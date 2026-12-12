# Diego Dark

A pure black, high-contrast dark theme for Visual Studio Code, designed for
**long reading sessions** and tuned with **astigmatism and presbyopia** in mind.

## Why another dark theme

- **Pure black background** (`#000000`), like a classic terminal.
- **Soft white text** (`#E8E8E8`, 17:1 contrast) instead of pure white:
  pure white on pure black "glows" and blurs for people with astigmatism.
- **Every syntax color is above 7:1 contrast** (WCAG AAA), comments included.
- **Clear hierarchy**: keywords, functions and operators stand out; punctuation
  and indentation guides step back.
- **Bold operators** (`=`, `<>`, `||`, `&&`, `!`...) so you never miss one.
- **Matching terminal colors** (16 ANSI colors).
- Tested with **RPG / SQLRPGLE** (IBM i), JavaScript, TypeScript, SQL, shell,
  JSON and Markdown. In RPG, embedded SQL reserved words are shown as keywords.

## Palette

| Element | Color | Contrast on black |
|---|---|---|
| Text, variables | `#E8E8E8` | 17.1:1 |
| Keywords | `#FF8CC6` pink | 9.8:1 |
| Functions, methods | `#33D6FF` cyan | 12.2:1 |
| Operators (bold) | `#FF7B72` coral | 8.5:1 |
| Strings | `#A5E075` green | 13.5:1 |
| Numbers, constants | `#FFB86C` orange | 12.3:1 |
| Types, classes | `#FFD866` yellow | 15.3:1 |
| Parameters (italic) | `#8EE6C4` aqua | 14.3:1 |
| Properties | `#B9A6FF` lavender | 10.0:1 |
| Comments (italic) | `#9AA0A6` gray | 8.0:1 |

## Diego Dark Soft

The same palette with less contrast, for dim rooms, long evenings or anyone who
finds pure black too harsh: a dark gray background (`#16181C`), softer text
(`#D4D4D4`, 12:1) and muted syntax colors. Code colors stay at 6.6:1 or more,
comments at 4.8:1 (WCAG AA).

| Element | Diego Dark | Diego Dark Soft |
|---|---|---|
| Background | `#000000` | `#16181C` |
| Text | `#E8E8E8` | `#D4D4D4` |
| Keywords | `#FF8CC6` | `#E39BC4` |
| Functions | `#33D6FF` | `#6CC8E8` |
| Operators | `#FF7B72` | `#E8857E` |
| Strings | `#A5E075` | `#A9CC8A` |
| Comments | `#9AA0A6` | `#7F868F` |

## Suggested settings for comfortable reading

The theme sets colors only. If you have presbyopia, size and spacing matter
even more:

```json
"editor.fontSize": 16,
"editor.lineHeight": 1.6,
"editor.fontWeight": "500",
"editor.cursorWidth": 3,
"editor.cursorBlinking": "solid",
"terminal.integrated.fontSize": 15,
"terminal.integrated.lineHeight": 1.3
```

A font designed for legibility, such as *JetBrains Mono* or
*Atkinson Hyperlegible Mono*, helps tell `0`/`O` and `1`/`l`/`I` apart.

## Install

From the Extensions view search for **Diego Dark**, or run:

```
code --install-extension diegopalumbo.diego-dark
```

Then select **Diego Dark** or **Diego Dark Soft** with `Cmd+K Cmd+T` (`Ctrl+K Ctrl+T` on Windows and Linux).

## License

[MIT](LICENSE)
