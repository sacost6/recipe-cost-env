# Recipe Cost: UX & visual design fixes

These are fixes for the UX and visual design issues found in the December 2026 frontend audit. Each section states the problem, then lists the fix as a checklist.

**Baseline:** frontend `42381fc`, backend `63b7e8f`. References name files and components rather than line numbers, because these files are changing quickly.

## Decisions these fixes assume

- **Audience:** built as a portfolio piece, to the standard of a real product for home cooks.
- **Devices:** phones (logging prices in the store) and desktop (planning recipes).
- **Scope:** backend changes are allowed.
- **Stores:** any retailer works. Kroger is an optional add-on for product search and live prices.
- **Visual style:** the "receipt" style extends to every screen, toned down on dense editing screens.
- **Stores at a time:** one "home store", built so that comparing stores can be added later.
- **Hosting:** Firebase Hosting in front of Cloud Run.

## Shared building blocks

Several fixes depend on the same three pieces. Build these first.

1. **Batch recipe pricing endpoint:** `GET /api/recipes/pricing?storeLocationId=`. It returns cost per serving, total, whether the cost is complete, and how many lines are missing, for every recipe in one request. It powers the recipe list, the dashboard, and the "price its ingredients" checklist.
2. **"Log a price" drawer:** one form you can open from anywhere. It fixes the nested price forms and gives phones a fast path for entering prices.
3. **Shared UI components and `lib/format.ts`:** these fix the two visual styles and the inconsistent formatting, and make the smaller fixes cheap.

## Suggested order

1. Shared components and format helpers
2. Stores
3. Cost visibility, using the batch endpoint
4. Price entry: the Kroger fix, editable prices, and the "Log a price" drawer
5. Onboarding
6. The remaining Medium and Low items

Automatic cost updates are simpler with a shared query cache (TanStack Query, still under consideration). None of these fixes requires it.

---

## Critical

### 1. Adding a store leads to a dead end

**Problem:** [StoresPage.tsx](../frontend/src/features/products/pages/StoresPage.tsx) is a placeholder, yet the dashboard's "Add a store" step and the product form's "Add or map a store" button both link to it. The only working way to create a store is a stripped-down form inside the price form. A complete [StoreLocationForm.tsx](../frontend/src/features/products/components/StoreLocationForm.tsx), with Kroger search and tests, isn't used anywhere.

**Fix:**

- [ ] Build the Stores page:
  - An "Add store" button opens `StoreLocationForm` in a `Drawer`.
  - Saved stores show as cards: retailer, short address, Kroger status, and number of prices recorded.
- [ ] Make the form work for any retailer. Ask for retailer and address first, and only show "Find this store on Kroger" for Kroger-family retailers.
- [ ] Move Kroger linking to the Stores page as a "Link to Kroger" action in each store card's ⋯ menu, reusing [KrogerStoreMappingForm.tsx](../frontend/src/features/products/components/KrogerStoreMappingForm.tsx).
- [ ] Remove the "Kroger price sync" list from every product's price panel ([ProductPricesPane.tsx](../frontend/src/features/products/components/ProductPricesPane.tsx)).
- [ ] Add a home store. The dashboard, recipe pricing and price entry all start from it.
- [ ] Make the "+ New store" option in [ProductPriceForm.tsx](../frontend/src/features/products/components/ProductPriceForm.tsx) open the same `StoreLocationForm`, and delete the stripped-down copy.
- [ ] Point the dashboard's "Add a store" step to `/stores?new=1` so the form opens right away.

**Backend** ([store_location.routes.ts](../backend/src/routes/store_location.routes.ts)):

- [ ] Let `PATCH /api/store-locations/:id` edit the address, not just `krogerLocationId`.
- [ ] Add `DELETE /api/store-locations/:id`. Block it, or require confirmation, when prices exist for that store.
- [ ] Add a `defaultStoreLocationId` field on the user, returned by `/api/auth/me` and editable.

### 2. The cost per serving is hidden

**Problem:**

- The dashboard only prices the most recently edited recipe. A fully priced recipe shows `$–.––` if a newer recipe is missing one price.
- The recipe list has no cost column.
- On the recipe page, cost sits below the ingredient editor behind a "Calculate cost" button, and goes stale when ingredient lines change.

**Fix:**

