# wow-font-loader

Small terminal app for installing a custom font into World of Warcraft Retail on macOS by copying one `.ttf` into the expected override filenames.

## What it does

It copies one source font into:

- `ARIALN.ttf`
- `FRIENDS.ttf`
- `FRIZQT__.ttf`
- `MORPHEUS.ttf`
- `skurri.ttf`

inside:

- `/Applications/World of Warcraft/_retail_/Fonts`

Those filenames cover the common retail custom-font override pattern currently used by the WoW UI community.

## Usage

```bash
wow font loader
```

Shortcut:

```bash
wfl
```

The repo-root executable is:

```bash
/Users/jd/Development/wow-font-loader/wfl
```

The command shows a banner, prompts for a font path, and then walks through the 5 WoW font copies with a colored progress display. Press `Enter` to use the default:

- Source font: `~/Downloads/Outfit/static/Outfit-Bold.ttf`
- WoW path: `/Applications/World of Warcraft/_retail_`

You can still pass the source directly:

```bash
wow font loader --source "/path/to/font.ttf"
```

Preview without changing anything:

```bash
wow font loader --dry-run
```

Show help:

```bash
wow font loader --help
```
