<html>
<body>
<!--StartFragment--><html><head></head><body><h1>概要</h1>
<p>本文件明确 <strong>分割模块 → 叠图导出 → LLM 报告生成/迭代</strong> 的端到端接口与职责划分，覆盖前后端调用方式、参数、字段示例与约束。内容依据你项目既有合同（SecondPage.jsx 说明）与现状整理：</p>
<ul>
<li>
<p>上传 → <strong><code inline="">POST /api/load_model</code></strong>（返回 image_embeddings）</p>
</li>
<li>
<p>点按/提示 → <strong><code inline="">POST /api/run_model</code></strong>（支持 <code inline="">refine</code>/<code inline="">recompute</code>、<code inline="">mask_input</code>/<code inline="">has_mask_input</code>，返回 <code inline="">maskOutput</code> 扁平数组与 <code inline="">maskDims [H,W]</code>）</p>
</li>
<li>
<p>叠图导出 → <strong>composeOverlayPNG()</strong>（前端生成 <code inline="">overlayBase64</code>）</p>
</li>
<li>
<p>LLM 报告（初始化） → <strong><code inline="">POST /api/medical_report_init</code></strong>（携带 overlay、ROI 统计与上下文）</p>
</li>
<li>
<p>LLM 报告（迭代/对话） → <strong><code inline="">POST /api/medical_report_rein</code></strong>（基于会话与最新报告 JSON 进行增量/重写）</p>
</li>
</ul>
<hr>
<h2>1. 角色与职责</h2>

模块 | 职责 | 主要入口 | 产出
-- | -- | -- | --
前端 · 分割交互（SecondPage.jsx/ReportPanel） | 读取影像、触发推理、接管用户点按、生成叠图、发起报告请求 | load_model→run_model→composeOverlayPNG→medical_report_init | maskDims、maskOutput、overlayBase64、初次报告/迭代结果渲染
后端 · 分割推理（Node/ONNX Runtime） | 预处理、生成/缓存 image_embeddings、根据点击与 mask_input 计算掩膜 | /api/load_model、/api/run_model | image_embeddings（可选缓存键）、maskOutput（扁平）、maskDims
后端 · 报告服务（LLM 网关） | 包装提示词与上下文，调用 LLM，返回结构化报告 JSON + 渲染文本 | /api/medical_report_init、/api/medical_report_rein | reportJson（结构化）、text（可渲染 Markdown/HTML）、conversationId
LLM（模型/供应商） | 严格遵守输出 Schema（JSON-only），生成/修改报告、保持医用措辞与审慎免责声明 | 由报告服务统一调用 | 结构化 JSON（见 §6 Schema）与理由、概率


<hr>
<h2>9. LLM 提示词（优化版，可直接复制给模型同学）</h2>
<h3>9.1 System（固定）</h3>
<pre><code>You are a board‑certified radiologist. Generate findings and an impression strictly from ONE overlay image (original + lesion mask in blue). Be conservative. Output one JSON object only, matching the schema. No prose, no code fences, no extra keys, no trailing commas. Missing values must be empty strings or empty arrays. Probabilities in [0.0, 1.0].
</code></pre>
<h3>9.2 User 模板（带占位符）</h3>
<pre><code># Inputs
- overlayBase64: &lt;base64 PNG&gt;
- imageMeta: { modality: &lt;CT|MR|...&gt;, plane: &lt;axial|...&gt;, sizeHW: [H,W], pixelSpacing: &lt;[] if unknown&gt; }
- roi: { maskDims: [H,W], areaPx: N, bbox: {x,y,w,h}, centroid: [cx,cy], huStats?: {mean,p10,p90} }

# Task
- Analyze ONLY the provided overlay.
- Provide objective findings (location, shape/margins, density/signal, relation to adjacent structures, pertinent negatives).
- Provide a concise impression with differentials ranked by likelihood and short justifications.

# Hard Rules
1) Return ONLY a single valid JSON object.
2) Use exact keys and types as in the schema below. Do not add keys or rename keys.
3) Unknown → empty string '' or empty array [].
4) Probabilities 0.0–1.0.

# Schema
{
  "findings": {
    "location": "",
    "shape_margins": "",
    "density_signal": "",
    "relation_adjacent": "",
    "pertinent_negatives": ""
  },
  "impression": {
    "differentials": [
      { "diagnosis": "", "probability": 0.0, "justification": "" }
    ],
    "disclaimers": []
  }
}

# Notes
- If pixelSpacing is empty, explicitly state size limits in disclaimers.
- Do not infer beyond the single slice; recommend further imaging when appropriate.
</code></pre>
<h3>9.3 迭代（Rein）指令模板</h3>
<pre><code>Given lastReportJson and new instruction &lt;userMessage&gt;, update the JSON while keeping the schema constraints. Adjust probabilities to sum ≤ 1.0 and reflect reasoning succinctly. Output JSON only.
</code></pre>
<h3>9.4 审计与兜底</h3>
<ul>
<li>
<p>报告网关在返回前执行 <strong>Schema 校验</strong>；失败则触发一次自动“修正提示”重试：</p>
<ul>
<li>
<p><em>"Your last output violated the schema (). Re-output strictly as JSON matching the schema, no prose."</em></p>
</li>
</ul>
</li>
<li>
<p>仍失败 → 返回 422 + 模型原始输出（供前端弹窗与复制诊断）</p>
</li>
</ul>
<hr>
<h2>10. 集成清单（Checklist）</h2>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <code inline="">load_model</code> 成功后缓存 <code inline="">embeddingKey</code></p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <code inline="">run_model</code> 回包长度校验：<code inline="">maskOutput.length === H*W</code></p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> 叠图导出前去除圆形裁剪，确保与 <code inline="">maskDims</code> 对齐</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <code inline="">medical_report_init</code> 必带 <code inline="">overlayBase64</code> 与 <code inline="">roi</code></p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> LLM 返回通过 Schema 校验（必含 <code inline="">findings</code> 与 <code inline="">impression</code>）</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> 迭代接口附带 <code inline="">conversationId</code> 与 <code inline="">lastReportJson</code></p>
</li>
</ul>
<hr>
<h2>11. 版本与兼容</h2>
<ul>
<li>
<p><strong>v0.4</strong>：增加 <code inline="">huStats</code>、<code inline="">deltaNotes</code>；明确 <code inline="">jsonOnly</code> 与语言参数；细化错误码。</p>
</li>
<li>
<p>兼容策略：新增字段一律 <strong>可选</strong>；前端以存在性检测渲染。</p>
</li>
</ul>
<hr>
<h2>12. FAQ（摘选）</h2>
<p><strong>Q：像素间距未知如何报告大小？</strong> 以像素计并在 <code inline="">disclaimers</code> 指出限制。</p>
<p><strong>Q：<code inline="">maskOutput</code> 用何类型？</strong> 建议 0/1 数组（number[]）。若体积过大可前端 RLE 压缩后再传，后端统一解码。</p>
<p><strong>Q：LLM 偶发输出英文？</strong> 传入 <code inline="">language: "zh-CN"</code> 且 System/模板明确中文；必要时在网关强制语言后处理。</p></body></html><!--EndFragment-->
</body>
</html>
