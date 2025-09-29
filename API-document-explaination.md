<html>
<body>
<!--StartFragment--><html><head></head><body><h1>医学图像工作流：LLM × Report 子系统 API 文档（整洁版 v1.0.0）</h1>
<blockquote>
<p><strong>目的</strong>：统一前后端与 LLM 网关的对接格式与约束，确保“分割 → 叠图 → 报告生成/迭代”链路稳定、可测、可追踪。</p>
<p><strong>范围</strong>：SecondPage.jsx / ReportPanel 前端、分割服务（ONNX Runtime / SAM‑Med2D）、报告服务网关（Node/Express 或 FastAPI）、LLM 提供商。</p>
</blockquote>
<hr>
<h2>1. 概要（Overview）</h2>
<p>医学图像工作流核心链路：</p>
<ol>
<li>
<p><strong>分割</strong>：前端上传影像触发 <strong><code inline="">/api/load_model</code></strong>、<strong><code inline="">/api/run_model</code></strong>；</p>
</li>
<li>
<p><strong>叠图</strong>：前端用 <strong><code inline="">composeOverlayPNG()</code></strong> 将原图与掩膜叠加导出；</p>
</li>
<li>
<p><strong>报告生成/迭代</strong>：调用 <strong><code inline="">/api/medical_report_init</code></strong> 产出初始报告；之后以 <strong><code inline="">/api/medical_report_rein</code></strong> 进行增量修订。</p>
</li>
</ol>
<p><strong>端点与关键前端函数</strong>：</p>
<ul>
<li>
<p><strong><code inline="">/api/load_model</code></strong></p>
</li>
<li>
<p><strong><code inline="">/api/run_model</code></strong></p>
</li>
<li>
<p><strong><code inline="">composeOverlayPNG()</code></strong></p>
</li>
<li>
<p><strong><code inline="">/api/medical_report_init</code></strong></p>
</li>
<li>
<p><strong><code inline="">/api/medical_report_rein</code></strong></p>
</li>
</ul>
<hr>
<h2>2. 角色与职责（R&amp;R）</h2>
<h3>前端（SecondPage.jsx / ReportPanel 等）</h3>
<ul>
<li>
<p>收集影像、ROI、用户指令。</p>
</li>
<li>
<p>调用 <code inline="">/api/load_model</code>、<code inline="">/api/run_model</code> 并校验掩膜尺寸。</p>
</li>
<li>
<p>生成 <code inline="">overlayBase64</code>（保持与分割区相同的视图裁剪/缩放）。</p>
</li>
<li>
<p>发起报告初始化与迭代请求，渲染返回的 <code inline="">reportJson</code> / 文本。</p>
</li>
</ul>
<h3>后端分割（ONNX Runtime / SAM‑Med2D）</h3>
<ul>
<li>
<p>缓存并复用 <code inline="">embeddingKey</code>。</p>
</li>
<li>
<p>返回 <code inline="">maskOutput</code>（扁平数组）与 <code inline="">maskDims</code> <code inline="">[H,W]</code>，<strong>长度一致</strong>。</p>
</li>
</ul>
<h3>报告服务网关（Node/Express 或 FastAPI）</h3>
<ul>
<li>
<p>构造 Prompt（System/Developer/User + 固定 Schema）。</p>
</li>
<li>
<p>调用 LLM 提供商，执行 Schema 校验、纠偏、落盘日志。</p>
</li>
<li>
<p>处理语言偏好、隐私过滤、错误重试、限流/熔断。</p>
</li>
</ul>
<h3>LLM</h3>
<ul>
<li>
<p><strong>严格 JSON‑only</strong> 输出 <code inline="">ReportJson</code> Schema。</p>
</li>
<li>
<p>保守生成；仅依据<strong>单张叠加图</strong>（原图 + 蓝色掩膜）。</p>
</li>
<li>
<p>禁止附加文本、代码块、<code inline="">null</code> 或多余键。</p>
</li>
</ul>
<h3>安全基线</h3>
<ul>
<li>
<p>使用 JWT（<code inline="">Authorization: Bearer &lt;token&gt;</code>）维护会话。</p>
</li>
<li>
<p>禁止回传 PHI（受保护健康信息）。</p>
</li>
<li>
<p>网关控制会话态与资源可见范围。</p>
</li>
</ul>
<hr>
<h2>3. 数据流与时序（Sequence）</h2>
<ol>
<li>
<p><strong>上传影像</strong>：前端提交 DICOM/PNG，校验并提取元数据。</p>
</li>
<li>
<p><strong><code inline="">/api/load_model</code></strong>：返回 <code inline="">embeddingKey</code>（需缓存）。</p>
</li>
<li>
<p><strong><code inline="">/api/run_model</code></strong>：输入 <code inline="">embeddingKey</code> 与参数，返回 <code inline="">maskOutput</code>、<code inline="">maskDims</code>；前端校验 <code inline="">maskOutput.length === maskDims[0] * maskDims[1]</code>。</p>
</li>
<li>
<p><strong><code inline="">composeOverlayPNG()</code></strong>：输出叠图 <code inline="">overlayBase64</code>（注意尺寸、裁剪、配准）。</p>
</li>
<li>
<p><strong><code inline="">/api/medical_report_init</code></strong>：提交叠图、元数据、ROI，LLM 生成初始报告。</p>
</li>
<li>
<p><strong>渲染与缓存</strong>：前端渲染 <code inline="">reportJson</code> 与可选 <code inline="">renderText</code>，保存 <code inline="">conversationId</code>、<code inline="">lastReportJson</code>。</p>
</li>
<li>
<p><strong><code inline="">/api/medical_report_rein</code></strong>：基于上一轮 <code inline="">reportJson</code> + 用户反馈增量修订（保持 Schema 与概率约束）。</p>
</li>
</ol>
<blockquote>
<p><strong>易错点</strong>：</p>
<ul>
<li>
<p>掩膜尺寸必须匹配原图；<code inline="">bbox/centroid</code> 与原图坐标系一致。</p>
</li>
<li>
<p><code inline="">pixelSpacing</code> 为空时，必须加“仅以像素计”免责声明。</p>
</li>
<li>
<p>语言偏好、token 统计随响应返回。</p>
</li>
</ul>
</blockquote>
<hr>
<h2>4. 前端组件交互（Segmentation.jsx × ReportPanel.jsx × Chatbot）</h2>
<ul>
<li>
<p><strong>Segmentation</strong> 页面通过状态钩子维护：上传文件、掩膜、交互点、聊天上下文等，为 Analyse/聊天提供上下文。</p>
</li>
<li>
<p><strong>Analyse 按钮 → <code inline="">handleAnalysis()</code></strong>：</p>
<ol>
<li>
<p>用 <code inline="">composeOverlayPNG()</code> + <code inline="">blobToDataURL()</code> 生成叠图；</p>
</li>
<li>
<p>调用 <code inline="">/api/medical_report_init</code>；</p>
</li>
<li>
<p>将返回写入 <code inline="">reportText</code>，切换到 Report 标签页，并置 <code inline="">isAnalysisTriggered = true</code>。</p>
</li>
</ol>
</li>
<li>
<p><strong>聊天 <code inline="">sendMessage()</code></strong>：</p>
<ul>
<li>
<p>校验是否已有 embeddings 且已触发 Analyse；</p>
</li>
<li>
<p>队列 <code inline="">messages</code> 推入 user 提问，调用 <code inline="">/api/medical_report_rein</code>；</p>
</li>
<li>
<p>用占位消息等待回包并替换，最后解除运行态。</p>
</li>
</ul>
</li>
<li>
<p><code inline="">isAnalysisTriggered</code> 与 <code inline="">messages</code> 状态共管，确保先 Analyse 再迭代。</p>
</li>
</ul>
<h3>4.1 方法与状态变量一览（Segmentation.jsx）</h3>

