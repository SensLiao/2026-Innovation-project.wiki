````md
# SOMA Segmentation ↔ Chatbot ↔ ReportPanel — Integration Notes (v2)

This note documents the **final data flow**, **contracts**, and **guards** between `SegmentationPage` and `ReportPanel`, with the *same features* and *behaviors* implemented in your latest code (Run Model with new-points-only, Foreground/Background points, object-contain overlay, Analyse workflow, chat gating, export overlay, etc.).

---

## 1) Responsibilities & Canonical State (SegmentationPage)

**Owns the canonical data** for segmentation and chat/report:

```ts
// Segmentation artefacts
uploadedImage: string | null            // dataURL for preview + overlays
origImSize: [number, number]            // [H, W] natural image size
imageEmbeddings: number[]               // from /api/load_model
embeddingsDims: number[]                // from /api/load_model

clickPoints: Array<{x:number, y:number}>// normalized to image rect (0..1)
pointLabels: number[]                   // 1=Foreground(blue), 0=Background(red)
lastRunIndex: number                    // split index for "new" points since last run

maskOutput: number[] | Float32Array | null // flat mask (H*W)
maskDims: [number, number] | null          // [H, W] of maskOutput
maskInput: number[] | null                 // low_res_masks logits for refine
hasMaskInput: [0] | [1]
lowResStack: number[][]                    // refine history (optional)

// UI mode
mode: "foreground" | "background"     // changes label for subsequent points (1/0)
tool: "point" | "box" | "everything"  // current tooling (backend supports "point")

// Chat / Report
reportText: string
question: string
messages: Array<{ role: "user" | "assistant"; text: string }>
isAnalysisTriggered: boolean
activeTab: "segmentation" | "report"

// Misc
isRunning: boolean
fileName: string | null
````

**Invariants/Guards**

* `sendMessage()` **blocks** until `imageEmbeddings.length > 0 && isAnalysisTriggered === true`.
* `runModel()` **requires new points only**:

  * If `clickPoints.slice(lastRunIndex).length === 0` → alert “请先添加新的点再运行模型”.
  * Only the **new** points and labels are posted to `/api/run_model` (refine).
  * If a **new positive** point lies **outside** the current mask, switch to **recompute** (but still send *only new points*; `mask_input` becomes `null`).
* Clicks are **restricted to the image area** (object-contain rect inside the dropzone); clicks outside are ignored.
* Foreground point **blue** dot; Background **red** dot; both continue to render after runs (history retained visually).

---

## 2) Upload → Embedding → Click → Run Model → Analyse — Lifecycle

### 2.1 Upload/Drop

* File input: `accept="image/png,image/jpeg"`.
* On file select/drop:

  1. Convert to dataURL → `uploadedImage`.
  2. `POST /api/load_model` with `FormData{ image: File }`.
  3. Save `imageEmbeddings`, `embeddingsDims`.
  4. Derive `origImSize` lazily when needed (via off-screen `<img>`).

### 2.2 Click Points

* `handleContainerClick(e)`:

  * Compute **image rect** within the container (object-contain).
  * Only accept click if `(x,y)` inside that rect.
  * Normalize `(x,y)` to `[0..1]` within the image rect.
  * `mode === "foreground"` → push label **1**; `"background"` → **0**.
  * Visually render small dots: blue (1), red (0).

### 2.3 Run Model (only new points)

```ts
POST /api/run_model
{
  image_embeddings: number[],
  embedding_dims: number[],
  point_coords: Array<[x:number, y:number]>, // from **new** points, mapped to original pixel space
  point_labels: number[],                    // from **new** labels
  mask_input: number[] | null,               // if refine && valid
  has_mask_input: [1] | [0],
  orig_im_size: [H:number, W:number],
  hint_type: "point"
}
→
{
  masks: number[],               // flat H*W, 0/1
  masks_shape: [ ... , H, W ],   // we use the last two dims
  low_res_masks?: number[],      // logits for refine
  low_res_masks_shape?: number[]
}
```

* **Refine vs Recompute**:

  * `wantRefine = !!maskInput && hasMaskInput[0] === 1` by default.
  * If any **new** positive point falls **outside** current mask → `wantRefine = false`.
  * Valid `mask_input` = square-length array, e.g. 64×64, 256×256 (prevents Resize NaN/0 errors).
* On success:

  * Update `maskOutput`, `maskDims`.
  * If `low_res_masks` present → set `maskInput`, `hasMaskInput=[1]`, push to `lowResStack`.
  * `lastRunIndex = clickPoints.length`.

### 2.4 Analyse

* `handleAnalysis()` rebuilds the overlay with `composeOverlayPNG({ imageEl: imgElRef.current, mask: maskOutput, maskDims })`.
* Convert to Base64 and `POST /api/medical_report_init`:

```ts
{ final_image: dataURL }
→ { report: string }
```

* On success:

  * `reportText = response.report`, switch to `activeTab="report"`.
  * `isAnalysisTriggered = true` (chat may proceed).

### 2.5 Export Overlay (PNG)

* `handleExportOverlay()` uses `composeOverlayPNG()` with `scale_factor:1, export_quality:1` and downloads `overlay_*.png`.

---

## 3) Chatbot Gating & Flow

### sendMessage()

* Guards:

  * `imageEmbeddings.length > 0`
  * `isAnalysisTriggered === true`
* Enqueue user message and a placeholder assistant `{ role:"assistant", text:"loading" }`.
* `POST /api/medical_report_rein`:

```ts
{ userMessage: string }
→ { reply: string }
```

* Replace placeholder with reply, clear `isRunning`.

### Chat Rendering

* If `messages.length === 0`, render canned exchange.
* If any assistant message has `text === "loading"`, show “…” bubble until replaced.

---

## 4) ReportPanel — Prop Contract & Overlay Rendering

**Segmentation → ReportPanel Props**

```ts
type ReportPanelProps = {
  reportText: string
  onChangeText: (t: string) => void
  model: string
  onChangeModel?: (m: string) => void
  samples?: { medical: string; formal: string }

  // imaging props for ROI Preview
  uploadedImage?: string | null          // dataURL
  maskOutput?: number[] | Float32Array | null
  maskDims?: [number, number] | null     // [H, W]
  origImSize?: [number, number] | null   // [H, W]
}
```

**Overlay Canvas (ROI Preview)**

* `useEffect` re-renders when any of `uploadedImage`, `maskOutput`, `maskDims`, `origImSize` changes:

  * Object-contain compute of `(drawW, drawH, offsetX, offsetY)` using `origImSize` and container size (fixed `h-[250px]`).
  * Draw base image → compose mask (DodgerBlue `rgba(30,144,255,0.6)`).
* Window resize triggers a redraw (DPR-aware sizing).

**Toolbar Buttons**

* **Edit**: toggle readOnly; autofocus textarea when enabled.
* **Save**: persists `{model,timestamp,text}` to `localStorage` (`soma_report_last` + append `soma_report_history`).
* **Download**: downloads a `.txt` file including metadata + report body.
* **Duplicate**: copies report to clipboard (fallback prompt on failure).
* **Print/PDF**: opens a minimal print window with ROI preview (canvas → PNG) and report text; invokes `window.print()`.
* **View JSON**: toggles a compact JSON metadata viewer (no embedding of full image/mask payloads, to keep it light).

---

## 5) Utility Contracts

### composeOverlayPNG (shared by Analyse & Export)

```ts
type ComposeArgs = {
  imageEl: HTMLImageElement           // must be fully loaded
  mask: number[] | Float32Array       // flat length = mH * mW
  maskDims: [number, number]          // [mH, mW]
  overlayColor?: string               // default "#FF4D4F"
  overlayOpacity?: number             // 0..1, default 0.35
  scale_factor?: number               // 0..1 (downscale), default 0.8
  export_quality?: number             // 0..1, default 0.8
}
returns Promise<Blob>                // prefers webp, fallback jpeg, then png
```

* Validates `mask.length === mH*mW`.
* Renders base image at natural size, draws mask via nearest-neighbor up-scale, optional downscale for export.

### getImageRect (for clicks & overlay in segmentation canvas)

```ts
function getImageRect(): {
  contW:number, contH:number, drawW:number, drawH:number, offsetX:number, offsetY:number
} | null
```

* Computes **object-contain** rect of the image within the fixed dropzone (used for click-hit-testing and drawing the mask overlay).

---

## 6) Backend Contracts (Minimal)

### /api/load_model

* **Req**: `multipart/form-data` with `image: File`
* **Res**:

```json
{
  "image_embeddings": number[],
  "embedding_dims": [number, number, number, number] // e.g. [1, 256, 16, 16]
}
```

### /api/run_model

* **Req**: see §2.3
* **Res**:

```json
{
  "masks": number[],                   // length = H*W
  "masks_shape": [*, H, W],            // we use tail dims
  "low_res_masks": number[] | null,
  "low_res_masks_shape": [*, h, w] | null
}
```

### /api/medical_report_init

* **Req**:

```json
{ "final_image": "data:image/png;base64,..." }
```

* **Res**:

```json
{ "report": "string" }
```

### /api/medical_report_rein

* **Req**:

```json
{ "userMessage": "string" }
```

* **Res**:

```json
{ "reply": "string" }
```

---

## 7) Visual Semantics

* **Points**

  * Foreground (mode="foreground", label=1): **blue dot**
  * Background (mode="background", label=0): **red dot**
  * Dots are rendered **on top of the image** (absolute positioned inside the image rect), and **persist** across runs.

* **Mask**

  * Overlays in **DodgerBlue** @ **60% alpha** in both Segmentation and ReportPanel, ensuring visual parity.

---

## 8) Error Handling & Troubleshooting

* `run_model`: If backend throws Resize/scale errors (e.g., `Scale value should be greater than 0`), ensure:

  * `orig_im_size = [H,W]` are **positive integers**.
  * `mask_input` is either **null** or a **square-length** number array (64×64, 256×256, …).
  * `point_coords` are integers in **original pixel space**.
* `sendMessage`: block until `isAnalysisTriggered` is **true**; otherwise prompt the user to click **Analyse** first.
* `Export PNG`: requires `imgElRef.current`, `maskOutput`, `maskDims` to exist; otherwise prompt “No mask to export”.

---

## 9) Extension Hooks / Future Work

* Tool `"box"` → add box capture UI; backend param `hint_type:"box"` & `box_coords`.
* Multi-mask support → if backend returns multiple masks, add “mask index” picker and weight/merge logic.
* Report autosave debounced to `localStorage`.
* Versioned export (include mask as RLE/PNG for traceability).
* Drag-to-move/zoom in segmentation view (zoomed hit-testing still uses normalized image-rect coordinates).

---

```
```
