# Design DNA

> Extracted from: Color Palette, Sizing System, Spacing System, Typography screenshots  
> Generated: 2026-03-24

---

## Dimension 1: Design System

### Color

#### Primary Palette


| Role           | Token               | Hex       |
| -------------- | ------------------- | --------- |
| Primary Blue   | `$color-blue-400`   | `#029AF7` |
| Primary Green  | `$color-green-300`  | `#A9D948` |
| Primary Red    | `$color-red-400`    | `#FF3652` |
| Primary Orange | `$color-orange-400` | `#F36D00` |
| Primary Yellow | `$color-yellow-200` | `#FFE539` |
| Primary Purple | `$color-purple-600` | `#AD3EED` |
| Primary Grey   | `$color-grey-400`   | `#8C8C8C` |
| Primary Brown  | `$color-brown-600`  | `#A85009` |


#### Secondary / Accent Palette


| Role             | Token               | Hex       |
| ---------------- | ------------------- | --------- |
| Secondary Blue   | `$color-blue-600`   | `#0074AE` |
| Secondary Green  | `$color-green-600`  | `#527B23` |
| Secondary Red    | `$color-red-600`    | `#CD2649` |
| Secondary Orange | `$color-orange-600` | `#BB4B00` |
| Secondary Yellow | `$color-yellow-600` | `#857117` |
| Secondary Grey   | `$color-grey-600`   | `#6D6D6D` |
| Secondary Brown  | `$color-brown-800`  | `#723401` |


#### Neutral Scale (Grey)


| Token                     | Hex       | Usage                                                   |
| ------------------------- | --------- | ------------------------------------------------------- |
| `$color-grey-50` (Alt BG) | `#F9F9F9` | Alt surface — zebra rows, empty-state card              |
| `$color-grey-75` (BG)     | `#F2F2F2` | Input field fill, disabled button fill, skeleton blocks |
| `$color-grey-100`         | `#DFDFDF` | 1-px dividers between list items, card borders          |
| `$color-grey-200`         | `#C4C4C4` | Disabled input border, unselected chip border           |
| `$color-grey-300`         | `#A7A7A7` | (default — unobserved in sample) Disabled text          |
| `$color-grey-400`         | `#8C8C8C` | Inline icon default, meta-icon in booking cards         |
| `$color-grey-500`         | `#7C7C7C` | Placeholder text, timestamp labels                      |
| `$color-grey-600`         | `#6D6D6D` | Secondary body — tutor bio line 2, section sub-copy     |
| `$color-grey-700`         | `#5E5E5E` | Strong secondary — tab label (inactive), breadcrumb     |
| `$color-grey-800`         | `#4F4F4F` | Body text on white cards, `detail-*` paragraphs         |
| `$color-grey-900` (Text)  | `#404040` | Primary text — headings, button labels, list titles     |


#### Chromatic Scales (50 – 900)

All seven chromatic families share an **11-step scale** that mirrors the Grey scale: `50 · 75 · 100 · 200 · 300 · 400 · 500 · 600 · 700 · 800 · 900`. All values below are pulled directly from **Figma Foundations Oriole** (file `y6XkywzKQxgWrdFFmLuZgx`, frame `843:7` / Color Palette). The **★** symbol marks each family's canonical anchor — the step used as the brand / semantic "primary" in existing Components-Oriole instances.

**Orange** (primary brand)


| Token                 | Hex       | Role                                                            |
| --------------------- | --------- | --------------------------------------------------------------- |
| `$color-orange-50`    | `#FFF7F0` | Faint tint — toast background, subtle highlight row             |
| `$color-orange-75`    | `#FFEFE1` | Softer tint — selected-row fill on white cards                  |
| `$color-orange-100`   | `#FFD6B3` | Light tint — chip fill, `background-orange` alt                 |
| `$color-orange-200`   | `#FDB479` | Lighter — badge fill, illustrative accent                       |
| `$color-orange-300`   | `#F99143` | Light hover tint for `orange-400`                               |
| `$color-orange-400` ★ | `#F36D00` | **Primary** — main CTA, active state, focus ring                |
| `$color-orange-500`   | `#D75B00` | Pressed state of `orange-400`                                   |
| `$color-orange-600` ★ | `#BB4B00` | **Secondary** — hover for `orange-400`, heading accent on beige |
| `$color-orange-700`   | `#A04001` | Text on light-orange surfaces                                   |
| `$color-orange-800`   | `#873601` | Pressed text, deep brand accent                                 |
| `$color-orange-900`   | `#6E2C00` | Darkest — high-contrast text on `orange-100`/`200`              |


**Red**


| Token              | Hex       | Role                                                         |
| ------------------ | --------- | ------------------------------------------------------------ |
| `$color-red-50`    | `#FFF4F5` | Faint alert background                                       |
| `$color-red-75`    | `#FEE9EA` | Error toast / inline alert background                        |
| `$color-red-100`   | `#FFCED1` | Error chip background, subtle warning tint                   |
| `$color-red-200`   | `#FFA8AC` | Lighter — illustrative error accent                          |
| `$color-red-300`   | `#FF7B83` | Hover tint for `red-400`                                     |
| `$color-red-400` ★ | `#FF3652` | **Primary red** — destructive CTA, error icon, overdue badge |
| `$color-red-500`   | `#E72E4E` | Pressed state of `red-400`                                   |
| `$color-red-600` ★ | `#CD2649` | **Secondary** — hover on `red-400`, error-strong text        |
| `$color-red-700`   | `#B32241` | Error text on light-red background                           |
| `$color-red-800`   | `#971D37` | Deepest readable error text                                  |
| `$color-red-900`   | `#7C192E` | Reserved — high-contrast, decorative dark shade              |


**Yellow**


| Token                 | Hex       | Role                                                |
| --------------------- | --------- | --------------------------------------------------- |
| `$color-yellow-50`    | `#FFFDED` | Faint caution tint                                  |
| `$color-yellow-75`    | `#FFFADA` | Caution toast background                            |
| `$color-yellow-100`   | `#FFF198` | Warning chip fill, highlight-note row               |
| `$color-yellow-200` ★ | `#FFE539` | **Primary yellow** — streak badge, attention accent |
| `$color-yellow-300`   | `#E0C730` | Hover for `yellow-200`                              |
| `$color-yellow-400`   | `#C1A927` | Pressed for `yellow-200`                            |
| `$color-yellow-500`   | `#A38D1F` | Warning icon on light background                    |
| `$color-yellow-600` ★ | `#857117` | **Secondary** — warning text, dark-mustard accent   |
| `$color-yellow-700`   | `#716014` | Warning text on `yellow-100`                        |
| `$color-yellow-800`   | `#5D4F11` | Deepest readable warning text                       |
| `$color-yellow-900`   | `#4A3F0E` | Reserved — decorative dark shade                    |


**Blue**


| Token               | Hex       | Role                                            |
| ------------------- | --------- | ----------------------------------------------- |
| `$color-blue-50`    | `#F1FAFF` | Faint info tint                                 |
| `$color-blue-75`    | `#E2F4FF` | Info toast background, link-chip fill           |
| `$color-blue-100`   | `#BEE3FC` | Info chip background                            |
| `$color-blue-200`   | `#93CDFA` | Lighter info accent                             |
| `$color-blue-300`   | `#5EB4F9` | Hover tint for `blue-400`                       |
| `$color-blue-400` ★ | `#029AF7` | **Primary blue** — link, info icon, focus alt   |
| `$color-blue-500`   | `#0087D1` | Pressed state of `blue-400`                     |
| `$color-blue-600` ★ | `#0074AE` | **Secondary** — hover on link, strong info text |
| `$color-blue-700`   | `#006495` | Info text on light-blue background              |
| `$color-blue-800`   | `#00537D` | Deepest readable info text                      |
| `$color-blue-900`   | `#004466` | Reserved — decorative dark shade                |


**Green**