名称 | 类型 / 数据格式 | 作用
-- | -- | --
handleAnalysis() | () => Promise<void> | 叠图 → POST /api/medical_report_init → 更新 reportText / activeTab / isAnalysisTriggered
composeOverlayPNG(options) | { imageEl; mask:number[]; maskDims:[H,W]; overlayColor?; overlayOpacity?; scale_factor?; export_quality? } => Promise<Blob> | 前端重建与导出掩膜叠加图；mask.length === maskDims[0]*maskDims[1]
blobToDataURL(blob) | Blob -> Promise<string> | 叠图转 Base64 用于请求体
sendMessage() | () => Promise<void> | 向 /api/medical_report_rein 发送 userMessage 并更新 messages
messages | `Array<{ role:"user" | "assistant"; text:string }>`
question | string | 文本域输入，作为 userMessage
imageEmbeddings | number[] | /api/load_model 返回的 embedding；缺失时阻止请求
maskOutput / maskDims | number[] / Float32Array & [number, number] | 掩膜数据与尺寸
reportText | string | Report 标签页显示的报告正文
model | string | 当前模型名称（用于 UI 展示与上下文）
activeTab | `"segmentation" | "report"`
isAnalysisTriggered | boolean | 是否已生成初始报告
clickPoints / pointLabels | Array<{x,y}> / number[] | 分割提示点与前/背景标签


