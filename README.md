# kakaDesign

`kakaDesign` is a Codex Skill for recreating UI screenshots or GPT-Image-2 UI drafts into editable Figma files.

It focuses on:

- Rebuilding UI with a box-model mindset: frames, auto layout, text layers, cards, lists, chips, dividers, and reusable structure.
- Treating mascots, illustrations, rich icons, bubbles, photos, and complex backgrounds as image assets.
- Using rough screenshot crops only as references, then regenerating clean transparent-background PNG assets before placing them in Figma.
- Reusing existing Figma typography and color styles first.
- Creating PingFang SC typography and color specs when no usable specs exist.
- Showing the typography and color specs beside the reconstructed design.

## Install

### Option 1: Ask Codex To Install It

In Codex, ask:

```text
请安装这个 GitHub Skill：PooKiZhang/kakaDesign
安装到 skill 名称：figma-ui-image-design
```

After installation, restart Codex so it can load the new Skill.

### Option 2: Manual Install

Clone this repository into your local Codex skills folder:

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/PooKiZhang/kakaDesign.git ~/.codex/skills/figma-ui-image-design
```

Then restart Codex.

## Update

```bash
cd ~/.codex/skills/figma-ui-image-design
git pull
```

Restart Codex after updating.

## Usage

After installation, you can trigger the Skill by naming it:

```text
用 $figma-ui-image-design，把这张 UI 图还原到 Figma：
https://www.figma.com/design/...
```

Example prompt:

```text
用 $figma-ui-image-design，把我上传的 UI 参考图写入 Figma。
要求：文字和结构用 Figma 原生 frame/text/auto layout 还原；
吉祥物、插画、复杂 icon 先作为参考切图，再重新生成透明 PNG 后放入 Figma；
优先引用 Figma 文件里的字体和颜色规范，没有的话创建 PingFang SC 规范并在旁边展示。
```

## Requirements

- Codex with local Skills support.
- Access to the Figma plugin/tools when writing into a Figma file.
- Image generation access for GPT-Image-2 or the configured image-generation path.

