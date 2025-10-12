<html>
<body>
<!--StartFragment--><html><head></head><body><pre><code class="language-md"># Segmentation.jsx &amp; ReportPanel.jsx — I/O Specs (Optimized)

&gt; 面向单文件/组件的**输入输出与数据形状**说明。仅关注核心交互与接口格式，便于联调与维护。

---

## Segmentation.jsx

### 组件标识
- **文件名**：`Segmentation.jsx`
- **职责**：医疗影像分割主页面，串联**上传 → 运行模型 → 掩码管理 → Analyse → 聊天/报告**全流程。

### Inputs（props）
- 顶层路由页面：**无外部 props**（自管理全部状态）。
- 页面向子组件（如 `Header`、`ReportPanel`、`SegmentationActionsBar`）**下发 props**（见下节）。

### Outputs（回调事件）
- 顶层页面：**不向外派发事件**（内部消费用户交互与副作用）。

### 传递给子组件的关键 props

| 子组件 | Prop 名称 | 类型 / 签名 | 说明 |
|---|---|---|---|
| `SegmentationActionsBar` | `isRunning` | `boolean` | 控制主按钮禁用与旋转 |
|  | `disabled` | `boolean` | 无图/运行中禁用整条工具栏 |
|  | `counts` | `{ points:number, newPoints:number } \| undefined` | 已选点/本轮新增点（驱动徽标） |
|  | `labels` | `{ run:string, undo:string, nextMask:string, reset:string }` | 工具栏按钮文案 |
|  | `onRunModel` | `() =&gt; Promise&lt;void&gt;` | 触发 `runModel`（封装请求与掩码更新） |
|  | `onUndoPoints` | `() =&gt; void` | 撤回最近新增点 |
|  | `onStartNextMask` | `() =&gt; void` | 当前掩码入栈，新建下一掩码草稿 |
|  | `onResetImage` | `() =&gt; void` | 清空点、掩码及画布状态 |
| `ReportPanel` | `reportText` | `string` | 报告正文 |
|  | `onChangeText` | `(text:string) =&gt; void` | 更新报告文本 |
|  | `model` | `string` | 报告模型名 |
|  | `onChangeModel` | `(model:string) =&gt; void` | 切换模型 |
|  | `samples` | `{ medical:string, formal:string }` | 示例文本 |
|  | `uploadedImage` | `string \| null` | 影像 dataURL（ROI 预览） |
|  | `masks` | `Array&lt;{ mask:number[]\|TypedArray; maskDims:[number,number]; visible:boolean; color?:string; name?:string }&gt;` | 掩码堆栈（顺序叠加） |
|  | `origImSize` | `[number, number] \| null` | 原图高宽（缩放参考） |

### 外部依赖（摘要）
- **样式**：Tailwind CSS、`patient.css`
- **图标**：`lucide-react`（Eye / EyeOff / Trash2 / ChevronDown …）
- **网络**：`axios`（`/api/load_model`、`/api/run_model`、`/api/medical_report_*`）
- **图像/文件**：`FileReader`、`Image`、`canvas`

### 视觉/交互约束（摘要）
- 左列：图像交互区（拖拽/点击上传、加点、掩码可见/删除/重命名、导出 PNG、多掩码折叠面板）。
- 图像下方：`SegmentationActionsBar`（主按钮 + `…` 溢出菜单：撤销点/下一掩码/重置）。
- 右列：报告与问答（`ReportPanel` 编辑器、示例填充、模型切换、消息流与输入框）。
- 切换 Tab（Segmentation/Report）时触发重绘，保证画布尺寸正确。
- 运行中显示遮罩与旋转图标。

### 内部状态（节选）
- 基础：`fileName`、`uploadedImage`、`isRunning`、`model`、`mode`（前景/背景）、`tool`（point）
- 点 &amp; 掩码：`clickPoints`、`pointLabels`、`lastRunIndex`、`masks`、`currentMaskIndex`、`maskListOpen`、`maskColors`
- 引用：`dropZoneRef`、`imgElRef`、`canvasRef`、`redrawTick`
- 报告/聊天：`reportText`、`messages`、`isAnalysisTriggered`、`question`

### 主要副作用 &amp; 方法
- `useEffect`：监听窗口尺寸/Tab 切换 → `redrawTick` 触发重绘
- `handleFile`：读取文件 → 预览 → `POST /api/load_model` 取 embeddings
- `runModel`：收集**新增点** → `POST /api/run_model` → 写入掩码、推进 `lastRunIndex`
- `handleGenerateReport` / `handleRefineReport`：`POST /api/medical_report_init` / `…_rein`
- `handleExportComposite`：导出当前叠加 PNG
- 聊天：维护 `messages` 队列与 `isAnalysisTriggered`

### Data Shapes