| Token                | Hex       | Role                                                  |
| -------------------- | --------- | ----------------------------------------------------- |
| `$color-green-50`    | `#F7FBEE` | Faint success tint                                    |
| `$color-green-75`    | `#EEF7DC` | Success toast background                              |
| `$color-green-100`   | `#DAEEB2` | Success chip fill, progress-row highlight             |
| `$color-green-200`   | `#C3E481` | Lighter success accent                                |
| `$color-green-300` ★ | `#A9D948` | **Primary green** — progress tick, positive indicator |
| `$color-green-400`   | `#8BB93C` | Hover for `green-300`                                 |
| `$color-green-500`   | `#6D992F` | Pressed for `green-300`                               |
| `$color-green-600` ★ | `#527B23` | **Secondary** — success text, checkmark on light bg   |
| `$color-green-700`   | `#46691E` | Success text on `green-100`                           |
| `$color-green-800`   | `#3B571A` | Deepest readable success text                         |
| `$color-green-900`   | `#2F4615` | Reserved — decorative dark shade                      |


**Purple**


| Token                 | Hex       | Role                                                    |
| --------------------- | --------- | ------------------------------------------------------- |
| `$color-purple-50`    | `#F9F6FD` | Faint premium tint                                      |
| `$color-purple-75`    | `#F2ECFB` | Premium feature toast background                        |
| `$color-purple-100`   | `#E7D7FC` | Premium chip fill, AI-feature tint                      |
| `$color-purple-200`   | `#DCC0FC` | Lighter premium accent                                  |
| `$color-purple-300`   | `#CFA3FB` | Hover tint for `purple-400`                             |
| `$color-purple-400`   | `#C386F8` | Vivid mid — secondary CTA on purple surfaces            |
| `$color-purple-500`   | `#B866F4` | Pressed for `purple-400`                                |
| `$color-purple-600` ★ | `#AD3EED` | **Primary purple** — premium CTA, AI-badge gradient end |
| `$color-purple-700`   | `#9333C9` | Hover for `purple-600`, premium-text strong             |
| `$color-purple-800`   | `#7929A7` | Deepest readable premium text                           |
| `$color-purple-900`   | `#5F1F84` | Reserved — decorative dark shade                        |


**Brown**


| Token                | Hex       | Role                                                            |
| -------------------- | --------- | --------------------------------------------------------------- |
| `$color-brown-50`    | `#F9F3EE` | Faint earth-tone tint                                           |
| `$color-brown-75`    | `#F3E6DD` | Earth-tone toast background, illustration tint                  |
| `$color-brown-100`   | `#EBD2C0` | Warm chip fill                                                  |
| `$color-brown-200`   | `#E1B99D` | Warm accent, illustration mid-tone                              |
| `$color-brown-300`   | `#D49D77` | Warm decorative accent                                          |
| `$color-brown-400`   | `#C5804F` | Warm CTA accent                                                 |
| `$color-brown-500`   | `#B6672E` | Hover for `brown-600`                                           |
| `$color-brown-600` ★ | `#A85009` | **Primary brown** — deep earth-tone variant of the brand orange |
| `$color-brown-700`   | `#8D4204` | Pressed / text on light-brown surfaces                          |
| `$color-brown-800` ★ | `#723401` | **Secondary brown** — strong accent text                        |
| `$color-brown-900` ★ | `#5B2900` | Footer copyright text, darkest brand earth-tone                 |


> **Usage cadence:** steps **50 – 100** are surface fills (tints); **200 – 300** are decorative accents / chip fills; **400 – 500** are interactive states for the vivid anchors; **600** is the canonical "strong" / secondary; **700 – 900** are text / high-contrast tones for use on light-color backgrounds. Never use `700`+ as an icon tint without verifying contrast; never use `50 – 100` alone as a brand-identity color.

#### Semantic / Functional


| Role              | Token                      | Hex       |
| ----------------- | -------------------------- | --------- |
| Text Black        | `$color-black`             | `#000000` |
| Text White        | `$color-white`             | `#FFFFFF` |
| Background Beige  | `$color-background-beige`  | `#F9F6F2` |
| Background Orange | `$color-background-orange` | `#FFECDC` |


#### Transparency Variants


| Token                  | Hex             | Usage                                           |
| ---------------------- | --------------- | ----------------------------------------------- |
| `$color-grey-400.20`   | `#8C8C8C` (20%) | (default — unobserved in sample) Ghost overlays |
| `$color-grey-400.30`   | `#8C8C8C` (30%) | (default — unobserved in sample) Subtle tints   |
| `$color-orange-400.20` | `#F36D00` (20%) | (default — unobserved in sample) Orange ghost   |
| `$color-orange-400.30` | `#F36D00` (30%) | (default — unobserved in sample) Orange tint    |


#### Illustration Colors


| Name       | Hex       |
| ---------- | --------- |
| Oni Orange | `#FF7300` |


---

### Typography

#### Font Families


| Token                | Family    | Usage                       |
| -------------------- | --------- | --------------------------- |
| `$font-family-latin` | Figtree   | Primary UI typeface (Latin) |
| `$font-family-jp`    | Noto Sans | Han/CJK script rendering    |


> **Note:** Figtree is used for Latin script. Noto Sans is used for Han (Japanese/Chinese/Korean) scripts. Icons use **Lucide** as the primary icon library; custom icons are acceptable when no suitable Lucide icon exists.

#### Font Sizes (Scale)


| Token            | Value | Usage (as observed in redesign screens)                                                    |
| ---------------- | ----- | ------------------------------------------------------------------------------------------ |
| `$font-size-25`  | 10px  | (default — unobserved in sample) Tiny labels                                               |
| `$font-size-50`  | 12px  | `$label-s` / `$detail-s` — chips, tags, tab labels, metadata (booking time, rating count)  |
| `$font-size-75`  | 14px  | `$label-m` / `$detail-m` — form labels, secondary body, card sub-copy, buttons (compact)   |
| `$font-size-100` | 16px  | `$label-l` / `$detail-l` — default body, list item text, input value, primary button label |
| `$font-size-200` | 18px  | `$title-s` — card title, modal title, list-group header                                    |
| `$font-size-300` | 20px  | `$title-m` — section title inside a card, stat-tile label                                  |
| `$font-size-400` | 22px  | `$title-l` — hero tile title, featured tutor name                                          |
| `$font-size-500` | 24px  | `$heading-s` — screen section heading (e.g. "Upcoming lessons", tutor-profile name)        |
| `$font-size-600` | 28px  | (default — unobserved in sample) Display medium                                            |
| `$font-size-700` | 32px  | `$heading-xxl` (Wide, Open Sans) — page title / dashboard greeting                         |


#### Font Weights


| Token                    | Value | Convention in type variants                                                         |
| ------------------------ | ----- | ----------------------------------------------------------------------------------- |
| `$font-weight-light`     | 300   | (default — unobserved in sample)                                                    |
| `$font-weight-regular`   | 400   | Default variant — plain `$label-*`, `$detail-*`, `$title-*` base                    |
| `$font-weight-semibold`  | 600   | `-strong` suffix (e.g. `$label-l-strong`) — medium emphasis, selected tabs, buttons |
| `$font-weight-bold`      | 700   | `-bold` suffix (e.g. `$label-m-bold`) — headings, titles, CTA labels                |
| `$font-weight-extrabold` | 800   | (default — unobserved in sample)                                                    |


#### Line Heights


| Token                 | Value | Usage                                                                    |
| --------------------- | ----- | ------------------------------------------------------------------------ |
| `$line-height-single` | 100%  | (default — unobserved in sample) Headings, display                       |
| `$line-height-tight`  | 140%  | Default for all `$label-*` and `$title-*` variants — single-line UI text |
| `$line-height-normal` | 150%  | `$detail-*` variants — multi-line paragraphs, bios, descriptions         |


> **Note:** A few type variants (e.g. `$heading-xxl`, certain `-strong`/`-bold` variants) carry a hard-coded 125% line-height baked into the text style itself, not a separate token. Treat these as variant-level overrides, not a public line-height scale.

#### Letter Spacing


