# Amazon Visual Rebuild

中文｜[English](#english)

用一张参考图和你的商品白底图，默认生成两条原创的 Amazon 商品视觉路线；生图前先展示构图方案供你确认。它不是“把参考图换个商品”，而是保留有效的视觉方法，并为你的商品重新完成一张画面。

这是一项“纯图片重建” Skill：它不自动编写商品文案、不生成最终文字排版，也不会替你发布到 Amazon。

## 它能做什么

- 以一张 Reference Image 为一个独立视觉任务，提取适用于当前商品的镜头、构图、光线、场景层级、信息承载区与视觉叙事。
- 使用你的商品白底图，生成原创的商品视觉底图，而不是把参考图直接换商品。
- 默认给出两条有明确差异的路线：
  - **Candidate A**：学习参考图有效的视觉方法，重新完成一张画面。
  - **Candidate B**：在相同商业目标下，沿一个高层视觉轴给出第二条合理路线，例如镜头、景别、商品主导程度或空间关系。
- 在生图前展示可回看的 Candidate A/B 对照表；你确认后才生成。之后可以基于 A 或 B 做一次明确的局部视觉修订。
- 检查商品可见结构、A/B 差异、参考来源相似风险、信息承载区与最终文件像素，并如实报告风险。
- 对确认的底图，提供两个结束选项：下载，或上传原尺寸文件到你的 Canva 素材库。

## 它不做什么

- 不复制参考图中的商品、人物、Logo、文案、认证、奖项或具体卖点表达。
- 不把 AI 生成的文字、Logo、参数或认证标识当作可交付资产。
- 不自动判断 Amazon 的具体 A+ 模块尺寸，也不维护可能过期的平台尺寸表。
- 不自动生成桌面端 / 移动端成对图片；若需要两份交付，请分别提供两个最终像素尺寸。
- 不自动在 Canva 创建版式、加文字、保存设计或发布商品页。

## 你需要提供什么

每张新的参考图都对应一个独立的视觉任务。请提供：

1. **Reference Image**：一张你希望借鉴视觉方法的参考图。
2. **User Product Image**（最终图需要出现你的商品时必填）：一张清晰、完整、无遮挡的商品白底图；SKU、颜色、版本和可见配件应明确。
3. **Final Delivery Size**：最终交付像素，例如 `1600 × 1600 px` 或 `1464 × 600 px`。
4. 可选补充：你特别在意的产品事实、需要保留的信息承载区、或不希望出现的元素。

同一 SKU、颜色、版本、可见配件和商品外观未变化时，可以复用已确认的商品白底图；但每张新的参考图仍会重新判断构图、镜头和候选路线。

## 三种任务方式

| 方式 | 适用情况 | 需要商品白底图 |
| --- | --- | --- |
| 商品替换重建 | 参考图中有一个明确的商品主体，应由你的商品承担其画面角色。 | 是 |
| 商品植入重建 | 参考图没有需要直接替换的商品主体，但最终图需要合理出现你的商品。 | 是 |
| 非商品主体视觉底图 | 最终图不需要出现你的商品，只需场景、氛围或信息底图。 | 否 |

Skill 会根据图片和你的意图判断，不要求你记住这些名称；只有存在实质歧义时才会追问。

## 使用方式

在 Codex 中调用：

```text
使用 $amazon-visual-rebuild：
参考图 + 我的商品白底图，最终需要 1600 × 1600 px。
```

或直接上传图片并说明：

```text
请用这张参考图的视觉方法，为我的商品做一张 1464 × 600 px 的视觉底图。
```

Skill 会先展示任务定位和 Candidate A/B 对照表；你确认，或提出一项明确且希望立即执行的调整后，才会调用图像生成。

## 工作流程

1. 识别本次任务、商品结构边界、目标像素与参考图的可迁移视觉方法。
2. 展示任务定位和 Candidate A/B 对照表，供你确认或提出一项明确调整。
3. 同时生成 Candidate A 与 Candidate B，并按已展示的计划核对结果。
4. 你选择路线，或针对其中一条提出一次明确的局部调整。
5. 你确认视觉底图后，选择下载，或授权上传原图到 Canva 素材库。

“信息承载区”指未来可添加文字的低干扰区域，不等于空白区域；当前 Skill 不会在图中自动加入文案。

## 商品结构与风险

商品好看不等于商品结构正确。Skill 会以你的商品白底图中可靠可见的外轮廓、比例、分层/分格、接口、支架、旋钮和其他关键部件作为结构边界。

- 轻微视觉偏差经你接受后，可以保留，并标记为“结构未完全验证”。
- 如果关键结构看起来可能画错，Skill 会明确指出。你仍可选择接受这张图，但它会保留“结构存在风险”的标记，不会被当作完全还原商品。
- SKU 身份级错误（例如关键门数、分格、接口、镜头、支架错误）不能作为正式确认的视觉底图。

## 尺寸说明

- **Native Generation Size**：图像模型实际返回的原始图片像素。
- **Final Delivery Size**：你要求的最终交付文件像素。

最终文件达到要求的像素，不表示模型原生细节就等同于该尺寸。Skill 会分别报告原始生成像素和实际交付像素；若不能满足最终像素，不会把它称为最终交付文件。

## Canva 交接

Canva 是可选的最后一步。选择上传后，Skill 只会在获得授权后上传你确认的原始底图到你的 Canva 素材库：不裁剪、不改尺寸、不加文字、不创建或保存 Canva 设计。你可以在那里使用自己的模板继续编辑；也可以直接下载图片自行处理。

## 安装

将仓库克隆到 Codex 的本地 Skills 目录：

```bash
git clone https://github.com/<your-account>/amazon-visual-rebuild.git ~/.codex/skills/amazon-visual-rebuild
```

重新打开或刷新 Codex 后，在对话中使用 `$amazon-visual-rebuild` 调用它。使用图像生成需要你的 Codex 环境本身已提供图像生成能力。

## 仓库结构

```text
amazon-visual-rebuild/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── modes-and-product-input.md
    ├── placement-size-and-qa.md
    ├── generation-review-canva-fallback.md
    └── user-interaction.md
```

`README.md` 面向 GitHub 使用者；`SKILL.md` 与 `references/` 是 Codex 执行时读取的流程说明。

## 注意事项

- 仅使用你有权使用的参考图、商品图与品牌资产。
- 图像生成结果仍需要人工审查，尤其是商品结构、合规要求、品牌资产和最终交付用途。
- 参考图提供的是视觉策略，不是可复制的模板；最终画面应重做具体空间、人物、物件关系与商品表达。

---

## English

Amazon Visual Rebuild is a Codex Skill for creating an original visual base for Amazon product content from one reference image and, when the product must appear, one clean product image.

It is not a simple product swap. Before image generation, it shows a task positioning summary and a reviewable Candidate A/B plan. Generation starts only after the user confirms that plan or gives one clear, execution-oriented adjustment.

### Required inputs

1. One reference image.
2. One clean, complete product image on a white or low-interference background when the user product must appear.
3. The exact final delivery size in pixels.

### Candidate routes

- **Candidate A** rebuilds the reference image’s effective visual strategy for the user’s product, without copying its concrete template.
- **Candidate B** provides a genuinely different, controlled visual route for the same expression goal.

The Skill checks the visible product structure, planned A/B difference, source-similarity risk, information-bearing area, and measured image dimensions. A material product-structure risk is disclosed for human acceptance; an SKU-identity error cannot become a confirmed visual base.

### Dimensions and Canva

**Native Generation Size** is the pixel size returned by the image model. **Final Delivery Size** is the pixel size requested for the delivered file. A final file meeting the requested dimensions does not mean the model natively generated the same level of detail.

The Skill is intentionally image-only. It does not generate final copy, text layouts, Amazon listings, or Canva designs. After a visual base is confirmed, the user may download it or optionally upload the unmodified original file to their Canva asset library; no resize, crop, text, layout, or Canva design is created automatically.
