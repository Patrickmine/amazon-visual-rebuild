# Final Pixels, Optional Compliance Profile, and QA

## Confirm before generation

Require one Final Delivery Size before creating a Visual Blueprint or Generation Brief. Treat that width × height as the final canvas. Do not infer Amazon Placement, Listing Image Type, Standard A+ / Premium A+, or an exact module from pixels alone.

Ask about an Amazon compliance profile only when:

- the user explicitly names a placement or asks for placement compliance; or
- the stated / evident intent would create a hard visual conflict, such as a lifestyle scene requested as an Amazon main image.

When no profile is stated or needed, produce a generic Amazon visual base at the requested pixels. Do not claim it is compliant with a specific placement.

Do not maintain an Amazon module-size table. If a user requires two separately uploaded deliverables, such as desktop and mobile assets, require both target sizes explicitly. Treat them as separate delivery targets; do not automatically generate a pair or expand A/B into four candidates.

## Canvas adaptation

Record Reference Canvas and Target Canvas. When their ratios differ, specify the intended composition adaptation: subject hierarchy, safe area, expanded or recomposed background, and the no-crop zone. Do not simply crop the reference subject into the target ratio.

## Final delivery size integrity

Use these distinct terms:

- **Native Generation Size**: the pixel dimensions of the image file actually returned by the image model before any output adaptation.
- **Final Delivery Size**: the pixel dimensions the user requires for the final delivered file.

Treat Final Delivery Size as a hard constraint. Always measure and report the Native Generation Size and the actual delivered file dimensions. A delivered file meeting Final Delivery Size does not mean the model natively generated equal-detail pixels.

If a generated file does not match the final pixels:

- continue visual review if helpful;
- label it as a confirmed visual base or candidate, not as the final delivery file;
- apply a measured, non-stretch output adaptation before calling it final;
- verify the adapted file width and height;
- inspect for accidental subject crop or distortion.

When Native Generation Size is below Final Delivery Size, report both values. A final file meeting requested pixels does not prove native-detail quality equal to that resolution.

Square and wide-banner sample paths have passed measured file-adaptation checks. This proves pixel measurement and some sample adaptations only. Continue regression testing for new ratios, difficult crops, low-quality source assets, and arbitrary target sizes; do not claim every size case is proven.

## Candidate and visual QA

Before user review, verify:

- inferred mode and product-presence rule;
- User Product Image appearance boundaries when Modes 1 / 2 apply;
- optional compliance profile when applicable, target ratio, information-bearing area, native dimensions, and measured final dimensions;
- Product Structure Map and any critical structural fidelity risk;
- reference information logic, not only its visual surface;
- core expression goal, Shared Framing Constraints, and each candidate Camera Plan are satisfied;
- Candidate A / B have the promised meaningful difference;
- Candidate A does not retain source-recognizable concrete anchors and relationships as a product swap;
- people, when present, do not retain the reference person’s overall identity through the same activity, pose, location, relationship, wardrobe, and environment;
- no unapproved source product, competitor identity, logo, award, certification, protected character, or unsupported claim;
- no reliance on generated text, logo, or parameter typography as a final asset.

## Information-bearing area

Treat a future text-readable area as an integrated compositional area, not as a blank box. Preserve low-distraction texture, light, gradient, or material continuity while maintaining contrast and hierarchy. Do not add copy, logo, icon, badge, or claim in the current pure-image scope.
