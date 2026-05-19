---
name: figma-ui-image-design
description: Use when the user asks Codex to design UI screens or UI drafts into Figma, especially with GPT-Image-2 / image_2, uploaded visual references, Figma auto layout, box-model UI redrawing, image-to-Figma reconstruction, image-element detection, reference cropping, PNG asset generation, crop-to-image_2-to-clean-transparent-asset workflows, transparent-background mascot/illustration/icon assets, background image generation, existing Figma text/color style reuse, and PingFang SC fallback typography. Trigger for Chinese or English requests such as "设计 UI 稿到 Figma", "用 GPT-Image-2 做 UI 设计", "参考这个风格做 Figma", "把 UI 图写入 Figma", "生成 Figma 设计稿", "用盒子模型和自动布局还原设计稿", "吉祥物生成透明 PNG 放到 Figma", "像网页盒子模型一样临摹 UI", "优先引用 Figma 文字颜色样式", "苹方简体", "先切图再图生图生成 PNG", "切图作为素材重新生成透明 PNG", or "图片/背景/icon 用生图能力放进 Figma".
---

# Figma UI Image Design

## Core Intent

Create polished UI concepts with GPT-Image-2 first when designing from scratch. When the user provides a UI reference image, treat the task as a visual redrawing/reconstruction exercise: imitate the UI design with a developer's box-model mindset. Text, layout, cards, lists, controls, and repeated structures should be rebuilt as editable Figma layers; only image-like regions should become PNG assets.

Never decompose a photographic, 3D, illustrated, mascot, rich-background, or complex icon region into many Figma vectors, ellipses, SVG paths, or primitive shapes. This causes poor fidelity and unmaintainable layers.

Never treat an approximate screenshot crop as the final placed asset when it contains background, nearby UI, text, shadows, fragments, or unrelated elements. A crop from the reference image is only an input reference for image_2/GPT-Image-2 to generate a clean isolated asset. The final foreground asset placed in Figma should be a transparent PNG that preserves the crop's main subject while removing unrelated pixels.

For reference-image reconstruction, the asset pipeline is mandatory: detect image-like elements first, crop each element from the reference image, send each crop to image_2 as image-to-image reference, generate a clean transparent-background PNG containing only the subject, then place that PNG into Figma. Do not skip from detection directly to Figma vector approximation.

Also never use the whole reference screenshot as the final Figma design unless the user explicitly asks for a static image paste. The goal is a faithful Figma reconstruction: editable UI structure plus high-fidelity PNG assets for true visual materials.

## Required Workflow

1. Clarify the design target only if necessary.
   - Identify product type, target users, platform, screen size, and key workflow.
   - If the user uploaded style references, treat them as the primary visual direction.
   - If no references exist, choose a strong, context-appropriate visual direction and state the assumption briefly.

2. Inspect the target Figma file before drawing.
   - Prefer existing Figma text styles, color styles, variables, and design system components.
   - Use Figma library/style/variable discovery tools when a file key is available.
   - Check whether the file already references usable text styles, paint/color styles, variables, or nearby design-system frames.
   - Record usable style names for font family, size, weight, line height, text color, surface color, border color, accent color, and state color.
   - Do not create or show a separate typography/color specification panel unless the user explicitly asks for one.
   - If the file has no usable text styles, use `PingFang SC` / `苹方简体` as the default Chinese UI font. Match the uploaded image's observed font size, weight, line height, letter spacing, and color as strictly as possible.
   - If the file has no usable color styles, sample or infer colors from the uploaded image and apply those colors directly to the reconstructed nodes.

3. Generate or analyze the UI draft.
   - Use GPT-Image-2 or the configured image-generation path that maps to GPT-Image-2.
   - When references are uploaded, explicitly ask the model to preserve their style language: composition, density, typography mood, color temperature, texture, depth, and interaction feel.
   - If the user already provided a UI design image, analyze that image first instead of replacing it with a different whole-screen design.
   - Generate a complete screen or state only when the user asks for a new design, not a decorative moodboard.
   - Prefer realistic UI content over lorem ipsum. Use domain-specific labels, data, and states.

