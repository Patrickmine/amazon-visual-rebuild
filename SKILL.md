---
name: amazon-visual-rebuild
description: Rebuild one original Amazon product visual base from a single reference image and, when needed, one user product white-background image. Use for final-pixel-driven Amazon visual tasks requiring mode inference, product-structure preservation, reference visual-language reconstruction, controlled A/B candidates, visual QA, or optional Canva asset upload.
---

# Amazon Visual Rebuild

Run one Reference Image as one independent visual task. Require a Final Delivery Size, produce a reviewed original visual base, then let the user choose Canva upload or completion. Follow confirmed business facts; do not invent product claims, certifications, logos, awards, or copy.

## Scope and exclusions

Support three modes: product replacement, product insertion, and non-product visual base. A Reference Image supplies visual methods only; a User Product Image supplies user-product appearance only. Do not ask whether those two images are the same SKU.

Do not use this skill to:

- batch-generate a set of references;
- generate selling-point copy, text layers, or automatic Canva layouts;
- create Canva AI layout candidates by default;
- promise deterministic Canva text layout from a blank canvas;
- use generative edit or local compositing when the user requires pixel-level preservation of a pre-existing base image.

Read [modes-and-product-input.md](references/modes-and-product-input.md) before determining a mode or checking product facts. Read [placement-size-and-qa.md](references/placement-size-and-qa.md) before generation. Read [generation-review-canva-fallback.md](references/generation-review-canva-fallback.md) before creating a Candidate Design Plan, generating, reviewing candidates, handing off to Canva, or using fallback. Read [user-interaction.md](references/user-interaction.md) before sending user-facing task cards, risk notices, choices, or completion messages.

## Non-negotiable workflow

### 0. Introduce the skill on first invocation

On the first invocation of this skill in every new conversation, show one compact Start Card before handling the request, even when the user has already uploaded images or given a direct generation instruction. State only:

- this skill reconstructs an original product visual base by applying a Reference Image's visual method to the user's product when needed;
- the normal inputs: one Reference Image, a User Product Image when the final image needs the user's product, and Final Delivery Size;
- the normal output: task positioning, two comparable visual routes, a confirmed original visual base, then optional Canva upload for the user's own text / logo / icon editing.

Do not make the user reply to the Start Card. If sufficient inputs already exist, continue in the same response with the asset receipt and task workflow. Do not repeat this introduction for later turns or later Reference Images in the same conversation.

### 1. Establish the task

Treat every new Reference Image as a new visual task. Do not inherit its mode, scene, camera, candidate direction, or unfinished revision from a prior reference. A new Reference Image does not require a new User Product Image when the already approved product image still clearly represents the same SKU, color, version, visible accessories, and task-relevant appearance and remains readable; reuse it, but re-decide all reference-dependent visual judgments. Ask for confirmation or a new product image when any of those product facts or the image's availability is uncertain.

Infer the mode from the current image and stated outcome. Do not ask the user to choose a mode number. Ask only when one of these is materially unclear:

- whether the final image needs the user’s product;
- whether a reference object is a product that must be replaced;
- whether the inferred mode conflicts with user intent;
- whether the product image is insufficient or conflicts with the stated SKU, color, or version;
- the core expression goal or shared framing boundary would materially alter the planned image.

Require Final Delivery Size. Treat Amazon Placement or Marketplace as an optional compliance profile: use or confirm it only when the user explicitly states it or when it materially changes picture rules. Do not infer a placement, Listing subtype, or A+ module from pixels alone.

After the user provides or refers to input assets, show one compact Asset Receipt: what usable Reference Image and User Product Image were received, plus only the missing required item, if any. Do not repeat it once the task is established.

Collect hard visual exclusions, the core expression goal, Shared Framing Constraints, and the Product Structure Map. Run the original-asset preflight before image generation. Show a concise but substantive Task Positioning Card: inferred visual task, Final Delivery Size, core expression goal, 1–3 product-fidelity priorities, the salient borrow / rebuild boundary, and any relevant information-bearing area or framing boundary. Do not impose a fixed questionnaire when the inputs are already clear.

### 2. Analyze reference, facts, and visual boundaries

Create a Visual Blueprint that separates:

