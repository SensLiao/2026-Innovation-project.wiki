
## Segmentation.jsx
--
 
### 组件标识
- **文件名**：`Segmentation.jsx`
- **职责一句话**：`医疗影像分割主页面，串联图像上传、模型运行、掩码管理、聊天问答与报告生成全流程`
 
---
 
### Inputs（props）
 
\| 名称 \| 类型 \| 必填 \| 说明 \|
\|------\|------\|:---:\|------\|
\| — \| — \| — \| 页面作为顶层路由组件，所有状态自管，无父级 props \|
 
> 页面引用了 `Header`、`ReportPanel`、`SegmentationActionsBar` 等子组件，并负责向它们下发所需 props。
 
---
 
### Outputs（回调事件）
 
\| 名称 \| 签名 \| 触发时机 \| 期望返回 \|
\|------\|------\|---------\|----------\|
\| — \| — \| — \| 页面直接消费用户交互与副作用，不向外派发事件 \|
 
---
 
### 传递给子组件的关键 props
 
\| 子组件 \| Prop 名称 \| 类型 / 签名 \| 说明 \|
\|--------\|-----------\|--------------\|------\|
\| `SegmentationActionsBar` \| `isRunning` \| `boolean` \| 控制主按钮禁用与旋转动画 \|
\|  \| `disabled` \| `boolean` \| 当没有图片或正在运行时禁用整条工具栏 \|
\|  \| `counts` \| `{ points:number, newPoints:number } \\| undefined` \| 已选点及本轮新增点数，驱动 UI badge \|
\|  \| `labels` \| `{ run:string, undo:string, nextMask:string, reset:string }` \| 工具栏按钮文案 \|
\|  \| `onRunModel` \| `() => Promise<void>` \| 触发 `runModel`，封装 API 请求与遮罩更新 \|
\|  \| `onUndoPoints` \| `() => void` \| 回退最近一次新增点 \|
\|  \| `onStartNextMask` \| `() => void` \| 将当前掩码入栈并创建新掩码草稿 \|
\|  \| `onResetImage` \| `() => void` \| 清空所有点、掩码及画布状态 \|
\| `ReportPanel` \| `reportText` \| `string` \| 当前报告正文 \|
\|  \| `onChangeText` \| `(text:string) => void` \| 更新报告文本的回调 \|
\|  \| `model` \| `string` \| 当前所选报告模型名 \|
\|  \| `onChangeModel` \| `(model:string) => void` \| 切换模型并更新下拉 \|
\|  \| `samples` \| `{ medical:string, formal:string }` \| 医学/正式两种示例文本 \|
\|  \| `uploadedImage` \| `string \\| null` \| 上传的影像 dataURL，用于 ROI 预览 \|
\|  \| `masks` \| `Array<{ mask:number[]\\|TypedArray, maskDims:[number,number], visible:boolean, color?:string, name?:string }>` \| 掩码堆栈（按顺序渲染叠加） \|
\|  \| `origImSize` \| `[number, number] \\| null` \| 原图高宽，供画布缩放计算 \|
 
---
 
### 外部依赖（可选）
- **样式**：Tailwind CSS + `patient.css` 自定义布局与分割画布样式。
- **图标**：`lucide-react`（Eye / EyeOff / Trash2 / ChevronDown 等）。
- **网络**：`axios` 访问本地后端 `load_model`、`run_model`、`medical_report_*` 接口。
- **文件/图像工具**：原生 `FileReader`、`Image`、`canvas` API。
- **内部组件**：`Header`、`ReportPanel`、`SegmentationActionsBar`。
 
---
 
### 视觉/交互约束（摘要）
- 页面背景为蓝色渐变，核心内容置于白色卡片；运行模型时遮罩 + 旋转图标标示 loading。
- 左列是图像交互区：拖拽/点击上传文件；在画布上添加点提示；支持掩码可见性切换、删除、重命名、导出 PNG；提供折叠面板容纳多掩码。
- `SegmentationActionsBar` 固定在图像下方：主按钮触发模型推理，`…` 菜单列出撤销点 / 下一掩码 / 重置图像。
- 右列为报告与问答：包含 `ReportPanel` 编辑器、快捷示例填充、模型切换、聊天信息流，以及后续问答的输入框。
- Tab 切换 `Segmentation` / `Report`：切换至 `Segmentation` 时会触发一次重绘以保证画布尺寸正确。
 
---
 
### 内部状态（节选）
- **基础状态**：`fileName`、`uploadedImage`、`isRunning`、`model`、`mode`（前景/背景）、`tool`（仅 point）。
- **点 & 掩码**：`clickPoints`、`pointLabels`、`lastRunIndex`、`masks`、`currentMaskIndex`、`maskListOpen`、`maskColors`。
- **画布引用**：`dropZoneRef`、`imgElRef`、`canvasRef`、`redrawTick`，搭配 window resize 事件保证绘制正确。
- **报告/聊天**：`reportText`、`messages`、`isAnalysisTriggered`、`question` 等，用于驱动右侧面板。
 
---
 
### 主要副作用 & 方法
- `useEffect` 监听窗口尺寸及 Tab 切换，触发 `redrawTick` 让子元素重绘。
- `handleFile`：读取上传文件 → 预览 → 请求 `/api/load_model` 获取 embeddings。
- `runModel`：收集新增点、构造请求体调用 `/api/run_model`，成功后将掩码写入 `masks` 并记录 `lastRunIndex`。
- `handleGenerateReport` / `handleRefineReport`：分别调用 `/api/medical_report_init`、`/api/medical_report_rein` 生成或补充报告。
- `handleExportComposite`：将当前叠加结果导出为 PNG。
- 聊天相关方法负责维护 `messages` 队列与 `isAnalysisTriggered` 状态。
 
