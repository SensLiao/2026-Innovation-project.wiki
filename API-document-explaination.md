````md
# SOMA Segmentation ↔ Chatbot ↔ ReportPanel — Integration Notes (v2)

本说明文档以 **Markdown 源码** 形式提供，记录了 `SegmentationPage` 与 `ReportPanel` 之间的**数据流**、**约束**、**按钮与方法契约**以及**故障排查**。实现细节完全贴合你之前的代码（包含：仅用“新增点”运行模型、前/后景点位、object-contain 叠加、Analyse 工作流、聊天前置门禁、导出覆盖图等）。

---

## 1) 组件职责与“唯一真相”状态（SegmentationPage）

**SegmentationPage** 持有分割与聊天/报告的所有“唯一真相”状态（canonical state）：

```ts
// —— 分割产物 —— //
uploadedImage: string | null             // dataURL，用于预览与叠加
origImSize: [number, number]             // [H, W] 原图尺寸（naturalWidth/Height）
imageEmbeddings: number[]                // /api/load_model 返回
embeddingsDims: number[]                 // /api/load_model 返回（如 [1,256,16,16]）

clickPoints: Array<{x:number, y:number}> // 归一化到图像矩形 [0..1]（仅限图像区域）
pointLabels: number[]                     // 1=前景(蓝点)、0=背景(红点)
lastRunIndex: number                      // “新增点”的分界索引（上次 run 后的位置）

maskOutput: number[] | Float32Array | null // 展示用平铺掩码（长度=H*W）
maskDims: [number, number] | null          // [H, W] 对应 maskOutput
maskInput: number[] | null                 // 低分辨率 logits（refine 用）
hasMaskInput: [0] | [1]
lowResStack: number[][]                    // 细化历史（可选）

// —— 交互模式 —— //
mode: "foreground" | "background"         // 决定后续点击点的标签 (1/0)
tool: "point" | "box" | "everything"      // 当前工具（后端目前只支持 point）

// —— 聊天 / 报告 —— //
reportText: string
question: string
messages: Array<{ role: "user" | "assistant"; text: string }>
isAnalysisTriggered: boolean
activeTab: "segmentation" | "report"

// —— 其它 —— //
isRunning: boolean
fileName: string | null
````

**核心约束（Guards）**

* `sendMessage()` 在满足 `imageEmbeddings.length > 0 && isAnalysisTriggered === true` 之前**禁止发送**。
* `runModel()` 必须有**新增点**：

  * 若 `clickPoints.slice(lastRunIndex).length === 0` → 弹窗提示“请先添加新的点再运行模型”。
  * 仅把**新增点/标签**发往 `/api/run_model`（细化 refine）。
  * 如果任一**新增前景点**落在当前掩码**外部** → 切换为 **recompute**（但依旧**只**发送新增点；同时 `mask_input=null`）。
* 点击点**只允许在图像区域内**（object-contain 计算的图像矩形），超出不采集。
* 点位颜色：**前景(1)=蓝点**，**背景(0)=红点**；点位在多次运行后**持续显示**（历史可视保留）。

---

## 2) 生命周期：上传 → Embedding → 打点 → Run Model → Analyse

### 2.1 上传/拖拽

* 文件输入：`accept="image/png,image/jpeg"`（只接收 PNG/JPEG）。
* 选择/拖拽后：

  1. 转为 dataURL → `uploadedImage`；
  2. `POST /api/load_model` with `FormData{ image: File }`；
  3. 保存 `imageEmbeddings`, `embeddingsDims`；
  4. `origImSize` 延迟读取（离屏 `<img>`），首次运行/导出时保证拿到。

### 2.2 打点（只在图像区域）

* `handleContainerClick(e)`：

  * 计算 dropzone 内**图像矩形**（object-contain），限制点击命中区域；
  * 命中后把点击位置**归一化**到图像矩形 `[0..1]`；
  * `mode==="foreground"` → `label=1`（蓝点）；`mode==="background"` → `label=0`（红点）；
  * 以小圆点叠在图像上，**前景蓝 / 背景红**。

### 2.3 Run Model（仅新增点）

**请求体**（仅包含 “新增点”）：

```ts
POST /api/run_model
{
  image_embeddings: number[],
  embedding_dims: number[],
  point_coords: Array<[x:number, y:number]>, // 新增点，映射到原图像素空间
  point_labels: number[],                    // 新增标签
  mask_input: number[] | null,               // 细化时提供，重算时为 null
  has_mask_input: [1] | [0],
  orig_im_size: [H:number, W:number],
  hint_type: "point"
}
```

**返回体**：

```json
{
  "masks": number[],                 // 平铺掩码，长度 = H*W
  "masks_shape": [ ..., H, W ],      // 末两维是 H、W
  "low_res_masks": number[] | null,
  "low_res_masks_shape": [ ..., h, w ] | null
}
```

**Refine vs Recompute**：

* 默认 `wantRefine = !!maskInput && hasMaskInput[0] === 1`；
* 若任一**新增前景点**落在当前掩码**之外** → `wantRefine = false`（重算，`mask_input=null`）；
* `mask_input` 必须是**平方长度**（如 64×64, 256×256），否则不要传（避免 ORT Resize 报错）。

成功后：

* 更新 `maskOutput`, `maskDims`；如果返回 `low_res_masks` → `maskInput=low_res_masks; hasMaskInput=[1]; lowResStack.push(low_res_masks)`；
* `lastRunIndex = clickPoints.length`（推进分界）。

### 2.4 Analyse（生成叠加图并初始化报告）

* `handleAnalysis()` 使用：

```ts
composeOverlayPNG({
  imageEl: imgElRef.current,       // 已加载的 <img>
  mask: maskOutput,                // 数组/TypedArray，长度 = H*W
  maskDims: [H, W],                // 与 mask 匹配
  overlayColor: "#1E90FF",
  overlayOpacity: 0.6,
  scale_factor: 0.6,
  export_quality: 0.8
})
```

* 得到 `Blob` → `dataURL`，`POST /api/medical_report_init { final_image }`；
* 成功后：`reportText = res.report; activeTab="report"; isAnalysisTriggered = true`。

### 2.5 导出覆盖图（PNG）

* `handleExportOverlay()` 也基于 `composeOverlayPNG()`，但 `scale_factor:1, export_quality:1`，下载文件名形如 `overlay_YYYY-MM-DDTHH-MM-SS.png`。

---

## 3) 聊天前置门禁与流程

### 3.1 `sendMessage()`

**门禁**：

* `imageEmbeddings.length > 0`
* `isAnalysisTriggered === true`

流程：

1. 压入用户消息 + 占位助理消息 `{ role:"assistant", text:"loading" }`；
2. `POST /api/medical_report_rein { userMessage }`；
3. 以返回内容替换占位消息；`isRunning=false`。

### 3.2 渲染规则

* `messages.length === 0` → 展示默认对话样例；
* 任一助理消息 `text === "loading"` → 渲染省略号“…”直至被替换。

---

## 4) ReportPanel — Prop 合同与 ROI 叠加渲染

**Segmentation → ReportPanel Props**（保持简洁、权责清晰）：

```ts
type ReportPanelProps = {
  reportText: string
  onChangeText: (t: string) => void
  model: string
  onChangeModel?: (m: string) => void
  samples?: { medical: string; formal: string }

  // 用于 ROI 预览画布叠加
  uploadedImage?: string | null
  maskOutput?: number[] | Float32Array | null
  maskDims?: [number, number] | null
  origImSize?: [number, number] | null
}
```

**ROI 叠加渲染**：

* `useEffect` 监听 `uploadedImage`, `maskOutput`, `maskDims`, `origImSize`，每次按**object-contain** 计算 `(drawW, drawH, offsetX, offsetY)`：

  * 先绘制原图，再把 `maskOutput` 转换到临时 canvas，再以**最近邻**缩放绘制到 `drawW × drawH`，叠加在 ROI 画布上（DodgerBlue 60% 透明），与分割视图一致；
  * DPR 适配，并在窗口 resize 时重绘。

**Toolbar 功能**（已实现）：

* **Edit**：切换报告 `readOnly`，进入编辑时自动 focus；
* **Save**：写入 `localStorage`（`soma_report_last`，并追加到 `soma_report_history`）；
* **Download**：下载 `.txt`（附带模型、生成时间、掩码元信息 + 正文）；
* **Duplicate**：拷贝报告到系统剪贴板（失败回退 `prompt`）；
* **Print/PDF**：新开窗口，嵌入 ROI 画布的 PNG 和报告文本，触发 `window.print()`（可另存为 PDF）；
* **View JSON**：展开/收起精简 JSON 元数据（不内嵌完整 base64 图片/掩码以保持轻量）。

---

## 5) 关键工具函数 & 点击区域计算

### 5.1 `composeOverlayPNG`（Analyse & Export 共用）

```ts
type ComposeArgs = {
  imageEl: HTMLImageElement            // 必须已加载
  mask: number[] | Float32Array        // 长度 = mH*mW
  maskDims: [number, number]           // [mH, mW]
  overlayColor?: string                // 默认 "#FF4D4F"
  overlayOpacity?: number              // 0..1，默认 0.35
  scale_factor?: number                // 0..1，下采样导出，默认 0.8
  export_quality?: number              // 0..1，默认 0.8
}
→ Promise<Blob>                         // 优先 webp → jpeg → png
```

* 校验 `mask.length === mH * mW`；
* 以原图像素尺寸绘制底图，再最近邻放大叠加掩码；可按需下采样导出。

### 5.2 `getImageRect`（点击命中测试 & 叠加绘制）

```ts
function getImageRect(
  containerW: number,
  containerH: number,
  naturalW: number,
  naturalH: number
): { drawW:number; drawH:number; offsetX:number; offsetY:number }
```

* 计算具有 `object-contain` 语义的绘制矩形（用于点击 & 画布叠加），点击点坐标需先转为该矩形内的相对坐标，再归一化。

---

## 6) 后端接口契约（最小版本）

### `/api/load_model`

**请求**：`multipart/form-data`，字段 `image: File`
**返回**：

```json
{
  "image_embeddings": [ ... ],
  "embedding_dims": [1, 256, 16, 16]
}
```

### `/api/run_model`

**请求**：见 §2.3
**返回**：

```json
{
  "masks": [ ... ],
  "masks_shape": [*, H, W],
  "low_res_masks": [ ... ] | null,
  "low_res_masks_shape": [*, h, w] | null
}
```

### `/api/medical_report_init`

**请求**：

```json
{ "final_image": "data:image/png;base64,..." }
```

**返回**：

```json
{ "report": "..." }
```

### `/api/medical_report_rein`

**请求**：

```json
{ "userMessage": "..." }
```

**返回**：

```json
{ "reply": "..." }
```

---

## 7) 视觉语义与一致性

* **点位颜色**：前景=**蓝**（label=1），背景=**红**（label=0）；历史点位**保留**呈现；
* **掩码颜色**：**DodgerBlue**，60% 透明；分割视图 & 报告视图保持一致；
* **点击区域**：严格限制在**图像矩形**内（基于 object-contain 计算），避免误点触发。

---

## 8) 故障排查要点

* `/api/run_model` 报 **Resize/Scale** 错：

  * 确保 `orig_im_size=[H,W]` 为**正整数**；
  * `mask_input` 要么是 **null**，要么是**平方长度**数组（64×64、256×256 …）；
  * `point_coords` 应为**原图像素空间**整数；
* `sendMessage` 无响应：检查 `isAnalysisTriggered === true`；
* 导出失败：确认 `imgElRef.current`、`maskOutput`、`maskDims` 均已准备好。

---

## 9) 后续扩展（Hook 位）

* 工具 `"box"`：加框选交互，传 `hint_type:"box"` & `box_coords`；
* 多掩码：返回多头时增加“掩码索引”选择或合并策略；
* 报告自动保存（防抖）到 `localStorage`；
* 导出时附带 RLE/PNG 掩码以便溯源；
* 分割视图支持缩放/拖拽（注意命中测试坐标的换算）。

---

```
```