| Token               | Value | Usage                                                                               |
| ------------------- | ----- | ----------------------------------------------------------------------------------- |
| `$letter-spacing-m` | 5%    | Universal — applied to every type variant in the system (observed in all 5 screens) |


#### Type Variants (Semantic Scale)

**Latin / Default** — all use Figtree, letter-spacing 5%:


| Variant                                  | Size | Weight                   | Line-height | Usage (observed)                                   |
| ---------------------------------------- | ---- | ------------------------ | ----------- | -------------------------------------------------- |
| `$heading-xxl` (Wide)                    | 32px | 600 SemiBold (Open Sans) | 140% †      | Page title, dashboard greeting                     |
| `$heading-s-bold`                        | 24px | 700 Bold                 | 140%        | Screen section heading, tutor name on profile      |
| `$title-l-bold` / `-strong`              | 22px | 700 / 600                | 140%        | Hero card title, featured item title               |
| `$title-m-bold` / `-strong`              | 20px | 700 / 600                | 140%        | In-card section title, stat-tile label             |
| `$title-s-bold` / `-strong`              | 18px | 700 / 600                | 140% †      | Card title, modal title, list-group header         |
| `$label-l-bold` / `-strong` / `$label-l` | 16px | 700 / 600 / 400          | 140% †      | Default body, button label, list item, input value |
| `$label-m-bold` / `-strong` / `$label-m` | 14px | 700 / 600 / 400          | 140%        | Form label, secondary body, compact button         |
| `$label-s-bold` / `-strong` / `$label-s` | 12px | 700 / 600 / 400          | 140%        | Chip/tag, tab label, small metadata                |
| `$detail-l-strong`                       | 16px | 600 SemiBold             | 150%        | Emphasised paragraph lead                          |
| `$detail-m-strong` / `$detail-m`         | 14px | 600 / 400                | 150%        | Body copy for descriptions, bios                   |
| `$detail-s-strong` / `$detail-s`         | 12px | 600 / 400                | 150%        | Caption, fine-print, booking meta                  |


**Convention:**

- **plain** (no suffix) → weight 400
- `**-strong`** → weight 600
- `**-bold`** → weight 700
- `**$label-***` uses line-height 1.4 (single-line UI text)
- `**$detail-***` uses line-height 1.5 (multi-line readable text)
- **†** A handful of variants override to a tighter 125% leading at the text-style level (not a separate line-height token).

**Han (CJK):** Same scale and variants as Latin but rendered with **Noto Sans JP** (e.g. `Han/$label-m`, `Han/$label-s-strong`). Applied automatically for Japanese content in the DMM/engoo screens.

---

### Spacing


| Token         | Pixels | REMs     | Usage                                                                      |
| ------------- | ------ | -------- | -------------------------------------------------------------------------- |
| `$space-xxxs` | 2px    | 0.125rem | Hairline offset — icon nudge, badge inner                                  |
| `$space-xxs`  | 4px    | 0.25rem  | Icon-to-label gap, tag inner padding                                       |
| `$space-xs`   | 8px    | 0.5rem   | Inline gap between icon + text, tight row padding, chip horizontal padding |
| `$space-s`    | 12px   | 0.75rem  | List item vertical padding, form field inner gap                           |
| `$space-m`    | 16px   | 1rem     | Default card inner padding, gap between form fields                        |
| `$space-l`    | 24px   | 1.5rem   | Card inner padding (roomy), gap between adjacent cards                     |
| `$space-xl`   | 32px   | 2rem     | Section block padding, gap above page title                                |
| `$space-xxl`  | 48px   | 3rem     | Major section separation on scrollable pages                               |


> **Rhythm:** 8px base unit. Scale follows: 2 → 4 → 8 → 12 → 16 → 24 → 32 → 48. Consistent 1.5× steps from `xs` upward.

---

### Sizing


| Token        | Pixels | REMs    | Usage                                              |
| ------------ | ------ | ------- | -------------------------------------------------- |
| `$size-5`    | 1px    | 0.05rem | 1-px borders, divider lines                        |
| `$size-10`   | 2px    | 0.1rem  | (default — unobserved in sample) Fine lines        |
| `$size-25`   | 4px    | 0.25rem | (default — unobserved in sample) Tiny icons        |
| `$size-50`   | 8px    | 0.5rem  | Status dot, tiny inline marker                     |
| `$size-75`   | 12px   | 0.75rem | (default — unobserved in sample) Small icons       |
| `$size-100`  | 16px   | 1rem    | Inline icon inside text (Lucide default in labels) |
| `$size-125`  | 20px   | 1.25rem | Small icon button, chip-leading icon               |
| `$size-150`  | 24px   | 1.5rem  | Standard toolbar / nav icon                        |
| `$size-200`  | 32px   | 2rem    | Avatar XS, large icon button, chip height          |
| `$size-250`  | 40px   | 2.5rem  | Button height (default), input height              |
| `$size-300`  | 48px   | 3rem    | Tall input / large button, compact avatar          |
| `$size-400`  | 64px   | 4rem    | Avatar S — list-item profile, tutor card           |
| `$size-500`  | 80px   | 5rem    | Avatar M — profile headers                         |
| `$size-600`  | 96px   | 6rem    | Avatar L — tutor profile hero                      |
| `$size-800`  | 128px  | 8rem    | Thumbnail, large media tile                        |
| `$size-1000` | 160px  | 10rem   | Card image height (wide tiles)                     |
| `$size-1200` | 192px  | 12rem   | Card medium — dashboard tile                       |
| `$size-1600` | 256px  | 16rem   | Panel S — sidebar column width                     |
| `$size-2000` | 320px  | 20rem   | Panel M — scheduling side panel                    |
| `$size-2400` | 384px  | 24rem   | (default — unobserved in sample) Panel L           |
| `$size-3200` | 512px  | 32rem   | (default — unobserved in sample) Modal S           |
| `$size-4000` | 640px  | 40rem   | (default — unobserved in sample) Modal M           |
| `$size-4800` | 768px  | 48rem   | (default — unobserved in sample) Modal L           |
| `$size-6000` | 960px  | 60rem   | (default — unobserved in sample) Content max-width |
| `$size-8000` | 1280px | 80rem   | (default — unobserved in sample) Layout max-width  |


> **Base unit:** 16px (1rem). Scale multiplier is 8px increments for small sizes, doubling pattern for large layout tokens.

---

### Shape & Border


| Property                | Value                       | Notes                                              |
| ----------------------- | --------------------------- | -------------------------------------------------- |
| Border radius (default) | 4px (`$size-25`)            | Chips, small tags                                  |
| Border radius (medium)  | 8px (`$size-50`)            | Input corners, dashboard tiles                     |
| Border radius (large)   | 12px (`$size-75`)           | Cards, booking rows, list items                    |
| Border radius (xlarge)  | 16px (`$size-100`)          | Feature cards, tutor-profile hero                  |
| Border radius (xxlarge) | 24px (`$size-150`)          | Bottom sheets, modal top corners                   |
| Border radius (full)    | 9999px                      | Buttons, avatars, round icon buttons, status pills |
| Border color            | `$color-grey-100` `#DFDFDF` | Reserved for dividers only                         |
| Border width            | 1px (`$size-5`)             | Only on outline-style components                   |


> **Border minimalism (global principle):** The system intentionally avoids borders. Surfaces are separated by **fill color contrast** (white card on beige page, grey-75 field on white card) rather than outlines. Borders are reserved for four specific cases:
>
> 1. **Outline-style buttons** — border defines the button's shape (Outline / Secondary / Tertiary variants).
> 2. **Hairline dividers** — 1-px `$color-grey-100` line between rows in a list where a full card split would be too heavy.
> 3. **Empty/placeholder states** — optional 1-px dashed `$color-grey-200` border to indicate "nothing here yet".
> 4. **Focus indicators** — 2-px blue focus ring for accessibility: `$color-blue-200` for most components; `$color-blue-300` for Textfield, Text Area, Dropdown, and Search.
>
> Cards, form fields, list-item containers, hero panels, and banner surfaces **must not** carry a border in default state.

