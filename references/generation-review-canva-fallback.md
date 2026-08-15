# Generation, Review, Canva, and Fallback

## Define the visual goal before candidates

For each Reference Image, write one short core expression goal. It is the common visual outcome that Candidate A and Candidate B must both serve.

Examples:

- show an immersive home-cinema experience;
- show the product fitting into a premium home;
- make the product’s compact footprint visually clear;
- show a shared outdoor viewing use scene;
- make the product’s design the visual lead.

Infer it from clear user intent and the reference’s visible visual narrative. Mark it as tentative when it is only a visual inference. Ask only if a different goal would materially change the candidate routes, product role, or user intent.

This is not permission to turn competitor copy, certification, specifications, or implications into user-product claims.

## Split framing into two layers

### Shared Framing Constraints

Set the A/B boundaries that neither candidate may violate:

- Target Canvas, target ratio, and confirmed information-bearing area;
- product structures that must remain visible, and prohibited crop / occlusion;
- minimum product legibility or product prominence;
- user-confirmed negative relationships, exclusions, and required blank areas;
- optional compliance-profile or Final Delivery Size constraints that materially affect composition.

These are common picture boundaries, not a shared camera setting.

### Candidate Camera Plan

Define separately for A and B:

- camera height: eye level, slight high angle, strong high angle, low angle;
- direction: front, three-quarter, elevated diagonal, rear-side;
- shot and spatial feel: wide, medium, close, broad spatial feel, standard lens feel;
- visible product faces / silhouette;
- product position, visual weight, and relation to the safe area.

Use visually defensible descriptions such as “slight high angle” rather than invented technical camera numbers. Candidate B may change camera, distance, or product dominance only when both candidates still respect Shared Framing Constraints.

## Candidate policy

Generate two candidates by default, after creating a short Candidate Design Plan.

### Candidate A: reference visual-language reconstruction

Candidate A answers the shared core expression goal using visual strategies that are effective for the current user product. It is not a reference-faithful copy and not “replace the source product.”

Keep strategies when they fit: hierarchy between product, scene, and experience; camera family / depth; light and color relationship; material mood; information-area logic; and visual narrative.

First make product expression and the effective visual strategy work. Then create source distance by rebuilding the concrete implementation. If strategy and source distance appear to conflict, retain the strategy through a different implementation; do not discard a good strategy merely to look different, and do not retain the source template.

Rebuild source identity anchors, including when relevant:

- room or scene geometry and the relationship among major background elements;
- exact product coordinates, camera path, and card geometry;
- people’s count, activity, position, relationship, pose, wardrobe, or facial identity;
- distinctive furniture, plants, curtains, desk, props, or decor combination;
- source product form, color, accessories, logo, copy, certification, award, or selling-point content.

Do not apply a mechanical rule such as “change three objects.” Check whether several source-recognizable concrete elements and their original relationships survive together, making the result look like a product swap.

### Candidate B: controlled alternative

Candidate B answers the same core expression goal with the same product facts, Product Structure Map, mode, optional compliance profile, Final Delivery Size, Shared Framing Constraints, and exclusions. Select one named high-level visual axis and let its related changes move together.

Valid axes include:

- camera height, direction, shot scale, or spatial feel;
- product dominance, position, or orientation;
- product-to-scene relationship;
- use-scene narrative;
- information-area organization;
- depth and foreground / middle / background relationship;
- lighting mood;
- balance between product demonstration and experiential scene.

Do not call any of the following Candidate B: adding or removing a plant, books, or a prop; a slight color shift; a tiny product move; a card-width adjustment; or a decor swap in the same composition. These are Revision-level changes.

Do not force a new scene simply to make B different. The route must still solve the same image goal for the same product.

### Revision

After the user selects Candidate A or Candidate B, accept one confirmed local visual target per revision. When the user gives a clear execution request, state the revision lock and execute without an extra confirmation turn. A question, comparison, or exploratory discussion is not an execution request. A Revision must not silently change product facts, core expression goal, Shared Framing Constraints, Placement, final pixels, or the overall narrative. Split unrelated feedback and ask the user to prioritize.

## Candidate Design Plan

Before generation, make a short plan that includes:

| Item | Candidate A | Candidate B |
| --- | --- | --- |
| Common invariant | Product facts, Product Structure Map, mode, optional compliance profile, final pixels, core expression goal, Shared Framing Constraints, exclusions | Same |
| Route | Reference visual-language reconstruction | Controlled alternative with one named high-level axis |
| Camera plan | Candidate A camera plan | Candidate B camera plan and its meaningful difference |
| Product role | Subject role, position, orientation, prominence | Second route serving the same goal |
| Information area | Safe-area and functional logic | Alternative organization if the chosen axis requires it |
| Source distance | Concrete anchors to rebuild | Concrete anchors to rebuild |

Show a concise user-facing summary, not the whole prompt. Before generation, pair the Task Positioning Card with the required six-row A/B comparison table in `user-interaction.md`. The table exposes the core expression goal, product position / framing, scene route, high-level A/B difference, information-bearing area, and reconstruction boundary. Keep the 1–3 consequential product-fidelity priorities in the Task Positioning Card. Use unambiguous labels “Candidate A”, “Candidate B”, and “Revision”; do not refer only to “first” or “second direction.”