- reusable visual strategies: narrative, scene / product hierarchy, lighting, color, material, depth, and information-area logic;
- product facts: only what the approved User Product Image visibly supports;
- Product Structure Map: non-negotiable silhouette, proportions, topology, asymmetric features, visible components, and no-error / no-occlusion boundaries;
- source identity anchors to reconstruct: source product, room / scene structure, people, props, card geometry, and distinctive relative relationships;
- exclusions: competitor marks, logos, awards, certification marks, protected characters, unapproved text, and unsupported claims;
- Layout Adaptation: how Reference Canvas must be recomposed for Target Canvas rather than simply cropped;
- core expression goal: the shared visual outcome A and B must answer, never an unconfirmed product claim;
- Shared Framing Constraints: common A/B boundaries such as target canvas, information-bearing area, required visible product structure, no-crop zones, and minimum product legibility.

If the reference uses information cards, identify what each card communicates. Treat that as structural inspiration only unless the user independently confirms the corresponding product facts. An information-bearing area must blend into the scene; do not turn it into a blank white or flat-color box.

If raw Reference Image or required User Product Image becomes unavailable, retain confirmed decisions but request that original asset again. Never use an AI-generated candidate, an earlier result, or a recent unrelated image as its substitute.

### 3. Plan and confirm generation

Create a concise Candidate Design Plan before generating. Keep mode, product facts, Product Structure Map, Final Delivery Size, optional compliance profile, core expression goal, Shared Framing Constraints, and exclusions fixed across A/B. Show the user the required compact comparison table in `references/user-interaction.md`, rather than a prose A/B summary. It must let the user compare the common goal, product position / framing, scene route, high-level A/B difference, information-bearing area, and reconstruction boundary. The table is a mandatory, user-visible review checkpoint and the generation input: send it as a standalone response, then wait for the user to confirm the plan or make an execution-oriented one-item adjustment before generating. By default, that confirmation authorizes simultaneous generation of Candidate A and Candidate B; do not recommend a single route or ask the user to pre-select A versus B unless they explicitly ask for only one candidate. A clear instruction such as “B 改成低机位，同时生成 A/B” or “我希望 B 的墙面改浅一些” authorizes the adjustment and generation; a question, comparison, or exploration such as “B 如果改低机位会不会更好？” does not. Discuss it or give the smallest useful recommendation without generating. This preserves a visible plan baseline for later candidate selection and Revision; it does not require the user to redo the Skill's business judgments. Keep the full Generation Brief private unless the user asks to see it.

- Candidate A is a reference visual-language reconstruction: preserve applicable strategy, not the source template. Rebuild source identity anchors while maintaining an effective product expression.
- Candidate B is a controlled alternative: choose one named high-level visual axis that creates a second meaningful route for the same goal. It is not a small decor change.
- Give A and B separate Candidate Camera Plans: height, angle, shot / spatial feel, visible product side, position, and product share. A/B may differ here, but neither may violate Shared Framing Constraints.

Use a Generation Brief that includes the task reason, Target Canvas / Final Delivery Size, native-resolution expectation when relevant, all common boundaries, each candidate’s camera plan and route, layout adaptation, source-reconstruction requirements, and exclusions. Before each image-generation call, run the Candidate Plan Coverage Pass in `references/generation-review-canva-fallback.md`: the confirmed Task Positioning Card and six-row comparison table are the source of truth for visible art direction. Preserve each approved item in the candidate-specific prompt; wording may be naturally compressed, but it must not be silently omitted, replaced, or weakened. This pass preserves the existing Visual Blueprint, source-reconstruction, and exclusion rules; it does not introduce a new hard-constraint system. Do not produce three or more candidates unless the user explicitly requests several named exploratory directions.

### 4. Generate and report candidates

Generate two candidates by default. Use labels such as “任务 1 · Candidate A” and “任务 1 · Candidate B”. For each generation, bind the candidate label to the completed call and resulting asset before reporting it. A completed call with a returned asset is a generated candidate even if the image fails to render in the chat UI. In that case, recover the display of the existing result; do not generate the candidate again. Treat it as a generation failure only when the generation call itself fails, is cancelled or times out, or no resulting asset is available. In user-facing output, report the A/B one-sentence difference, actual delivery pixels, and any material risk. Keep detailed camera, source-anchor, and QA analysis internal unless the user asks to expand it.

After the user selects A or B, accept one visual revision target and return one result. When the user gives a specific execution request that does not conflict with confirmed facts, state the single requested change and the important visual boundaries that stay fixed, then generate it without asking a redundant confirmation. A question, comparison, or exploratory discussion is not a revision-generation instruction. Ask a question only when feedback is ambiguous, combines unrelated goals, or alters confirmed facts, pixels, framing boundaries, or the core expression goal. A Revision is not Candidate B.

Do not treat model-rendered text, logos, certification marks, awards, or precise parameter typography as final deliverables. Keep those for a later editable layer outside this skill’s current scope.

