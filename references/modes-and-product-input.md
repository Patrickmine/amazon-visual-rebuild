# Modes and Product Input

## Infer the output mode

Apply this decision order to every new Reference Image:

```text
Does the final image need the user's product?
├─ No → Mode 3: non-product visual base
└─ Yes → require User Product Image
         ├─ Reference has a product that must be directly replaced → Mode 1
         └─ Reference has no such product → Mode 2
```

Do not infer Mode 1 merely because a product-like object appears in the reference. It must be a clear product subject that carries the primary narrative, main composition, or saleable-product expression and is intended to be replaced. A background object, incidental prop, or object that need not be replaced does not trigger Mode 1.

## Mode definitions

| Mode | When it applies | Required output |
| --- | --- | --- |
| Mode 1: product replacement | The final image needs the user product and the reference contains a clear product subject to replace. | Do not retain the source product's recognizable identity, appearance, brand, copy, or selling-point expression. Let the user product assume the primary product-subject role while rebuilding the approved scene and visual language. |
| Mode 2: product insertion | The final image needs the user product but the reference has no clear product subject to replace. | Preserve the approved scene / visual logic and insert the user product with a clear functional role. |
| Mode 3: non-product visual base | The final image does not need the user product. | Remove product subjects from the reference and create a scene / atmosphere / information-base image with no user product or invented product. |

Show the inferred mode and reason in the task-positioning card. Ask only for a minimum clarification when the final product presence, source-product role, or user intent is materially ambiguous.

## User Product Image standard

Mode 1 and Mode 2 require a User Product Image. The V1 standard input is one clear, complete, unobstructed product white-background image.

Check all of the following:

- the full product body is visible and its edge is legible;
- target SKU, color, and version are identifiable;
- no meaningful product portion is blocked;
- the background is white or sufficiently clean and neutral;
- scene lighting, other objects, reflections, or visual clutter do not obscure appearance.

A clear product image with low background interference can be accepted as a downgrade only when the user accepts this warning:

> 当前商品图不是标准白底输入。可以继续，但商品轮廓、颜色、局部结构和最终外观保真风险会增加。

Do not infer functional specifications, certification, performance, brand authorization, or commercial claims from a User Product Image.

## Create a Product Structure Map

Before generation in Modes 1 / 2, identify the product facts that image generation must not alter:

- outer silhouette and overall proportions;
- symmetric or asymmetric relationships;
- visible shelves, doors, partitions, interfaces, supports, controls, feet, or accessories;
- components that cannot be added, removed, merged, swapped, cropped, or materially occluded;
- elements that may fall into natural scene occlusion but must not be redrawn incorrectly.

Treat this Product Structure Map as higher priority than scene decor or aesthetic polish. Mention only the 1–3 most consequential structure risks to the user unless they ask for detail.

## Classify Product Structure Map deviations

Treat correct key product structure as higher priority than scene attractiveness. After generation, classify each material difference from the approved Product Structure Map as one of the following:

| Class | Meaning | Allowed handling |
| --- | --- | --- |
| Mild visual deviation | A limited appearance difference that does not change the observed product identity or a consequential structure relationship. | The user may accept it as a Confirmed Visual Base, but state that structure fidelity is not fully verified. |
| Key structural risk | A consequential visible structure may be inaccurate, missing, added, merged, moved, or occluded, but the result is not yet clearly a different SKU identity. | Keep it as a visual-direction reference unless the user sees and explicitly accepts the exact risk. After acceptance it may be a `Confirmed Visual Base（已接受结构风险）`, but retain the risk label and never call it fully structure-verified or product-fidelity compliant. |
| SKU-identity error | A count, topology, key support, door, partition, interface, lens, control, or other identity-level component is materially wrong. | Do not call it product-fidelity compliant or a Confirmed Visual Base. Offer one targeted Revision or a new candidate; it may remain only as non-deliverable visual reference. |

Do not let a strong scene, lighting, or aesthetic result downgrade the classification. User acceptance of a non-perfect result does not make its structure verified.

## Reuse an approved product image

Reuse an already approved product image across a new Reference Image only when the same SKU, color, version, visible accessories, task-relevant appearance, and original-asset readability remain clear. Reuse does not carry forward scene, camera, candidate, or reference-derived judgments. Ask for a new image or confirmation when any of those product facts or image availability are uncertain.

## Preserve original-asset authority

If the original Reference Image or a required User Product Image cannot be read during the task:

1. retain already confirmed mode, final pixels, visual direction, and Generation Brief;
2. identify exactly which original asset is unavailable and request its re-upload;
3. do not use an AI-generated candidate, an earlier visual base, or a recent image as substitute evidence for the missing reference or user product;
4. after re-upload, resume only the interrupted step rather than repeating already confirmed business decisions.

## Run a lightweight asset preflight

Immediately before image generation, verify that the current Reference Image, any required original User Product Image, the Final Delivery Size, and the confirmed Generation Brief are all accessible and aligned with the current task. Do not invoke image generation against an unverified file path or an earlier AI candidate.
