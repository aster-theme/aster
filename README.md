<h1 align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/banner-dark.svg"><img src="docs/readme/banner-light.svg" width="860" alt="Aster: a warm, calm theme palette for daily tools"></picture></h1>

**Aster** is a warm, calm color palette and design system born from [Orbit](https://github.com/reicursion/orbit) and [Comet](https://github.com/reicursion/comet). It pairs crisp paper-white and warm charcoal surfaces with dusty blush-rose accents, soft planet hues, and `JetBrains Mono` typography.

## Ports

| App | Repository | Status |
| --- | --- | --- |
| **Obsidian** | [aster-theme/obsidian](https://github.com/aster-theme/obsidian) | Ready |
| **Orbit** *(origin)* | [reicursion/orbit](https://github.com/reicursion/orbit) | Native |
| **Comet** *(origin)* | [reicursion/comet](https://github.com/reicursion/comet) | Native |

## Flavors & Palette

Aster comes in two paired flavors: **Aster Light** (warm crisp paper) and **Aster Dark** (warm soft charcoal).

### Surfaces & Ink

| Token | Aster Light | Aster Dark | Role |
| --- | --- | --- | --- |
| `bg` | `#ffffff` | `#191919` | Primary canvas / editor |
| `pale` | `#f7f7f5` | `#202020` | Sidebar, cards, code blocks |
| `soft` | `#f1f1ef` | `#2c2c2b` | Subtle controls, pills, hover fills |
| `rule` | `#e3e2de` | `#343433` | Hairline dividers & table borders |
| `edge` | `#d3d2cd` | `#4a4a48` | Input borders & card outlines |
| `ink` | `#37352f` | `#e6e5e2` | Primary text & headings |
| `dim` | `#6f6e69` | `#a3a29d` | Secondary text, metadata, icons |

### Blush & Rose Accents

| Token | Aster Light | Aster Dark | Role |
| --- | --- | --- | --- |
| `btn` | `#e6b3c0` | `#e6b3c0` | Primary buttons, checked boxes, fills |
| `on` | `#1f1d1a` | `#1f1d1a` | High-contrast ink on `btn` |
| `hot` | `#cc7b91` | `#cc7b91` | Focus rings, list bullets, active indicators |
| `pick` | `#f7e4e9` | `#4d323b` | Key-term highlights & selections |
| `ring` | `#dfa3b3` | `#b27687` | Selection rings & soft borders |
| `tint` | `#faeef1` | `#33242a` | Soft rose banners & callouts |
| `tab` | `#f6e3e8` | `#452c35` | Active navigation pill |
| `tabink` | `#8f3f57` | `#f0bccb` | Links & active tab text |

### Planet Hues

| Hue | Aster Light | Aster Dark |
| --- | --- | --- |
| Blue | `#337ea9` | `#7db1d3` |
| Teal | `#2f8f8a` | `#76b8b2` |
| Green | `#448361` | `#7fb596` |
| Yellow | `#cb912f` | `#d9ac58` |
| Orange | `#cf7020` | `#dfa06a` |
| Red | `#c4554d` | `#e0807a` |
| Purple | `#8a66ad` | `#b79ad2` |
| Pink | `#c0567f` | `#e093ad` |

## Using the Palette

- **JSON:** [`palette.json`](palette.json) — machine-readable hex and RGB values for building new ports.
- **CSS:** [`tokens.css`](tokens.css) — ready-to-import CSS custom properties using `light-dark()`.

## Design Principles

- **Typography:** `JetBrains Mono` for UI, headings, notes, and code (`tabular-nums` for numbers).
- **Geometry:** Soft rounded corners (`6px`–`16px`), hairline `1px` rules, dashed horizontal dividers, and flat tinted cards with a `4px` left accent bar.
- **Calm contrast:** Warm neutrals without pure-black harshness; blush-rose highlights (`pick`) for key terms instead of jarring neon yellow.
