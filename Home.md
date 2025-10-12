# API document template for single jsx page:
## 组件标识
- **文件名**：`<ComponentName>.jsx`
- **职责一句话**：`<做什么？例如：呈现主按钮 + 溢出工具栏，并把用户操作通过回调抛出>`

---

## Inputs（props）

| 名称            | 类型                                       | 必填 | 说明                                      |
|-----------------|--------------------------------------------|:---:|-------------------------------------------|
| `<isRunning>`   | `boolean`                                  | 否  | `<是否处于执行中，控制主按钮禁用/旋转>`     |
| `<disabled>`    | `boolean`                                  | 否  | `<整体禁用态>`                              |
| `<counts>`      | `{ points:number, newPoints:number }`      | 否  | `<可选统计展示>`                            |
| `<labels>`      | `{ run:string, undo:string, nextMask:string, reset:string }` | 否 | `<按钮文案/a11y>`                          |
| `<ariaLabel>`   | `string`                                   | 否  | `<toolbar 的 aria-label>`                  |

> Props 由父组件传入且不可在子组件内部修改；需要变化时由父组件改值后再次传入。

---

## Outputs（回调事件）

| 名称               | 签名                         | 触发时机               | 期望返回 |
|--------------------|------------------------------|------------------------|----------|
| `<onRunModel>`     | `() => void \| Promise<void>`| 点击主按钮             | —        |
| `<onUndoPoints>`   | `() => void`                 | 菜单项：撤销点         | —        |
| `<onStartNextMask>`| `() => void`                 | 菜单项：新建下一掩码   | —        |
| `<onResetImage>`   | `() => void`                 | 菜单项：重置图像       | —        |

---

## 外部依赖（可选）
- **样式**：`<Tailwind/项目现有 CSS>`
- **图标**：`<lucide-react / 现有 Icon 库>`
- **无其它强依赖**

---

## 视觉/交互约束（摘要）
- 左侧一个 **Primary** 主按钮；右侧 `…` 溢出菜单（键盘可达、`Esc` 关闭、外点关闭）。
- 小于某断点时可换两行，但**不影响回调签名**。

---

## Data Shapes（若页面直接请求 API，建议统一形状）

### 请求：`POST <BASE>/run_model`
```json
{
  "image_embeddings": "<number[]>",
  "embedding_dims": "<[n,c,h,w]>",
  "point_coords": "<Array<[x,y]>>",
  "point_labels": "<number[]>",
  "mask_input": "<number[] | null>",
  "has_mask_input": "<[0] | [1]>",
  "orig_im_size": "<[H,W]>",
  "hint_type": "point"
}
响应：200 OK
json
复制代码
{
  "masks": "<number[]>",
  "masks_shape": "<[... , H, W]>",
  "low_res_masks": "<number[] | null>",
  "low_res_masks_shape": "<[... , h, w] | null>"
}
错误（统一 Problem Details，推荐）
json
复制代码
{
  "type": "https://errors.example.com/<slug>",
  "title": "<简要错误名>",
  "status": 400,
  "detail": "<人类可读解释>",
  "instance": "/run_model"
}
最小使用范例（父组件如何对接）
jsx
复制代码
// Parent.jsx
import SegActionsBar from "./SegActionsBar.jsx";

export default function Parent() {
  const state = {
    isRunning: false,
    disabled: false,
    counts: { points: 5, newPoints: 2 },
  };

  async function onRunModel() {
    // 这里仅演示：真实实现里用父级状态驱动 loading
    const res = await fetch("/api/run_model", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(/* 组装请求体 */),
    });
    if (!res.ok) {
      const err = await res.json(); // Problem Details
      console.error(err);
      return;
    }
    const data = await res.json(); // { masks, ... }
    // TODO: 提交到父状态树
  }

  return (
    <SegActionsBar
      isRunning={state.isRunning}
      disabled={state.disabled}
      counts={state.counts}
      labels={{
        run: "Run Model",
        undo: "Undo Points",
        nextMask: "Start Next Mask",
        reset: "Reset Image"
      }}
      onRunModel={onRunModel}
      onUndoPoints={() => {/* 撤销逻辑 */}}
      onStartNextMask={() => {/* 新掩码逻辑 */}}
      onResetImage={() => {/* 重置逻辑 */}}
      ariaLabel="Segmentation Tools"
    />
  );
}
组件文件最小签名（仅接口示意）
jsx
复制代码
// SegActionsBar.jsx
export default function SegActionsBar({
  isRunning = false,
  disabled = false,
  counts,
  labels,
  ariaLabel = "Tools",
  onRunModel,
  onUndoPoints,
  onStartNextMask,
  onResetImage,
}) {
  /* ...渲染：左主按钮 + 右溢出菜单... */
}
样例数据（可直接拿来跑 Story/Playground）
json
复制代码
{
  "props": {
    "isRunning": false,
    "disabled": false,
    "counts": { "points": 7, "newPoints": 3 },
    "labels": {
      "run": "Run Model",
      "undo": "Undo Points",
      "nextMask": "Start Next Mask",
      "reset": "Reset Image"
    },
    "ariaLabel": "Segmentation Tools"
  },
  "events": [
    { "name": "onRunModel", "payload": null, "returns": "Promise<void>" },
    { "name": "onUndoPoints", "payload": null },
    { "name": "onStartNextMask", "payload": null },
    { "name": "onResetImage", "payload": null }
  ]
}