<p><strong>重试策略</strong></p>
<ul>
<li>
<p>对 <code inline="">429/500</code>：<strong>指数退避</strong>，最大重试 2 次。</p>
</li>
<li>
<p>对 <code inline="">422</code>：<strong>不自动重试</strong>（由前端提示用户手动重试）。</p>
</li>
</ul>
<hr>
<h2>10. 安全与合规</h2>
<ul>
<li>
<p><strong>JWT</strong>：所有受控端点均需 <code inline="">Authorization: Bearer &lt;token&gt;</code>。</p>
</li>
<li>
<p><strong>PHI 隐私</strong>：严禁回传病人姓名、ID 等敏感信息。</p>
</li>
<li>
<p><strong>最小可见性</strong>：网关按会话/资源作用域下发数据。</p>
</li>
</ul>
<hr>
<h2>11. 检查清单（Checklist）</h2>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" disabled=""> 缓存：<code inline="">embeddingKey</code>、<code inline="">conversationId</code> 已保存并随请求传递。</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> 尺寸一致性：<code inline="">maskOutput.length === maskDims[0] * maskDims[1]</code>。</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> 语言一致性：<code inline="">language: 'zh-CN'</code> 时报告与免责声明均为中文。</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> 隐私合规：输出不含 PHI。</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> 免责声明：<code inline="">pixelSpacing</code> 为空时包含“仅以像素计”。</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> 前端健壮性：失败重试、并发队列/防抖、（如使用）RLE 解码与对齐。</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> 概率约束：鉴别诊断概率在 <code inline="">[0,1]</code>，总和 <code inline="">≤ 1.0</code>。</p>
</li>
</ul>
<hr>
<h2>12. 附录：Prompt 模板（给模型/代理同学）</h2>
<p><strong>System（固定）</strong></p>
<pre><code>You are a board-certified radiologist. Generate findings and an impression strictly from ONE overlay image (original image + lesion mask in blue). Be conservative; separate objective findings from diagnostic impression. Output ONLY one JSON object that matches the schema. No prose, no code fences, no extra keys, no trailing commas. Missing values must be empty strings or empty arrays. Probabilities in [0.0, 1.0].
</code></pre>
<p><strong>Developer（可选注入）</strong></p>
<pre><code>Enforce Chinese output when language === "zh-CN".
If pixelSpacing is empty, include size limitation in disclaimers.
Do not infer beyond the single slice; suggest further imaging conservatively.
</code></pre>
<p><strong>User（初始化）</strong></p>
<pre><code class="language-json">{
  "language": "zh-CN",
  "overlayBase64": "...",
  "imageMeta": { "modality": "CT", "plane": "axial", "sizeHW": [512,512], "pixelSpacing": [] },
  "roi": { "maskDims": [512,512], "areaPx": 8200, "bbox": { "x": 300, "y": 270, "w": 120, "h": 100 }, "centroid": [355,315], "huStats": { "mean": -50.3, "p10": -150.0, "p90": 20.0 } },
  "style": { "tone": "objective" }
}
</code></pre>
<p><strong>User（迭代）</strong></p>
<pre><code class="language-json">{
  "lastReportJson": { "...": "..." },
  "userMessage": "请补充是否建议短期随访 CT。",
  "language": "zh-CN",
  "constraints": { "probabilitySumUpperBound": 1.0 }
}
</code></pre>
<p><strong>Schema（嵌入 Prompt）</strong></p>
<pre><code class="language-json">{
  "findings": {
    "location": "",
    "shape_margins": "",
    "density_signal": "",
    "relation_adjacent": "",
    "pertinent_negatives": ""
  },
  "impression": {
    "differentials": [ { "diagnosis": "", "probability": 0.0, "justification": "" } ],
    "disclaimers": []
  }
}
</code></pre>
<hr>
<h2>13. 修订记录</h2>
<ul>
<li>
<p><strong>v1.0.0（2025‑09‑29）</strong>：首版整合与格式整理。</p>
</li>
</ul></body></html><!--EndFragment-->
</body>
</html>