---
 
### Data Shapes
 
#### POST `http://localhost:3000/api/load_model`
上传表单：`FormData { image: File }` → 响应 `{ image_embeddings:number[], embedding_dims:number[] }`。
 
#### POST `http://localhost:3000/api/run_model`
```json
{
"image_embeddings": number[],
"embedding_dims": number[],
"point_coords": Array<[number, number]>,
"point_labels": number[],
"mask_input": number[] \| null,
"has_mask_input": [0] \| [1],
"orig_im_size": [number, number],
"hint_type": "point"
}
```
响应：`{ masks:number[], masks_shape:number[], low_res_masks:number[] \| null, low_res_masks_shape:number[] \| null }`
 
#### POST `http://localhost:3000/api/medical_report_init`
```json
{ "final_image": string }
```
响应：`{ report:string }`
 
#### POST `http://localhost:3000/api/medical_report_rein`
```json
{ "userMessage": string }
```
响应：`{ reply:string }`
 
---
 
## ReportPanel.jsx
 
### 组件标识
- **文件名**：`ReportPanel.jsx`
- **职责一句话**：`展示与编辑自动生成的医疗报告，并提供 ROI 预览、PDF 导出、复制、示例填充等工具`
 
---
 
### Inputs（props）
 
\| 名称 \| 类型 \| 必填 \| 说明 \|
\|------\|------\|:---:\|------\|
\| `reportText` \| `string` \| 是 \| 当前报告正文内容 \|
\| `onChangeText` \| `(text:string) => void` \| 是 \| 编辑模式下更新报告文本 \|
\| `model` \| `string` \| 是 \| 显示在报告头部的模型名称 \|
\| `onChangeModel` \| `(model:string) => void` \| 否 \| 模型下拉选择改变时触发 \|
\| `samples` \| `{ medical:string, formal:string }` \| 否 \| 医学风格与正式风格的示例文本按钮 \|
\| `uploadedImage` \| `string \\| null` \| 否 \| dataURL，ROI 预览中的原始图像 \|
\| `masks` \| `Array<{ mask:number[]\\|TypedArray, maskDims:[number,number], visible:boolean, color?:string, name?:string }>` \| 否 \| 掩码列表，用于 ROI 叠加 \|
\| `origImSize` \| `[number, number] \\| null` \| 否 \| 原始图像高宽，ROI 画布缩放参考 \|
 
---
 
### Outputs（回调事件）
 
\| 名称 \| 签名 \| 触发时机 \| 期望返回 \|
\|------\|------\|---------\|----------\|
\| `onChangeText` \| `(text:string) => void` \| 报告 `textarea` 输入时调用 \| — \|
\| `onChangeModel` \| `(model:string) => void` \| 模型选择下拉更新时调用 \| — \|
 
> 组件内部按钮（下载、复制、导出 PDF、查看 JSON 等）直接消费 DOM / Canvas，无额外外抛事件；若需接管可在外层包裹新的回调。
 
---
 
### 外部依赖（可选）
- **样式**：Tailwind CSS（容器、排版、按钮）。
- **图标**：`lucide-react`（Edit3 / Save / Download / Copy / Printer / Code2）。
- **导出**：`html2canvas`、`jspdf` 用于截图并生成 PDF。
 
---
 
### 视觉/交互约束（摘要）
- 顶部 `ReportToolbar` 以水平按钮列呈现操作，窄屏时可横向滚动；编辑/保存切换会聚焦文本域。
- 报告正文可在编辑与只读模式切换，保存时序列化 `{ model, timestamp, text }` 到控制台并展示提示。
- ROI 预览区固定高度（`h-[250px]`），根据 `origImSize` 计算缩放比例，叠加所有 `visible` 的掩码并应用 60% alpha。
- 右上角示例按钮快速填充 `samples` 文本；复制/下载/PDF 功能基于当前 DOM/Canvas 渲染结果。
- “View JSON” 打开模态显示带格式的报告 JSON 字符串；`showJSON` 状态控制遮罩与 Esc/点击关闭。
 
---
 
### 内部状态 & 引用
- `isEditing`：控制文本域是否可编辑。
- `showJSON`：控制 JSON 模态可见。
- `textAreaRef`、`hostRef`、`canvasRef`：分别引用文本域、ROI 容器与画布以便焦点与绘制管理。
 
---
 
### 主要方法
- `handleEdit` / `handleSave`：切换编辑态并在保存时打印序列化报告（可接入真实 API）。
- `handleDownload`：使用 `html2canvas` 截图 ROI 预览区并触发 PNG 下载。
- `handleDuplicate`：将报告文本写入剪贴板。
- `handlePrint`：结合 `jsPDF` 与 `html2canvas` 生成纵向 A4 PDF。
- `handleViewJSON`：打开 JSON 模态；同时提供关闭按钮与 Esc 监听。
- `useEffect`：根据 `uploadedImage`、`masks`、`origImSize` 重绘 ROI 叠加画布，并在窗口 resize 时刷新。
 
---
 
### Data Shapes
- **保存序列化**：`{ model:string, timestamp:string, text:string }`。
- **ROI 绘制**：`masks` 中每项需包含 `maskDims:[H,W]` 与与之匹配的 `mask` 线性数组（>0.5 视为填充）。
- **PDF 元数据**：导出时生成 `{ fileName: "medical-report-${ts}.pdf" }`（文件名含时间戳）。