4. Classify every visible region before writing to Figma.
   - **Text**: recreate as Figma text layers. This includes headings, body copy, labels, numbers, chips, button text, and table/list text.
   - **Structural UI**: recreate as Figma frames, rectangles, strokes, effects, constraints, and auto layout. This includes cards, nav, panels, tables, buttons, chips, form fields, dividers, color swatches, and simple status indicators.
   - **List/repeated structure**: recreate as repeated Figma frames with consistent padding, gap, text layers, and asset slots. Do not flatten a list into one image just because it contains small illustrations.
   - **Image / photo / illustration / mascot**: first crop the visual element from the reference image, then regenerate it as a separate single PNG asset per object or per meaningful illustration using image_2. Use transparent background for foreground objects such as mascots, characters, objects, stickers, floating badges, decorative illustrations, and product cutouts. Do not trace, vectorize, or recreate these as Figma primitive shapes.
   - **Background**: use Figma fills/effects for simple flat or linear backgrounds. Regenerate as a rectangular PNG only when the background contains complex gradients, light blooms, textures, depth, rings, scenery, glass, atmospheric effects, or decorative composition that would not match as native shapes.
   - **Icon**: recreate simple system icons with existing Figma components or native icon style only when they are plain, monochrome, structural, and consistent with the design system. For colorful, 3D, textured, illustrated, or reference-specific icons, crop the icon first, then use image_2 to generate a transparent PNG icon asset.

## Mandatory Image Asset Pipeline

When reconstructing from a screenshot/reference, run this pipeline before placing any image-like element in Figma:

1. Detect image-like elements.
   - Identify every mascot, robot, character, product render, illustration, 3D icon, colorful icon, sticker, bubble, photo, rich background detail, and decorative object.
   - Examples: a hero robot in an AI assistant app, a book/pen illustration in a card, a blue assistant blob icon, a coupon cube, a tomato product photo, or a mascot pose.
   - Record a bounding box for each element: `asset name`, `x/y`, `width/height`, and whether it needs transparent or rectangular background.

2. Crop each element from the reference image.
   - Crop slightly larger than the visible subject so no important edge is cut off.
   - The crop is allowed to include nearby background or UI only because it is a reference input, not the final asset.
   - If two image-like elements overlap visually, crop them separately when they are semantically separate assets.

3. Generate the final asset with image_2.
   - Send the crop to image_2/GPT-Image-2 as image-to-image reference.
   - Prompt for a transparent-background PNG for foreground elements.
   - Preserve the subject's pose, silhouette, proportions, color, material, lighting, expression, style, and viewpoint.
   - Remove all UI background, neighboring text, card edges, partial objects, screenshot artifacts, and unrelated pixels.
   - Do not add new objects or reinterpret the subject beyond cleaning and isolating it.

4. Verify the generated PNG before Figma placement.
   - The PNG must contain only the intended subject.
   - The background must be transparent for floating foreground assets.
   - The subject must not be clipped, deformed, over-smoothed, or compositionally changed.
   - If verification fails, regenerate that asset. Do not replace it with Figma vectors.

5. Place the PNG into Figma.
   - Place it inside a named Figma image slot such as `Asset / Hero robot mascot`, `Asset / Writing book icon`, or `Asset / Tomato product image`.
   - Use Figma frames, constraints, and auto layout for the surrounding card/list/section, but the image subject itself remains one PNG layer.
   - Keep a side note or layer naming that shows the asset came from `crop -> image_2 -> transparent PNG`.