- [ ] Add the batch pricing endpoint (see Shared building blocks).
- [ ] [RecipeList.tsx](../frontend/src/features/recipes/components/RecipeList.tsx): switch to the card-list layout used by Ingredients. Show name, servings, and cost per serving on the right, or "3 of 4 priced" when lines are missing.
- [ ] Recipe detail ([RecipeDetailsPage.tsx](../frontend/src/features/recipes/pages/RecipeDetailsPage.tsx), [RecipePricingPane.tsx](../frontend/src/features/recipes/components/RecipePricingPane.tsx)):
  - [ ] Put a cost summary at the top: large cost per serving, total, and the store selector. On desktop it sits in a sticky right column; on phones it goes at the top.
  - [ ] Calculate the cost on load and after every line change, and remove the "Calculate cost" button.
  - [ ] Merge the pricing lines into the ingredient table, so each line shows its own cost.
  - [ ] Turn each pricing problem into a link that fixes it:
    - "No product → Add one" opens the ingredient with Add product already open.
    - "No price at Kroger · Cincinnati → Log price" opens the "Log a price" drawer.
    - "Needs density → Set conversion" opens the density section.
  - [ ] When lines are missing, show the partial cost labelled "At least $3.78 · 1 missing", not "Incomplete".
- [ ] Dashboard ([OverviewPage.tsx](../frontend/src/pages/OverviewPage.tsx), [OverviewPanels.tsx](../frontend/src/pages/OverviewPanels.tsx)): replace the single most-recent-recipe tile with "Your recipes at [store]". It lists every recipe with its cost and marks incomplete ones. A fully priced recipe always shows its number.

---

## High

### 3. The onboarding steps contradict each other

**Problem:**

- The landing page says recipe → store prices → total. The dashboard says ingredient → store → price → recipe.
- Once any recipe exists, step 3 depends on step 4.
- Later steps look locked even though nothing blocks them.
- "Set up your first recipe" stays up for users who already have recipes.

**Fix:**

- [ ] Start from the recipe, because people ask "what does my lasagna cost?", not "ingredient, product, price". The flow:
  1. Pick a home store.
  2. Add a recipe, creating its ingredients while typing them.
  3. The cost summary lists what's missing, and each item opens the "Log a price" drawer.
  4. The cost appears.
- [ ] Rewrite the dashboard checklist as "Pick your store → Add a recipe → Price its ingredients (3 of 5) → See the cost".
- [ ] Remove the fake locking. Every step stays clickable; only the next step is highlighted.
- [ ] Once a recipe exists, change the title to the specific task, e.g. "Finish costing Pesto spaghetti".
- [ ] Hide the checklist once one recipe is fully costed, or let users dismiss it.
- [ ] Update the landing page steps in [LandingReceiptStory.tsx](../frontend/src/components/LandingReceiptStory.tsx) to match word for word.

### 4. The Kroger price is silently dropped

**Problem:** In [ProductForm.tsx](../frontend/src/features/products/components/ProductForm.tsx), when Kroger's package size doesn't match a unit, the unit is left blank. Choosing the unit by hand clears the selected Kroger product, so the "$X will be recorded" price is never saved. Editing the brand, quantity or UPC drops it the same way.

**Fix:**

- [ ] Treat the Kroger match as separate from the form fields. Show it as a chip: "Kroger match: Barilla Spaghetti · $2.10 · ✕ Remove".
- [ ] Only remove the match when the user clicks Remove. Editing unit, quantity, brand or UPC keeps it.
- [ ] When the unit can't be read, show Kroger's raw size ("Kroger lists this as '16 oz box'. Pick the unit") and highlight the unit field.
- [ ] Teach `parsePackageSize` to read "16 oz box", "1 lb bag", "12 ct" and "2 × 8 oz".
- [ ] Next to the Save button, confirm what else gets saved: "Will also record $2.10 at Kroger · Cincinnati".
- [ ] Add a test for this path: pick a suggestion, choose the unit by hand, save, and check that the price was recorded.

### 5. Prices can't be edited or deleted

**Problem:** Prices can only be added. The backend only offers GET and POST ([product_prices.routes.ts](../backend/src/routes/product_prices.routes.ts)). A mistyped price permanently skews best price, trends, and recipe cost, because the latest price wins.

**Fix:**

