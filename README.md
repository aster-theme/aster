<h1 align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/banner-dark.svg"><img src="docs/readme/banner-light.svg" width="860" alt="Aster: a warm, calm theme palette for daily tools"></picture></h1>

**Aster** is a warm, calm color palette and design system born from [Orbit](https://github.com/reicursion/orbit) and [Comet](https://github.com/reicursion/comet). It pairs crisp paper-white and warm charcoal surfaces with dusty blush-rose accents, soft pastel tints, planet hues, and `JetBrains Mono` typography.

## Ports

| App | Repository | Status |
| --- | --- | --- |
| **Obsidian** | [aster-theme/obsidian](https://github.com/aster-theme/obsidian) | Ready |
| **Orbit** *(origin)* | [reicursion/orbit](https://github.com/reicursion/orbit) | Native |
| **Comet** *(origin)* | [reicursion/comet](https://github.com/reicursion/comet) | Native |

## Flavors & Color Feels

Aster comes in two paired flavors — **Aster Light** (warm crisp paper) and **Aster Dark** (warm soft charcoal) — plus four **Color Feels**:

- **Halo** — underlined berry-rose H1, soft pastel pill halos on H2–H5, plain sage-green H6
- **Mist** — muted, dusty, calm accents
- **Gleam** — livelier, brighter accents
- **Still** — quiet monochrome Orbit & Comet ink

### Color Feel Accents (Mist/Halo vs. Gleam)

| Token | Mist / Halo Light | Gleam Light | Mist / Halo Dark | Gleam Dark |
| --- | --- | --- | --- | --- |
| `love` | `#b56178` | `#d4507a` | `#e6b3c0` | `#ff9eb8` |
| `rose` | `#cc7b91` | `#e06d94` | `#db9cad` | `#f58eb2` |
| `gold` | `#c79244` | `#e0932b` | `#dfb97c` | `#f6c46a` |
| `pine` | `#5d87a4` | `#2e8bc0` | `#8fb4cf` | `#6ec4f2` |
| `foam` | `#458a85` | `#269e94` | `#86c2bc` | `#66d9ce` |
| `iris` | `#8a74b8` | `#8f62d4` | `#bdaae2` | `#c9a6ff` |
| `sage` | `#448361` | `#2e9968` | `#7fb596` | `#7adca8` |

### Surfaces & Ink

| Token | Aster Light | Aster Dark | Role |
| --- | --- | --- | --- |
| `bg` | `#ffffff` | `#191919` | Primary canvas / editor |
| `pale` | `#f7f7f5` | `#202020` | Sidebar, cards, code blocks |
| `soft` | `#f1f1ef` | `#2c2c2b` | Subtle controls, pills, hover fills |
| `dayband` | `#ecebe8` | `#30302e` | Grouped date bands & header strips |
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

### Soft Pastel Tints (Orbit Surfaces & Sleep)

| Pastel | Aster Light | Aster Dark | Role |
| --- | --- | --- | --- |
| `blush` | `#faeef1` | `#33242a` | Soft rose banner & callout card |
| `petal` | `#f4dbe1` | `#452c35` | Light blush pill |
| `sky` | `#e7f3f8` | `#1d333e` | Soft blue card & study tint |
| `mist` | `#d4dfea` | `#283540` | Ice-blue secondary tint |
| `seafoam` | `#eaf4f3` | `#1c2d2c` | Soft teal tip & module tint |
| `sage` | `#e6f1ea` | `#24382d` | Soft green success surface |
| `mint` | `#dcebdf` | `#25382d` | Highlighted green summary card |
| `cream` | `#fbf3db` | `#38311f` | Warm yellow day-card & energy tint |
| `sunbeam` | `#fff8d6` | `#3b3316` | Bright butter-yellow important callout surface |
| `peach` | `#fbecdd` | `#402d20` | Soft orange exam / warning tint |
| `coral` | `#fdebec` | `#43292a` | Soft red alert surface |
| `clay` | `#f9e9e7` | `#432a28` | Destructive / error surface |
| `lavender` | `#f1edfa` | `#2c2738` | Sleep / lavender card surface |
| `lilac` | `#b3a0dc` | `#7866a8` | Mid lavender sleep bar |
| `iris` | `#8a74b8` | `#bdaae2` | Deep lavender sleep accent |
| `sand` | `#f5efe9` | `#2e2722` | Warm mocha quote / cite surface |
| `steelbg` | `#edf1f7` | `#222833` | Soft periwinkle note / info surface |
| `slatebg` | `#f1f3f5` | `#25282c` | Cool slate abstract / summary surface |
| `cycle` | `#e3b7c4` | `#7d4a5b` | Soft rose cycle bar |

### Mood Scale (`m0` – `m8`)

| Step | `m0` | `m1` | `m2` | `m3` | `m4` | `m5` | `m6` | `m7` | `m8` |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Light** | `#7fa0c4` | `#9cb6d2` | `#b9cce0` | `#d4dfea` | `#e3e2de` | `#f4dbe1` | `#eabdc8` | `#db9cad` | `#cc7b91` |
| **Dark** | `#54789d` | `#4f6f8f` | `#4c657e` | `#50606f` | `#5c5b58` | `#6b545c` | `#7c5666` | `#905d6f` | `#a4637a` |

### Planet Hues

| Hue | Aster Light | Aster Dark |
| --- | --- | --- |
| Blue | `#337ea9` | `#7db1d3` |
| Teal | `#2f8f8a` | `#76b8b2` |
| Green | `#448361` | `#7fb596` |
| Yellow | `#cb912f` | `#d9ac58` |
| Sunbeam | `#e5a812` | `#ffd859` |
| Orange | `#cf7020` | `#dfa06a` |
| Red | `#c4554d` | `#e0807a` |
| Purple | `#8a66ad` | `#b79ad2` |
| Pink | `#c0567f` | `#e093ad` |
| Slate | `#5f7488` | `#9badbe` |
| Brown | `#94694f` | `#c3a08b` |
| Steel | `#6d83b0` | `#a4b4d6` |
| Warm Gray | `#85837d` | `#a3a19b` |

### Notion Subject Dots

The 10 Notion subject colors used beside subjects in Orbit, Comet, and Obsidian:

| Color | Aster Light | Aster Dark |
| --- | --- | --- |
| Pink | `#c14c8a` | `#e08bb6` |
| Blue | `#337ea9` | `#7db1d3` |
| Green | `#448361` | `#7fb596` |
| Orange | `#d9730d` | `#e69b54` |
| Purple | `#9065b0` | `#b79ad2` |
| Red | `#d44c47` | `#dc8a85` |
| Yellow | `#cb912f` | `#d9ac58` |
| Brown | `#9f6b53` | `#c3a08b` |
| Gray | `#a6a299` | `#a3a19b` |
| Light Gray | `#c7c4bd` | `#7c7a75` |

## Using the Palette

- **JSON:** [`palette.json`](palette.json) — machine-readable hex and RGB values for building new ports.
- **CSS:** [`tokens.css`](tokens.css) — ready-to-import CSS custom properties using `light-dark()`.
- **Icons:** [`assets/`](assets/) — light and dark Aster sparkle icons in SVG and 512×512 PNG.

## Design Principles

- **Typography:** `JetBrains Mono` for UI, headings, notes, and code (`tabular-nums` for numbers).
- **Icons:** Minimal `1.7px`-stroke rounded-cap monochrome outlines matching Orbit and Comet.
- **Geometry:** Soft rounded corners (`6px`–`16px`), hairline `1px` rules, dashed horizontal dividers, and flat tinted cards with a `4px` left accent bar.
- **Calm contrast:** Warm neutrals without pure-black harshness; blush-rose highlights (`pick`) for key terms instead of harsh neon yellow.
