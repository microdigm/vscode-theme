# Microdigm Theme for VS Code

The official VS Code theme for **Microdigm**, built from the Microdigm brand guidelines.

Includes two variants:

- **Microdigm Dark** — near-black (`#050505`) background with lime green (`#B8FF4D`) accents.
  Matches the brand's video, social, and pitch-deck styling.
- **Microdigm Light** — white/`#F8FAFC` background using deep forest green (`#406513`) for
  text and links, per the brand guideline's print/contrast rule ("use #406513 instead of
  lime on light backgrounds").

## Install

**From the VS Code Marketplace:**

1. Open the Extensions panel in VS Code (`Ctrl+Shift+X` / `Cmd+Shift+X`) and search for **Microdigm Theme**, or install directly from the [Marketplace listing](https://marketplace.visualstudio.com/items?itemName=microdigm.microdigm-theme).
2. Alternatively, run this from the Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`) or a terminal:
   ```
   ext install microdigm.microdigm-theme
   ```
3. Open the Command Palette → **Preferences: Color Theme** → choose **Microdigm Dark** or **Microdigm Light**.

**From a `.vsix` file** (if you received one directly rather than through the Marketplace):

1. In VS Code, open the Extensions panel → **...** menu (top right) → **Install from VSIX...** → select the `.vsix` file.
2. Open the Command Palette → **Preferences: Color Theme** → choose **Microdigm Dark** or **Microdigm Light**.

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

| Color | Hex | Use |
|---|---|---|
| Lime green | `#B8FF4D` | Buttons, badges, primary accent, dark-theme cursor/highlights |
| Light lime | `#CBFF59` | Dark-mode links/accent text |
| Deep forest green | `#406513` | Light-mode links/accent text |
| Darkest green | `#253A0B` | Text on lime backgrounds (e.g. button labels) |
| Near-black | `#050505` | Dark theme page background |
| Dark surface | `#0C0F0D` | Dark theme surface/sidebar background |
| White | `#FFFFFF` | Light theme page background |
| Light surface | `#F8FAFC` | Light theme surface/sidebar background |

Syntax highlighting extends the brand's lime/forest-green family with a small set of
complementary hues (sky blue, amber, violet, soft red) for readability across keywords,
strings, types, and parameters, while keeping lime as the dominant accent for UI chrome
(activity bar, selections, buttons, cursor).

## License

MIT