5. Generate image assets with GPT-Image-2 before Figma placement.
   - For each image-like region, generate a separate asset matching the UI draft and the uploaded reference style.
   - Generate assets at the right granularity: `Mascot main`, `Mascot welcome pose`, `Mascot inspect pose`, `Mascot confirm pose`, `Heart bubble icon`, etc. Do not generate a whole card image when the card has editable text, lists, and layout.
   - If an asset is extracted from an existing screenshot, use the crop only as a reference input. Send that crop to image_2/GPT-Image-2 and ask for a new isolated PNG that keeps the main subject visually consistent with the crop.
   - The generated asset must remove accidental background, neighboring UI, partial shapes, labels, clipped edges, and unrelated elements introduced by rough cropping.
   - Do not place the rough crop directly into Figma unless it is already a clean isolated asset and the user explicitly accepts crop-based placement.
   - For foreground assets, request transparent background PNG and clean edges.
   - For background assets, request a full rectangular PNG at the target aspect ratio.
   - For icons, request isolated PNG icons with transparent background, consistent lighting, stroke weight, and color style.
   - When the uploaded reference already contains the target asset but not as a clean cutout, use it only as visual reference; regenerate a clean transparent PNG instead of cropping a messy embedded screenshot.
   - Use prompts like: `Use this crop as image-to-image reference. Recreate only the main subject as a clean transparent-background PNG. Preserve the subject's exact pose, silhouette, style, color, expression, lighting, viewpoint, and proportions. Remove all surrounding UI, background, text, fragments, and unrelated objects. Do not add new elements.`
   - Keep a mapping from each asset to its Figma placement: `asset name`, `source prompt/reference`, `target frame`, `x/y`, `width/height`, and `fit mode`.

6. Rebuild the Figma file with structure and placed assets.
   - Use frames and auto layout as the default construction model.
   - Use nested auto layout for navigation, grouped controls, cards, rows, columns, list items, tables, and repeated modules.
   - Use consistent padding, gap, radius, stroke, and shadow tokens inferred from existing Figma styles or the generated draft.
   - Use text layers for all readable UI copy unless it is unavoidable decorative text embedded inside an image asset.
   - Apply discovered text styles to text nodes when they match the uploaded image closely. Apply discovered color styles or variables to text fills, fills, and strokes when they match the uploaded image closely.
   - If no matching style exists, use PingFang SC and directly set the text size, weight, line height, and color to match the uploaded image.
   - Place generated PNG assets into explicit image slots inside the Figma-native layout. Do not convert image assets to SVG, `createNodeFromSvg`, traced vectors, or many primitive layers.
   - Use Figma components or imported design-system components where available instead of redrawing common controls.
   - Name important layers semantically: `Header`, `Sidebar`, `Primary action`, `Metric card`, `Asset / hero visual`, etc.

7. Verify visual quality and editability.
   - Compare the rebuilt Figma design against the GPT-Image-2 draft.
   - Check that the screen is attractive, coherent, and faithful to the reference style.
   - Check that text, color, spacing, and component choices follow existing Figma norms.
   - Check that important UI regions are editable and auto-layout-friendly.
   - Fix obvious overlap, clipping, low contrast, inconsistent spacing, and awkward raster placement before finalizing.

## Reference Reconstruction Protocol

When the user provides a UI screenshot/reference, reconstruct it like a frontend page:

1. Observe from macro to micro.
   - Identify the root canvas size, background, global gradient, decorative background details, header, title block, main sections, cards, lists, and repeated content.
   - Think in boxes first: root frame, header frame, title frame, card frames, inner content frames, row/list frames, image slots, and text nodes.

2. Build the skeleton first.
   - Create the large root frame.
   - Add the background as a native Figma fill/effect if it is simple; use a generated rectangular PNG only if the background has complex light, texture, orbit rings, or depth.
   - Add major content containers as frames with matching radius, shadow, fill, padding, spacing, and position.

3. Rebuild editable UI regions.
   - Header logo text, Chinese/English labels, large titles, subtitles, captions, hex values, tag text, and descriptions are Figma text.
   - Underlines, dividers, dashed lines, regular color bars, regular chips, panels, and card backgrounds are Figma shapes/frames.
   - Lists and repeated groups are repeated Figma frames. For example, a bottom three-item mascot state row should be three item frames, each with a badge frame, image slot, and caption text.

4. Generate only true material assets.
   - Logo mark, mascot, mascot poses, soft 3D bubbles, rich icons, photos, product cutouts, and complex illustrations are separate PNG assets.
   - A rough crop from the reference screenshot is a reference image, not the final asset.
   - Feed the rough crop to image_2/GPT-Image-2 to regenerate a clean transparent PNG that preserves the crop's main subject and removes unrelated elements.
   - Generate each asset alone, with transparent background when it floats over UI.
   - If the model cannot directly produce transparent PNG, generate on a plain background and remove the background before placing it.
   - Place the PNG inside the relevant Figma-native frame/image slot.