- [ ] Backend: add `PATCH /api/product-prices/:priceId` and `DELETE /api/product-prices/:priceId`, limited to the owner's prices.
- [ ] Give each row in [ProductPriceList.tsx](../frontend/src/features/products/components/ProductPriceList.tsx) a ⋯ menu (`RowActionsMenu`) with Edit (in a `Drawer`) and Delete (`DeleteButton`).
- [ ] After saving a price, offer a 5-second Undo, which catches most typos without opening an edit form.
- [ ] Warn on outliers. If a price is more than double, or less than half, the last price at the same store, ask "That's 3× your last price. Save anyway?"

### 6. Common tasks force you to leave the page

**Problem:** You can't create a new ingredient from inside a recipe, so you lose your place. Recording a price means filling in a form inside an expanded row of the products table, which is unusable on phones.

**Fix:**

- [ ] Replace the ingredient dropdown in [RecipeIngredientsPane.tsx](../frontend/src/features/recipes/components/RecipeIngredientsPane.tsx) with a type-to-search box.
  - Its last option is "Create 'fresh basil'", which creates the ingredient and selects it.
  - Category can be set later.
- [ ] Build the "Log a price" drawer and make it reachable from the dashboard, from pricing-problem links on recipes, from the ingredient page, and as a main button on phones.
  - **Fields:** product (searchable, with a "new product" option), store (defaults to the home store), price, and date.
- [ ] Expanding a product in [ProductList.tsx](../frontend/src/features/products/components/ProductList.tsx) shows only its price history. "Add price" opens the drawer.
- [ ] Switch products from a table to the card-list layout so they work on phones.

### 7. The app uses two visual styles

**Problem:**

- Landing, dashboard and ingredients use the receipt style: Fraunces headings, DM Mono, scalloped paper and offset shadows.
- The recipe list and detail, the pricing section, login/register and Stores use generic cards, uppercase sans-serif table headers, and `slate-*`, `green-50` and `emerald-*` colours that don't fit the palette (25 uses).

**Fix:**

- [ ] Create shared components first:
  - `PageHeader`: serif heading, small monospaced info line, and action buttons.
  - `ReceiptCard`: two versions. The receipt look (scalloped edge, stamps, dotted lines) is only for summaries and totals. Dense editing screens use the plain card.
  - `ListRow`: the ingredient row layout, with a dotted line, a value on the right, and a ⋯ menu.
  - `StatusChip`: green (olive) for good, amber for needs attention, grey for neutral.
  - `Money`, `Field`, `Input`, `Select`, and `EmptyState`. Inputs always use the `input-border` outline.
- [ ] Move the recipe list and detail, the pricing section, login/register and Stores onto these components.
- [ ] Replace every `slate-*`, `green-50` and `emerald-*` class with theme colours from [index.css](../frontend/src/index.css). Add a CI grep check so they don't come back.
- [ ] Login and register:
  - [ ] On desktop, split the page and show a small receipt illustration on one side.
  - [ ] Add a show-password toggle.
  - [ ] Use "Log in" consistently.
  - [ ] Add "Already have an account? Log in" to [RegistrationPage.tsx](../frontend/src/features/users/pages/RegistrationPage.tsx). There's currently no way back to login.

---

## Medium

### 8. The density messages contradict each other

**Problem:** For an ingredient that a recipe measures in cups, the sidebar on [IngredientDetailsPage.tsx](../frontend/src/features/ingredients/pages/IngredientDetailsPage.tsx) says "Needs density". Meanwhile [IngredientDensityPane.tsx](../frontend/src/features/ingredients/components/IngredientDensityPane.tsx) says "Optional · only needed if recipes use cups or spoons" and stays collapsed. The density section is never told how the ingredient is used.

**Fix:**

- [ ] Work out the status once on the page, `confirmed | needed | optional`, based on whether any recipe measures the ingredient by volume. Pass it to both the sidebar and the density section.
- [ ] When the status is `needed`, open the density section automatically and title it, e.g. "Needed: Pesto spaghetti measures this in cups", with an amber "Needed" chip.
- [ ] When the status is `optional`, show a grey "Not needed" chip.

### 9. Two "Add product" buttons on the same screen

**Problem:** An ingredient with no products shows one "Add product" in the Products empty state and another in Costing status. On phones, the costing summary appears last.