---

### Layout

> **Scope:** These tokens define the page-level skeleton that designers own — container max-width, page padding, and two-column proportions. Viewport **breakpoint switching**, **sticky offset** calculation, and **sidebar collapse** behavior are implementation decisions and intentionally NOT defined here. Section-to-section vertical rhythm uses regular `$space-`* tokens chosen per-page (see *Composition Strategy*), not a fixed layout token.

#### Content Container


| Token                 | Desktop  | Mobile         | Usage                                                      |
| --------------------- | -------- | -------------- | ---------------------------------------------------------- |
| `$layout-max-content` | `1280px` | — (full-bleed) | Max-width of page content. Header & footer stay full-bleed |


#### Page Padding


| Token                     | Desktop | Mobile | Usage                                |
| ------------------------- | ------- | ------ | ------------------------------------ |
| `$layout-page-pad-x`      | `80px`¹ | `16px` | Page horizontal padding (left/right) |
| `$layout-page-pad-top`    | `24px`  | `24px` | Space below fixed header             |
| `$layout-page-pad-bottom` | `48px`  | `24px` | Space above footer                   |


¹ On the 1440px desktop canvas. On viewports between mobile and desktop the padding is fluid — curve is an implementation decision.

#### Two-Column Layout (desktop)


| Token                 | Value   | Usage                                       |
| --------------------- | ------- | ------------------------------------------- |
| `$layout-sidebar`     | `320px` | Secondary navigation / filter rail width    |
| `$layout-columns-gap` | `24px`  | Gap between sidebar and main content column |


On mobile the sidebar collapses; the collapse pattern (drawer / dropdown / hidden) is an implementation choice.

#### Breakpoint (reference only)


| Token        | Value   | Purpose                                                                                   |
| ------------ | ------- | ----------------------------------------------------------------------------------------- |
| `$bp-mobile` | `768px` | Convention used to switch between desktop / mobile token sets. Implementation may adjust. |


> **Sources.** Desktop values calibrated from `Redesign of DMM Dashboard` (file `phpa3dCEJYbgznygkdmnBV`, node `3404:20210`, 1440px canvas). Mobile values calibrated from `Redesign of Booking/Scheduling Page` (file `H8b3XwjM2hSF5uLbR55Daa`, node `3004:32156`, 375px canvas).

---

### Elevation


| Token         | CSS Value                              | Usage                                                                   |
| ------------- | -------------------------------------- | ----------------------------------------------------------------------- |
| `$shadow-s`   | `0px 1px 8px 0px rgba(0,0,0,0.10)`     | Floating button, time-slot card (observed in Scheduling)                |
| `$shadow-m`   | `0px 2px 10px 0px rgba(0,0,0,0.10)`    | Default card lift — dashboard tiles, list cards (observed in Dashboard) |
| `$shadow-l`   | `0px 6px 18px 0px rgba(0,0,0,0.10)`    | (default — unobserved in sample) Dropdowns, popovers                    |
| `$shadow-xl`  | `0px 8px 24px 0px rgba(0,0,0,0.10)`    | (default — unobserved in sample) Modals, dialogs                        |
| `$shadow-xxl` | `0px 16px 54px -12px rgba(0,0,0,0.15)` | (default — unobserved in sample) Full-screen overlays, drawers          |


---

### Motion


| Property         | Value                          | Usage             |
| ---------------- | ------------------------------ | ----------------- |
| Duration fast    | 100ms                          | Hover, focus      |
| Duration default | 200ms                          | State transitions |
| Duration slow    | 300ms                          | Panel slides      |
| Easing standard  | `cubic-bezier(0.4, 0, 0.2, 1)` | Most transitions  |
| Easing enter     | `cubic-bezier(0, 0, 0.2, 1)`   | Elements entering |
| Easing exit      | `cubic-bezier(0.4, 0, 1, 1)`   | Elements leaving  |


---

## Dimension 2: Design Style

### Mood & Personality


| Attribute           | Value                                                                                                                                                                |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Overall mood**    | Friendly, warm, encouraging — like a learning companion, not a tool                                                                                                  |
| **Personality**     | Approachable and supportive; celebrates progress, reduces anxiety around language learning                                                                           |
| **Energy level**    | Positive and motivating — lively enough to feel engaging, calm enough for daily study habit                                                                          |
| **Formality**       | Casual-to-semi-formal; adapts to context (relaxed in lesson flow, cleaner in scheduling/booking)                                                                     |
| **Target audience** | **DMM Eikaiwa (Japan):** students, working adults, corporate trainees, retirees learning English. **engoo (International):** primarily Korean and Taiwanese learners |


### Visual Language


