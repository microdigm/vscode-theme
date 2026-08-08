# Microdigm for VS Code

The official VS Code theme for **Microdigm Digital Agency**, built directly from the
Microdigm brand guidelines (`src/styles/global.css` as source of truth).

Includes two variants:

- **Microdigm Dark** — near-black (`#050505`) background with lime green (`#B8FF4D`) accents.
  Matches the brand's video, social, and pitch-deck styling.
- **Microdigm Light** — white/`#F8FAFC` background using deep forest green (`#406513`) for
  text and links, per the brand guideline's print/contrast rule ("use #406513 instead of
  lime on light backgrounds").

## Install

1. Copy this folder into your VS Code extensions directory, or package it with `vsce package`
   and install the generated `.vsix`.
2. Open the Command Palette → **Preferences: Color Theme** → choose **Microdigm Dark** or
   **Microdigm Light**.

## Recommended companion settings

The brand typeface is **Plus Jakarta Sans**. Install it from
[fonts.google.com/specimen/Plus+Jakarta+Sans](https://fonts.google.com/specimen/Plus+Jakarta+Sans),
then optionally set it as your UI/editor font:

```jsonc
{
  "workbench.colorTheme": "Microdigm Dark",
  "editor.fontFamily": "'Plus Jakarta Sans', system-ui, Consolas, monospace",
  "window.titleBarStyle": "custom"
}
```

Note: VS Code's editor typically renders better with a monospace font for code; Plus Jakarta
Sans is best applied to `workbench.fontAliasing`-adjacent UI contexts or left for non-code
surfaces. Adjust to taste.

## Palette reference

| Token | Hex | Use |
|---|---|---|
| `brand-400` (Lime green) | `#B8FF4D` | Buttons, badges, primary accent, dark-theme cursor/highlights |
| `brand-300` | `#CBFF59` | Dark-mode links/accent text |
| `brand-800` (Deep forest) | `#406513` | Light-mode links/accent text |
| `brand-900` | `#253A0B` | Text on lime backgrounds (e.g. button labels) |
| `ink-950` | `#050505` | Dark theme page background |
| `ink-900` | `#0C0F0D` | Dark theme surface/sidebar background |
| `white` | `#FFFFFF` | Light theme page background |
| `surface` | `#F8FAFC` | Light theme surface/sidebar background |

Syntax highlighting extends the brand's lime/forest-green family with a small set of
complementary hues (sky blue, amber, violet, soft red) for readability across keywords,
strings, types, and parameters, while keeping lime as the dominant accent for UI chrome
(activity bar, selections, buttons, cursor).

## License

MIT