**Fix:**

- [ ] With no products, keep the main button in the Products empty state. Costing status just says "No price yet. Add a product to start."
- [ ] Keep "Add a price" in Costing status when products exist but have no price, because it's a different action.
- [ ] On phones, show the summary first, as a compact line under the page heading.

### 10. Prices are shown per gram

**Problem:** Values like `$0.0046/g` are the headline number on every ingredient row. People compare prices per lb, per oz, or per 100 g.

**Fix:**

- [ ] Add a units setting (US or metric) on the Account page, defaulting to US.
- [ ] Display unit prices in human units:
  - weight: $/lb (metric: $/kg)
  - volume: $/fl oz (metric: $/L)
  - count: $/each
- [ ] Change only the display in `formatUnitPrice` ([unitPricing.ts](../frontend/src/features/products/utils/unitPricing.ts)). The best-price comparison already uses base amounts. For example, $0.0046/g becomes $2.10/lb.

### 11. The recipe edit form opens inline at the top of the page

**Problem:** In [RecipePage.tsx](../frontend/src/features/recipes/pages/RecipePage.tsx), clicking Edit on a recipe further down opens the form out of view. Ingredients already moved to the `Drawer`; recipes didn't.

**Fix:**

- [ ] Move recipe create and edit into the `Drawer`.
- [ ] Give the instructions editor "Write / Preview" tabs instead of side-by-side panes, which are too cramped in a drawer.
- [ ] Remove `aria-live` from the instructions preview, which makes screen readers re-read it on every keystroke.
- [ ] After creating a recipe, open its page with the ingredient search box focused.

### 12. Inconsistent formatting, repeated store names, the greeting, and the landing page

**Fix:**

- [ ] Create `lib/format.ts` with `formatMoney(amount, currency)` and `formatStoreLabel(store, 'short' | 'long')`.
  - [ ] Delete the four local store formatters and the separate money formatters.
  - [ ] The recipe page's `USD 3.78` becomes `$3.78`.
- [ ] Dashboard "Latest prices": drop the store from each row, since the store picker already filters them. Show product, price, change and date.
- [ ] Greeting:
  - [ ] Add an optional display name, stored on the user and editable on the Account page.
  - [ ] When it isn't set, say "Good evening." Never build a name from the email address.
- [ ] Landing page:
  - [ ] Use one recipe name in both receipts ([Hero.tsx](../frontend/src/components/Hero.tsx), [LandingReceiptStory.tsx](../frontend/src/components/LandingReceiptStory.tsx)).
  - [ ] Change the third receipt ([LandingBenefitsReceipt.tsx](../frontend/src/components/LandingBenefitsReceipt.tsx)) to show the app's main insight: "You paid $8.40 for the bottle; this recipe uses $1.68 of it."
  - [ ] On phones, make the hero's background fade run top to bottom, so the subheading sits on a near-solid background.

---

## Low

- [ ] **Ingredient names cut off on phones:** in [IngredientRow.tsx](../frontend/src/features/ingredients/components/IngredientRow.tsx), hide the dotted line below the `sm` breakpoint and let names wrap to two lines instead of truncating.
- [ ] **Invisible ⋯ menu:** in [RowActionsMenu.tsx](../frontend/src/components/RowActionsMenu.tsx), show the ⋯ button at about 60% opacity at all times, rising to 100% on hover, instead of hiding it completely.
- [ ] **"Change email" looks clickable but does nothing:** hide it on [AccountPage.tsx](../frontend/src/pages/AccountPage.tsx) until it's built. Building it needs password re-entry and a uniqueness check on the backend.
- [ ] **Dead footer links:** in [Footer.tsx](../frontend/src/components/Footer.tsx), signed-in users get links to real pages. Signed-out users get "How it works" and a real `/privacy` page.
- [ ] **Redirect after login:** after logging in or registering, return to the page the user was trying to reach (`location.state.from`), or go to the dashboard. [RequireAuth.tsx](../frontend/src/features/users/components/RequireAuth.tsx) needs to pass that page along.
- [ ] **"cup (cup)":** show only the unit abbreviation in tables and keep the full name in dropdowns ([RecipeIngredientsPane.tsx](../frontend/src/features/recipes/components/RecipeIngredientsPane.tsx)).
