# Recipe Cost: Jira backlog (draft)

**Status:** created in Jira project **KAN** on 2026-12-17 (KAN-4 to KAN-355). Jira is now the source of truth; see [Jira keys](#jira-keys). This file keeps the reasoning behind each issue.

**Baseline:** frontend `e14e1e5`, backend `6a49c55`, pricing-service `96b2d31`, kroger-service `a50cef9`, plus the uncommitted conversion work (phases 0 to 2 of [conversion-gaps-plan.md](conversion-gaps-plan.md)).

**Sources:** [conversion-gaps-plan.md](conversion-gaps-plan.md), [ux-fixes.md](ux-fixes.md), the UI/UX audit in [frontend/issues.md](../frontend/issues.md) (cited as B1, H4, Medium #2 and so on), [DESIGN.md](../DESIGN.md), and the December 2026 discussions about pricing assumptions and product-first entry.

## Decisions this backlog assumes

- **Home cooks first, businesses later.**
  - Recipe lines show a number with a clear caveat rather than a blank.
  - Cost of what the recipe uses stays the headline number. Businesses need it, and it's what cost per serving means.
  - Home cooks also get what they'd pay at the register.
  - Choices that only businesses need are parked: per-line product pins, and a strict mode that leaves a line unpriced when the user's product has no price.
- **Big changes first, small bugs last.** A bug in code that a big change rewrites is fixed inside that change. The [Fixed once](#fixed-once) table shows where each audit item went.
- **No commit or deploy until the app is usable.** Committing the pending work and the dev release are the last epic.
- **No new Kroger API usage.** UPC lookups go to USDA.
- **Issue types:**
  - **Story:** something a user can do that they couldn't before.
  - **Bug:** something that works wrongly today.
  - **Task:** work with no direct user-facing change: data, infrastructure, refactors, spikes.

## Epic order

| # | Epic | Size | Depends on |
|---|---|---|---|
| E1 | Design system foundations | M | none |
| E2 | Product-first catalog | L | E1 |
| E3 | Core workflow and recipe builder | L | E1, E2 |
| E4 | Recipe costing for home cooks | L | E2, E3 |
| E5 | Item weights and refuse (conversion phase 3) | L | E3 |
| E6 | Item units (conversion phase 4) | S | E5 |
| E7 | Receipts and purchases | L | E2 |
| E8 | Product label data (conversion phase 5) | M | E2, E5 |
| E9 | Cleanup: remaining screens and bugs | M | E1 |
| E10 | Build health, CI and release | M | All |

E1 and the backend tasks of E2 (E2-1, E2-4) can run in parallel.

### Jira keys

Each Jira summary starts with its draft ID ("E3-1 · …"), so references like "the E3-1 drawer" can be searched for. KAN has no Bug type, so the draft's Bugs are Tasks labelled `bug`. Sizes are labels: `size-s`, `size-m`, `size-l`.

| Epic | Epic key | Stories, tasks and bugs | Subtasks |
|---|---|---|---|
| E1 | KAN-4 | E1-1 to E1-6 = KAN-14 to KAN-19 | KAN-76 to KAN-109 |
| E2 | KAN-5 | E2-1 to E2-5 = KAN-20 to KAN-24 | KAN-110 to KAN-138 |
| E3 | KAN-6 | E3-1 to E3-7 = KAN-25 to KAN-31 | KAN-139 to KAN-180 |
| E4 | KAN-7 | E4-1 to E4-7 = KAN-32 to KAN-38 | KAN-181 to KAN-215 |
| E5 | KAN-8 | E5-1 to E5-8 = KAN-39 to KAN-46 | KAN-216 to KAN-252 |
| E6 | KAN-9 | E6-1 to E6-2 = KAN-47 to KAN-48 | KAN-253 to KAN-259 |
| E7 | KAN-10 | E7-1 to E7-4 = KAN-49 to KAN-52 | KAN-260 to KAN-276 |
| E8 | KAN-11 | E8-1 to E8-4 = KAN-53 to KAN-56 | KAN-277 to KAN-289 |
| E9 | KAN-12 | E9-1 to E9-11 = KAN-57 to KAN-67 | KAN-290 to KAN-328 |
| E10 | KAN-13 | E10-1 to E10-8 = KAN-68 to KAN-75 | KAN-329 to KAN-355 |

Added on 2026-12-18 (all but E10-10 come from the [click-through](#click-through-2026-12-18)):

| Issue | Key | Subtasks |
|---|---|---|
| E5-9 | KAN-356 | KAN-361, KAN-365, KAN-369, KAN-372 |
| E9-12 | KAN-357 | KAN-362, KAN-366, KAN-370, KAN-373 |
| E9-13 | KAN-358 | KAN-363, KAN-367, KAN-371, KAN-374 |
| E9-14 | KAN-359 | KAN-364, KAN-368, KAN-375 |
| E10-9 | KAN-360 | none |
| E10-10 | KAN-377 | KAN-378 to KAN-383 |
| E3-4 (new subtask) | KAN-28 | KAN-376, "Ingredients page form" |

### Why this order

1. **E1 comes first** because E2 and E3 build the Products page, the "Log a price" drawer, the recipe builder and the recipe drawer. Built on today's mixed styles, each of these would need migrating again later. Ten audit findings also live in shared code, so fixing them once fixes every screen.
2. **E2 comes before the rest of the product work** because it changes the data model under the "Log a price" drawer, product choice, receipts and label data.
3. **E3 comes before E5 and E6** because those add controls to recipe lines (size picker, "can't convert" drawer, trimmed-weight option) and units to its unit picker. With the builder rebuilt first, they're added once.

## Fixed once

Audit and ux-fixes items that a bigger issue closes, so none of them is fixed twice.

| Item | Closed by |
|---|---|
| B1 build fails | E10-1 |
| B2 density can't be set | Done (uncommitted phase 2 work) |
| B3 recipe builder at 390px | E3-3 |
| B4 "Log a price" off-screen on phones | E2-2 |
| H1, H2, H3 builder focus, inline edit, quantities | E3-3 |
| H4 $0.00 prices, empty recipe "Complete" | E9-1, E9-2; the form side in E3-1 |
| H5 names truncate on phones | E1-3 |
| H6 14px inputs | E1-1 |
| H7 drawer focus and scroll | E1-2 |
| H8 field errors | E1-1, E3-1 |
| H9 error states | E3-3 (builder), E9-3 (rest) |
| H10 contrast | E1-4 |
| Medium #1 unit price alignment | E1-3, E3-7 |
| Medium #2 cost summary hierarchy | E1-3, applied in E4-4 |
| Medium #3, #4 builder columns, edit-mode width | E3-3 |
| Medium #5 touch targets | E1-5, E3-3 |
| Medium #6, #7 filter chips, loading states | E9-4 |
| Medium #8 search field outline | E9-8 |
| Medium #9, #10 focus styles, sticky header | E1-5 |
| Medium #11 `<dd>` in `<td>` | E2-2 (table removed) |
| Medium #12 half-built combobox | E2-3 |
| Medium #13 instructions editor | E3-5 |
| ux #1 Stores page, ux #2 cost visibility | Done (`d688461`, `4242a4f`) |
| ux #3 onboarding | E3-6 |
| ux #4 Kroger price dropped | E2-4 |
| ux #5 edit and delete prices | E3-2 |
| ux #6 inline creation, Log a price, product cards | E3-4, E3-1, E2-2 |
| ux #7 two visual styles | E1, E9-8, E9-9 |
| ux #8 contradictory density messages | Done (uncommitted phase 2 work) |
| ux #10 per-gram prices | E3-7 |
| ux #11 recipe form inline | E3-5 |
| ux #12 formatting, landing page | E1-6, E9-10 |
| Pricing: `missing_price` names an unordered `candidates[0]` | E4-2 |

## Click-through, 2026-12-18

A Playwright run of the uncommitted work on the local stack, against the dev database, at 1280px and 390px. The full flow works and the costs checked out by hand. Each finding went to an existing issue where one already rewrites that code, and to a new issue otherwise.

| Finding | Goes to |
|---|---|
| A $0.00 price is accepted and counts as priced | E9-2 |
| Prices can't be edited or deleted | E3-2 |
| An empty recipe reads "$0.00 · Complete" | E9-1 |
| Recipe builder overflows its card at 1280px and 390px | E3-3 |
| The recipe builder keeps the last ingredient and unit selected after adding a line | E3-3 (updated) |
| The products table at 390px | E2-2 |
| "Log a price" doesn't preselect the user's only store | E3-1 |
| The dashboard checklist's order | E3-6 |
| The ingredient dropdown isn't sorted | E3-4 |
| "Add ingredient" refuses to save without a price | E3-4 (updated) |
| Login and registration land on `/ingredients`, and ignore the page asked for | E9-5 (updated) |
| The Privacy link is `#privacy` | E9-6 |
| Two "Add product" buttons on an ingredient with no products, and one wraps | E9-6 (updated) |
| Dashboard counts show as "01" | E9-8 (updated) |
| "Checking your session.." | E9-11 (updated) |
| The Stores count stays 0 after adding a store; lists are fetched many times per page | E9-12 (new) |
| Ingredient names are rewritten in title case | E9-13 (new) |
| The retailer list sorts capitals first and includes non-US retailers | E9-14 (new) |
| No way to enter a density when USDA has no match | E5-9 (new) |
| The local pricing service gets an empty USDA key | E10-9 (new, fixed) |
| ZIP isn't required when adding a store | Not a bug: `OptionalStoreLocationRegion` made `postal_code` optional on purpose |

---

## E1. Design system foundations

**Description:** Build the shared components and fix the theme tokens that every later screen will use. This epic covers only the components and tokens. A screen moves onto them when an epic rebuilds it; E9 moves the screens no epic touches.

**Why this design:** DESIGN.md already specifies these components (§7) and lists 20 off-system patterns (§9). Building the components before the new screens means each screen is built once. Fixing the shared input class, `Button`, `Drawer` and tokens closes ten audit findings everywhere at once, instead of patching about 40 call sites.

**Done when:** the components exist with tests, the ingredient list and recipe list use `ListRow`, and the contrast, focus and drawer findings no longer reproduce.

### E1-1 · Task · Shared form controls with field-level errors (M)

**Description:** Add one `control` style and three components, `Field`, `Input` and `Select`, for every form to use.
- `Field` renders the label, an optional hint and the error, and wires `aria-invalid` and `aria-describedby`.
- Inputs are 16px on phones and 14px from `sm` up.

**Why this design:**
- Today there are seven label variants and five control variants (DESIGN.md §9).
- 14px inputs make iOS zoom in on focus (H6).
- Errors are shown for the whole form, one of them 330px below its field (H8).
- Putting the error slot in `Field` gives every later form accessible errors at no extra cost.
- **Not chosen:** a form library such as react-hook-form. The forms are small, and adopting a library means rewriting every form at once instead of as each one is rebuilt.

**Subtasks:**
1. **`control` class:** per DESIGN.md §7.4 in `products/utils/classNames.ts`: `input-border` outline, focus-visible ring, `text-base sm:text-sm`. Make `inputClassName` an alias so existing forms pick it up.
2. **`Field` component:** label, hint, error slot, generated ids, ARIA wiring.
3. **`Input` and `Select`:** with a numeric mode (`inputMode="decimal"`, `autoComplete="off"`).
4. **`focusFirstInvalid()` helper:** after a failed submit, focus the first invalid field in the open form or drawer.
5. **Tests:** label association, error announced, first invalid field focused.

**Done when:** a form built with `Field` shows each error next to its field, screen readers announce it, and no input is under 16px at 390px.

### E1-2 · Bug · Drawer lets focus and scrolling escape (S)

**Description:**
- Tab from the drawer's last control reaches the page behind it.
- The page behind still scrolls, and scrolling inside the drawer carries on to the page.
- Autofocus opens the phone keyboard while the drawer is still sliding in.

These are audit H7 and a Low item.

**Why this design:** E2 and E3 add four drawers: product form, Log a price, recipe edit, and line edit on phones. Fixing the one shared component covers all of them. Making the app root `inert` is simpler and more reliable than a hand-written focus trap.

**Subtasks:**
1. **Contain the drawer:** make `#root` `inert` and lock body scroll while a drawer is open; restore both on close.
2. **Nested drawers:** make the parent drawer `inert` too (for example, the store form inside the price form).
3. **Panel:** add `overscroll-contain`, and make the close button 44px on touch screens.
4. **Autofocus:** only autofocus when `matchMedia('(pointer: fine)')` matches.
5. **Tests:** focus stays inside the drawer, and returns to the button that opened it on close.

### E1-3 · Task · Layout and display components (M)

**Description:** Build the components DESIGN.md §7 specifies: `PageHeader`, `ReceiptCard`, `ListRow`, `StatusChip`, `Money` and `EmptyState`. Use `ListRow` in the ingredient list and recipe list.

**Why this design:**
- `ListRow` comes from the ingredient row. Below `sm`, names wrap to two lines instead of truncating. A stretched link makes the whole row clickable and keeps Ctrl-click working. This fixes H5 (12 of 18 ingredient names and every recipe name cut off) and the Low row-click item.
- `ReceiptCard` and `Money` give cost summaries the hierarchy DESIGN.md describes (Medium #2).
- `Money` uses fixed fraction digits, so decimals line up (Medium #1).
- `Badge.tsx` is deleted, since nothing imports it.

**Subtasks:**
1. **`PageHeader`:** title role, small monospaced info line, actions slot.
2. **`ReceiptCard`:**
   - `receipt` variant (scalloped edge, offset shadow), for totals only.
   - `plain` variant, for editing screens.
3. **`ListRow`:**
   - Name with `line-clamp-2` below `sm`; dotted leader from `sm` up.
   - Value on the right, ⋯ menu, stretched link.
4. **Adopt `ListRow`:** in `IngredientRow` and `RecipeList`. The recipe row stacks its cost under the name on phones.
5. **`StatusChip`:** good, attention and neutral, per §2.2.
6. **`Money`:** formatted with `Intl`, monospaced tabular figures, fixed fraction digits.
7. **`EmptyState`.**
8. **Delete `Badge.tsx`.**
9. **Tests:** for each component, and a 390px check that ingredient and recipe names aren't cut off.

### E1-4 · Bug · Text contrast fails WCAG AA in four places (S)

**Description:** Small text fails the 4.5:1 minimum:

| Text | Ratio |
|---|---|
| `muted` on the background | 3.98 |
| The "Back to recipes" link | 4.08 |
| `muted` on the butter tint | 4.28 |
| The active nav item | 4.49 |

This is audit H10.

**Why this design:** DESIGN.md §2.4 already proposes these fixes, and they stay inside the current palette. Changing the token fixes every screen.

**Subtasks:**
1. **Muted color:** set `--color-muted: #70695e`. That gives 4.53 on the background, 5.34 on surface and 4.89 on butter.
2. **Back link:** give it the quiet-link style the ingredient page uses.
3. **Active nav:** use `text-primary-hover` (5.92).
4. **DESIGN.md:** update the §2.4 ratios.

### E1-5 · Task · Theme and base style fixes (S)

**Description:**
- `Button` shows its focus ring on mouse clicks too.
- Some focus outlines have no color.
- The sticky header can cover the focused element.
- Shared controls are under 44px on touch screens.
- The ⋯ menu is invisible until hovered.
- `index.css` has unused variables.

**Why this design:** each of these lives in one shared file, so fixing it there fixes every screen. This covers audit Medium #5 (shared controls), #9 and #10, the Low `index.css` and `index.html` items, ux Low "invisible ⋯ menu", and the §9 rows for `Button` and the unused CSS.

**Subtasks:**
1. **`Button`:** focus-visible outline per DESIGN.md §6; `min-h-11 sm:min-h-9`; remove the unused `outline` variant; make `destructive` red-700.
2. **`RowActionsMenu`:** always visible at 75% opacity (60% gives 2.43:1, under the 3:1 icon minimum), 100% on hover; 44px on touch.
3. **Focus outlines:** add `focus-visible:outline-primary` where the outline has no color (`IngredientRow`, `CategoryFilterChips`, `RowActionsMenu`).
4. **`index.css`:** `scroll-padding-top: 5rem`, `touch-action: manipulation`, tap highlight color.
5. **`index.html`:** add `<meta name="theme-color" content="#f1eadd">`.
6. **Unused CSS:** delete `.counter` and the unused variables, and replace `bg-canvas` with `bg-background`.

### E1-6 · Task · Shared formatting and quantity helpers (S)

**Description:** Create `lib/format.ts` with:
- `formatMoney` and `formatStoreLabel(store, 'short' | 'long')`
- `parseQuantity` (accepts "1/3", "1½", "0,5")
- `formatKitchenQuantity` (shows ⅛ ¼ ⅓ ½ ⅔ ¾)
- `formatUnitPrice`, moved here

Replace the duplicate formatters.

**Why this design:**
- Four local store formatters and several money formatters disagree today: the recipe page shows "USD 3.78" where other pages show "$3.78" (ux #12).
- New screens in E2 and E3 should import one set.
- The quantity helpers live here because both the recipe builder and the "Log a price" drawer need them.

**Subtasks:**
1. **`formatMoney`:** using `Intl.NumberFormat`.
2. **`formatStoreLabel`:** with short and long forms.
3. **Quantity helpers:** `parseQuantity` and `formatKitchenQuantity`, with a 0.01 tolerance for matching fractions.
4. **Remove duplicates:**
   - The four store formatters and the separate money formatters.
   - The hand-built currency strings in `RecipePricingPane`, `ProductPriceForm`, `ProductForm`, `CreateProductPane` and `unitPricing.ts`.
5. **Unit tests.**

---

## E2. Product-first catalog

**Description:** Let people add the products they actually buy, then link each one to an ingredient. People think in products ("Great Value all-purpose flour, 5 lb"), and receipts and barcodes are product data. Recipes still name ingredients ("2 cups flour"), so many products still link to one ingredient. Only the order of entry changes.

**Why this design:**
- It changes the data model under four later epics: the "Log a price" drawer, product choice, receipts and label data. It needs to come before them.
- **Not chosen:**
  - **One product under several ingredients (many-to-many):** costs become ambiguous, and home cooks don't need it.
  - **Renaming `ingredient_products`:** it touches about 32 backend files and changes no behavior.
  - **A product catalog shared between users:** parked until there's a UPC source and more users.

**Done when:**
- A user can add a product with no ingredient and link it later.
- A product can be filled in from its UPC.
- Linked products price recipes exactly as they do today.

### E2-1 · Task · Allow a product to exist without an ingredient (M)

**Description:** Make `ingredient_products.ingredient_id` nullable.
- Pricing looks products up by ingredient, so an unlinked product never prices a line. It shows as "Needs an ingredient".
- Deleting an ingredient unlinks its products instead of being blocked.

**Why this design:**
- Today the foreign key is `ON DELETE RESTRICT`, so an ingredient with products can't be deleted.
- `SET NULL` keeps the product and its price history, which receipts (E7) will depend on.
- The pricing query already filters by ingredient, so it needs no change.

**Subtasks:**
1. **Migration:**
   - Drop `NOT NULL` on `ingredient_id`, and change the foreign key to `ON DELETE SET NULL`.
   - Write the down migration, which fails if any unlinked products exist.
2. **Backend model:** make `ingredientId` optional in the entity and request schemas.
3. **Unlinked filter:** `GET /api/products?unlinked=true`.
4. **Link, relink and unlink:** `PATCH /api/products/:id` accepts `ingredientId`, checking that the ingredient is the user's own or shared.
5. **Frontend types:** make `ingredientId` `string | null`, and fix the files in `features/products` that assume it's set.
6. **Tests:**
   - An unlinked product is never a pricing candidate.
   - Linking it makes it price.
   - Deleting an ingredient unlinks its products.

### E2-2 · Story · Products page (L)

**As a home cook,** I want one place that lists everything I buy, so I can add a product without first finding its ingredient.

**Description:**
- `/products` in the main nav.
- Cards grouped by ingredient, with a "Needs an ingredient" group first.
- Each card shows name, brand, package size, latest price and store, and the "My usual" mark from E4.
- Add and edit open a drawer.
- Ingredient pages keep listing their linked products, so the old way in still works.

**Why this design:** cards, not a table. The audit measured the product table at 390px: "Log a price" sat at x=345–470 and prices were cut to "$5…" (B4). Building the page from cards closes B4 instead of patching the table, and removes the `<dd>` inside a `<td>` (Medium #11).

**Subtasks:**
1. **Route and header:** `/products`, nav item, `PageHeader`.
2. **Cards:** `ListRow` cards grouped by ingredient. The "Needs an ingredient" group has a Link action.
3. **Search and filter:** search by name, brand or UPC; filter by ingredient; keep both in the URL.
4. **Product form in a drawer:** create and edit, built on `Field`.
5. **Expanded card:** shows price history only; "Log a price" opens the E3-1 drawer.
6. **Ingredient page:** show its products as cards too, then delete `ProductList` and `ProductRow`.
7. **Empty and loading states:** an empty state and a loading skeleton.
8. **Tests:** grouping, unlinked group, search, and a 390px layout check.

### E2-3 · Story · Link a product to an ingredient, with a suggestion (M)

**As a home cook,** when I save a product, I want the app to suggest which ingredient it is, so my recipes can use it without me hunting for it.

**Description:** The app suggests an ingredient. The user confirms it, picks another, creates a new one, or skips. Skipped products go to "Needs an ingredient".

**Why this design:**
- **Suggest, never auto-link:** a wrong silent link prices recipes with the wrong product, the problem E4 fixes.
- **Shared ingredients rank first:** so people don't create a private "Flour" next to the shared "All-purpose flour". The dev database already has "Sugar" next to "Granulated sugar".
- **Plain name matching:** enough for 70 shared ingredients plus a user's own.
- **One endpoint for both places:** the recipe builder (E3-4) uses the same one, so both rank ingredients the same way.

**Subtasks:**
1. **Suggest endpoint:** `GET /api/ingredients/suggest?q=`.
   - Normalize: lowercase; strip sizes ("5lb", "16 oz"), punctuation and words like "brand".
   - Rank: exact match, then all words match, then some words match. Shared ingredients come before the user's own.
2. **Ingredient combobox:** in the product form, with arrow keys, `aria-activedescendant` and selected state. This also fixes the product-name combobox (Medium #12).
3. **Create option:** "Create ingredient 'X'".
4. **Ingredient page:** add "Link an existing product" next to "Add product".
5. **Tests:** for example, "KA All Purpose Flour 5lb" suggests all-purpose flour.

### E2-4 · Story · Fill in a product from its UPC (M)

**As a home cook,** I want to type a barcode number and have the product's name, brand and package size filled in.

**Description:**
- The app looks the UPC up in USDA's branded-foods data, using the rule settled in conversion phase 0.
- The match shows as a chip ("USDA: Hunt's Diced Tomatoes 14.5 oz · ✕"). Fields can be edited without losing the match; only ✕ removes it.
- Kroger product matches get the same chip.

**Why this design:**
- **USDA rather than Kroger:** keeps Kroger usage where it is today.
- **Shared lookup:** E8 needs the same lookup for label data, so building it here leaves E8 only the confirmation step.
- **Match separate from the fields:** this fixes ux #4 in the same code. Today, picking the unit by hand clears the Kroger match, and its price is never saved.
- **Cache in the database:** Cloud Run instances shut down when idle, so an in-memory cache would be lost. USDA's key allows 1,000 requests an hour.

**Subtasks:**
1. **pricing-service lookup:**
   - Compute the GS1 check digit to get the GTIN-14.
   - Search the 12-, 11- and 13-digit forms in one query, and take the most recent `publishedDate`.
   - Skip 4- and 5-digit produce codes (PLUs).
2. **Package size:** parse "14.5 oz/411 g" into quantity and unit, and keep the raw text when it can't be read.
3. **Backend endpoint:** `GET /api/products/lookup?upc=`, with a `usda_branded_cache` table keyed by GTIN-14. Cache misses too, for a shorter time.
4. **Match chip:** in the product form. Editing unit, quantity, brand or UPC keeps the match.
5. **Kroger path:**
   - Use the same chip, and show "Will also record $2.10 at Kroger · Cincinnati" next to Save.
   - `parsePackageSize` reads "16 oz box", "1 lb bag", "12 ct" and "2 × 8 oz".
   - When the size can't be read, show Kroger's text and highlight the unit field.
6. **UPC field:** `inputMode="numeric"`, `spellCheck={false}`.
7. **Tests:**
   - The branded fixtures: a match, two records for one UPC, and no match.
   - The Kroger path: pick a suggestion, choose the unit by hand, save, and check the price was recorded.

### E2-5 · Story · Scan a barcode with the phone camera (M, stretch)

**As a home cook** in the store, I want to scan a barcode instead of typing it.

**Description:** A camera button on the UPC field opens a scanner and fills the field.

**Why this design:**
- Logging prices in the store is the phone use case.
- It's a stretch goal because a typed UPC already works, and camera barcode support differs between browsers.

**Subtasks:**
1. **Spike:** compare the browser's built-in barcode detection with a JavaScript decoding library, on iOS Safari and Chrome on Android, including the library's bundle size.
2. **Scanner sheet:** handles camera permission, with a typed-UPC fallback.
3. **Hand-off:** pass the scanned UPC to the E2-4 lookup.

---

## E3. Core workflow and recipe builder

**Description:** Make the main loop fast: add a recipe, type its ingredients, log prices from any screen, and fix mistakes. This includes rebuilding the recipe builder for phones and keyboards.

**Why this design:** E5 and E6 add controls to recipe lines: the size picker, the "can't convert" drawer, the trimmed-weight option and new units. Rebuilding the builder first means those controls are added once, to the new builder.

**Done when:**
- A new user can go from no data to a costed recipe on a phone without leaving the recipe page for more than one price entry.
- The builder works with only a keyboard.

### E3-1 · Story · One "Log a price" drawer, reachable from anywhere (M)

**As a home cook** in the store, I want to log a price in a few taps from whatever screen I'm on.

**Description:**
- **Fields:** product (searchable, with "New product" opening the E2 form), store (defaults to the home store), price, and date (defaults to today).
- **Opened from:** the dashboard, recipe cost problems ("No price at Kroger · Cincinnati → Log price"), the ingredient page, product cards, and a main button on phones.

**Why this design:**
- It turns the drawer that already exists inside the product price panel (`03d8f40`) into one shared drawer, replacing the nested price forms.
- It defaults to the home store because home cooks mostly shop at one store.
- It's built on `Field`, so its errors sit next to their fields (H8).

**Subtasks:**
1. **Shared drawer:** move the drawer out of `ProductPricesPane` into a global component, opened with a `useLogPrice()` hook.
2. **Product picker:** search, recent products first, "New product".
3. **Store field:** defaults to the home store, and keeps the option of recording a price for a retailer without a specific store.
4. **Validation:**
   - Price above $0.00, which closes the form side of H4.
   - Accept "$12.40" and ".99" (H8).
5. **Entry points:** dashboard, recipe cost problems, ingredient page, product cards, and a floating button below `sm`.
6. **Refresh:** recipe cost and best price update after saving, without reloading the page.
7. **Tests:** open from each entry point; the home store default; validation.

### E3-2 · Story · Edit and delete prices, with undo (M)

**As a home cook,** I want to fix a mistyped price, because the newest price drives every cost.

**Description:**
- Each price row gets a ⋯ menu with Edit, which opens the E3-1 drawer in edit mode, and Delete, with confirmation.
- After saving any price, a 5-second Undo appears.
- A price more than double, or less than half, the last price at the same store asks for confirmation.

**Why this design:**
- Today prices can only be added, so a typo permanently skews best price, trends and recipe cost (ux #5).
- Reusing the drawer for editing keeps a single price form.
- Undo catches most typos without opening a form.
- The warning compares against the same store, because prices differ between stores.

**Subtasks:**
1. **Backend:** `PATCH` and `DELETE /api/product-prices/:priceId`, limited to the owner's prices, with schemas and tests.
2. **Row menu:** a ⋯ menu on each price row, with Edit and Delete.
3. **Edit mode:** in the "Log a price" drawer.
4. **Undo:** a toast that deletes the price just created.
5. **Outlier warning:** "That's 3× your last price at Kroger. Save anyway?"
6. **Tests:** edit, delete, undo, the warning, and that another user's price can't be changed.

### E3-3 · Story · Rebuild the recipe builder for phones and keyboards (L)

**As a home cook,** I want to enter and edit a recipe's ingredients quickly on my phone or with only a keyboard.

**Description:**
- **Phones (below `md`):** stacked rows showing name, amount, cost and a ⋯ menu. Lines are edited in a drawer.
- **Wider screens (`md` up):** a table with one right-aligned Amount column ("2 tbsp").
- **Quantities:** accept fractions, and display as kitchen fractions instead of "0.3333 cup".
- **Focus:** stays in place after adding, moving or deleting a line. Inline edit saves on Enter and cancels on Escape.
- **Problems on the line:** each line shows its own pricing problem and fix link.

**Why this design:**
- **One rewrite of `RecipeIngredientsPane`** fixes B3, H1, H2, H3, Medium #3 and #4, "cup (cup)", and that file's ellipses and off-palette colors, instead of patching each one. B3 alone measured a 742px table in a 294px box.
- **Text input, not `type="number"`:** number inputs reject "1/3", and arrow keys and the scroll wheel change the value by 0.0001.
- **Fraction chips on phones:** ¼ ½ ⅓ ¾ chips, because the iOS decimal keypad has no "/" key.

**Subtasks:**
1. **Split `RecipeIngredientsPane`:** into `LineList`, `LineRow` (table and stacked versions), `AddLineForm` and `EditLineDrawer`.
2. **Layout:** stacked rows below `md`; a table from `md` up with the merged Amount column.
3. **Quantity field:** uses `parseQuantity`, with fraction chips on phones; amounts are shown with `formatKitchenQuantity`.
4. **Focus management:**
   - Fields stay enabled while a line saves.
   - After adding, the ingredient, quantity and unit fields clear and focus returns to the ingredient field. Today the last ingredient and unit stay selected, which invites a duplicate line.
   - Move buttons keep focus, using `aria-disabled` during the request.
   - After a delete, focus moves to the next row.
   - Changes are announced in a live region.
5. **Inline edit:** in a `<form>`. Enter saves, Escape cancels, and Edit focuses the quantity.
6. **Error state:** a failed load no longer also says "no ingredients yet", and has a retry button (the builder part of H9).
7. **Delete confirmation:** one shared dialog instead of one per row.
8. **Tests:** keyboard flow, fractions, and a 390px layout check in Playwright.

### E3-4 · Story · Type an ingredient into a recipe, and create it if it's new (M)

**As a home cook,** I want to type an ingredient's name while building a recipe, and create it on the spot if it doesn't exist.

**Description:**
- The ingredient dropdown becomes a type-to-search field listing shared and personal ingredients.
- Its last option is "Create 'fresh basil'".
- Category can be set later.

**Why this design:**
- Today the user has to leave the recipe to create an ingredient, and loses their place (ux #6).
- It uses the E2-3 suggest endpoint, so shared ingredients come first and duplicates are less likely.

**Subtasks:**
1. **Combobox:** the shared ingredient combobox from E2-3, in `AddLineForm`.
2. **Create inline:** create the ingredient with `POST /api/ingredients` and select it.
3. **Ranking:** match quality first, then alphabetical. This closes the Low item "dropdown not sorted".
4. **Ingredients page form:** make the first price optional, so an ingredient can be added before it has a price, the same as from a recipe. Today `IngredientForm` refuses to save without one ("Price is required in order to calculate recipe costs!").
5. **Tests.**

### E3-5 · Story · Create and edit recipes in a drawer (S)

**As a home cook,** I want to edit a recipe without the form opening somewhere off-screen.

**Description:**
- Recipe create and edit move into the drawer.
- The instructions editor gets Write and Preview tabs instead of side-by-side panes.
- After creating a recipe, its page opens with the ingredient field focused.

**Why this design:**
- Clicking Edit on a recipe lower down the page opens the form at the top, out of view (ux #11). Ingredients already moved to the drawer.
- Tabs fit a drawer's width; side-by-side panes don't.
- This also fixes the instructions editor items (Medium #13): `aria-live` re-reads the preview on every keystroke, `bg-canvas` gives no hover feedback, and Italic renders upright.

**Subtasks:**
1. **Drawer:** move the recipe form from `RecipePage` into the drawer.
2. **Tabs:** Write and Preview in `InstructionsEditor`.
3. **Remove `aria-live`:** from the preview.
4. **Editor buttons:** fix the hover color, and load an italic face or drop the Italic button.
5. **After create:** navigate to the new recipe and focus the ingredient field.
6. **Tests.**

### E3-6 · Story · Onboarding that starts from the recipe (M)

**As a new user,** I want the dashboard to walk me from "what does my lasagna cost?" to the answer.

**Description:**
- **Checklist:** "Pick your store → Add a recipe → Price its ingredients (3 of 5) → See the cost".
- **No fake locking:** every step stays clickable; only the next one is highlighted.
- **Title:** once a recipe exists, it names the task ("Finish costing Pesto spaghetti").
- **Hiding:** the checklist hides once a recipe is fully costed, or when dismissed.
- **Landing page:** its steps match the checklist word for word.

**Why this design:**
- Today the landing page and the dashboard describe different orders, and later steps look locked when nothing blocks them (ux #3).
- People start from a recipe, not from "ingredient, product, price".
- "Price its ingredients" opens the E3-1 drawer for each missing price.
- Dismissal is stored in the browser: it needs no backend change, and showing the checklist again on a new device does no harm.

**Subtasks:**
1. **Checklist state:** worked out from existing data: the default store, the recipe count, and the batch pricing endpoint's missing-line counts.
2. **Step actions:**
   - Store: the store picker.
   - Recipe: the new-recipe drawer.
   - Prices: the "Log a price" drawer for the first missing line.
   - Cost: the recipe page.
3. **Title:** changes to the next specific task.
4. **Hide and dismiss:** hide after the first fully costed recipe, and remember a dismissal.
5. **Landing page:** rewrite the steps in `LandingReceiptStory` to match.
6. **Tests.**

### E3-7 · Story · Unit prices in $/lb, $/fl oz and $/each (M)

**As a home cook,** I want unit prices in units I compare in the store, not "$0.0046/g".

**Description:**
- An Account setting for US or metric units, defaulting to US.
- Unit prices display as:

  | Measure | US | Metric |
  |---|---|---|
  | Weight | $/lb | $/kg |
  | Volume | $/fl oz | $/L |
  | Count | $/each | $/each |

**Why this design:**
- Only the display changes. Best-price comparison already uses base amounts, so no pricing logic changes (ux #10).
- A fixed number of decimals per unit keeps prices aligned (Medium #1).

**Subtasks:**
1. **Backend setting:** `users.unit_system` (`us` or `metric`, default `us`), returned by `/api/auth/me` and editable.
2. **Account page:** the setting.
3. **Display:** `formatUnitPrice` converts to human units with fixed decimals.
4. **Ingredient screens:** replace the per-gram headline on ingredient rows and the ingredient page.
5. **Tests:** for example, $0.0046/g becomes $2.09/lb.

---

## E4. Recipe costing for home cooks

**Description:**
- Price each recipe line with the product the cook actually buys.
- Say plainly when a substitute product or an old price was used, and prompt the cook to update prices over a month old.
- Show what the cook would pay at the register.
- Cost of what the recipe uses stays the headline number.

**Why this design:** the December 2026 assumptions review found that recipes silently use whichever linked product is cheapest, and that nothing shows a price's age. Each issue below fixes one of those findings without changing how cost is calculated.

**On product-first entry and product choice:** product-first (E2) changes how products get into the app. It doesn't change which product prices a recipe line, because recipes still name ingredients. The choice is stored as a flag on the product row, which product-first doesn't touch, so neither epic reworks the other. What product-first does change is how often the choice comes up: most cooks will link one product per ingredient, and then there's nothing to choose.

**Done when:**
- A recipe uses the cook's usual products.
- A substitute is always labelled.
- The cost summary shows both cost per serving and the register total.
- Prices over a month old at the home store are listed on the dashboard, and each can be updated in one tap.

### E4-1 · Story · Mark my usual product for an ingredient (M)

**As a home cook,** I want to mark the product I usually buy, so all my recipes use it.

**Description:**
- On an ingredient with two or more products, the cook can mark one as "My usual".
- With only one product, that product is the usual one.
- Linking a second product asks "Use this one from now on?"

**Why this design:**
- **Per ingredient, not per recipe line:** home cooks buy the same flour for every recipe, so one choice covers every recipe. Per-line pins would repeat that choice in each recipe; they're parked for businesses, who may need them.
- **A flag on the product row:** products already belong to one user, so `is_preferred` is per user without a new table. A partial unique index allows at most one per ingredient.

**Subtasks:**
1. **Migration:** add `ingredient_products.is_preferred`, with a unique index on `(user_id, ingredient_id)` where it's true.
2. **Endpoint:** `PUT /api/ingredients/:id/preferred-product`, which clears the previous usual product in the same transaction. `DELETE` unsets it.
3. **UI:** a "My usual" mark and action on product cards and the ingredient page.
4. **Prompt:** ask when a second product is linked.
5. **Tests:** only one usual product per ingredient; the prompt; unlinking the usual product clears the mark.

### E4-2 · Story · Price lines with my usual product, and label substitutes (M)

**As a home cook,** I want my recipe priced with what I buy, and told when that wasn't possible.

**Description:** Each line is priced with the usual product when it has a price at the selected store.
- **No usual price at that store:** the cheapest other priced product prices the line, labelled "Substitute: Store-brand flour (no price for King Arthur at Kroger)".
- **No usual product set:** the cheapest product is used, as today.
- **No priced product at all:** the line names the usual product, or the first product by name, instead of whichever the database returns first.

**Why this design:**
- **A labelled fallback, not a blank:** a home cook gets more from a number with a caveat than from a blank line, and the label stops the swap from being silent.
- **Business mode later:** the calculator reports whether the usual product was used, so a strict mode can be added without changing it again.
- **Selection in the calculator:** the rule lives in the pricing service, so the recipe page and the ingredient check can't disagree.
- **Fixes the unordered `candidates[0]`:** the product named on lines with no price no longer depends on database order.

**Subtasks:**
1. **`PricingModels.cs`:**
   - Add `IsPreferred` to the product input.
   - Add `Substituted` and `PreferredProductId` to the line result.
2. **`PricingCalculator`:** apply the selection rule, with tests.
3. **Backend request:** `recipe_pricing.service.ts` sends the flag and orders products by usual first, then name.
4. **Backend response:** map the new fields, and name the usual or first product on lines with no price.
5. **Frontend:** the substitute label on the line, and a count of substitutes in the cost summary.
6. **Tests:**
   - The usual product is used.
   - With no usual price at the store, a substitute is used and labelled.
   - A line with no price names a stable product.

### E4-3 · Task · Batch the pricing queries (M)

**Description:** Today pricing runs several queries per line:
- one for the line's products
- one for its conversions
- one for its density
- one for each product's latest price

The recipe list then repeats all of that once per recipe, with one pricing-service call per recipe. Load each kind of data for all lines at once instead.

**Why this design:**
- Store comparison (E4-6) multiplies the work by the number of stores, so the queries need batching first.
- The number of pricing-service calls stays as it is until a measurement shows they matter: the database queries are the larger cost.

**Subtasks:**
1. **Products, conversions and densities:** one query each for all ingredients in the request.
2. **Latest prices:** one `DISTINCT ON (product_id)` query per store, covering store prices and chain-wide prices.
3. **Wire it in:** `getRecipePricingService` and `getRecipesPricingService` use the batched loaders.
4. **Equivalence test:** the same results as the old path on the existing fixtures.
5. **Measure:** query count and time for 20 recipes, before and after.

### E4-4 · Story · See what I'd pay at the register (M)

**As a home cook** on a budget, I want to know what I'll spend at the store, not only the share of each package the recipe uses.

**Description:** The cost summary shows two numbers:
- **Cost per serving:** today's headline, unchanged.
- **Register total:** for each product chosen, the number of whole packages needed, times its price. Two lines using the same product share its packages.

A preview lists the packages to buy.

**Why this design:**
- Cost of what's used stays the headline: it's what cost per serving means, and businesses need it.
- The register total answers the budget question, which was the main gap for home cooks.
- Product choice still uses cost of what's used. With a usual product set, the register total is for the packages the cook really buys, which removes most of the bulk-bag effect: without one, a 25 lb bag wins on cost of what's used but costs $12 at the register.
- A pantry "I already have this" is parked: pantry counts go stale quickly.

**Subtasks:**
1. **Calculator:** add up the quantity per product across lines, round up to whole packages, and return `registerTotal` and `packagesToBuy[]`.
2. **Backend:** pass the fields through.
3. **Cost summary:**
   - Rebuild it on `ReceiptCard` with the DESIGN.md hierarchy: a large cost per serving, then the total and the register total (Medium #2).
   - Add the line "You'd pay $12.40 at the register for 3 items".
4. **Package list:** expandable.
5. **Tests:** two lines from one bag; bulk bag versus small bag; an incomplete recipe shows "At least".

### E4-5 · Story · Show each price's age and source (S)

**As a home cook,** I want to see when a price was recorded, so I know whether to trust the total.

**Description:**
- Each line shows its price date, and "chain price" when the price was recorded for the retailer rather than this store.
- The summary counts prices over a month old.

**Why this design:**
- "Newest price wins" stays. Prices change over time more than they differ between stores in one chain, and keeping the rule needs no logic change.
- **Not chosen:** always preferring the store's own price. A two-year-old store price would beat last week's chain price.
- Showing the date and source makes the assumption visible instead of hidden.

**Subtasks:**
1. **Backend:** include `recordedAt` and whether the price is chain-wide in each line's result.
2. **Recipe line:** shows "Mar 3 · chain price".
3. **Summary:** "2 prices are over a month old", with the 30 days kept in one backend constant that E4-7 also uses.
4. **Tests.**

### E4-6 · Story · Compare a recipe's cost across my stores (M)

**As a home cook,** I want to see where this recipe is cheapest to make.

**Description:**
- "Compare stores" on the recipe page lists each of the user's stores, with the recipe's total and how many lines are priced there.
- Stores where every line is priced come first.

**Why this design:**
- **Whole recipe per store:** few home cooks split one recipe across three stores, so cheapest-item-per-store isn't offered.
- **Reuses the single-store calculation:** so there's no new pricing logic.
- **Coverage ranks first:** a store with fewer prices would otherwise look cheaper.
- **Expect sparse data at first:** manual entry rarely covers several stores. Receipts (E7) are the main source of prices from more stores.

**Subtasks:**
1. **Endpoint:** `GET /api/recipes/:id/pricing/compare`, which prices the recipe at each of the user's stores using the E4-3 loaders.
2. **Ranking:** complete stores first, then by total.
3. **UI:** stores as a list (`ListRow`) with coverage, "3 of 14 priced".
4. **Tests.**

### E4-7 · Story · Prompt me to update prices over a month old (M)

**As a home cook,** I want to be reminded which prices are out of date, so my recipe costs stay current.

**Description:**
- A price is out of date when it's the one a recipe would use at a store and it was recorded more than a month ago.
- Only products the cook's recipes use count: the usual product when one is set (E4-1), otherwise every product linked to an ingredient a recipe uses.
- **Dashboard:** "4 prices are over a month old" at the home store, listing each product with its last price and date, oldest first. Each row has:
  - **Update:** opens "Log a price" (E3-1) with the product and store filled in.
  - **Still $3.29:** records the same price dated today, in one tap.
- **Recipe page:** a line priced with an out-of-date price shows "Update price" next to its date (E4-5), at whichever store the recipe is priced for.

**Why this design:**
- **One month:** grocery prices change often, and most home cooks shop at least monthly, so a month-old price can be refreshed on the next trip.
- **The same threshold as E4-5:** "old" means one thing everywhere in the app.
- **Home store on the dashboard:** home cooks mostly shop at one store. Old prices at stores they rarely visit would keep nagging, with no trip coming to update them. The recipe page still flags them when that store is selected.
- **"Still $3.29" logs a new price:** newest price wins, and the history stays true, because the cook saw that price today. No extra "confirmed" column is needed.
- **In place, not a pop-up or email:** the prompt sits where the cook already looks, and works from the store aisle.

**Subtasks:**
1. **Threshold:** use E4-5's constant.
2. **Endpoint:** `GET /api/prices/out-of-date`, for the home store: product, store, last price and date.
3. **Line results:** each priced line says whether its price is out of date.
4. **Dashboard panel:** the list, next to "Latest prices", with Update and "Still $X".
5. **Recipe line:** "Update price" on out-of-date lines.
6. **Tests:**
   - 29 and 31 days old.
   - Only the home store on the dashboard.
   - Only products recipes use, and only the usual product when one is set.
   - "Still $3.29" creates a price dated today, and the product leaves the list.

---

## E5. Item weights and refuse (conversion phase 3)

**Description:** Price recipes that count items ("1 onion", "1 can tomatoes") against products sold by weight, by volume or by the package. Apply refuse by what a line's amount describes, not by the route it converts through.

**Why this design:**
- The size and refuse decisions in conversion-gaps-plan.md apply.
- Item weights follow the same pattern as densities: shared USDA defaults, a user override, and the same order of use. That gives users one rule to learn and reuses the density code.
- **E5-7 comes before E5-3:** both change the unit graph, and E5-3's item weights join grams as bought. With the edible and as-bought weight nodes in place first, the count edges are added to the right node once.

**Order:** E5-1, E5-2 and E5-7 can run in parallel. E5-3 needs E5-1 and E5-7. E5-8 needs E5-7 and E3-3.

**Done when:**
- "1 can tomatoes" against a 28 oz can costs one can.
- "1 onion" against a 3 lb bag costs about 122 g of it.
- "1 large onion" on one line costs 167 g.
- A medium banana is priced on 184 g.
- "1 cup onion" costs the same through USDA's density and through the ingredient's own cup-to-gram conversion.
- "300 g onion" marked as trimmed is priced on 333 g.

### E5-1 · Task · Item weight table and shared defaults (M)

**Description:** Add an `ingredient_item_weights` table. Each row holds either "1 each is one whole package" or a weight in grams as purchased, with:
- its source: a USDA portion with refuse, or typed by the user
- its size label
- its unit

Seed shared defaults for global ingredients.

**Why this design:**
- **A unit column now:** E6 adds clove, head and other units, and this saves migrating the same table twice.
- **Grams as purchased:** refuse is already included, so the calculator multiplies once.
- **A whole-package option:** USDA's "1 can" is 190 g, which matches no real can.

**Subtasks:**
1. **Migration and entity:** an owner column (empty for shared rows), with at most one row per ingredient, unit and size for each owner.
2. **Defaults:** generate shared defaults from SR Legacy per-item portions for the ingredients in `backend/data/ingredient_defaults/`, applying the size rules.
3. **Weak spots in USDA's data:**

   | Food | Handling |
   |---|---|
   | Avocado | Use the all-varieties entry |
   | Canned tomatoes | Whole package |
   | Skinless chicken thighs | 0% refuse |
   | Eggplant | Don't divide by refuse; the portion is already the whole vegetable |
   | Broccoli, ginger, herbs | No default |
   | Shallots, bay leaves | No default |

4. **Seed migration:** with a down migration, like the density seed.
5. **Backend endpoints:** get, set, change and remove, for item weights, user's own first and then the shared default, mirroring the density endpoints.
6. **Tests:** migrations up and down; the order of use.

### E5-2 · Task · USDA per-item portions with refuse (S)

**Description:** The pricing service offers SR Legacy per-item portions (sizes, slices, sticks) with refuse applied and shown.

**Subtasks:**
1. **Parser:** keep count portions ("1 medium (2-1/2" dia)", "1 slice") with their size label.
2. **Refuse:** apply it and report it, as density suggestions do.
3. **Endpoint:** returns item-size suggestions for a food.
4. **Fixture tests:** onion, banana, egg, bread.

### E5-3 · Story · Price counted items against products sold by weight or volume (L)

**As a home cook,** I want "1 onion" priced against a 3 lb bag.

**Description:**
- The unit graph converts a count to grams as bought (E5-7), then to the package unit. When the package is sold by volume, it goes through density.
- When a line names no size and the ingredient has no medium, the size rule applies by direction:
  - The larger size when the recipe counts items.
  - The lighter size when the product is sold by the item.
- Skipped products report `item_weight`, and the backend returns `itemWeightNeeded`, like `densityNeeded`.

**Why this design:** item weights are edges in the existing unit graph, so the conversion check and the calculator get them together, and the ingredient page and recipe can't disagree.

**Subtasks:**
1. **Backend request:** send item weights in the pricing request, user's own first, then shared.
2. **Unit graph:** count-to-gram edges for each size, including the whole-package edge.
3. **Size rule:** the direction rule when no size is named and there's no medium.
4. **Missing weight:** report `item_weight` on skipped products, and `itemWeightNeeded` in the backend.
5. **Conversion check:** includes item-weight routes.
6. **Tests:** the first four "Done when" cases of this epic, plus the direction rule.

### E5-4 · Story · See and change the item size on a recipe line (M)

**As a home cook,** I want to see what size the app assumed, and change it for one recipe.

**Description:**
- The line reads "priced as medium, 122 g · change".
- Picking another size overrides the ingredient's default for that line only.

**Why this design:** recipes differ ("1 large onion" in one, "1 onion" in another), so the override belongs on the line. The ingredient's default stays as it is.

**Subtasks:**
1. **Migration:** add a nullable `recipe_ingredients.item_size`.
2. **Line endpoints:** the create and update endpoints accept it.
3. **Calculator:** the line's size beats the ingredient's default.
4. **Size control:** on the new line row and edit drawer from E3-3.
5. **Tests.**

### E5-5 · Story · Fix a "can't convert ea" line from the line (M)

**As a home cook,** when a counted ingredient can't be priced, I want to fix it right there.

**Description:** "Can't convert ea…" on a line opens a drawer with three choices:
- one whole package
- a USDA size
- a weight typed in grams

Saving creates the user's item weight.

**Subtasks:**
1. **Drawer:** with the three options and USDA suggestions from E5-2.
2. **Save:** creates the user's item weight, and the recipe's cost refreshes.
3. **Prompt:** on lines whose skipped products report `item_weight`.
4. **Tests.**

### E5-6 · Story · Item weight section on the ingredient page (S)

**Description:** An "Item weight" section next to density, using the same status rules (confirmed, needed, not needed, USDA default). Its status comes from the conversion check.

**Subtasks:**
1. **Section UI:** view, set and change, and "Use USDA's default".
2. **Status:** from the conversion check, not a separate copy of the rules.
3. **Tests.**

### E5-7 · Task · Edible and as-bought weights in the unit graph (M)

**Description:** Apply refuse once, where an amount of edible food becomes an amount to buy, whatever route a line takes. Today refuse is folded into the density edge. The ingredient's own conversions are tried before density, so an ingredient with both skips refuse: its "1 cup onion" costs less than another's that converts by density alone.
- The graph gets two weight nodes, edible grams and grams as bought, joined by one refuse edge: edible grams ÷ (1 − refuse) is grams as bought.
- Density joins millilitres to edible grams, at USDA's edible g/mL.
- The ingredient's own conversions between a volume unit and a weight unit join the volume unit to edible grams.
- Weight units, products and (from E5-3) item weights join grams as bought. The ingredient's other conversions are taken as written.

**Why this design:**
- **Not refuse on every unit:** "1 onion" and "2 lb potatoes, peeled" already describe what's bought, so refuse would be counted twice.
- **Not refuse on no unit:** "1 cup diced onion" would be 10% low.
- **Nodes, not adjusted factors:** where an amount enters the graph says whether it's edible, so a new route can't skip refuse or apply it twice. E5-3's count edges and E5-8's trimmed weights use the same nodes.

**Subtasks:**
1. **Unit graph:** the edible weight node and the refuse edge. Density moves onto the edible node and is no longer divided by the edible share.
2. **Own conversions:** volume-to-weight conversions join edible grams.
3. **Docs:** update the `UnitGraph` remarks and diagram.
4. **Tests:**
   - "1 cup onion" costs the same by density and by its own conversion.
   - Weight against weight is unchanged.
   - A weight line against a product sold by volume gets the edible volume.
   - 0% refuse changes nothing.

### E5-8 · Story · Mark a weight as trimmed on a recipe line (S)

**As a home cook,** I want "300 g peeled potatoes" priced on the potatoes I have to buy.

**Description:**
- Weight lines get "Weighed after peeling or trimming", shown only when the ingredient's refuse is above 0.
- A marked line starts at edible grams, so 300 g of onion at 10% refuse is priced on 333 g.
- Lines start unmarked.

**Why this design:**
- **As bought by default:** a weight can mean either amount, and US home recipes usually give it as bought ("1 lb carrots, peeled"). The plan's "overstate when unsure" rule is for missing data, and here the usual meaning is known.
- **On the line:** the same ingredient is weighed both ways in different recipes, as with the item size in E5-4.

**Subtasks:**
1. **Migration:** add `recipe_ingredients.weight_is_edible`, not null, default false.
2. **Line endpoints and pricing request:** accept and send it.
3. **Calculator:** a marked weight line starts at edible grams. The flag is ignored on volume and count lines.
4. **Control:** on the line row and edit drawer from E3-3, next to the size control from E5-4.
5. **Tests.**

### E5-9 · Story · Enter a density by hand when USDA has no match (M)

**As a home cook,** I want to type in what a cup of my ingredient weighs when USDA doesn't list it.

**Description:**
- The density drawer gets "Enter it yourself": "1 [cup ▾] weighs [ ] g".
- The ingredient page and recipe lines show the source as "Entered by you", next to "USDA default" and confirmed USDA portions.
- Today a density can only come from a USDA portion: `saveIngredientDensitySchema` requires `fdcId` and `portionId`. USDA has no cocoa nibs, and its top result is "Oil, cocoa butter", so the only way to price that line is to confirm the wrong food.

**Why this design:**
- A cook can weigh a cup on a kitchen scale in a minute, and that's more accurate than a near-miss USDA food.
- It sits in E5 because E5 reworks the same drawer and the same ingredient page sections.

**Subtasks:**
1. **Backend:** accept a volume unit and a weight in grams as well as a USDA portion, and record the source.
2. **Drawer:** the "Enter it yourself" form, with field errors.
3. **Source label:** "Entered by you" on the ingredient page and recipe lines.
4. **Tests.**

---

## E6. Item units (conversion phase 4)

**Description:** Add clove, head, bunch, stick, slice and stalk, so "2 cloves garlic" isn't entered as "2 ea" and priced as two heads.

**Why this design:** specific count units convert only through grams, never through "each", because a clove isn't a head. Only "ea" and "doz" multiply directly.

**Done when:** "2 cloves garlic" against garlic sold by the head is priced by weight.

### E6-1 · Task · Add specific count units (S)

**Subtasks:**
1. **Migration:** add clove, head, bunch, stick, slice and stalk (also called a rib).
2. **Unit graph:** specific count units don't link to the count base; only ea and doz convert directly.
3. **Unit pickers:** show the new units, abbreviation only in tables.
4. **Tests:** a clove doesn't convert to ea; ea converts to doz.

### E6-2 · Task · Item weights per unit (S)

**Description:** Seed per-unit weights into the E5 table:

| Unit | Weight | Source |
|---|---|---|
| Garlic clove | 3 g | USDA |
| Garlic head | Entered by the user | |
| Celery stalk | 40 g | USDA |
| Celery bunch | 1 lb | Store listings |

**Subtasks:**
1. **Seed data:** with a down migration.
2. **Calculator:** the specific unit goes to grams, then to the package unit.
3. **Tests:** two cloves of garlic against garlic sold by the head.

---

## E7. Receipts and purchases

**Description:** Let a cook photograph a receipt and turn its lines into prices for their products.

**Why this design:**
- Receipts are the easiest way for home cooks to enter prices, and the best source of prices from more than one store (see E4-6).
- A purchase layer sits above `product_prices`:
  - A receipt can be imported or undone as one unit.
  - Lines with no product yet form a queue.
  - Lines already matched act as the lookup for the next receipt, so no separate alias table is needed.
- Purchase lines also record what was bought, which inventory would need later, without committing to inventory now.

**Done when:** a cook can upload a receipt, confirm its lines, and see the prices in recipe costs; the next receipt from the same store is mostly matched automatically.

### E7-1 · Task · Spike: choose how to read receipts (M)

**Description:** Compare the options on about 20 real receipts from the stores in use:
- a cloud receipt parser, such as Google Document AI (the app already runs on Google Cloud)
- a vision-capable LLM
- open-source OCR

**Measure:**
- line accuracy: name, price, quantity
- cost per receipt
- speed
- privacy terms

Output: a short decision note.

**Why this design:** receipt abbreviations ("KA BRD FLR 5LB") and layouts vary by retailer. Measuring on real receipts is cheaper than committing to a provider and finding out.

**Subtasks:**
1. **Receipts:** collect about 20, and hand-label the expected lines.
2. **Run each option:** and score it.
3. **Decision note:** in `notes/`.

### E7-2 · Task · Purchases data model (M)

**Description:**
- Add `purchases`: user, retailer, store location (optional), purchase date, total, and an optional image.
- Add `purchase_lines`: purchase, product (optional), raw text, quantity, line total.
- Add `purchase_line_id` to `product_prices`, and `'receipt'` as a price source.

**Why this design:** the image is kept only until the receipt is confirmed, then deleted. That limits stored personal data and storage cost; the parsed lines keep everything pricing needs.

**Subtasks:**
1. **Migration and entities:** with a down migration.
2. **Price source:** extend `product_prices.source` and its check.
3. **Cascade:** deleting a purchase deletes the prices it created.
4. **Tests.**

### E7-3 · Story · Upload a receipt and review its lines (L)

**As a home cook,** I want to snap my receipt and confirm the prices in one pass.

**Description:**
- **Upload:** from a phone or desktop.
- **Store and date:** read from the receipt, and editable.
- **Each line:** shows a suggested product. The cook can confirm it, pick another, create a product from the line text (E2 form, filled in), or skip it.
- **Confirm:** saves the prices together. Undo removes the whole receipt.

**Subtasks:**
1. **Upload:** to a private storage bucket, and parse with the E7-1 choice.
2. **Review screen:** cards on phones, using `ListRow`.
3. **Line actions:** match, create a product, skip.
4. **Confirm:** creates the purchase, its lines and its prices in one transaction, then deletes the image.
5. **Undo:** delete the purchase.
6. **Tests:** parsing with a stub, confirm, undo.

### E7-4 · Story · Automatically match receipt lines I've matched before (S)

**As a home cook,** I want "KA BRD FLR 5LB" recognized the second time.

**Description:** A line whose normalized text matches a line the same user matched before, at the same retailer, starts with that product selected. The cook still confirms the receipt as a whole.

**Subtasks:**
1. **Normalize:** receipt text (case, spacing, punctuation).
2. **Lookup:** previous matches for the same user and retailer.
3. **Pre-select:** the match, with a "matched before" label.
4. **Tests.**

---

## E8. Product label data (conversion phase 5)

**Description:**
- A product's nutrition label ("0.5 cup, 121 g", "1 slice, 28 g") can supply its own density or item weight, after the cook confirms it.
- Foods with only Foundation data get a route through branded data.

**Why this design:**
- Per the plan's decision, label values apply only after the user confirms them.
- Confirmed values override the ingredient's values for that product only.
- The UPC lookup and cache from E2-4 are reused.

**Done when:** a product with a UPC can confirm a label density or slice weight in one step, and foods that only have Foundation data still have a route.

### E8-1 · Task · Product-level values in pricing (M)

**Description:**
- Store a confirmed label density and item weight on the product, with the label text and when it was confirmed.
- The calculator uses them for that product ahead of the ingredient's values.

**Why this design:** the product's values are added on top of the shared unit graph for that product only. The shared graph stays reusable and isn't rebuilt for each product.

**Subtasks:**
1. **Migration:** product label columns.
2. **Calculator:** an overlay of the product's own edges.
3. **Backend:** send the values in the pricing request.
4. **Tests:** a product's label beats the ingredient's density for that product only.

### E8-2 · Story · Confirm a product's label serving (S)

**As a home cook,** I want to use what's printed on my product's label.

**Description:** The product card suggests the label value ("Label: ½ cup = 121 g → 1.02 g/mL. Use for this product?"). It applies only on confirmation.

**Subtasks:**
1. **Suggestion:** built from the cached branded record.
2. **Confirm and remove:** actions on the product card.
3. **Tests.**

### E8-3 · Task · Branded foods in density search (S)

**Description:** When a food has no usable SR Legacy or Foundation portion, density search includes branded foods.

**Subtasks:**
1. **Search:** include the Branded dataset when no standard portion exists.
2. **Ranking:** branded foods last.
3. **Fixture tests.**

### E8-4 · Task · Name search for products without a UPC (S)

**Description:** Products without a UPC fall back to searching branded foods by name, and the user picks the match.

**Subtasks:**
1. **Search:** by brand and product name.
2. **Picker:** in the product drawer.
3. **Tests.**

---

## E9. Cleanup: remaining screens and bugs

**Description:** Fix the audit bugs that no bigger issue closes, and move the screens that no epic rebuilds onto the shared components.

**Why this design:** these bugs come last, per the work order, after the big changes have removed or rewritten the code behind most of the others.

### E9-1 · Bug · An empty recipe reads "$0.00 · Complete" (S)

**Description:** A recipe with no ingredients shows "$0.00 per serving · Status: Complete". `PricingCalculator` uses `lines.All(...)`, which is true for an empty list (H4).

**Subtasks:**
1. **Calculator:** `isComplete = lines.Count > 0 && lines.All(...)`, with a test.
2. **Recipe page and list:** say "Add ingredients to see a cost."

### E9-2 · Bug · $0.00 prices count as real prices (S)

**Description:** The backend accepts a price of 0. Kosher salt at $0.00/g shows as "Best price" and counts as priced (H4). E3-1 already blocks $0.00 in the form, so this issue covers the backend.

**Why this design:** with no real data to clean up, stopping $0 from being stored is enough. The screens need no special case for it.

**Subtasks:**
1. **Schema:** require a price above 0, for manual and Kroger prices alike.
2. **Database:** change `chk_product_price_nonnegative` from `price >= 0` to `price > 0`. The migration deletes any $0 rows first, so it runs on test databases.
3. **Tests.**

### E9-3 · Bug · Price failures repeat on every row and can't be retried (S)

**Description:**
- When prices fail to load, the ingredient list says "Prices unavailable" 18 times, with no alert and no retry.
- Recipe pricing failures have no retry either (H9, the part outside the builder).

**Subtasks:**
1. **Ingredient list:** one alert with "Try again" above the list; remove the text from each row.
2. **Recipe pricing:** a retry button.
3. **Tests.**

### E9-4 · Bug · The ingredients page jumps while loading and hides filter chips (S)

**Description:**
- While loading, the page says "0 ingredients", has no skeleton, and jumps from 307px to about 1,900px tall.
- 360px of category chips sit off-screen with no cue (Medium #6, #7).

**Subtasks:**
1. **Loading:** show "…" for counts, and six fixed-height skeleton rows with `aria-busy`.
2. **Chips:** a fade mask on the chip row, or wrap the chips below `sm`.
3. **Categories:** remove the separate "Loading categories…" line.

### E9-5 · Bug · After logging in, users don't return to the page they asked for (S)

**Description:**
- `RequireAuth` redirects to `/login` without the requested page.
- After logging in or registering, users always land on `/ingredients` (`LoginPage` and `RegistrationPage` both redirect there), so a new user never sees the dashboard and its setup checklist.

**Subtasks:**
1. **`RequireAuth`:** pass `state={{ from: location }}`.
2. **Login and register:** go to `from`, or to the dashboard.
3. **Tests.**

### E9-6 · Bug · Dead and misleading controls (S)

**Description:**
- The footer links to `#privacy`, which doesn't exist.
- "Change email" looks clickable but does nothing.
- "Add a product" on an ingredient row looks like an action but is plain text.
- The empty recipe list's "Go to ingredients" competes with "Add recipe", and the search field shows with no recipes.
- An ingredient with no products shows two "Add product" buttons, one in the Products card and one under Costing status (ux #9, confirmed on 2026-12-18). At 1280px the Products card's button wraps onto two lines.

**Subtasks:**
1. **Footer:** real links for signed-in users; "How it works" and a `/privacy` page for signed-out users.
2. **"Change email":** hide it until it's built.
3. **"Add a product":** make it a real action.
4. **Recipe empty state:** one action, and no search field until recipes exist.
5. **ux #9:** keep one "Add product" button, on one line.

### E9-7 · Story · Keep search and filters in the URL (S)

**As a user,** I want a filtered list to survive a refresh, or be shareable as a link.

**Description:** The search and category filter on the Ingredients and Recipes pages go into the URL.

**Subtasks:**
1. **Ingredients page:** use `useSearchParams`.
2. **Recipes page:** the same.
3. **Tests.**

### E9-8 · Task · Move the remaining screens onto the shared components (M)

**Description:**
- Move the Stores page, the Account page, the dashboard panels and the ingredient search field onto the E1 components.
- Clear the remaining DESIGN.md §9 rows: off-palette colors, heading roles, label and control variants, `shadow-sm` cards, page spacing.
- On the dashboard, drop the store from "Latest prices", since the store picker already filters it (ux #12).
- On the dashboard, show counts as plain numbers: `OverviewPanels` passes `padded` to `CountUp`, so one recipe reads "01".

**Subtasks:**
1. **Stores page.**
2. **Account page.**
3. **Dashboard panels:** including the store picker, "Latest prices" and unpadded counts.
4. **Ingredients page search:** use `Input`, which gives it the `input-border` outline (Medium #8).
5. **Off-palette colors:** run the DESIGN.md §9 check until it prints nothing.

### E9-9 · Story · Login and registration polish (S)

**As a new user,** I want registration and login to be easy to move between and to get right.

**Description:**
- A show-password toggle.
- "Already have an account? Log in" on the registration page.
- "Log in" used consistently.
- On desktop, a split layout with a small receipt illustration.

**Subtasks:**
1. **Show password:** the toggle.
2. **Login link:** on the registration page.
3. **Wording:** use "Log in" everywhere.
4. **Desktop layout:** split, using the E1 components.
5. **Tests.**

### E9-10 · Task · Landing page fixes (S)

**Description:**
- Use one recipe name in both receipts.
- Make the third receipt show the main insight: "You paid $8.40 for the bottle; this recipe uses $1.68 of it."
- On phones, run the hero's fade from top to bottom.
- Decide whether `LandingBenefitsReceipt` stays, since it's currently imported but unused.

**Subtasks:**
1. **Recipe name:** the same in `Hero` and `LandingReceiptStory`.
2. **Third receipt:** rewrite `LandingBenefitsReceipt`, or remove it.
3. **Hero:** fade direction on phones.

### E9-11 · Task · Text and attribute sweep (S)

**Description:** The audit's remaining Low items:
- "..." instead of "…", and "Checking your session.." (two dots) in `RequireAuth`, shown on every full page load
- `tracking-wide` instead of the system's tracking values
- bold weights on monospaced text
- missing `name` and `autoComplete="off"` on fields that aren't for login
- long recipe titles without `text-balance`

**Subtasks:**
1. **Ellipses:** the files listed in audit Low, and `RequireAuth`.
2. **Tracking and mono weights.**
3. **Field attributes.**
4. **Recipe titles:** `text-balance break-words`.

### E9-12 · Bug · Nav counts go stale, and every page change downloads three full lists (M)

**Description:**
- `Header` fetches the full ingredient, recipe and store lists on every navigation (`location.key`), only to count them.
- So the counts only change when the page does. After adding a store on the Stores page, the nav still says "Stores 0" until you go to another page.
- Pages also fetch their own copies of the same lists. Over a couple of page loads, the click-through counted 11 store-list, 9 ingredient-list and 9 recipe-list requests. StrictMode runs effects twice in development, so a production build makes about half as many, which is still several per page.

**Why this design:** counting needs one small query, not three full lists, and the counts only change when the user creates or deletes something.

**Subtasks:**
1. **Counts endpoint:** returns the three counts in one query.
2. **Header:** loads the counts once per session, and refreshes them after a create or delete.
3. **Duplicate fetches:** measure them in a production build, and share the store list between the components that each fetch it.
4. **Tests.**

### E9-13 · Bug · Ingredient names are rewritten in title case (S)

**Description:**
- `ingredient.service.ts` saves every new name through `toTitleCase`, which lowercases it first: "Cocoa nibs" becomes "Cocoa Nibs", "BBQ sauce" becomes "Bbq Sauce", and "half-and-half" becomes "Half-And-Half".
- Shared ingredients use sentence case ("All-purpose flour"), so the user's own ingredients look different next to them.

**Why this design:** the title-casing also does a job. The unique indexes on `(user_id, name)` and `(name)` are case-sensitive, so it's what stops "onion" and "Onion" from both being saved. Case-insensitive indexes do that job without rewriting names.

**Subtasks:**
1. **Save names as typed:** trimmed, with repeated spaces collapsed.
2. **Database:** replace `uq_ingredients_private_name` and `uq_ingredients_shared_name` with indexes on `lower(name)`.
3. **Sort:** order ingredient lists by `lower(name)`. The dev database sorts by byte order, which title-casing hides today (see E9-14).
4. **Tests:** "BBQ sauce" stays as typed; "onion" and "Onion" can't both exist.

### E9-14 · Bug · The retailer list sorts capitals first and includes stores outside the US (S)

**Description:**
- `retailer.service.ts` orders retailers by `name`, and the dev database sorts by byte order: "BJ's Wholesale Club" comes before "Bashas'", and "CVS Pharmacy" before "Costco".
- 16 of the 112 seeded retailers don't operate in the US (Carrefour, Coles, Co-op Food, ICA, Loblaws, Marks & Spencer Food, Metro, Morrisons, REWE, Sainsbury's, Sobeys, Tesco, Waitrose, Woolworths, Mercadona, SPAR), while the store form only offers US states.

**Why this design:** the app is for US home cooks first, and the reference-data migration isn't committed or run on dev yet, so the retailers can simply be dropped from its seed.

**Subtasks:**
1. **Sort:** order by `lower(name)`.
2. **Seed:** remove the 16 retailers from `reference-data-2026-12.ts`, and update the count in its test.
3. **Tests.**

---

## E10. Build health, CI and release

**Description:** Get the build and tests green, add CI, lock down the internal services, then commit, deploy to dev and check everything end to end.

**Why this design:** this epic comes last per the work order. CI is cheap enough to move earlier if regressions start costing time.

**Done when:**
- Every repo builds and passes its tests in CI.
- All work is merged.
- Dev runs the new migrations and images.
- The end-to-end costing check passes.

### E10-1 · Bug · `npm run build` fails on TypeScript errors (S)

**Description:** `tsc -b` fails with `noUnusedLocals`:
- `Home.tsx` imports `LandingBenefitsReceipt` and never uses it.
- `LandingReceiptStory` infers literal types from `as const` data in two `useState` calls.

Vite's dev server doesn't type-check, which is why this hasn't shown up (B1).

- backend: two dynamic imports fail with TS2307 under NodeNext

**Subtasks:**
1. **Fix the errors:** remove or use the import (see E9-10), and type the `useState` calls as `number`.
2. **Check:** `npm run build` passes.

### E10-2 · Bug · Tests that fail on the current code (M)

**Description:** These tests already fail on the committed code:
- 4 backend session and cookie tests
- 9 frontend tests, 7 of them in RecipeWorkflow, Hero and ProductForm

Run the suites again after E1 to E9: some tests will have been rewritten, and new failures may appear.

**Subtasks:**
1. **Backend:** session and cookie tests.
2. **Frontend:** the remaining failures.
3. **Record:** a clean run of every suite.

### E10-3 · Task · Run the backend route tests without hand-set secrets (S)

**Description:** Four route test suites only load when `DATABASE_URL`, `API_SECRET` and `SESSION_SECRET` are set. Give the tests their own environment file with placeholder values.

**Subtasks:**
1. **Environment:** a test environment file and setup.
2. **Database tests:** use PGlite for the database-backed tests, as the migration tests already do.

### E10-4 · Task · CI for each repo (M)

**Description:** None of the four repos has CI. Add GitHub Actions for each:

| Repo | Checks |
|---|---|
| frontend | type check, build, tests, lint, DESIGN.md §9 color check |
| backend | build, tests |
| pricing-service | `dotnet build`, `dotnet test` |
| kroger-service | build |

**Subtasks:**
1. **Frontend workflow.**
2. **Backend workflow:** with a PostgreSQL service.
3. **pricing-service workflow.**
4. **kroger-service workflow.**
5. **Branch protection:** require the checks on `main`.

### E10-5 · Task · Only the backend can call the pricing and Kroger services (S)

**Description:** In `infra/dev/services.tf`, the pricing and Kroger Cloud Run services let anyone invoke them (`allUsers`), and rely only on a shared token. Allow only the backend's service account, and keep the token as a second check.

**Subtasks:**
1. **Permissions:** replace the `allUsers` invoker with the backend's service account.
2. **Backend calls:** send a Google-signed identity token.
3. **Check:** a direct call is refused; calls from the backend work.

### E10-6 · Task · Versioned images and a deploy script (S)

**Description:** Images are tagged `:dev` and `session-cookie-v1`, so Terraform can't tell when an image changed. Tag each image with its git commit, and script the build, push and apply.

**Subtasks:**
1. **Image tags:** pass them as Terraform variables.
2. **Deploy script:** build, push and apply for each service.
3. **Docs:** a short note in the repo's README.

### E10-7 · Task · Commit and merge the pending work (M)

**Description:** Commit the uncommitted work in the frontend, backend and pricing-service repos (conversion phases 0 to 2, plus everything since), update the submodule pointers, and bring the notes up to date.

**Subtasks:**
1. **Review and commit:** each repo on a feature branch, with a pull request.
2. **Root repo:** commit `DESIGN.md`, `notes/` and `skills-lock.json`; add `.playwright-mcp/` to `.gitignore`.
3. **Notes:**
   - Remove the gRPC `CheckConversions` mention from conversion-gaps-plan.md; gRPC has been removed.
   - Retire `worker-and-pricing.md`, whose worker no longer exists.
   - Mark `ux-fixes.md` and `frontend/issues.md` as replaced by Jira.
4. **Architecture diagram:** update it.
5. **Submodules:** update the pointers.

### E10-8 · Task · Dev release and end-to-end check (S)

**Description:** Deploy to dev, run every migration (including the shared-ingredient seed), and repeat the end-to-end costing check from conversion phase 2, extended with item weights and units.

**Subtasks:**
1. **Migrations:** run the migration job.
2. **Services:** deploy all three.
3. **End-to-end check:**
   - flour by volume
   - onion with refuse
   - "1 onion" against a 3 lb bag
   - "2 cloves garlic"
   - a substitute product
   - the register total
4. **Rollback:** write down the steps.

### E10-9 · Bug · The local pricing service starts with an empty USDA key (S)

**Description:** In `docker-compose.yml`, pricing-service's `environment:` set `USDA_FDC_API_KEY: ${USDA_FDC_API_KEY:-}`. An `environment:` entry overrides `env_file:`, so unless the key was exported in the shell, the container got an empty key and density search returned 503, even with the key in `.env.dev`.

**Status:** fixed on 2026-12-18 on the branch `fix/KAN-360-local-usda-key`. The line is removed, so the key comes from `.env.dev`; a recreated container has it with nothing set in the shell.

### E10-10 · Task · Seed reference data and the session table through migrations (S)

**Description:**
- Units, ingredient categories and retailers came from hand-run SQL files (`backend/data/*.sql`), so a new database had none.
- connect-pg-simple only created the session table in development, so a new production database had none and logins failed.

**Status:** done on 2026-12-18 on the backend branch `feat/KAN-377-reference-data-migration`, one commit per subtask.

**Subtasks:**
1. **Production session table.**
2. **Reference data file.**
3. **Migration.**
4. **Migration tests.**
5. **Shared ingredient test.**
6. **Remove the SQL seeds:** the README and the three files.

---

## Parked

These aren't proposed as epics now.

- **Per-recipe-line product pins and a strict "missing price" mode:** for businesses. E4-2 already reports whether the usual product was used, so either can be added later.
- **Preparation variants** (sifted, packed, chopped; conversion phase 6): the error is a few cents per cup. Revisit after E8.
- **Kroger price-sync worker and the live `soldBy` check:** the worker was removed, and Kroger usage is to stay at today's level.
- **A product catalog shared between users:** waits for a UPC source and more users. Moving to it later means merging products with the same UPC, which `uq_product_user_upc` keeps manageable.
- **Pantry tracking** and "I already have this": pantry counts go stale quickly.
- **Mixing stores within one recipe:** few home cooks split one recipe across stores.
- **Changing email:** needs password re-entry and a uniqueness check.
- **More than one currency:** today a product priced in another currency makes the whole recipe fail.
- **Renaming `ingredient_products`:** cosmetic.