5. Work left-to-right and top-to-bottom.
   - Recreate the top-left logo + text, then the title/subtitle/underline, then the left card, then the right card, then the nested groups and assets.
   - Keep checking whether each next element is a box/text/shape/list or an image asset. Do not switch to whole-screen raster placement.

6. Compare and repair.
   - Compare spacing, size, text weight, color, radius, shadow, and asset placement against the reference.
   - Fix the largest visual mismatch first, then details.
   - If a generated asset lowers fidelity, regenerate that asset only; do not replace surrounding editable UI with a screenshot.

## Figma Style Priority

Follow this priority order:

1. Existing Figma variables and published styles.
2. Existing Figma components and component sets.
3. Styles inferred from nearby frames in the same Figma file.
4. Styles inferred from the uploaded reference images.
5. New local styles created only when needed for a coherent design.

When creating new colors or type choices, keep them compatible with the file's current system. Do not create a one-off palette that clashes with the user's design system.

## Typography And Color Style Protocol

Before reconstructing UI, inspect the Figma file for existing text and color styles:

1. Search for local and published styles.
   - Text styles: font family, size, weight, line height, paragraph spacing, and naming conventions.
   - Paint/color styles and variables: brand, text, surface, border, background, accent, state, and semantic colors.
   - Nearby spec frames: typography pages, color palettes, component documentation, or design-system examples already present in the file.
   - Imported libraries: if the file has available libraries or design-system search results, prefer their styles over ad-hoc values.

2. Reuse existing specs when they exist.
   - Apply existing text styles to recreated text layers instead of only matching font values manually.
   - Apply existing paint styles or variables to text fills, fills, strokes, and semantic color surfaces where possible.
   - Keep the visual reconstruction faithful to the reference, but resolve ambiguous values through the file's existing design system first.
   - If a reference color is close to an existing semantic color, use the semantic style and adjust only when the mismatch is visually important.

3. Fallback when no usable styles exist.
   - Do not generate a typography/color specification explanation panel by default.
   - Use `PingFang SC` / `苹方简体` as the default Chinese UI font.
   - If PingFang SC is unavailable in the current Figma environment, use the closest available Chinese UI font only as a practical fallback.
   - Match the uploaded image directly: estimate and apply each text layer's font size, weight, line height, alignment, opacity, and color from the reference image.
   - Sample or infer each fill, stroke, shadow color, and text color from the uploaded image. Do not replace the reference palette with a generic default palette.
   - Create local styles only if required by the Figma operation or explicitly requested by the user; otherwise direct node styling is acceptable.

4. No default spec panel.
   - Do not create a side frame named `Design Specs / Typography & Colors` unless the user explicitly requests a visible style board.
   - Do not spend Figma canvas space explaining the typography or color rules. The priority is faithful reconstruction.
   - It is acceptable to keep internal notes or layer names for maintainability, but the final Figma output should focus on the recreated UI.

## Box-Model Analysis Format

Before writing the final Figma structure, produce or internally maintain a compact breakdown like:

```text
Native Figma rebuild:
- Root screen/board: frame with background.
- Main card: frame with radius/shadow.
- Header/content areas: frames with absolute placement or auto layout as appropriate.
- Keyword list: frame row, each chip is a frame with text and icon slot.
- Bottom state list: repeated item frames with badge text, image slot, caption text.

Generated assets:
- Mascot main: transparent PNG, one whole image placed in mascot slot.
- Mascot state poses: three transparent PNG images placed in repeated item slots.
- Heart bubble: transparent PNG if it has soft 3D style.
- Background glow/rings: rectangular PNG only if native fills/effects cannot match.
- Styled icons: transparent PNG only if visual style is not a simple system icon.
- Reference crops: temporary source images only; regenerate clean transparent PNG assets with image_2 before placement.

Image asset pipeline:
- Detect image-like elements and bounding boxes first.
- Crop each image-like element from the screenshot.
- Use image_2 image-to-image generation to create subject-only transparent PNGs.
- Place the generated PNGs in Figma image slots.
- Never use Figma primitive vectors as fallback for these image subjects.

Existing Figma styles to reuse:
- Text: Heading/L, Body/M, Label/S.
- Colors: Surface/Default, Text/Primary, Brand/Primary.

Typography/color handling:
- Reuse matching existing text and color styles first.
- If no matching styles exist, use PingFang SC / 苹方简体 and match the uploaded image's text size, weight, line height, and colors directly.
- Do not create a visible typography/color spec panel unless explicitly requested.
```

