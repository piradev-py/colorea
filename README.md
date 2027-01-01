<p align="center">
  <img src="docs/capturas/logo.svg" alt="Colorea" width="520">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Claude-Skill-8A63D2" alt="Claude Skill">
  <img src="https://img.shields.io/badge/Codex-compatible-111827" alt="Codex">
  <img src="https://img.shields.io/badge/Gemini_CLI-compatible-4285F4" alt="Gemini CLI">
  <img src="https://img.shields.io/badge/Cursor-compatible-000000" alt="Cursor">
  <img src="https://img.shields.io/badge/GitHub_Copilot-compatible-24292F" alt="GitHub Copilot">
  <img src="https://img.shields.io/badge/Claude_Code-compatible-D97757?logo=anthropic&logoColor=white" alt="Claude Code compatible">
  <img src="https://img.shields.io/badge/language-EN_%7C_ES-1E40AF" alt="English and Spanish">
  <img src="https://img.shields.io/badge/release-v1.2.0-111827" alt="v1.2.0">
  <img src="https://img.shields.io/badge/license-MIT-22C55E" alt="MIT license">
</p>

<p align="center"><a href="README.es.md">Español</a></p>

**A skill for Claude and other AI agents that lets you pick a color palette by seeing it applied.** Type `/colorea`, or just say "I need colors for my website".

<p align="center">
  <img src="docs/capturas/demo-en.webp" alt="The tool switching between colors and formulas while the sample card changes" width="615">
</p>

## Try it on the web

No install: open **[piradev-py.github.io/colorea/](https://piradev-py.github.io/colorea/)**, pick your palette and press **Copy palette and code**. You get the HEX values and CSS variables, ready for your project or any AI chat.

## Compatible agents

| Agent | How it shows the tool | Install |
| --- | --- | --- |
| Claude (web and desktop) | Inside the chat | ZIP from Releases |
| Claude Code | In your browser | Plugin, one line |
| Codex CLI | In your browser | `~/.agents/skills/` |
| Gemini CLI | In your browser | `~/.agents/skills/` |
| Cursor | In your browser | `~/.agents/skills/` |
| GitHub Copilot | In your browser | `~/.agents/skills/` |

It follows the open `SKILL.md` format, so other agents that read skills should work too. Outside Claude it has not been tested yet: if something fails, open an issue. With any other AI chat, use the [web version](https://piradev-py.github.io/colorea/) and paste the palette.

## Install

**Claude Code**, one line:

```
/plugin install colorea --marketplace piradev-py/colorea
```

**Claude (web and desktop):** download `colorea.zip` from [Releases](https://github.com/piradev-py/colorea/releases) and upload it in **Customize > Skills** (or Plugins, depending on your version). Code execution must be enabled.

**By hand:** copy `skills/colorea` into `~/.claude/skills/`.

**Codex, Gemini CLI, Cursor, GitHub Copilot:** they read skills from `~/.agents/skills/`.

```bash
git clone https://github.com/piradev-py/colorea
mkdir -p ~/.agents/skills && cp -r colorea/skills/colorea ~/.agents/skills/
```

## Use

```
/colorea
```

Or ask in your own words:

```
Find me colors for a coffee shop logo
```

```
I want to color my website, and I already have this blue: #0F6F8C
```

## What you get

| | |
| --- | --- |
| **Color wheel** | Pick by eye or paste a HEX, then adjust saturation and brightness. |
| **3 to 6 colors** | With the share each one should take, from 60/30/10. |
| **Formulas** | Single color, metal, analogous, complementary, split complementary, triangle, square, pentagon, sum, golden angle, Fibonacci. |
| **Colorea distribution** | The 6 color brand palette, rotating with your color. |
| **63 named trios** | Browse them by family or by contrast category, on your color or as saved. |
| **Live sample card** | Brand, headline, buttons, chart, toggles and a form, painted with your palette. |
| **Contrast check** | ✓ on every palette, or a red warning that explains what is hard to read and why. |
| **Filters** | Light or dark background, and colors you never want to see. |

## How it works

1. The skill opens the tool inside the chat. Agents without a chat widget open it in your browser.
2. You try palettes on the sample card.
3. Press **Use this palette**. In the browser the button copies it, and you paste it into the chat.
4. Claude checks text contrast and applies it to your logo, website, app or design.

## Fine print

- The 4, 5 and 6 color splits are this skill's own proposal, not backed by a study.
- Recoloring a flat image is a draft. A final version needs the vector or the layers.
- Fonts load from jsDelivr. Without a connection, system fonts are used.

## License

[MIT](LICENSE). Font credits in [CREDITS](CREDITS.md).