The table is visible planning information and the source of truth for prompt coverage. It is a mandatory review checkpoint: show it in a standalone user-facing response and wait for the user to confirm the plan or make one execution-oriented adjustment before generating. An unambiguous instruction to change the plan and generate authorizes the adjustment; a question, comparison, or exploratory discussion does not. In the latter case, discuss or recommend without calling image generation. This preserves a visible plan baseline for later candidate selection and Revision. It does not ask the user to re-decide matters the Skill can infer; request an additional business choice only if the mode, product facts, core expression goal, Shared Framing Constraints, or meaningful A/B route is genuinely ambiguous or conflicts with stated user intent.

## Candidate Plan Coverage Pass

Before every Candidate A, Candidate B, or Revision image-generation call, treat the confirmed Task Positioning Card and user-facing candidate table as the source of truth for the visible art direction. Make a short internal mapping for that one call:

| Confirmed plan item | Expression carried into this image prompt |
| --- | --- |
| Core expression goal | The visual outcome this candidate must serve |
| Product position / framing | Candidate-specific camera, position, product share, and visible faces |
| Scene route | The named spatial, narrative, lighting, and material relationships that make the route meaningful |
| A/B distinction | The named high-level visual axis for this candidate, when applicable |
| Information area | Its intended integrated material and compositional role, when applicable |
| Reconstruction boundary | The source anchors to rebuild rather than reuse |
| Product-fidelity priorities | Any task-card structure or appearance priority relevant to this image |

The mapping is an internal traceability check, not a second user document and not a new list of negative constraints. Use natural positive image-prompt wording; an exact sentence-for-sentence copy is unnecessary. However, do not silently omit, replace, or weaken a confirmed plan item. If an item is too vague to express in a prompt, ask the smallest necessary clarification rather than generalizing it away. Keep all existing rules for visual-strategy extraction, source reconstruction, product facts, and exclusions unchanged.

## Candidate result verification and display recovery

For each Candidate A, Candidate B, or Revision:

1. use the image-generation call’s completion status and resulting asset as the source of truth;
2. retain the in-turn label-to-asset mapping so the result can be reviewed and reported correctly;
3. emit the returned asset to the conversation once it is available;
4. if the generation completed and an asset exists but it did not appear in the chat, recover only the display / forwarding of that existing asset;
5. do not call image generation again merely because a successful result was not shown to the user;
6. enter retry or independent-task fallback only for an actual generation failure: explicit tool error, cancellation, timeout, or no resulting asset.

This is an in-turn execution check, not an Image Job system or a new workflow layer. Never describe a successfully completed generation as “not generated” merely because its display transport failed.

## Review before user selection

For each candidate, check:

- it serves the core expression goal without inventing a user-product claim;
- it materially follows the same Candidate Plan Coverage Pass used for its prompt; if a central scene route, framing choice, information-area role, or A/B distinction did not materialize, identify that difference plainly rather than reporting the planned route as achieved;
- it preserves Product Structure Map; any material structure deviation is explicitly flagged rather than silently accepted;
- it preserves all Shared Framing Constraints;
- it executes its own Candidate Camera Plan;
- it retains suitable strategy but does not look like a direct product-swapped reference;
- any people are sufficiently rebuilt in face, activity, pose, location, relationship, wardrobe, camera, or environment; a face swap alone is insufficient;
- Candidate B can be described in one sentence using its high-level visual difference, not a small prop difference;
- no source product, competitor mark, logo, award, certification, protected character, unsupported claim, or unapproved text remains;
- native and actual final output dimensions are measured and reported.

Source-distance review is a creative similarity check, not legal advice. If swapping the user product back to the source product would make the result look like an edited reference, flag it as a source-distance risk and rebuild the concrete implementation.

Do not automatically regenerate merely because a planned item has a visual deviation. Present the actual deviation clearly and let the user choose whether to accept it or make one targeted Revision.

## Image-generation fallback

Use the main task first. After an actual network error, timeout, cancellation, or no-asset failure, make one reasonable retry. A display-only failure after a completed result is not a retry condition.

When that retry fails, an independent Codex image-generation task is a recovery execution environment, not a replacement workflow. Keep the main task as source of truth and give the independent task only:

- one Reference Image;
- a User Product Image when required;
- confirmed Generation Brief, including core expression goal, Shared Framing Constraints, and candidate-specific Camera Plan;
- Target Canvas and Final Delivery Size;
- exclusions;
- one purpose: Candidate A, Candidate B, or one confirmed Revision.

Do not ask the independent task to determine product facts, mode, compliance profile, Amazon subtype, candidate strategy, or next user decision. Return result to the main task for QA.

## Canva default handoff

Use Canva only after the user confirms one visual base. Ask:

> 🟢 **这张视觉底图已确认。**
>
> 🟣 **下一步（可选）**
>
> ① **上传到 Canva**：使用 Canva 模板自行添加文字、Logo、图标等元素。  
> ② **到此结束**：下载原图后自行修改。

If the user chooses upload:

1. identify the one confirmed visual base and actual dimensions;
2. state that its original file will be uploaded to Canva assets;
3. obtain explicit authorization;
4. upload that file unchanged;
5. report uploaded dimensions and asset identifier if available;
6. ask the user to confirm it is visible and usable in Canva.

This validated path ends there. If the user chooses to end, deliver the confirmed base without extra Canva, copy, or layout suggestions. Do not generate a Canva layout, add text, create a design, or save a design.

## Conditional Canva assistance

Only attempt Codex-assisted Canva work when the user provides a single confirmed base, exact approved copy, authorized assets, layout requirements, and preferably a compatible existing Canva design or template. Preview drafts and obtain explicit approval before any design save.

Do not represent Canva AI multi-candidate generation or blank-canvas deterministic text construction as validated default capabilities.