This analysis guides implementation; it does not need to be verbose in the final user response unless the user asks.

## Asset Placement Rules

- Keep generated assets in dedicated frames named with `Asset / ...`.
- Keep each visual asset whole. A mascot should be one image layer, not dozens of vector pieces.
- Treat screenshot crops as source references only. The Figma-placed asset should be the regenerated clean PNG, not the raw crop.
- For every image-like element in a reference screenshot, create a crop first and use image_2 to generate the final subject-only transparent PNG before Figma placement.
- Before placing a generated PNG, check that alpha/background is clean, the subject is not clipped, and no unrelated UI/text/fragments remain.
- Keep structural regions out of assets. A card, list, table, chip group, or text block should remain Figma-native unless it is purely decorative.
- Avoid baking ordinary UI text, buttons, form fields, or layout containers into raster images.
- If an asset contains unavoidable text, keep it decorative or secondary; recreate primary readable text as Figma text layers.
- Match asset crop, corner radius, and shadows to the surrounding Figma box model.
- Use enough raster assets to preserve visual fidelity. Do not force native Figma reconstruction when the result would visibly diverge from the reference.
- Place background image assets behind structural UI and lock or name them clearly so they are not mistaken for editable UI.
- Place icon PNGs at consistent sizes and align them inside Figma-native chips, buttons, and cards.

## Hard Prohibitions

- Do not recreate a generated mascot, 3D object, photo, rich illustration, complex background, or style-specific icon with Figma primitive vectors.
- Do not use `createNodeFromSvg` for image-like regions just to make them editable.
- Do not approximate image-like elements with Figma rectangles, ellipses, polygons, text glyphs, gradients, or hand-drawn vectors when the reference contains a concrete visual subject.
- Do not place a whole UI card or whole screen as a PNG when its layout, list, and text can be rebuilt with Figma frames/text.
- Do not use raw screenshot crops as final foreground assets when they contain background, neighboring UI, partial objects, labels, or unrelated fragments.
- Do not place placeholder vector reconstructions for robots, mascots, 3D icons, product photos, or illustrated card icons as the final asset. They must go through crop -> image_2 -> transparent PNG.
- Do not call a crop "transparent PNG" unless the background is actually transparent or has been removed before Figma placement.
- Do not ignore existing typography or color styles in the target Figma file.
- Do not use one-off font sizes, font colors, fills, or strokes when a matching local style or variable is available.
- Do not use a non-PingFang SC fallback font unless PingFang SC is unavailable.
- Do not create a visible typography/color specification panel unless the user asks for it.
- Do not prioritize editability over fidelity for visual assets, and do not prioritize fidelity by flattening editable UI structure. The right handoff is both: editable box-model UI plus high-fidelity PNG assets.
- Do not place a flat screenshot of the whole UI as the final answer unless the user explicitly asks for a static mockup.

## Quality Bar

- The first visible screen should look like a finished product design, not a wireframe.
- The result should be practical for handoff: editable text, structured layers, reusable layout patterns, and clear naming.
- The design should privilege the user's reference style when provided.
- Text and color should reuse existing Figma styles when available; otherwise they should directly match the uploaded image with PingFang SC as the default font.
- Image assets should look intentionally isolated, not like visible rectangular crops from a screenshot.
- Do not stop at placing one flat screenshot into Figma unless the user explicitly asks for a static image mockup.