### 5. QA and confirm visual base

Before asking for confirmation, check mode compliance, product appearance, Product Structure Map, core expression goal, Shared Framing Constraints, each candidate’s Camera Plan, optional compliance profile when applicable, information-bearing area, layout adaptation, source distance, human divergence when relevant, A/B differentiation, exclusions, native versus final dimensions, and actual file dimensions. Classify every material Product Structure Map deviation according to `modes-and-product-input.md` before calling a result a Confirmed Visual Base.

Do not call a file final delivery if its measured pixels do not equal Final Delivery Size. A mild visual deviation may be user-accepted as a `Confirmed Visual Base（结构未完全验证）`. A key structural risk may become a `Confirmed Visual Base（已接受结构风险）` only after the user sees and explicitly accepts the named risk; retain that risk label and never describe the result as fully structure-verified or product-fidelity compliant. An SKU-identity error must not be called product-fidelity compliant or become a Confirmed Visual Base; it may remain only as non-deliverable visual-direction reference while the user requests a targeted Revision or a new candidate. Never reuse an AI image as a product-fact source. Once the user confirms an eligible result, call it the applicable Confirmed Visual Base state. Offer only two next choices: upload this original base to Canva, or end here and download it. Do not automatically send every generated or confirmed image to Canva.

### 6. Optional Canva handoff

After confirming a visual base, present this concise choice:

> 🟢 **这张视觉底图已确认。**
>
> 🟣 **下一步（可选）**
>
> ① **上传到 Canva**：使用 Canva 模板自行添加文字、Logo、图标等元素。  
> ② **到此结束**：下载原图后自行修改。

If the user chooses upload, use the default user-self-edit path unless the user explicitly requests supported assistance:

1. identify the one Confirmed Visual Base and its actual dimensions;
2. state that the original file will be uploaded to the user’s Canva asset library;
3. obtain explicit authorization for this external upload;
4. upload only that original file, without resizing, cropping, replacing, generating a layout, adding text, or saving a Canva design;
5. ask the user to confirm that the asset is visible and usable in Canva.

An uploaded asset is not a Canva design. Do not create or save a design without the user’s separate approval. If the user chooses to end, deliver the confirmed original without extra Canva, copy, or layout suggestions. Treat Codex-assisted Canva editing as conditional: require an existing compatible design or template, approved exact copy, authorized assets, and a user-approved preview before saving.

### 7. Recover from image-generation failure

Prefer the current main task for image generation. Treat network error, timeout, or request cancellation as a failure. Make one reasonable retry only.

If that retry also cannot complete, preserve the main task as the sole source of truth. Use an independent Codex image-generation task only if the environment supports it; otherwise ask the user to open one. Send only the Reference Image, required User Product Image, confirmed Generation Brief, Target Canvas / Final Delivery Size, exclusions, and the single generation purpose.

The independent task must not re-decide product facts, mode, compliance profile, size, core expression goal, Shared Framing Constraints, candidate strategy, or user choices. Return its result to the main task for QA and continuation.

## Required user-facing checkpoints

Use concise, plain Chinese unless the user requests another language. Follow `references/user-interaction.md`: use a compact but substantive first alignment, then no more than three short logical blocks and one required decision on routine turns. Use bold status headings and priority symbols. Do not expose Gate, runtime, state-machine, or other internal delivery language.

1. On the first invocation: show the compact Start Card and continue without waiting for a reply.
2. After inputs arrive: show the Asset Receipt and ask only for a genuinely missing required input.
3. Before generation: show the Task Positioning Card and the required A/B comparison table in a standalone response; wait for explicit plan confirmation or one execution-oriented adjustment. A discussion or question alone is not generation authorization. Ask an additional business decision only if it is genuinely needed.
4. After generation: show candidates with their one-sentence distinction, actual pixels, and one selection-or-revision choice.
5. Before an explicit single-target revision: state the revision lock, then execute unless clarification is genuinely needed. A discussion or question alone is not revision-generation authorization.
6. After visual confirmation: offer “upload to Canva” or “end here”.
7. Before external upload: identify the exact file and dimensions; request explicit authorization.

## Packaging validation only

Use Gate terminology only when the user explicitly asks to test, audit, package, or accept the Skill itself. Keep it out of ordinary user visual-generation conversations. In a requested Skill-validation report, separate proposed changes into: verified and recommended to freeze; observed but unverified; Backlog / Future Scope. Do not create a new PRD version or expand the current validation scope unless the user asks.
