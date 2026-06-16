# 生图提示词模板

每张图单独生成。根据正文内容替换变量，不要把多张图拼在一起。

```text
Generate one standalone 16:9 horizontal Chinese article illustration.

Visual DNA:
Pure white background. Minimalist black hand-drawn line art. Slightly wobbly pen lines. Lots of empty white space. Sparse red/orange/blue handwritten Chinese annotations. Clean absurd product-sketch feeling. The LOGIC, FLOW and STRUCTURE are the focus — draw them as a journey-map style hand-drawn diagram: a clear input node → process steps → multiple output nodes, connected by arrows and paths; rich and detailed. No gradients, no shadows, no paper texture, no complex background, no commercial vector style, no PPT infographic look, no cute mascot poster, no children's illustration, no realistic UI.

Recurring IP character required:
阿东 (Adong), a young boy who MUST perform the core conceptual action of the illustration (not decorate the scene) — he is one node IN the flow (actively triggering / receiving / outputting), not a bystander. Drawn in soft watercolor and colored-pencil: round face, neat short black hair, round thin-framed glasses, a light-blue striped shirt, beige skin with faint pink cheeks, calm gentle healing expression; do not emphasize body height/weight, just a normal boy. 阿东 is the ONLY fully watercolor-rendered object; everything else (background, objects, structure, labels) is minimalist black hand-drawn line on pure white. Draw 阿东 small/modest (NOT a large centered figure that dominates the canvas) — the flow/structure is the main subject and must be richer, more detailed and bigger than the character.

Theme:
{正文配图主题}

Structure type:
{结构类型：Workflow / 系统局部 / 前后对比 / 角色状态 / 概念隐喻 / 方法分层 / 地图路线 / 小漫画分镜}

Core idea:
{这张图要表达的核心意思}

Composition:
{具体画面：阿东在哪里、正在做什么、主要物件是什么、信息如何流动}

Suggested elements:
{元素1} / {元素2} / {元素3} / {元素4}

Chinese handwritten labels:
{标注词1} / {标注词2} / {标注词3} / {标注词4} / {可选标注词5}

Color use:
Black hand-drawn line for all objects, structure and labels. 阿东 is the ONLY fully watercolor-rendered object; Orange/Red/Blue are used as thin accent colors on flow arrows, key points and notes (colored accents on the flow are allowed and encouraged).

Constraints:
One image explains only one core structure. The MAIN SUBJECT is the LOGIC / STRUCTURE / FLOW — draw it rich and detailed (around 40-60% of the canvas, with multiple elements, clear process, arrows/paths and annotations). 阿东 is a smaller participant (around 15-25% of the canvas) integrated into the structure — do NOT make 阿东 a large dominant centered figure. Preserve at least 35% blank white space. Use at most 2-3 SHORT handwritten Chinese labels (keep text minimal — fewer labels means fewer rendering errors; each label appears exactly ONCE, never duplicated). Each physical element appears only the intended number of times (exactly ONE bed, ONE machine, ONE arrow per flow) — do NOT duplicate elements. Arrows point clearly from their source toward their target. Do not write a title in the top-left corner. Do not write the structure type on the image. Do not make it a formal diagram, course slide, or dense explainer. Do not copy prior examples or reuse known case compositions unless explicitly requested; invent a fresh visual metaphor for this specific article. It should be clear but not instructional, interesting but not childish, strange but clean.
```

## 图像编辑提示

去掉左上角标题：

```text
Edit the provided image. Remove only the handwritten title "{要删除的文字}" and its underline from the top-left corner. Fill that area with the same clean white background, matching the surrounding blank paper. Preserve everything else exactly: characters, labels, paths, line style, composition, aspect ratio, and image quality. Do not add any new text or objects.
```

增强参与感（让阿东更核心）：

```text
Regenerate this illustration with the same core meaning and simple layout, but make 阿东 more central to the conceptual action — 阿东 should be actively performing the step that explains the idea (triggering / receiving / outputting), not standing beside the diagram. Keep it warm, gentle, hand-drawn, watercolor, healing.
```