| Attribute             | Value                                                                                                                 |
| --------------------- | --------------------------------------------------------------------------------------------------------------------- |
| **Style archetype**   | Friendly EdTech — warm and structured (closer to Duolingo's warmth meets a cleaner scheduling SaaS)                   |
| **Color philosophy**  | Full spectrum with clear semantic roles; muted backgrounds let accent colors and the Owl mascot carry the personality |
| **Density**           | Medium-dense; compact enough for scheduling and booking workflows, with breathing room in lesson and profile views    |
| **Whitespace**        | Generous in motivational / onboarding contexts; tighter in data-heavy views (calendars, booking lists)                |
| **Contrast approach** | High contrast text on neutral backgrounds; color signals status, category, and encouragement (not just decoration)    |


### Composition Strategy


| Attribute          | Value                                                                                                                       |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------- |
| **Grid (web)**     | 8px base grid, 12-column layout — design starts here                                                                        |
| **Grid (mobile)**  | Same 8px base, collapses to 4-column via RWD breakpoints                                                                    |
| **Page skeleton**  | Container, page padding, and two-column proportions are tokenized — see *Layout* section                                    |
| **Alignment**      | Left-aligned content, consistent vertical rhythm                                                                            |
| **Hierarchy**      | Typography-driven: size + weight + color distinguish levels                                                                 |
| **Visual balance** | Task-focused layouts; data-dense in scheduling and booking contexts, more visual and open in profile and motivational views |


> **Vertical rhythm.** Spacing between sections is chosen per-page from the `$space-`* scale, not a fixed "section gap" token. Typical cadence: `$space-xxl` (48px) for major topic breaks between unrelated sections, `$space-l` (24px) for related sub-sections within the same topic, `$space-m` (16px) for tight stacks of closely related cards. Mobile pages generally step down one tier (e.g. sections that use 48px on desktop often become 24px on mobile) — this is a per-page design judgment, not a tokenized rule.

### Imagery & Iconography


| Attribute              | Value                                                                                                                                                                |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Icon style**         | Lucide icons (primary); custom icons acceptable when no suitable Lucide icon exists                                                                                  |
| **Illustration style** | Character-driven; features a branded Owl mascot alongside warm, friendly illustrations — uses brand colors (e.g. Oni Orange) with expressive, personality-led scenes |
| **Photography**        | Not prominent in the design system; likely content-driven                                                                                                            |
| **Data visualization** | Flat, clean charts with color-coded series from the palette                                                                                                          |


### Interaction Feel


| Attribute           | Value                                                  |
| ------------------- | ------------------------------------------------------ |
| **Feedback speed**  | Fast micro-interactions (100–200ms)                    |
| **Hover states**    | Subtle: background tint shift using 50/75-level colors |
| **Focus states**    | Visible, keyboard-accessible; 2-px blue ring — `$color-blue-200` (most components) · `$color-blue-300` (Textfield, Text Area, Dropdown, Search) |
| **Active states**   | Filled background with primary color                   |
| **Disabled states** | Grey-300 text, reduced opacity                         |


### Brand Voice (Design Tone)


| Attribute                | Value                                                      |
| ------------------------ | ---------------------------------------------------------- |
| **Tone**                 | Direct, informative, non-decorative                        |
| **Ornamentation**        | Minimal — color carries meaning, not decoration            |
| **Diversity support**    | Strong — explicit Latin + Han (CJK) typography tracks      |
| **Cultural sensitivity** | High — multilingual-first design with full Unicode support |


---

## Dimension 3: Visual Effects

### Overview


| Property              | Value                              |
| --------------------- | ---------------------------------- |
| **Effect intensity**  | Low — clean, flat, functional      |
| **Performance tier**  | Lightweight (CSS-only transitions) |
| **Special rendering** | None observed                      |


### Effect Inventory


| Effect                | Enabled | Notes                                   |
| --------------------- | ------- | --------------------------------------- |
| CSS transitions       | ✅ Yes   | State changes, hover, focus             |
| Box shadows           | ✅ Yes   | Elevation system ($shadow-s/m/l/xl/xxl) |
| Background tints      | ✅ Yes   | Alt backgrounds per color family        |
| Transparency overlays | ✅ Yes   | 20% / 30% grey + orange variants        |
| Canvas / WebGL        | ❌ No    | Not present                             |
| 3D transforms         | ❌ No    | Not present                             |
| Particle systems      | ❌ No    | Not present                             |
| GLSL shaders          | ❌ No    | Not present                             |
| Glassmorphism         | ❌ No    | Not present                             |
| Scroll animations     | ❌ No    | Not indicated                           |
| Cursor effects        | ❌ No    | Not present                             |
| Lottie/SVG animations | ❌ No    | Not indicated                           |
| Gradient backgrounds  | ❌ No    | Not present (flat color only)           |
| Noise textures        | ❌ No    | Not present                             |


### Composite Notes

> This design system prioritizes **clarity over spectacle**. The visual effect strategy is deliberately minimal — color conveys all semantic weight, and motion is reserved for functional state transitions only. The system is built for scale: the same token set renders correctly in dense data tables, modal dialogs, and CJK-heavy interfaces without visual conflict. Designers extending this system should resist adding decorative effects; the brand voice is expressed through **systematic color use**, **typographic hierarchy**, and **consistent spatial rhythm** rather than visual flourish.

---

## Dimension 4: Core Components

> Source: Components-Oriole Figma library (`9CQkGfXea41FH3Yp6JHnuy`).  
> Specs marked ✅ are verified from Figma. Specs marked 〜 are inferred from redesign screens or token patterns.

---

### Button


| Property          | Value                                                               |
| ----------------- | ------------------------------------------------------------------- |
| **Sizes**         | S (32px) · M (40px) · L (48px) ✅                                    |
| **Typography**    | `$button-s` / `$button-m` / `$button-l` (Foundations text styles) ✅ |
| **Border radius** | `$radius-full` (9999px — pill shape) ✅                              |
| **States**        | Default · Hover · Active · Focus · Disabled ✅                       |


> **Shape convention:** All buttons (Primary, Secondary, Tertiary, Outline, Transparent, Negative variants) use the full pill radius. This applies to button-like anchors (CTAs rendered as `<a>`) as well. Icon-only buttons continue to use `$radius-full` as a perfect circle.

**Types (8 variants):** ✅


| Type                 | Description                                        |
| -------------------- | -------------------------------------------------- |
| `Primary`            | Filled — main CTA (orange)                         |
| `Primary with icon`  | Primary + leading Lucide icon                      |
| `Secondary`          | Softer fill — secondary action                     |
| `Tertiary`           | Even lighter — low-emphasis action                 |
| `Outline`            | Transparent bg + visible border                    |
| `Transparent`        | No bg, no border — ghost style                     |
| `Negative Primary`   | Inverted primary — for dark/coloured backgrounds   |
| `Negative Secondary` | Inverted secondary — for dark/coloured backgrounds |


---

### Icon Button


| Property   | Value                                         |
| ---------- | --------------------------------------------- |
| **Sizes**  | S · M · L ✅                                   |
| **States** | Default · Hover · Active · Focus · Disabled ✅ |


**Variants (axes):** ✅


| Axis  | Options                                 |
| ----- | --------------------------------------- |
| Type  | Selected · Unselected (toggle behavior) |
| Icon  | Left · Right · Icon only                |
| Color | Orange · Grey                           |


---

### Tag


| Property          | Value                                                             |
| ----------------- | ----------------------------------------------------------------- |
| **Height**        | 24px ✅                                                            |
| **Border radius** | `$radius-full` (9999px) — pill shape ✅                            |
| **Padding**       | 8px horizontal (`$space-xs`) ✅                                    |
| **Typography**    | `$label-s` (12px, Regular) · `$label-s-strong` (12px, SemiBold) ✅ |
| **Icon**          | Optional leading icon (16px) ✅                                    |
| **Dismiss**       | Optional × button (Dismissible=True) ✅                            |


**Variants (axes):** ✅


| Axis        | Options                                                                                   |
| ----------- | ----------------------------------------------------------------------------------------- |
| Type        | NonClickable · Clickable                                                                  |
| Color       | Grey · Blue · Red · Green · Orange · Yellow · Purple · Outline · Link                     |
| Icon        | True · False                                                                              |
| Dismissible | True · False                                                                              |
| State       | Default · Hover · Active · Focus · Disabled (Clickable only; NonClickable = Default only) |


---

### Chip

Choice / filter chip — used for selecting from a set of options (e.g. filter panels, preference pickers).


| Property               | Value                         |
| ---------------------- | ----------------------------- |
| **Height**             | 32px ✅                        |
| **Horizontal padding** | 16px ✅                        |
| **Max width**          | 320px (`$static-size-2000`) ✅ |
| **Border radius**      | `$radius-full` (pill shape) 〜 |
| **Typography**         | `$label-m` (14px) 〜           |


**Variants (axes):** ✅


| Axis  | Options                                     |
| ----- | ------------------------------------------- |
| Type  | Selected · Unselected                       |
| State | Default · Hover · Active · Focus · Disabled |


> **Overflow behaviour:** Chips in a group wrap to a new row. Long labels truncate with ellipsis (`…`). ✅

---

### Input / Form Field


| Property             | Value                                                                             |
| -------------------- | --------------------------------------------------------------------------------- |
| **Height**           | 76px (no help text) · 102px (with help text) ✅                                    |
| **Background**       | `$color-grey-75` (`#F2F2F2`) 〜                                                    |
| **Border (default)** | None — the grey-75 fill provides enough contrast against the white card surface ✅ |
| **Border (focus)**   | 2-px `$color-blue-300` ring                                                       |
| **Border (error)**   | 1 – 2 px `$color-red-400`                                                         |
| **Border radius**    | 8px (`$size-50`) 〜                                                                |
| **Typography**       | `$label-l` (16px Regular) for value · `$label-m` (14px) for label                 |
| **States**           | Default · Hover · Active · Disabled · Error ✅                                     |


> **Note:** Error state is only available when Help Text = True ✅

**Variants (axes):** ✅


| Axis        | Options      |
| ----------- | ------------ |
| Required    | True · False |
| Help Text   | True · False |
| Placeholder | True · False |


---

### Text Area


| Property       | Value                                           |
| -------------- | ----------------------------------------------- |
| **Min height** | 124px (no help text) · 150px (with help text) ✅ |
| **States**     | Default · Hover · Active · Disabled · Error ✅   |


**Variants (axes):** ✅


| Axis        | Options      |
| ----------- | ------------ |
| Required    | True · False |
| Help Text   | True · False |
| Placeholder | True · False |
| Counter     | True · False |
| Resizable   | True · False |


---

### Avatar


| Size name | px   | Usage                                               |
| --------- | ---- | --------------------------------------------------- |
| Small     | 24px | Compact inline contexts (e.g. chat, row metadata) 〜 |
| Medium    | 32px | List items, table rows 〜                            |
| Large     | 40px | Card headers, scheduling slots 〜                    |
| XLarge    | 48px | Featured list items, booking cards 〜                |
| XXLarge   | 96px | Profile hero (tutor profile page) ✅                 |


- **Shape:** `$radius-full` (circle) ✅
- **Fallback:** Initials variant (letter on solid bg) ✅

**Variants (axes):** ✅


| Axis  | Options                                   |
| ----- | ----------------------------------------- |
| Type  | Photo · Initials                          |
| Size  | Small · Medium · Large · XLarge · XXLarge |
| State | Default · Focus · Disabled                |


---

### Card


| Property          | Value                                                               |
| ----------------- | ------------------------------------------------------------------- |
| **Background**    | `$color-white` (Default) · `$color-white` (White — subtle variant)  |
| **Border**        | None — borderless ✅                                                 |
| **Border radius** | 12px (`$size-75`) 〜                                                 |
| **Shadow**        | None — flat surface ✅                                               |
| **Padding**       | `$space-m` (16px) compact · `$space-l` (24px) roomy ✅               |
| **Inner gap**     | `$space-xs` (8px) between rows · `$space-s` (12px) between sections |


> **Flat-surface rule:** Cards use neither border nor box-shadow. Separation from the page background comes from the contrast between `$color-white` and the warm `$color-background-beige` (`#F9F6F2`) page surface. Elevation tokens (`$shadow-s` … `$shadow-xxl`) remain available for transient surfaces (dropdowns, modals, toasts, popovers) but **must not** be applied to Card, Section, or list-item surfaces.

**Variants (axes):** ✅


| Axis  | Options                                     |
| ----- | ------------------------------------------- |
| Type  | Default · White                             |
| State | Default · Hover · Active · Focus · Disabled |


---

### Alert


| Property          | Value   |
| ----------------- | ------- |
| **Desktop width** | 768px ✅ |
| **Mobile width**  | 343px ✅ |


**Types:** Success · Warning · Error · Info ✅

**Variants (axes):** ✅


| Axis   | Options                          |
| ------ | -------------------------------- |
| Type   | Success · Warning · Error · Info |
| Title  | On · Off                         |
| Button | On · Off                         |
| Close  | On · Off                         |
| Device | Desktop · Mobile                 |


---

### Modal


| Property                | Value                                                |
| ----------------------- | ---------------------------------------------------- |
| **Resolution: Desktop** | 512px wide ✅                                         |
| **Resolution: Mobile**  | 351px wide ✅                                         |
| **Border radius**       | 12px (`$size-75`) 〜                                  |
| **Shadow**              | `$shadow-xl` (`0px 8px 24px 0px rgba(0,0,0,0.10)`) 〜 |
| **Padding**             | `$space-l` (24px) 〜                                  |
| **Overlay**             | `$color-grey-400` at 30% opacity 〜                   |


**Variants (axes):** ✅


| Axis         | Options          |
| ------------ | ---------------- |
| Resolution   | Desktop · Mobile |
| Buttons      | 0 · 1 · 2        |
| Illustration | True · False     |
| Highlight    | True · False     |
| Dismissible  | True · False     |


---

### RadioButton


| Property          | Value                                                          |
| ----------------- | -------------------------------------------------------------- |
| **Icon size**     | 16px × 16px ✅                                                  |
| **Row height**    | 20px ✅                                                         |
| **Border**        | 1px `$color-grey-200` default · `$color-orange-400` selected 〜 |
| **Selected fill** | `$color-orange-400` 〜                                          |
| **Label**         | `$label-m` (14px) · gap 8px between icon and label ✅           |


**Variants (axes):** ✅


| Axis  | Options                                     |
| ----- | ------------------------------------------- |
| Type  | Selected · Unselected                       |
| State | Default · Hover · Active · Focus · Disabled |


---

### Checkbox


| Property          | Value                                                          |
| ----------------- | -------------------------------------------------------------- |
| **Icon size**     | 20px × 20px ✅                                                  |
| **Row height**    | 20px ✅                                                         |
| **Border**        | 1px `$color-grey-200` default · `$color-orange-400` selected 〜 |
| **Selected fill** | `$color-orange-400` (checkmark) 〜                              |
| **Label**         | `$label-m` (14px) · gap 8px between icon and label ✅           |


**Variants (axes):** ✅


| Axis  | Options                                     |
| ----- | ------------------------------------------- |
| Type  | Selected · Unselected                       |
| State | Default · Hover · Active · Focus · Disabled |
| Badge | Yes · No                                    |


> **Badge=Yes** adds a numeric badge to the checkbox label (e.g. count of items in a group). ✅

---

### Header

Top-of-page app bar. Hosts the brand logo, primary navigation tabs, and user action icons (language switcher, notifications, account).


| Property              | Value                                                                                |
| --------------------- | ------------------------------------------------------------------------------------ |
| **Height (Desktop)**  | 72px ✅                                                                               |
| **Height (Mobile)**   | 64px (`$size-400`) ✅                                                                 |
| **Background**        | `$color-background-beige` (`#F9F6F2`) — Engoo brand ✅ · `$color-white` — DMM brand ✅ |
| **Padding (Desktop)** | 18px `$space-xl` (32px) ✅                                                            |
| **Padding (Mobile)**  | `$space-m` (16px) horizontal ✅                                                       |
| **Layout**            | Flex, space-between — `[Logo]` · `[Tabs]` · `[Actions]` ✅                            |
| **Logo size**         | 126.244 × 32 (Engoo wordmark) ✅                                                      |
| **Border / Shadow**   | None — borderless, flat ✅                                                            |


**Tabs (primary nav, Desktop):**


| Property               | Value                                                                                                                   |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| **Tab height**         | 40px (`$size-250`) ✅                                                                                                    |
| **Group gap**          | `$space-xl` (32px) between tabs ✅                                                                                       |
| **Icon + text gap**    | `$space-xxs` (4px) ✅                                                                                                    |
| **Icon size**          | 16px (`$size-100`) ✅                                                                                                    |
| **Typography**         | Figtree Medium 16px, line-height 125%, tracking 5% ✅                                                                    |
| **Color (Normal)**     | `$color-grey-700` (`#5E5E5E`) ✅                                                                                         |
| **Color (Active)**     | `$color-orange-400` (`#F36D00`) + 2-px orange underline along the full tab width ✅                                      |
| **Dropdown indicator** | Optional trailing `Icon/chevron-down-fill` (12px) when tab exposes a menu ✅                                             |
| **Badge**              | Optional `TextBadge` — gradient blue-purple, `NEW` label (10px Bold, uppercase), radius 8px except bottom-left corner ✅ |


**Action icons (right cluster):**


| Property                  | Value                                                            |
| ------------------------- | ---------------------------------------------------------------- |
| **Cluster gap (Desktop)** | `$space-xl` (32px) ✅                                             |
| **Cluster gap (Mobile)**  | `$space-l` (24px) ✅                                              |
| **Icon Button padding**   | `$space-xxs` (4px) ✅                                             |
| **Icon Button radius**    | `$radius-m` (8px) ✅                                              |
| **Icon size**             | 20px (`$size-125`) ✅                                             |
| **Dot badge**             | 8px (`$size-50`) red dot, top-right of icon — unread indicator ✅ |
| **Standard set**          | Language globe · Notifications (with dot badge) · Account ✅      |


**Variants (axes):** ✅


| Axis   | Options                                     |
| ------ | ------------------------------------------- |
| Brand  | Engoo · DMM                                 |
| Device | Desktop · Mobile                            |
| Sticky | True (recommended for app surfaces) · False |


> **Mobile behaviour:** Tabs collapse into a hamburger icon (leading) + logo; action cluster uses tighter `$space-l` gap. DMM brand uses a white background and a dedicated tab strip with 1-px `#F6F6F6` dividers between tab cells.

---

### Footer

Bottom-of-page site footer. Hosts link columns, brand logo, social icons, and copyright.


| Property              | Value                                                                                                       |
| --------------------- | ----------------------------------------------------------------------------------------------------------- |
| **Background**        | `$color-background-beige` (`#F9F6F2`) ✅                                                                     |
| **Content max-width** | 1120px (Desktop) ✅                                                                                          |
| **Section padding**   | `$space-xxl` (48px) vertical ✅                                                                              |
| **Border / Shadow**   | None — borderless, flat ✅                                                                                   |
| **Layout (Desktop)**  | Flex, space-between — `[Link columns]` · `[Logo + Social]` ✅                                                |
| **Layout (Mobile)**   | Stacked — each link column collapses to an accordion (`State = Default` closed · `State = Open` expanded) ✅ |


**Link columns:**


| Property                   | Value                                                       |
| -------------------------- | ----------------------------------------------------------- |
| **Column count (Desktop)** | 3 columns ✅                                                 |
| **Column gap**             | `$space-xxl` (48px) between columns ✅                       |
| **Intra-column gap**       | `$space-m` (16px) between links ✅                           |
| **Column width**           | 192px (narrow) · 256px (wide, for long-label columns) ✅     |
| **Heading**                | `$label-l-strong` (16px SemiBold) · `$color-black` ✅        |
| **Link**                   | `$label-m` (14px Regular) · `$color-grey-800` (`#4F4F4F`) ✅ |
| **Link hover**             | Underline · color shifts to `$color-orange-400` 〜           |


**Logo + Social cluster:**


| Property             | Value                                                                  |
| -------------------- | ---------------------------------------------------------------------- |
| **Cluster gap**      | `$space-m` (16px) vertical ✅                                           |
| **Logo size**        | 192 × 60 (tagline + wordmark) ✅                                        |
| **Social icon gap**  | `$space-m` (16px) ✅                                                    |
| **Social icon size** | 20px (`$size-125`), with 4px padding inside a `$radius-m` hit target ✅ |
| **Social set**       | Facebook · LinkedIn · Instagram · YouTube ✅                            |


**Copyright bar:**


| Property       | Value                                                           |
| -------------- | --------------------------------------------------------------- |
| **Height**     | 40px content + section padding ✅                                |
| **Typography** | `$label-s` (12px Regular), center-aligned ✅                     |
| **Color**      | `#5B2900` — brand brown accent (use `$color-brown-900` token) ✅ |
| **Content**    | `© {year} DMM.com LLC. All Rights Reserved.` ✅                  |


**Variants (axes):** ✅


| Axis   | Options          |
| ------ | ---------------- |
| Brand  | Engoo · DMM      |
| Device | Desktop · Mobile |


> **Token note:** The copyright color `#5B2900` is the darkest brown in the system; surface it as `$color-brown-900` alongside the existing `$color-brown-600` / `$color-brown-800`. Figtree Medium (500) is used for Header tabs; extend the type variants with `$label-l-medium` (16px, 500, line-height 125%, tracking 5%) to keep the tab style named.

---

## Implementation — Shared CSS & Partials

This repo is a static-HTML prototype. To avoid re-implementing the Header, Buttons, and tokens on every new page, the design system is split into three shared files plus a canonical header markup partial.

### File map


| Path                           | Role                                                                                                                                    |
| ------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------- |
| `assets/css/tokens.css`        | All `:root` design tokens (colors, spacing, radii, layout, motion) + global resets + `body` defaults + `.sr-only`. Must load **first**. |
| `assets/css/components.css`    | Reusable components — Header (`.nav`*) and Buttons (`.btn`, `.btn--primary`, `.btn--secondary`). Depends on `tokens.css`.               |
| `partials/header.html`         | Canonical Header markup. Copy-paste into any page.                                                                                      |
| `<page>.html` inline `<style>` | **Page-specific CSS only** — layout, forms, section patterns unique to that page.                                                       |


> **Source of truth order:** `DESIGN.md` (spec) → `assets/css/` (implementation) → pages (composition). When a component is updated, update `components.css` first; pages don't need to change.

### Boilerplate for a new page

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Page title — engoo</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Figtree:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <!-- Oriole DS — shared tokens + components -->
  <link rel="stylesheet" href="assets/css/tokens.css" />
  <link rel="stylesheet" href="assets/css/components.css" />
  <style>
    /* Page-specific CSS only. */
  </style>
</head>
<body>
  <!-- Paste Header from partials/header.html here -->
  <main class="page">
    <!-- Page content -->
  </main>
</body>
</html>
```

### Header usage

Copy the `<nav class="nav">…</nav>` block from `partials/header.html`. To mark the active primary tab, add `is-active` to the corresponding `<a class="nav-tab">`:

```html
<a class="nav-tab is-active" href="#">Dashboard</a>
```

Pages that don't map to any primary tab (e.g. Profile, Settings) leave every tab inactive. Unused action icons (language globe, notifications, account) can be deleted per-page.

### Button usage

```html
<button class="btn btn--primary">Save</button>
<button class="btn btn--secondary">Cancel</button>
```

The older class names `.btn-primary` / `.btn-secondary` are preserved as aliases for backward compatibility — both render identically.

### When to promote a pattern to `components.css`

Promote a class out of page-specific CSS into `components.css` when **all** of these hold:

1. The same markup + styling appears in 2+ pages (or is specified in `DESIGN.md` → Core Components).
2. The API is stable (props/states won't churn per page).
3. It doesn't depend on page-specific layout or data.

Good candidates for future promotion: `.section-card`, `.field` / `.field-input` / `.field-select`, `.checkbox-item`, `.page-lang`. Leave them page-local until the second page needs them.

---

## CSS Custom Properties Reference

```css
:root {
  /* === COLORS: GREY === */
  --color-grey-50: #F9F9F9;
  --color-grey-75: #F2F2F2;
  --color-grey-100: #DFDFDF;
  --color-grey-200: #C4C4C4;
  --color-grey-300: #A7A7A7;
  --color-grey-400: #8C8C8C;
  --color-grey-500: #7C7C7C;
  --color-grey-600: #6D6D6D;
  --color-grey-700: #5E5E5E;
  --color-grey-800: #4F4F4F;
  --color-grey-900: #404040;

  /* === COLORS: ORANGE === */
  --color-orange-50:  #FFF7F0;
  --color-orange-75:  #FFEFE1;
  --color-orange-100: #FFD6B3;
  --color-orange-200: #FDB479;
  --color-orange-300: #F99143;
  --color-orange-400: #F36D00;  /* ★ Primary */
  --color-orange-500: #D75B00;
  --color-orange-600: #BB4B00;  /* ★ Secondary */
  --color-orange-700: #A04001;
  --color-orange-800: #873601;
  --color-orange-900: #6E2C00;

  /* === COLORS: RED === */
  --color-red-50:  #FFF4F5;
  --color-red-75:  #FEE9EA;
  --color-red-100: #FFCED1;
  --color-red-200: #FFA8AC;
  --color-red-300: #FF7B83;
  --color-red-400: #FF3652;     /* ★ Primary */
  --color-red-500: #E72E4E;
  --color-red-600: #CD2649;     /* ★ Secondary */
  --color-red-700: #B32241;
  --color-red-800: #971D37;
  --color-red-900: #7C192E;

  /* === COLORS: YELLOW === */
  --color-yellow-50:  #FFFDED;
  --color-yellow-75:  #FFFADA;
  --color-yellow-100: #FFF198;
  --color-yellow-200: #FFE539;  /* ★ Primary */
  --color-yellow-300: #E0C730;
  --color-yellow-400: #C1A927;
  --color-yellow-500: #A38D1F;
  --color-yellow-600: #857117;  /* ★ Secondary */
  --color-yellow-700: #716014;
  --color-yellow-800: #5D4F11;
  --color-yellow-900: #4A3F0E;

  /* === COLORS: BLUE === */
  --color-blue-50:  #F1FAFF;
  --color-blue-75:  #E2F4FF;
  --color-blue-100: #BEE3FC;
  --color-blue-200: #93CDFA;
  --color-blue-300: #5EB4F9;
  --color-blue-400: #029AF7;    /* ★ Primary */
  --color-blue-500: #0087D1;
  --color-blue-600: #0074AE;    /* ★ Secondary */
  --color-blue-700: #006495;
  --color-blue-800: #00537D;
  --color-blue-900: #004466;

  /* === COLORS: GREEN === */
  --color-green-50:  #F7FBEE;
  --color-green-75:  #EEF7DC;
  --color-green-100: #DAEEB2;
  --color-green-200: #C3E481;
  --color-green-300: #A9D948;   /* ★ Primary */
  --color-green-400: #8BB93C;
  --color-green-500: #6D992F;
  --color-green-600: #527B23;   /* ★ Secondary */
  --color-green-700: #46691E;
  --color-green-800: #3B571A;
  --color-green-900: #2F4615;

  /* === COLORS: PURPLE === */
  --color-purple-50:  #F9F6FD;
  --color-purple-75:  #F2ECFB;
  --color-purple-100: #E7D7FC;
  --color-purple-200: #DCC0FC;
  --color-purple-300: #CFA3FB;
  --color-purple-400: #C386F8;
  --color-purple-500: #B866F4;
  --color-purple-600: #AD3EED;  /* ★ Primary */
  --color-purple-700: #9333C9;
  --color-purple-800: #7929A7;
  --color-purple-900: #5F1F84;

  /* === COLORS: BROWN === */
  --color-brown-50:  #F9F3EE;
  --color-brown-75:  #F3E6DD;
  --color-brown-100: #EBD2C0;
  --color-brown-200: #E1B99D;
  --color-brown-300: #D49D77;
  --color-brown-400: #C5804F;
  --color-brown-500: #B6672E;
  --color-brown-600: #A85009;   /* ★ Primary */
  --color-brown-700: #8D4204;
  --color-brown-800: #723401;   /* ★ Secondary */
  --color-brown-900: #5B2900;   /* ★ Footer copyright */

  /* === COLORS: NEUTRAL === */
  --color-black: #000000;
  --color-white: #FFFFFF;
  --color-background-beige: #F9F6F2;
  --color-background-orange: #FFECDC;

  /* === SPACING === */
  --space-xxxs: 0.125rem;  /* 2px */
  --space-xxs:  0.25rem;   /* 4px */
  --space-xs:   0.5rem;    /* 8px */
  --space-s:    0.75rem;   /* 12px */
  --space-m:    1rem;      /* 16px */
  --space-l:    1.5rem;    /* 24px */
  --space-xl:   2rem;      /* 32px */
  --space-xxl:  3rem;      /* 48px */

  /* === SIZING === */
  --size-5:    0.05rem;  /* 1px */
  --size-50:   0.5rem;   /* 8px */
  --size-100:  1rem;     /* 16px */
  --size-150:  1.5rem;   /* 24px */
  --size-200:  2rem;     /* 32px */
  --size-250:  2.5rem;   /* 40px */
  --size-300:  3rem;     /* 48px */
  --size-400:  4rem;     /* 64px */
  --size-600:  6rem;     /* 96px */
  --size-800:  8rem;     /* 128px */
  --size-1000: 10rem;    /* 160px */
  --size-1600: 16rem;    /* 256px */
  --size-2000: 20rem;    /* 320px */
  --size-3200: 32rem;    /* 512px */
  --size-4000: 40rem;    /* 640px */
  --size-6000: 60rem;    /* 960px */
  --size-8000: 80rem;    /* 1280px */

  /* === TYPOGRAPHY === */
  --font-family-latin: 'Figtree', sans-serif;
  --font-family-jp: 'Noto Sans JP', 'Noto Sans', sans-serif;

  --font-size-25:  0.625rem;   /* 10px */
  --font-size-50:  0.75rem;    /* 12px */
  --font-size-75:  0.875rem;   /* 14px */
  --font-size-100: 1rem;       /* 16px */
  --font-size-200: 1.125rem;   /* 18px */
  --font-size-300: 1.25rem;    /* 20px */
  --font-size-400: 1.375rem;   /* 22px */
  --font-size-500: 1.5rem;     /* 24px */
  --font-size-600: 1.75rem;    /* 28px */
  --font-size-700: 2rem;       /* 32px */

  --font-weight-light:     300;
  --font-weight-regular:   400;
  --font-weight-medium:    500;
  --font-weight-semibold:  600;
  --font-weight-bold:      700;
  --font-weight-extrabold: 800;
  --font-weight-black:     900;

  --line-height-tight:   1.0;
  --line-height-normal:  1.4;
  --line-height-relaxed: 1.6;

  /* === SHAPE === */
  --radius-s:    4px;
  --radius-m:    8px;
  --radius-l:    12px;
  --radius-xl:   16px;
  --radius-xxl:  24px;
  --radius-full: 9999px;
  --border-color: var(--color-grey-100);
  --border-width: 1px;

  /* === LAYOUT === */
  --layout-max-content:       1280px;
  --layout-page-pad-x:          80px;
  --layout-page-pad-top:        24px;
  --layout-page-pad-bottom:     48px;
  --layout-sidebar:            320px;
  --layout-columns-gap:         24px;
  --bp-mobile:                 768px;
}

/* Mobile overrides — breakpoint is an implementation choice */
@media (max-width: 768px) {
  :root {
    --layout-page-pad-x:         16px;
    --layout-page-pad-bottom:    24px;
  }
}

:root {
  /* === ELEVATION === */
  --shadow-s:   0px 1px 8px 0px rgba(0,0,0,0.10);
  --shadow-m:   0px 2px 10px 0px rgba(0,0,0,0.10);
  --shadow-l:   0px 6px 18px 0px rgba(0,0,0,0.10);
  --shadow-xl:  0px 8px 24px 0px rgba(0,0,0,0.10);
  --shadow-xxl: 0px 16px 54px -12px rgba(0,0,0,0.15);

  /* === MOTION === */
  --duration-fast:    100ms;
  --duration-default: 200ms;
  --duration-slow:    300ms;
  --easing-standard: cubic-bezier(0.4, 0, 0.2, 1);
  --easing-enter:    cubic-bezier(0, 0, 0.2, 1);
  --easing-exit:     cubic-bezier(0.4, 0, 1, 1);
}
```

---

*Design DNA v1.6 — 2026-04-18. Added `### Layout` section under Dimension 1 — tokenizes content container max-width (`1280px` desktop, full-bleed mobile), page padding (`80/24/48` desktop; `16/24/24` mobile), and two-column layout (sidebar `320px`, gap `24px`). Breakpoint reference at `768px`; viewport switching, sticky offset, and sidebar collapse pattern left as implementation decisions. Values calibrated from DMM Dashboard (file `phpa3dCEJYbgznygkdmnBV`, node `3404:20210`) for desktop and Booking/Scheduling (file `H8b3XwjM2hSF5uLbR55Daa`, node `3004:32156`) for mobile. Section-to-section vertical rhythm intentionally NOT tokenized — uses regular `$space-`* per-page; cadence guidance added to Composition Strategy. v1.5 — All seven chromatic families (orange · red · yellow · blue · green · purple · brown) reconciled against **Figma Foundations Oriole** (file `y6XkywzKQxgWrdFFmLuZgx`, frame `843:7`). Every step — including the newly-surfaced `75` step — now uses the official published hex value, so `$color-*-`* tokens match the Figma variable library 1:1. Anchor steps (`★`) mark the values used as brand / semantic primaries in existing Components-Oriole instances. Previous v1.4 scales contained harmonically-computed (non-official) values; those have been replaced. v1.4 — All seven chromatic families expanded to a 50 – 900 scale (10 steps each), matching the Grey scale coverage. v1.3 — Button radius locked to `$radius-full` (pill). Card border + shadow removed — flat surface via white-on-beige fill contrast. New global "Border minimalism" principle; borders reserved for outline buttons, hairline dividers, empty states, and focus indicators only. Input default border removed. Letter-spacing 5% confirmed universal. Added Header and Footer component specs (Figma Components-Oriole `9CQkGfXea41FH3Yp6JHnuy`, nodes `36:4231` and `29:526`) with brand × device variants. Introduced `$color-brown-900` (`#5B2900`) for Footer copyright. v1.2 — calibrated against 5 DMM/engoo redesign screens; `$color-background-beige` corrected `#F1F0F2` → `#F9F6F2`. Usage cells marked `(default — unobserved in sample)` are inferred defaults and should be validated before relying on them.*