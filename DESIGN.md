# Recipe Cost design system

The rules every screen in [`frontend/`](frontend/) follows: color tokens, type, spacing, and the class recipes built from them. Token values live in the `@theme` block of [`frontend/src/index.css`](frontend/src/index.css); this file says how to use them. When you change one, change the other in the same commit.

**Reference screens.** Every value here comes from three parts of the app:

- the landing page: [Home](frontend/src/pages/Home.tsx), [Hero](frontend/src/components/Hero.tsx), [LandingReceiptStory](frontend/src/components/LandingReceiptStory.tsx), [LandingBenefitsReceipt](frontend/src/components/LandingBenefitsReceipt.tsx)
- the dashboard: [OverviewPage](frontend/src/pages/OverviewPage.tsx), [OverviewPanels](frontend/src/pages/OverviewPanels.tsx)
- the ingredient screens: [features/ingredients](frontend/src/features/ingredients/)

Where those screens disagreed, this file picks one value. Recipes, Stores, Account, Log in and Register don't match yet; [section 9](#9-off-system-today) lists what to change.

Measured against frontend `e14e1e5` with Tailwind CSS 4.3.3.

## Rules at a glance

1. Color comes from theme utilities (`bg-surface`, `text-muted`, …). The only Tailwind palette colors allowed are the amber and red status colors in [2.2](#22-status-colors), `bg-white` for form controls, and `text-white` on filled buttons.
2. No hex or `rgb()` values in TSX. A new color goes into `@theme` first.
3. Headings are Fraunces (`font-serif`) at `font-medium` with negative tracking. UI text is DM Sans. Money, quantities and counts are `font-mono tabular-nums`.
4. `text-sm` is the default UI size. No text is smaller than `text-[11px]`.
5. Spacing uses the steps in [4.1](#41-scale): page sections `space-y-6`, cards `p-5 sm:p-6`, fields `space-y-4`, label to control `mb-1.5`.
6. Cards on a page use `receipt-offset-shadow`, not `shadow-*`; the form card inside a drawer is the one exception. The scalloped `receipt-paper` edge is for summaries and totals; editing screens use the plain card.
7. Interactive elements get `focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-primary`. Text inputs get the input focus ring in [section 6](#6-states).
8. `border-border` is decorative. Form controls use `border-input-border`.
9. Give every heading explicit margins (`mt-0 mb-…`): `index.css` adds default margins to `h1` and `h2`.
10. Animate only inside `prefers-reduced-motion: no-preference`.

## 1. How styling works

- Tailwind v4 runs through `@tailwindcss/vite`; there is no `tailwind.config.js`. Each `--color-*` and `--font-*` variable in `@theme` becomes utilities: `--color-surface` gives `bg-surface`, `text-surface`, `border-surface` and so on.
- **The root font size changes at 1024px.** `:root` is 18px above 1024px and 16px at or below it. Tailwind sizes are in rem, so text, spacing and radii are 12.5% larger on desktop. The tables below give both sizes. Breakpoints don't move: media queries use 16px rems, so `sm` is always 640px.
- **Unknown tokens fail silently.** A class that names a token missing from `@theme`, such as `bg-canvas`, produces no CSS and no error.
- **Don't use the old `:root` variables** (`--text`, `--text-h`, `--bg`, `--border`, `--code-bg`, `--accent`, `--accent-bg`, `--accent-border`, `--social-bg`, `--shadow`, `--sans`, `--heading`, `--mono`). They come from the Vite starter and their names mislead: `--text` is the muted grey, and `--accent` is the primary red while the `accent` utility is gold. In CSS, write `var(--color-primary)`, `var(--font-mono)` and so on.
- **Custom classes in `index.css` sit outside any layer**, so they beat utilities on the same element. A `shadow-*` utility next to `receipt-offset-shadow` does nothing.
- **`h1` and `h2` have base styles** in `@layer base`: Fraunces, weight 500, `text-text`. `h1` is 56px with `margin: 32px 0` (36px and `20px 0` at 1024px and below). `h2` is 24px with `margin: 0 0 8px` (20px at 1024px and below). Utilities override them, so set the size and margins on every heading.

## 2. Color

### 2.1 Theme tokens

| Token | Utilities | Value | Use for |
| --- | --- | --- | --- |
| `background` | `bg-background` | `#f1eadd` | Page canvas and drawer body. Hover fill on surfaces. Neutral chip fill. |
| `surface` | `bg-surface` | `#fffdf9` | Cards, receipts, header, footer, menus, drawer header. |
| `ink` | `text-ink`, `bg-ink` | `#1f1a17` | List-row titles, headline figures, quiet links, the pressed filter chip, completed step markers, the `bg-ink/35` scrim. |
| `text` | `text-text` | `#292620` | Default text and headings. |
| `muted` | `text-muted` | `#797267` | Labels, meta lines, captions, hints, placeholders. See the [open contrast issue](#24-contrast). |
| `border` | `border-border`, `divide-border`, `bg-border` | `#e8dfd3` | Card outlines, dividers, dashed placeholders, progress track. Decorative only. |
| `input-border` | `border-input-border` | `#857d70` | Outlines of inputs, selects, textareas and search fields. Hover border of filter chips. |
| `primary` | `bg-primary`, `text-primary`, `border-primary`, `outline-primary`, `ring-primary` | `#c44735` | Primary buttons, accent links, kickers, focus outlines, stamps, the current step, a price that went up. |
| `primary-hover` | `hover:bg-primary-hover`, `text-primary-hover` | `#a8382a` | Hover on primary. Primary-colored text on `background` or a tint. |
| `butter` | `bg-butter`, `bg-butter/10` to `bg-butter/35` | `#e6ce69` | Highlight fills: hovered and expanded rows, the current step, nav counts, progress fill, the new-price flash. Never text. |
| `olive` | `text-olive`, `bg-olive`, `bg-olive/10` | `#626d49` | Positive: confirmed, home store, best price, Kroger linked, a price that went down. |
| `accent` | — | `#d7a928` | Not used anywhere, and fails as text (2.15:1). Use `butter` for highlights. |

Also allowed: `bg-white` (`#ffffff`) as the fill of form controls, and `text-white` on `bg-primary`, `bg-red-700` and `bg-ink`.

These colors are hard-coded in `index.css` rather than being tokens. Use the classes instead of copying the values:

| Value | Used by |
| --- | --- |
| `#bdb1a2` | `receipt-leader` (dotted leader line) |
| `rgba(31, 26, 23, 0.12)`, ink at 12% | `receipt-offset-shadow` |
| `#f4ecdf` with a primary glow at 8% | `hero-panel` |
| `rgba(230, 206, 105, 0.5)`, butter at 50% | `price-row-flash` |
| `#f1e9de` | `code` background |

### 2.2 Status colors

| Tone | Means | Text | Fill | Other |
| --- | --- | --- | --- | --- |
| Good | confirmed, linked, home store, cheaper | `text-olive` | `bg-olive/10` | Dot: `bg-olive` |
| Attention | no price, needs density, not linked | `text-amber-950` on `bg-amber-100`; `text-amber-800` on `surface` | `bg-amber-100` | Dot: `bg-amber-500`, always beside a text label |
| Danger | errors, destructive actions | `text-red-700` | `bg-red-50` | Alert border `border-red-200`; invalid control `border-red-600`; confirm button `bg-red-700 hover:bg-red-800` |
| Neutral | optional, loading, unavailable | `text-muted` | `bg-background` | — |

Amber and red come from the Tailwind v4 palette, which defines colors in OKLCH. The sRGB column is what a standard display shows.

| Color | OKLCH | sRGB |
| --- | --- | --- |
| `red-50` | `oklch(97.1% 0.013 17.38)` | `#fef2f2` |
| `red-200` | `oklch(88.5% 0.062 18.334)` | `#ffc9c9` |
| `red-600` | `oklch(57.7% 0.245 27.325)` | `#e7000b` |
| `red-700` | `oklch(50.5% 0.213 27.518)` | `#c10007` |
| `red-800` | `oklch(44.4% 0.177 26.899)` | `#9f0712` |
| `amber-100` | `oklch(96.2% 0.059 95.617)` | `#fef3c6` |
| `amber-500` | `oklch(76.9% 0.188 70.08)` | `#fe9a00` |
| `amber-800` | `oklch(47.3% 0.137 46.201)` | `#973c00` |
| `amber-950` | `oklch(27.9% 0.077 45.635)` | `#461901` |

### 2.3 Tints

Use only these opacity steps:

| Tint | Use for |
| --- | --- |
| `bg-butter/10` | Clickable row on hover or focus-within |
| `bg-butter/15` | Option on hover, such as a USDA search result |
| `bg-butter/20` | Expanded row; stamp callout fill |
| `bg-butter/30` | Current step of a checklist |
| `bg-butter/35` | Nav count badge |
| `bg-olive/10` | Good status chip |
| `bg-primary/5` | Active nav item; tap marker on the hero receipt |
| `border-primary/40` | Tap marker on the hero receipt |
| `border-primary/50` | Stamp callout's dashed border |
| `ring-primary/25` | Input focus ring |
| `border-muted/50` | Upcoming step marker |
| `text-surface/70` | Secondary text on `bg-ink` |
| `bg-ink/35` | Drawer and dialog scrim |
| `from-background/95 via-background/85 to-background/50` | Fade over the landing hero photo |

### 2.4 Contrast

Measured WCAG 2 contrast. AA needs 4.5:1 for text, and 3:1 for large text and control outlines.

| Pair | Ratio | Result |
| --- | --- | --- |
| `text` on `background` / `surface` | 12.61 / 14.85 | AAA |
| `ink` on `surface` | 16.97 | AAA |
| `muted` on `surface` / white | 4.68 / 4.76 | AA |
| `muted` on `background` | 3.98 | **Fails AA** (open issue below) |
| `muted` on `butter/20` / `butter/30` over `surface` | 4.30 / 4.12 | **Fails AA** |
| `primary` on `surface` | 4.81 | AA |
| `primary` on `background` / `bg-primary/5` | 4.08 / 4.49 | **Fails AA**: use `primary-hover` (5.38 / 5.92) |
| white on `primary` / `primary-hover` | 4.88 / 6.43 | AA |
| `olive` on `surface` / `background` / `olive/10` | 5.44 / 4.62 / 4.77 | AA |
| `red-700` on `surface` / `background` / `red-50` | 6.32 / 5.37 / 5.88 | AA |
| white on `red-700` | 6.42 | AA |
| `amber-950` on `amber-100` | 13.47 | AAA |
| `amber-800` on `surface` | 7.02 | AAA |
| `input-border` on white / `surface` / `background` | 4.07 / 4.00 / 3.40 | Passes 3:1 for controls |
| `border` on `surface` / `background` | 1.30 / 1.10 | Decorative only |
| `butter` / `accent` on `surface` | 1.54 / 2.15 | Never use as text |

- Small `text-primary` (links, inline actions) belongs on `surface` or white. On `background` or a tint, use `text-primary-hover`.
- `border-border` never marks the edge of a control on its own.
- **Open issue: `text-muted` fails AA on `background` and on butter tints.** The reference screens put muted meta lines, hints and neutral chips straight on the page canvas. Proposed fix: set `--color-muted` to `#70695e`, which lowers OKLCH lightness from 0.555 to 0.525, a barely visible change. It measures 4.53 on `background`, 5.34 on `surface`, 4.70 on `butter/30` and 4.63 on the hero panel. Update this table when the change lands.

## 3. Typography

### 3.1 Families

| Family | Utility | Weights loaded | Use for |
| --- | --- | --- | --- |
| DM Sans | `font-sans` (the default) | 400, 500, 600, 700 | All UI text: body, labels, buttons, nav, captions |
| Fraunces | `font-serif` | 400, 500, 600, optical size 9–144 | Headings, list-row titles, drawer titles |
| DM Mono | `font-mono` | 400, 500 | Money, quantities, counts, meta lines, kickers, receipt labels |

The stacks are `'DM Sans', system-ui, 'Segoe UI', sans-serif`, `'Fraunces', Georgia, serif` and `'DM Mono', ui-monospace, Consolas, monospace`. The fonts load from Google Fonts in [`frontend/index.html`](frontend/index.html); a new weight has to be added to that URL first.

`:root` sets `font-synthesis: none`, so the browser never fakes a weight or a slant:

- `font-mono` with `font-semibold` or `font-bold` renders at 500. Use `font-medium` for emphasis in mono.
- `font-serif` stops at 600. Don't pair it with `font-bold`.
- No italic faces are loaded, so `italic` and Markdown `*emphasis*` render upright. Don't rely on italics to carry meaning.

### 3.2 Roles

| Role | Classes |
| --- | --- |
| Display: landing hero `h1` | `font-serif text-5xl font-medium leading-[0.98] tracking-[-0.02em] text-text sm:text-6xl lg:text-7xl` |
| Landing section title: `h2` | `font-serif text-3xl font-medium leading-tight tracking-[-0.02em] text-text sm:text-4xl` |
| Dashboard greeting: `h1` | `font-serif text-4xl font-medium tracking-[-0.04em] text-text lining-nums sm:text-5xl` |
| Page title: `h1` | `font-serif text-4xl font-medium tracking-[-0.03em] text-text` |
| Section title: page sections, drawer titles | `font-serif text-2xl font-medium tracking-[-0.02em] text-text` |
| Panel title: cards, sidebars | `font-serif text-xl font-medium tracking-[-0.02em] text-text` |
| Row title: a list item's name | `font-serif text-lg font-medium leading-tight text-ink` |
| Subheading: a group inside a form or card | `text-base font-semibold text-text` |
| Lead: landing intro paragraph | `text-sm leading-7 text-muted sm:text-base` |
| Body | `text-sm text-text` |
| Secondary: descriptions, hints | `text-sm text-muted` |
| Label: form field | `text-sm font-medium text-muted` |
| Caption: under a row title | `text-xs text-muted` |
| Meta line: under a page title | `font-mono text-xs text-muted sm:text-sm` |
| Kicker: above a landing section title | `font-mono text-xs font-medium uppercase tracking-[0.16em] text-primary` |
| Micro label: "best price", receipt column heads | `text-[11px] uppercase tracking-[0.1em] text-muted`, adding `font-mono` inside receipts |

- `text-5xl` and larger appear only on the landing page and in the dashboard greeting.
- Uppercase is only for kickers and micro labels. Everything else, buttons included, is sentence case.
- Use only the tracking values in the table. Body text has no tracking class; it inherits `letter-spacing: 0.18px` from `:root`.
- Paragraphs longer than two lines use `leading-relaxed` and at most `max-w-2xl` in the app, or `leading-7` with `max-w-lg` or `max-w-[52ch]` on the landing page. Titles that can wrap use `leading-tight`.

### 3.3 Sizes

| Utility | rem | px at 16px root | px at 18px root | Line height |
| --- | --- | --- | --- | --- |
| `text-[11px]` | — | 11 | 11 | inherited |
| `text-xs` | 0.75 | 12 | 13.5 | 1.333 |
| `text-sm` | 0.875 | 14 | 15.75 | 1.429 |
| `text-base` | 1 | 16 | 18 | 1.5 |
| `text-lg` | 1.125 | 18 | 20.25 | 1.556 |
| `text-xl` | 1.25 | 20 | 22.5 | 1.4 |
| `text-2xl` | 1.5 | 24 | 27 | 1.333 |
| `text-3xl` | 1.875 | 30 | 33.75 | 1.2 |
| `text-4xl` | 2.25 | 36 | 40.5 | 1.111 |
| `text-5xl` | 3 | 48 | 54 | 1 |
| `text-6xl` | 3.75 | 60 | 67.5 | 1 |
| `text-7xl` | 4.5 | 72 | 81 | 1 |

The other leading values in use are `leading-tight` (1.25), `leading-relaxed` (1.625), `leading-7` (1.75rem) and `leading-[0.98]` (display only).

### 3.4 Numbers

- Any number a user reads or compares is `font-mono tabular-nums`: money, unit prices, quantities, counts, and dates in meta lines.
- An inline value in a receipt row is `font-mono tabular-nums text-text`. The value on the right of a list row is `font-mono text-base font-medium tabular-nums text-ink`. A summary figure is `font-mono text-xl font-medium tabular-nums text-ink`.
- Format money with `formatCurrency` ([formatters.ts](frontend/src/features/ingredients/utils/formatters.ts)) and unit prices with `formatUnitPrice` ([unitPricing.ts](frontend/src/features/products/utils/unitPricing.ts)). Don't build `$` strings by hand.
- Animated numbers use [`CountUp`](frontend/src/components/CountUp.tsx). Serif headings that can contain digits add `lining-nums`.
- A missing value is `—`. Loading is `…`, the single character, not three periods. Meta lines separate items with ` · `.

## 4. Spacing and layout

### 4.1 Scale

One step is `--spacing: 0.25rem`, so `p-4` is 4 × 0.25rem = 1rem.

| Step | rem | px at 16px root | px at 18px root | Use for |
| --- | --- | --- | --- | --- |
| `0.5` | 0.125 | 2 | 2.25 | Caption under a row title (`mt-0.5`) |
| `1` | 0.25 | 4 | 4.5 | Title to meta line (`mb-1`), hint or error under a control (`mt-1`), receipt rows (`space-y-1`) |
| `1.5` | 0.375 | 6 | 6.75 | Label to control (`mb-1.5`), large chip (`py-1.5`) |
| `2` | 0.5 | 8 | 9 | Inline gaps (`gap-2`), meta line to description (`mt-2`), receipt-row padding (`py-2`) |
| `2.5` | 0.625 | 10 | 11.25 | Control padding (`py-2.5`), small chip (`px-2.5`) |
| `3` | 0.75 | 12 | 13.5 | Control padding (`px-3`), panel title to content (`mb-3`), field grids and button rows (`gap-3`), list stacks (`space-y-3`) |
| `4` | 1 | 16 | 18 | Field stack (`space-y-4`), row padding (`px-4 py-4`), a divided section (`mt-4 border-t pt-4`), header gap (`gap-4`) |
| `5` | 1.25 | 20 | 22.5 | Card padding on phones (`p-5`), row padding from `sm` (`sm:px-5`) |
| `6` | 1.5 | 24 | 27 | Card padding from `sm` (`sm:p-6`), form card (`p-6`), page rhythm (`space-y-6`, `py-6`), column gap (`gap-6`) |
| `8` | 2 | 32 | 36 | Primary panel from `sm` (`sm:p-8`), column gap from 900px (`gap-8`), empty states (`py-8`) |

- The landing page may also use 7, 10, 12, 14, 16, 20 and 24 for hero and section rhythm. Its sections sit `space-y-20` apart.
- Exceptions with a fixed purpose: `px-3.5` (filter chip), `pl-8` (input after a `$` sign), `pl-9` (input after a search icon), `p-5 sm:p-7` (inside `Drawer`), and `top-24` and `scroll-mt-24` (clearing the sticky site header).
- Any other value is off the scale. Use the nearest step.

### 4.2 Layout

- **Container** ([Container.tsx](frontend/src/components/Container.tsx)): `mx-auto w-full max-w-7xl px-4 sm:px-6 lg:px-8`. `App.tsx` wraps every route in it; the landing page (`/`) turns off its width and padding to go full-bleed. `max-w-7xl` is 80rem, so 1440px on desktop.
- **Page:** `<main className="w-full min-w-0 space-y-6 py-6">`. Detail pages add `detail-enter`.
- **Two columns** (dashboard, ingredient detail): `grid items-start gap-6 min-[900px]:grid-cols-[7fr_5fr] min-[900px]:gap-8`. Both children get `min-w-0`; a sticky sidebar adds `min-[900px]:sticky min-[900px]:top-24`.
- **Drawer** ([Drawer.tsx](frontend/src/components/Drawer.tsx)): slides in from the right, up to `max-w-[40rem]` (640px, or 720px on desktop), with its body on `bg-background`. Create and edit forms open here.
- **Breakpoints:** `sm` (640px) for most responsive changes, `md` (768px) for toolbars, `lg` (1024px) for the desktop nav, where the root font size also switches, and `min-[900px]` for the two-column split.
- Flex and grid children that hold text get `min-w-0`, so `truncate` works.

## 5. Shape and depth

### 5.1 Radius

| Utility | Size | Use for |
| --- | --- | --- |
| `rounded-xl` | 0.75rem (12 / 13.5px) | Cards, list containers, form cards, `Button` |
| `rounded-lg` | 0.5rem (8 / 9px) | Controls, inner panels, alerts, the popover menu, checklist rows |
| `rounded-md` | 0.375rem (6 / 6.75px) | Menu items, stamp callout |
| `rounded` (same as `rounded-sm`) | 0.25rem (4 / 4.5px) | Focus shape around inline links and receipt-row links |
| `rounded-full` | pill | Chips, search field, icon buttons, step markers, progress bar |
| none | — | `receipt-paper` cards: square corners with a scalloped bottom edge |

### 5.2 Borders

- Outlines are `border border-border`. Row dividers are `border-t border-border` with `first:border-t-0`, or `divide-y divide-border` on the list.
- Dashed `border-dashed border-border` marks empty states and the section breaks inside a receipt.
- Dotted leaders between a label and its value are `receipt-leader`.
- Controls use `border-input-border`; an invalid control uses `border-red-600`.

### 5.3 Elevation

| Treatment | Use for |
| --- | --- |
| `receipt-offset-shadow` (`4px 4px 0` ink at 12%) | Every card and receipt on app screens |
| `shadow-sm` | The form card inside a drawer |
| `shadow-lg` | Popover menus (`RowActionsMenu`) |
| `shadow-xl` | Confirm dialogs (`DeleteButton`) |
| `shadow-2xl` | The drawer panel |
| `shadow-md shadow-primary/20` | The primary `Button` (built in) |
| `shadow-md`, `shadow-lg`, `shadow-xl` | Floating receipts on the landing page only |

### 5.4 Layers

| Layer | Use for |
| --- | --- |
| `z-10` | Sticky bars inside a panel or drawer |
| `z-20` | Popover menus |
| `z-50` | Site header |
| `z-[70]` | Drawer |
| Top layer | Native `<dialog>` (`DeleteButton`); needs no z-index |

## 6. States

| State | Classes |
| --- | --- |
| Focus on links, buttons, rows, chips and `<summary>` | `focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-primary` |
| Focus on inputs, selects and textareas | `transition-colors focus:border-primary focus:outline-none focus:ring-2 focus:ring-primary/25` |
| Focus on a control made of several inputs | Wrapper `focus-within:border-primary focus-within:ring-2 focus-within:ring-primary/25`; inner inputs `border-0 bg-transparent focus:outline-none focus:ring-0` |
| Hover on an item inside a surface (menu item, receipt row, icon button) | `hover:bg-background` |
| Hover on a clickable list row | `hover:bg-butter/10 focus-within:bg-butter/10` |
| Expanded or selected row | `bg-butter/20` |
| Current checklist step | `bg-butter/30 text-text` |
| Pressed toggle (`aria-pressed`), such as a filter chip | `border-ink bg-ink text-surface` |
| Hover on a quiet link / an accent link | `hover:decoration-ink` / `hover:text-primary-hover` |
| Hover nudge on a receipt-row link | `transition-transform motion-safe:hover:translate-x-1` |
| Disabled | `Button` handles it (`opacity-75`, `cursor-not-allowed`); other controls use `disabled:cursor-not-allowed disabled:opacity-50` |

## 7. Recipes

Use the shared components before writing classes: [`Button`](frontend/src/components/Button.tsx), [`Container`](frontend/src/components/Container.tsx), [`Drawer`](frontend/src/components/Drawer.tsx), [`DeleteButton`](frontend/src/components/DeleteButton.tsx), [`RowActionsMenu`](frontend/src/components/RowActionsMenu.tsx) with `rowActionsMenuItemClassName`, [`CountUp`](frontend/src/components/CountUp.tsx) and [`ExpandableRowToggleButton`](frontend/src/components/ExpandableRowToggleButton.tsx). `Badge` is unused and off-palette; don't use it.

### 7.1 Page headers

List page:

```tsx
<header className="flex flex-wrap items-center justify-between gap-4">
  <div>
    <h1 className="mb-1 mt-0 font-serif text-4xl font-medium tracking-[-0.03em] text-text">
      Ingredients
    </h1>
    <p className="font-mono text-xs text-muted sm:text-sm">24 ingredients · 18 priced</p>
    <p className="mt-2 text-sm text-muted">One sentence on what this page is for.</p>
  </div>
  <Button onClick={openCreate}>Add ingredient</Button>
</header>
```

Detail page:

```tsx
<Link
  to="/ingredients"
  className="inline-block rounded text-sm font-medium text-ink underline decoration-border underline-offset-4 hover:decoration-ink focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-primary"
>
  ← Back to ingredients
</Link>
<header className="flex flex-col gap-2 border-b border-border pb-6">
  <h1 className="m-0 font-serif text-4xl font-medium tracking-[-0.03em] text-text">Olive oil</h1>
  <p className="font-mono text-xs tabular-nums text-muted sm:text-sm">2 products · 5 prices · density confirmed</p>
  <p className="max-w-2xl text-sm leading-relaxed text-muted">Optional description.</p>
</header>
```

### 7.2 Cards

Receipt card, for summaries and totals such as dashboard panels, cost summaries and landing receipts:

```tsx
<section className="receipt-paper receipt-offset-shadow relative border-x border-t border-border bg-surface p-5 sm:p-6">
  <h2 className="mb-3 mt-0 font-serif text-xl font-medium tracking-[-0.02em] text-text">Latest prices</h2>
  {/* receipt rows */}
</section>
```

`receipt-paper` draws the scalloped bottom edge 8px below the box. Keep `relative` and `border-x border-t`: no bottom border and no rounding.

Plain card, for editing screens and sidebars:

```tsx
<section className="receipt-offset-shadow rounded-xl border border-border bg-surface p-5 sm:p-6">
  <h2 className="mb-3 mt-0 font-serif text-xl font-medium tracking-[-0.02em] text-text">Costing status</h2>
  {/* content */}
  <div className="mt-4 space-y-2 border-t border-border pt-4 text-sm">{/* divided section */}</div>
</section>
```

Plain card variants:

- A list container drops the padding, because its rows pad themselves.
- A one-line bar uses `px-4 py-3`.
- The main dashboard panel steps up to `p-5 sm:p-8`.
- A collapsible card is a `<details>` with the plain-card classes and the padding on its `<summary>`, as in `IngredientDensityPane.tsx`.

### 7.3 Rows

Receipt row (label, dotted leader, value):

```tsx
<div className="flex min-h-10 items-baseline gap-2 py-2 text-sm">
  <span className="min-w-0 truncate text-text">Olive oil</span>
  <span aria-hidden="true" className="receipt-leader" />
  <span className="shrink-0 font-mono tabular-nums text-text">$8.40</span>
</div>
```

As a link, add `rounded px-1 transition-transform hover:bg-background motion-safe:hover:translate-x-1 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-primary`. Stack rows with `space-y-1`, or with `divide-y divide-border` when each row has two lines. Existing markup also carries a `receipt-row` class, which has no CSS behind it; don't rely on it.

List row, inside `<ul className="receipt-offset-shadow rounded-xl border border-border bg-surface">`. The full version is `IngredientRow.tsx`.

```tsx
<li className="group flex items-center gap-3 border-t border-border px-4 py-4 transition-colors first:rounded-t-xl first:border-t-0 last:rounded-b-xl hover:bg-butter/10 focus-within:bg-butter/10 sm:gap-4 sm:px-5">
  <div className="min-w-0 shrink">
    <Link to={path} className="inline-flex max-w-full items-center gap-2 rounded font-serif text-lg font-medium leading-tight text-ink focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-primary">
      <span className="truncate">Olive oil</span>
    </Link>
    <p className="mt-0.5 truncate text-xs text-muted">Oils · 2 products · Kroger</p>
  </div>
  <span aria-hidden="true" className="receipt-leader self-center" />
  <div className="shrink-0 text-right">
    <span className="block font-mono text-base font-medium tabular-nums text-ink">$2.10/lb</span>
    <span className="block text-[11px] uppercase tracking-[0.1em] text-muted">best price</span>
  </div>
  <RowActionsMenu label="More actions for Olive oil">{(close) => /* menu items */ null}</RowActionsMenu>
</li>
```

A destructive menu item is `` `${rowActionsMenuItemClassName} text-red-700 hover:bg-red-50` ``.

### 7.4 Forms

All inputs, selects and textareas use one class string:

```ts
const control =
  'w-full rounded-lg border border-input-border bg-white px-3 py-2.5 text-sm text-text placeholder:text-muted transition-colors focus:border-primary focus:outline-none focus:ring-2 focus:ring-primary/25';
```

A field:

```tsx
<div>
  <label htmlFor={id} className="mb-1.5 block text-sm font-medium text-muted">Package size</label>
  <input id={id} aria-describedby={hintId} className={control} />
  <p id={hintId} className="mt-1 text-sm text-muted">Optional hint.</p>
</div>
```

- **Invalid field:** add `aria-invalid="true"`, swap `border-input-border` for `border-red-600`, and put the message in `<p id={errorId} className="mt-1 text-sm text-red-700">`, referenced from `aria-describedby`.
- **Form-level error:** `<p role="alert" className="text-sm text-red-700">`.
- **Fields side by side:** `grid gap-3 sm:grid-cols-2`.
- **A titled group of fields:** `space-y-3 border-t border-border pt-4`, with a subheading as its title.

A money input:

```tsx
<div className="relative">
  <span className="pointer-events-none absolute inset-y-0 left-3 flex items-center font-mono text-muted">$</span>
  <input inputMode="decimal" className={`${control} pl-8 font-mono tabular-nums`} />
</div>
```

A search field:

```tsx
<div className="relative">
  <svg aria-hidden="true" className="pointer-events-none absolute left-3 top-1/2 h-4 w-4 -translate-y-1/2 text-muted">{/* icon */}</svg>
  <input
    type="search"
    className="h-10 w-full rounded-full border border-input-border bg-surface pl-9 pr-4 text-sm text-text placeholder:text-muted focus:border-primary focus:outline-none focus:ring-2 focus:ring-primary/25"
  />
</div>
```

A form in a drawer:

```tsx
<Drawer title="Add ingredient" closeLabel="Close ingredient form" onClose={close}>
  <div className="w-full rounded-xl border border-border bg-surface p-6 text-left shadow-sm">
    <form className="space-y-4">
      {/* fields */}
      <div className="flex justify-end gap-3 pt-3">
        <Button type="submit" className="flex-1">Add ingredient</Button>
        <Button variant="secondary" onClick={close}>Cancel</Button>
      </div>
    </form>
  </div>
</Drawer>
```

### 7.5 Buttons and links

- `<Button>` (primary, the default) is the main action of a view or form, at most one per region.
- `<Button variant="secondary">` is for Cancel and other secondary actions. The compact size is `className="px-4 py-2 text-sm"`.
- `<Button variant="plain">` is an unstyled base for icon and text buttons. Add your own classes, including `focus-visible:outline-primary`.
- Deleting goes through `<DeleteButton>`, which opens a confirm dialog with a `bg-red-700 hover:bg-red-800` button. Don't use `variant="destructive"` or `variant="outline"`.
- A quiet link (navigation, item names) is `rounded text-sm font-medium text-ink underline decoration-border underline-offset-4 hover:decoration-ink`. It works on any background.
- An accent link (a panel action such as "All recipes") is `text-xs font-semibold text-primary underline underline-offset-4 hover:text-primary-hover`. It belongs on `surface`; on `background`, use `text-primary-hover`.

### 7.6 Chips

Status chip, with a tone from [2.2](#22-status-colors): good `bg-olive/10 text-olive`, attention `bg-amber-100 text-amber-950`, neutral `bg-background text-muted`.

```tsx
<span className="rounded-full bg-olive/10 px-2.5 py-1 text-xs font-medium text-olive">Confirmed</span>
```

A standalone status inside a card uses the large size: `inline-flex rounded-full px-3 py-1.5 text-sm font-medium` plus a tone.

Filter chip, a toggle:

```tsx
<button
  type="button"
  aria-pressed={active}
  className={`inline-flex h-9 shrink-0 items-center gap-2 rounded-full border px-3.5 text-sm font-medium transition-colors focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-primary ${
    active ? 'border-ink bg-ink text-surface' : 'border-border bg-surface text-text hover:border-input-border'
  }`}
>
  Oils <span className={`font-mono text-xs tabular-nums ${active ? 'text-surface/70' : 'text-muted'}`}>4</span>
</button>
```

### 7.7 Feedback

Error alert:

```tsx
<div className="rounded-lg border border-red-200 bg-red-50 p-4 text-sm text-red-700">
  <p role="alert">Couldn't load ingredients.</p>
  <Button variant="plain" className="mt-2 font-medium underline" onClick={retry}>Reload ingredients</Button>
</div>
```

Loading or status line: `<p role="status" className="text-sm text-muted">Loading prices…</p>`.

Empty state:

```tsx
<div className="flex flex-col items-center rounded-xl border border-dashed border-border bg-surface px-5 py-8 text-center">
  <p className="text-sm font-medium text-text">No ingredients yet</p>
  <p className="mt-1 text-sm text-muted">Add your first ingredient to start tracking recipe costs.</p>
  <Button className="mt-4" onClick={openCreate}>Add your first ingredient</Button>
</div>
```

Inside a card, an empty state shrinks to `rounded-lg border border-dashed border-border p-3` with `text-xs text-muted` copy.

Stamp callout, for the one figure a panel exists to show:

```tsx
<div className="rounded-md border-2 border-dashed border-primary/50 bg-butter/20 p-4">
  <p className="text-xs text-muted">Best unit price</p>
  <p className="mt-1 font-mono text-xl font-medium tabular-nums text-ink">$2.10/lb</p>
</div>
```

### 7.8 Landing page only

Keep these off app screens: `hero-panel`, `receipt-total-stamp`, `tap-hint`, tilted receipts (`lg:rotate-[1.5deg]`), floating receipt shadows, display type and kickers.

## 8. Motion

- UI feedback (hover, color, expand) uses `transition`, `transition-colors` or `transition-transform`, which run 150ms with `cubic-bezier(0.4, 0, 0.2, 1)`.
- Entrances are defined in `index.css`: `detail-enter` (page, 200ms), `price-panel-enter` (180ms), `dashboard-step-enter` (240ms, staggered 50ms through `--step-delay`) and `price-row-flash` (butter flash on a new row, 2.4s).
- Celebrations: `receipt-total-stamp` (320ms), `dashboard-check-path` (260ms), `dashboard-total-land` (520ms) and `CountUp` (600ms, ease-out cubic).
- New keyframes go in `index.css` inside `@media (prefers-reduced-motion: no-preference)`. Transform utilities use `motion-safe:`, and JavaScript animations check `prefers-reduced-motion` the way `CountUp` does. Keep feedback at 320ms or less.

## 9. Off-system today

These spots break the rules above. Fix them when you touch the file; most belong to fix 7 in [notes/ux-fixes.md](notes/ux-fixes.md).

| Problem | Where | Change to |
| --- | --- | --- |
| `slate-*` colors | `Button.tsx` (secondary hover, focus ring), `DeleteButton.tsx` (Cancel hover, backdrop), `Header.tsx`, `ProductRow.tsx`, `RecipeIngredientsPane.tsx` | `hover:bg-background`; backdrop `backdrop:bg-ink/35` |
| `green-50` | `RecipeList.tsx` (row hover), `RecipeIngredientsPane.tsx` | `hover:bg-butter/10` on rows, `hover:bg-background` on buttons |
| `emerald-*` | `Badge.tsx`, which nothing imports | Delete it, or rebuild it as a status chip |
| `bg-canvas`, which isn't a token and produces no CSS | `InstructionsEditor.tsx` | `bg-background` |
| Danger red used as decoration on "Tap the price…" | `Hero.tsx`, `LandingReceiptStory.tsx` | `text-primary-hover` |
| `variant="destructive"` uses `red-600`; `outline` is unused | `Button.tsx` | Switch to `red-700` or remove both variants |
| Control outlined with `border-border` (1.30:1) | `AccountPage.tsx` inputs, `IngredientsPage.tsx` search | `border-input-border` |
| `text-primary` on `bg-primary/5` (4.49:1) | `Header.tsx` active nav item | `text-primary-hover` |
| Headings sized with `text-3xl font-semibold`, `text-lg font-semibold` or `text-xl font-semibold` instead of a title role | `RecipePage.tsx`, `RecipeDetailsPage.tsx`, `RecipeList.tsx`, `RecipeIngredientsPane.tsx`, `StoresPage.tsx`, `LoginPage.tsx`, `RegistrationPage.tsx`, the `DeleteButton.tsx` dialog | Page, section or panel title from [3.2](#32-roles) |
| `text-[10px]` | `Hero.tsx`, `LandingReceiptStory.tsx`, `LandingBenefitsReceipt.tsx`, `OverviewPanels.tsx`, `ProductPriceForm.tsx` | `text-[11px]` |
| Uppercase tracking other than 0.1em and 0.16em (`0.12em`, `0.14em`, `0.18em`, `tracking-wide`) | Landing components, `IngredientRow.tsx`, `InstructionsEditor.tsx`, `RecipePricingPane.tsx`, `RecipeIngredientsPane.tsx` | Micro label or kicker |
| `font-semibold` or `font-bold` on `font-mono`, which renders at 500 anyway | `OverviewPanels.tsx`, `IngredientDetailsPage.tsx`, `Hero.tsx`, `LandingBenefitsReceipt.tsx`, `RecipePricingPane.tsx` | `font-medium` |
| Seven label variants (`mb-1 block text-sm`, `font-semibold text-text`, …) | Products forms, `AccountPage.tsx`, `RecipePage.tsx`, `RecipeIngredientsPane.tsx`, `RecipePricingPane.tsx`, `OverviewPanels.tsx`, `IngredientDensityPane.tsx` | Field label in [7.4](#74-forms) |
| Control variants | `inputClassName` in `products/utils/classNames.ts` (`py-2`, no `text-sm`, no focus ring), `LoginPage.tsx` and `RegistrationPage.tsx` (`bg-background p-2`), `AccountPage.tsx`, the `OverviewPanels.tsx` store picker (`bg-background`), `IngredientDensityPane.tsx` (`bg-surface`) | The `control` string in [7.4](#74-forms); make `inputClassName` hold it |
| `Button` focus uses `focus:ring`, which also shows on mouse click and sets both `ring` and `ring-2` | `Button.tsx` | The focus-visible outline from [section 6](#6-states) |
| Cards with `shadow-sm` | `StoresPage.tsx` cards, `RecipePricingPane.tsx`, the `LoginPage.tsx` and `RegistrationPage.tsx` receipts | `receipt-offset-shadow` |
| Page rhythm off the scale | `OverviewPage.tsx` (`space-y-7`), `RecipePage.tsx` (`space-y-8`) | `space-y-6` |
| Three periods instead of `…` | `IngredientsPage.tsx`, `IngredientForm.tsx`, `Header.tsx`, `DeleteButton.tsx` and others | `…` |
| Unused CSS | `.counter` and the unused `--accent`, `--accent-bg`, `--accent-border`, `--social-bg`, `--shadow`, `--border` in `index.css` | Delete them |

This command prints every off-palette color, every `text-[10px]` and every `bg-canvas` left in the source. It prints nothing once those rows are fixed, so it can become the CI check the UX plan asks for:

```sh
grep -rnE --include='*.tsx' --include='*.ts' \
  '\b(bg|text|border|ring|outline|divide|fill|stroke|from|via|to|shadow|placeholder|decoration)-(slate|gray|zinc|neutral|stone|orange|yellow|lime|green|emerald|teal|cyan|sky|blue|indigo|violet|purple|fuchsia|pink|rose)-[0-9]{2,3}\b|text-\[10px\]|\b(bg|text|border)-canvas\b' \
  frontend/src
```