#### `POST http://localhost:3000/api/load_model`
- **请求**：`FormData { image: File }`
- **响应**
  ```json
  { "image_embeddings": [/* number */], "embedding_dims": [/* n,c,h,w */] }
</code></pre>
<h4><code inline="">POST http://localhost:3000/api/run_model</code></h4>
<ul>
<li>
<p><strong>请求</strong></p>
<pre><code class="language-json">{
  "image_embeddings": [/* number */],
  "embedding_dims": [/* n,c,h,w */],
  "point_coords": [[/* x */, /* y */]],
  "point_labels": [/* 0|1 */],
  "mask_input": null,
  "has_mask_input": [0],
  "orig_im_size": [/* H */, /* W */],
  "hint_type": "point"
}
</code></pre>
</li>
<li>
<p><strong>响应</strong></p>
<pre><code class="language-json">{
  "masks": [/* number */],
  "masks_shape": [/* ..., H, W */],
  "low_res_masks": [/* number */],
  "low_res_masks_shape": [/* ..., h, w */]
}
</code></pre>
</li>
</ul>
<h4><code inline="">POST http://localhost:3000/api/medical_report_init</code></h4>
<ul>
<li>
<p><strong>请求</strong></p>
<pre><code class="language-json">{ "final_image": "data:image/png;base64,..." }
</code></pre>
</li>
<li>
<p><strong>响应</strong></p>
<pre><code class="language-json">{ "report": "..." }
</code></pre>
</li>
</ul>
<h4><code inline="">POST http://localhost:3000/api/medical_report_rein</code></h4>
<ul>
<li>
<p><strong>请求</strong></p>
<pre><code class="language-json">{ "userMessage": "..." }
</code></pre>
</li>
<li>
<p><strong>响应</strong></p>
<pre><code class="language-json">{ "reply": "..." }
</code></pre>
</li>
</ul>
<hr>
<h2>ReportPanel.jsx</h2>
<h3>组件标识</h3>
<ul>
<li>
<p><strong>文件名</strong>：<code inline="">ReportPanel.jsx</code></p>
</li>
<li>
<p><strong>职责</strong>：展示/编辑自动生成的医疗报告，提供 ROI 叠加预览、复制/下载/PDF、示例填充等。</p>
</li>
</ul>
<h3>Inputs（props）</h3>

名称 | 类型 | 必填 | 说明
-- | -- | -- | --
reportText | string | 是 | 报告正文
onChangeText | (text:string) => void | 是 | 文本更新回调
model | string | 是 | 模型名称
onChangeModel | (model:string) => void | 否 | 切换模型
samples | { medical:string, formal:string } | 否 | 示例文本
uploadedImage | string \| null | 否 | ROI 预览原图（dataURL）
masks | Array<{ mask:number[]\|TypedArray; maskDims:[number,number]; visible:boolean; color?:string; name?:string }> | 否 | 叠加掩码
origImSize | [number, number] \| null | 否 | 原图高宽（缩放参考）


<blockquote>
<p>内部操作（下载、复制、PDF、查看 JSON）<strong>直接消费 DOM/Canvas</strong>；若需上抛事件，可在外层包裹代理。</p>
</blockquote>
<h3>外部依赖（摘要）</h3>
<ul>
<li>
<p><strong>样式</strong>：Tailwind</p>
</li>
<li>
<p><strong>图标</strong>：<code inline="">lucide-react</code>（Edit3 / Save / Download / Copy / Printer / Code2）</p>
</li>
<li>
<p><strong>导出</strong>：<code inline="">html2canvas</code>、<code inline="">jspdf</code></p>
</li>
</ul>
<h3>视觉/交互约束（摘要）</h3>
<ul>
<li>
<p>顶部工具栏水平排列，窄屏可横向滚动；编辑/保存自动聚焦。</p>
</li>
<li>
<p>ROI 预览固定高（约 <code inline="">h-[250px]</code>），按 <code inline="">origImSize</code> 计算缩放；对所有 <code inline="">visible</code> 掩码以 60% alpha 叠加。</p>
</li>
<li>
<p>示例按钮一键填充 <code inline="">samples</code>；复制/下载/PDF 基于当前渲染结果。</p>
</li>
<li>
<p>“View JSON” 以模态展示，支持 <code inline="">Esc</code>/点击遮罩关闭。</p>
</li>
</ul>
<h3>内部状态 &amp; 引用</h3>
<ul>
<li>
<p><code inline="">isEditing</code>（编辑态）、<code inline="">showJSON</code>（JSON 模态）</p>
</li>
<li>
<p><code inline="">textAreaRef</code>、<code inline="">hostRef</code>、<code inline="">canvasRef</code>（焦点与绘制管理）</p>
</li>
</ul>
<h3>主要方法</h3>
<ul>
<li>
<p><code inline="">handleEdit</code> / <code inline="">handleSave</code>：切换编辑态并在保存时序列化 <code inline="">{ model, timestamp, text }</code></p>
</li>
<li>
<p><code inline="">handleDownload</code>：<code inline="">html2canvas</code> 截图 ROI → PNG 下载</p>
</li>
<li>
<p><code inline="">handleDuplicate</code>：复制报告文本到剪贴板</p>
</li>
<li>
<p><code inline="">handlePrint</code>：<code inline="">html2canvas</code> + <code inline="">jsPDF</code> 生成 A4 纵向 PDF</p>
</li>
<li>
<p><code inline="">handleViewJSON</code>：打开/关闭 JSON 模态</p>
</li>
<li>
<p><code inline="">useEffect</code>：监听 <code inline="">uploadedImage/masks/origImSize</code> 与窗口 <code inline="">resize</code> 以重绘 ROI</p>
</li>
</ul>
<h3>Data Shapes</h3>
<ul>
<li>
<p><strong>保存序列化</strong>：<code inline="">{ model:string, timestamp:string, text:string }</code></p>
</li>
<li>
<p><strong>ROI 绘制</strong>：<code inline="">maskDims:[H,W]</code> 与匹配长度的线性 <code inline="">mask</code>（阈值 &gt;0.5 视为填充）</p>
</li>
<li>
<p><strong>PDF 元数据</strong>：<code inline="">{ fileName: "medical-report-&lt;ISO_DATE&gt;.pdf" }</code></p>
</li>
</ul>
<pre><code>::contentReference[oaicite:0]{index=0}
</code></pre></body></html><!--EndFragment-->
</body>
</html>