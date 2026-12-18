# Recipe Cost: plan for closing unit conversion gaps

This plan closes the gaps that stop recipe lines from being costed when a recipe measures an ingredient differently from how its products are sold. Each phase lists what it closes, the work as a checklist, and how to tell it is done.

**Baseline:** frontend `e14e1e5`, backend `6a49c55`, pricing-service `96b2d31`, plus the uncommitted density work listed under [Already done](#already-done). The research behind this plan used USDA's SR Legacy and SR28 downloads and the live FoodData Central (FDC) API in December 2026.

## Decisions

- **Shared defaults:** global ingredients (no owner) get default densities and item weights seeded from USDA. Users can override them with their own values and revert to the default.
- **Item size:** "1 onion" defaults to medium. The user can change the size for the ingredient, and for a single recipe line.
  - Where USDA has no medium, the default is the size that gives the higher cost, because overstating a cost is the safer error for pricing. Which size that is depends on which side of the conversion the weight sits:
    - **The recipe counts items and the store sells by weight** ("1 lemon" against a bag sold by the pound), which is the common case: the larger size.
    - **The store sells the item itself and the recipe uses part of it** ("2 stalks" against a celery bunch sold each, or "100 g lemon" against lemons sold each): the lighter weight, because a heavier item makes each part cheaper.
  - Eggs default to large, the size US recipes assume.
- **Refuse:** cost includes only the waste that's in what you buy.
  - **USDA's figure matches how the item is sold:** use it. This is most produce, including pineapple, which is sold with its crown.
  - **The store already removed the waste:** refuse is 0. This covers shelled almonds and skinless chicken thighs, and USDA portions that already describe the whole item, like eggplant and whole potatoes.
  - **Partly trimmed produce** (broccoli crowns, cauliflower heads): use the USDA Food Buying Guide's figure for the form sold. Until one is sourced, these get no shared default, so recipes prompt the user for density.
  - **Which recipe amounts are edible:** refuse is applied once, where an amount of edible food becomes an amount to buy. What a line's amount describes decides this, not the route it converts through.
    - **Volume is always edible**, because a whole onion doesn't fit in a cup. This includes the ingredient's own volume-to-weight conversions, which are skipping refuse today.
    - **Count is always the whole item.** Item weights are stored as purchased, so refuse is already in them.
    - **Weight is as bought by default**, as US home recipes write it ("1 lb carrots, peeled"). A line can mark its weight as trimmed ("300 g peeled potatoes"), and then refuse applies.
    - **Not one rule for every unit:** refuse on every unit would count it twice for "1 onion", and on none would price "1 cup diced onion" 10% low.
- **"ea" lines:** no review prompt when specific item units (clove, head, bunch, stick, slice, stalk) ship. They ship before release, so no real recipe will have old "ea" lines to review.
- **Product-level data:** a product's own label values (from USDA Branded Foods) are only used after the user confirms them.
- **Kroger:** no new Kroger API usage. See [Kroger dependency](#kroger-dependency).

## The gaps

| Gap | Example | Phase |
|---|---|---|
| The USDA parser drops standard-reference (SR Legacy) cup portions, which sit in `modifier`, and survey (FNDDS) portions, which have `amount` 0 | All-purpose flour offers no volume portion, so "1 cup flour" can't be costed against a bag sold by weight | 1 |
| USDA gram weights are for the edible part only (refuse) | A medium banana is 118 g peeled but 184 g as bought, so costing on 118 g is 36% low | 2 |
| Ingredient conversions don't chain through standard units | A cup-to-gram conversion doesn't price a product sold in pounds | 2 |
| Count against weight or volume | "1 onion" against a 3 lb bag; "1 can tomatoes" against a 28 oz can | 3 |
| Refuse follows the route, not what the amount describes | "1 cup onion" skips refuse when the ingredient has its own cup-to-gram conversion; "300 g peeled potatoes" can't be marked as trimmed | 3 |
| Item units the app can't express, and silent mis-costs | "2 cloves garlic" entered as "2 ea" is priced as 2 heads | 4 |
| Foods with no usable USDA volume portion | Foundation entries list only a serving size; Branded data isn't searched | 5 |
| One density per ingredient | Packed and loose brown sugar share a value | 6 |

## Already done

Uncommitted in the frontend, backend and pricing-service submodules:

- [x] The pricing calculator reports `densityNeeded` when a priced product was skipped for lack of density, including when the line was still costed from another product.
- [x] The recipe builder opens a density drawer from the line instead of linking away. Lines that were costed without some products say so.
- [x] The ingredient page shows the density section. Its status (confirmed, needed, not needed) is based on actual weight/volume mismatches and the ingredient's own unit conversions, using the same rule as the calculator.

## Phase 0: settle the unknowns

Small. No Kroger calls.

- [x] Find the rule that turns stored product UPCs (13 digits, from Kroger) into USDA Branded `gtinUpc` values. See [UPC rule](#upc-rule).
- [x] Save USDA responses for flour, milk, onion, butter and brown sugar as test fixtures: `pricing-service/Tests/Fixtures/Usda/`. Its README lists what each one shows and what phase 1 should return from it.
- [x] Pick a USDA food and portion for each shared ingredient: `backend/data/ingredient_defaults/`, 70 ingredients.
- [x] Apply the item size and refuse decisions to the draft defaults.
- [x] Settle the last 4 review rows with other sources. The README in that folder has the details.
  - Garlic is minced, at 5 g per teaspoon, from USDA's survey data and 85 jar labels.
  - White bread is 28 g per slice, from USDA's survey data and 173 labels.
  - Chicken breast keeps USDA's 272 g.
  - Celery gets a stalk unit and a 1 lb bunch, from store listings.

### Phase 0 results

All 41 USDA calls used the project's key. None went to Kroger.

**The dev database has no shared ingredients.** It holds 3 private ingredients, 3 products, no UPCs and no densities. So:

- Shared defaults need shared ingredients to exist first. Phase 2 now includes creating them.
- The UPC rule couldn't be checked against stored UPCs. It was checked against 1,000 of USDA's Kroger-brand records instead.

**The current parser finds 1 volume portion in the 13 saved food records.** It's Foundation whole milk's cup. Once SR Legacy `modifier` and FNDDS descriptions are read, it should find 23. FNDDS records have no `amount` at all, and some FNDDS descriptions name a unit without being that size, such as "Guideline amount per fl oz of beverage" (2.5 g).

**USDA's search ranking doesn't surface staples.** Searching "flour" puts all-purpose flour 107th of 165, and "milk" puts SR Legacy whole milk 200th of 463. The client shows only the first 25. Search results carry portions only for FNDDS foods.

**Portion IDs match.** SR Legacy portion IDs in the bulk download match the ones the API returns, so seeded defaults fit the existing `ingredient_densities` columns.

#### UPC rule

Kroger's 13-digit ID is a GTIN-14 without its check digit.

To look a product up in USDA:

1. Append the GS1 check digit to get the GTIN-14. For example, `0001111088318` becomes `00011110883186`.
2. Search Branded Foods with three forms in one query, because USDA stores some UPCs differently:
   - The 12-digit UPC-A, which is 93% of records: `011110883186`.
   - The 11 digits without the check digit, 2.5%: `01111088318`.
   - The 13-digit EAN form, 4%: `0011110883186`.
3. USDA matches any of the forms exactly. If the same UPC returns more than one record, use the most recent `publishedDate`.

Evidence:

- 983 of 1,000 Kroger-brand records in USDA start with Kroger's company prefix `011110`.
- The stored Kroger ID matches that prefix under this reading. Read the other way, as a leading 0 plus a complete UPC-A, its prefix would be `001111` and its last digit would fail the check-digit test.
- USDA search finds a known UPC exactly.

The Kroger sugar from the frontend tests isn't in USDA's data, so no product has yet been matched end to end.

IDs with only 4 or 5 significant digits are produce codes (PLUs), not UPCs. Skip the lookup for those.

## Phase 1: make density work

Small. Can ship on its own. No Kroger calls.

- [x] Parser: use `modifier` when `measureUnit` is "undetermined" (SR Legacy), and show it as the portion's label ("cup, sifted").
- [x] Parser: when `amount` is missing (FNDDS), read the quantity from the description, including fractions ("1/4 cup"). Only accept descriptions that start with a quantity and a unit, so "Guideline amount per fl oz of beverage" is skipped.
- [x] Search: show each food's dataset. Request 200 results (still one call) and rank them locally, so "Flour" doesn't open with arrowroot and carob. Rank SR Legacy foods with volume portions first, using the bundled SR Legacy portions, since search results don't include them.
- [x] Add a test project under `pricing-service/Tests/`, and tests built from the saved fixtures.

**Done when** all-purpose flour (FDC 168894) offers "cup, 125 g" and 1 cup of flour against a 5 lb bag is costed as 125 g of the bag. Met: the tests check both, and so did a live check through the running service.

### Phase 1 results

- **Portions:** the 13 fixture foods went from 1 volume portion to 23. Labels include the amount: "1 cup, chopped", "0.5 cup, diced", "1 tsp packed". FNDDS labels are USDA's description ("1 cup, NFS").
- **Dataset:** the density drawer already showed each food's dataset and FDC ID, so it didn't change.
- **Search** asks USDA for 200 results in one call, ranks them, and returns the first 25. The order:
  1. Staples: the 54 foods in `backend/data/ingredient_defaults/densities.csv`. A staple whose name matches the query comes first, the closest name first. If USDA didn't return it, it's added: long-grain rice isn't in the top 200 for "rice".
  2. Foods that contain every query word.
  3. Foods that aren't branded or prepared (fast food, restaurant food, baby food, snacks, meals).
  4. Foods that aren't cooked, unless the query says so.
  5. Foods with a volume portion. SR Legacy uses the bundled portion data. FNDDS uses the portions in the search result.
  6. Fewer other words before the query words.
  7. SR Legacy before the other datasets, then USDA's order.
- **Staples weren't in this phase's plan.** I added them because ranking alone can't fix flour or milk, and the reviewed defaults were ready. The list grows as `densities.csv` grows.
- **Bundled data:** `pricing-service/Integrations/UsdaSearchData.json`, 40 KB and built into the service. It holds the 3,200 SR Legacy foods with a volume portion, and the staples. Rebuild it whenever `densities.csv` changes: `python -I pricing-service/scripts/build_usda_search_data.py <sr-legacy-csv-dir>`.
- **Ranking measured on 17 saved searches** of 200 results each, for staples such as flour, milk, sugar and rice. This counts where the food chosen in `densities.csv` lands:

  | Order | First | In the top 5 |
  |---|---|---|
  | USDA's own | 2 of 17 | 9 of 17 |
  | Ranking without staples | 9 of 17 | 13 of 17 |
  | Ranking with staples (shipped) | 17 of 17 | 17 of 17 |

  Without staples, all-purpose flour and whole milk fall below the first 25. They tie with arrowroot flour and sheep's milk on every rule, and USDA lists them 107th and 200th. Ingredients that aren't staples get the middle row, which is better than USDA's order but still often needs the user to pick.
- **Tests:** `pricing-service/Tests/`, xUnit, 59 tests. They cover the parser on every fixture, the parser traps, search order, and flour costing: 1 cup against a 5 lb bag at $10.00 costs $0.55, which is 125 g of 2,268 g.
- **Live check** through the running service: "flour" opens with all-purpose flour, "rice" opens with the added long-grain rice, flour offers "1 cup" at 125 g, and FNDDS garlic offers "1 teaspoon" at 5 g.
- **Fixed after phase 1:** the drawer showed a density with every decimal the service sends (0.5283441047162968307597998432 g/mL). It now rounds to 3 places (0.528 g/mL), in the drawer and on the ingredient page.

## Phase 2: one conversion engine and shared defaults

Medium. Phases 3 to 5 build on it.

- [x] Calculator: convert through one unit graph that covers standard same-type conversions, the ingredient's own conversions, density and, from phase 3, item weights. The backend sends the full list of units.
- [x] Calculator: for each skipped product, report what was missing (density, item weight, or no route) instead of a single flag.
- [x] Refuse: bundle the SR28 refuse table (about 7,800 rows, unchanged since 2018). FDC's API still returns each food's `ndbNumber` (flour is 20081), so the two join directly. Store density as edible g/mL plus a refuse percentage the user can change. Existing densities start at 0% refuse, so their costs don't change.
- [x] Shared ingredients: create the reviewed list from `backend/data/ingredient_defaults/` as shared ingredients (`user_id` NULL). None exist today.
- [x] Shared defaults: allow density rows with no owner for shared ingredients, seeded from `densities.csv`. Pricing uses the user's own value, then the shared default.
- [x] A store-independent "what does this ingredient need" check in the pricing service, so the ingredient page stops copying calculator rules (`frontend/src/features/ingredients/utils/densityStatus.ts` does today).

**Done when** a cup-to-gram conversion prices a product sold in pounds, "1 cup chopped onion" includes onion's 10% refuse, a global ingredient like flour is costed by volume with no setup, and the ingredient page and recipe builder can't disagree. Met: tests check each one, and so did an end-to-end run on a real PostgreSQL with the running pricing service (below).

### Phase 2 results

- **Unit graph** (`pricing-service/Application/UnitGraph.cs`): each unit links to its measure's base (grams, millilitres or count). The ingredient's own conversions work in both directions, and a density links millilitres to grams. Routes are tried in order:
  1. Standard: the same unit, or the same measure.
  2. The ingredient's own conversions, chained through standard units, so a cup-to-gram conversion reaches pounds.
  3. Density.

  The backend now sends every unit, not only the ones on the line and its products.
- **Skipped products:** each priced product a line can't reach is listed with what's missing:
  - `density`: a density would link the units.
  - `item_weight`: the weight of one item would (phase 3).
  - `route`: nothing would.

  The backend still returns `densityNeeded`, now worked out from that list, so the recipe builder's prompts didn't change. Products with no price aren't listed.
- **Refuse:**
  - `pricing-service/Integrations/UsdaRefuseData.json` (79 KB, built into the service) holds the 1,944 SR28 foods with refuse above 0, by NDB number. The other foods have none. Rebuild it with `python -I pricing-service/scripts/build_usda_refuse_data.py <sr28-dir>`.
  - Density suggestions now include `ndbNumber`, `refusePercent` and `refuseDescription`. Only SR Legacy foods have an NDB number, so survey (FNDDS) and Foundation foods get 0%.
  - `ingredient_densities` gains `refuse_percent` (0 up to 99.99) and `refuse_description`. Existing densities get 0%, so their costs don't change.
  - Pricing adds refuse only when it converts by density. The ingredient's own conversions are taken as written. Phase 3 changes this; see the refuse decision.
- **Shared ingredients and defaults:**
  - Migration `1793800000000-SharedDensitiesAndRefuse` allows density rows with no owner, at most one per ingredient, and adds the refuse columns.
  - Migration `1793900000000-SeedSharedIngredientDefaults` creates the 70 shared ingredients and 54 densities from `backend/src/migrations-v2/data/shared-ingredient-defaults-2026-12.ts`, which is generated from `densities.csv` (see the README in `backend/data/ingredient_defaults/`).
  - Every user's ingredient list now includes the 70 shared ingredients. In the dev database, the private "Sugar" and "Milk" don't clash with the shared names ("Granulated sugar", "Whole milk"), but they'll appear side by side.
  - Users still can't change a shared ingredient or its conversions. For a density, they save their own, which takes precedence.
- **Density API** (backend):
  - `GET /api/ingredients/:id/density` returns the user's own density, or else the shared default, with `source` (`user` or `shared`) and `hasSharedDefault`. Recipe pricing uses the same order.
  - `PUT` takes an optional `refusePercent`. Without it, USDA's refuse is saved.
  - New `PATCH` changes the refuse. On the shared default it saves a copy as the user's own, so the default stays as USDA gives it.
  - `DELETE` removes only the user's own density, and the default applies again.
- **Conversion check:**
  - The pricing service answers `POST /v1/pricing/conversion-check` (and gRPC `CheckConversions`): for one ingredient and a list of unit pairs, the route each pair takes or what it's missing. It uses the pricing graph, with no store or prices.
  - The backend's `GET /api/ingredients/:id/conversion-check` pairs the user's recipe lines for the ingredient with their products and asks the pricing service.
  - The ingredient page uses it instead of its own copy of the rules and one request per recipe. The density status gains "USDA default", and "Couldn't check" for when the pricing service can't be reached.
- **Density editor:**
  - Shows refuse with USDA's description: "Refuse 10% · Stem ends, sprouts and defects".
  - Confirming a USDA match has a refuse field that starts at USDA's figure. Use 0 for food bought already trimmed.
  - A saved density has "Change refuse". The shared default is labelled "USDA default". When a default exists, the user's own density offers "Use USDA's default" in place of "Remove conversion".
- **Tests:**
  - Pricing service: 89 (from 59). They cover the graph, the calculator's routes and skipped products, the conversion check, request parsing, and refuse data.
  - Backend: 47 new. These cover the density service, the conversion check, the pricing client and the density schemas. Seven of them run the two migrations up and down against a throwaway PostgreSQL when `PRODUCT_TEST_DATABASE_URL` is set; they passed against PGlite, a WebAssembly build of PostgreSQL.
  - Frontend: the density status tests now work from check results. New ingredient page tests cover the USDA default, changing refuse, going back to the default, and a failed check.
- **End-to-end run:** the backend's own services ran on PGlite with every migration, calling the running pricing service, at a test store:

  | Recipe line | Product | Cost | How |
  |---|---|---|---|
  | 1 cup all-purpose flour (shared) | 5 lb, $3.29 | $0.18 | Shared default density: 125 g |
  | 1 cup onion (shared) | 3 lb, $2.99 | $0.39 | Shared default: 160 g edible plus 10% refuse is 177.8 g |
  | The same, refuse changed to 0 | 3 lb, $2.99 | $0.35 | The user's own copy. The default was unchanged, and deleting the copy brought back $0.39. |
  | 1 cup cane sugar (private, 1 cup = 200 g) | 4 lb, $3.29 | $0.36 | Its own conversion, then grams to pounds |
  | 1 cup cocoa nibs (private, no density) | 1 lb, $9.99 | Not costed | Product skipped: missing density |

  The conversion check gave the same answer for each ingredient: density, conversion, missing density.
- **Schema:** after every migration, TypeORM finds nothing to change for the new columns, index and check. Its other differences (foreign key names and three indexes the entities don't declare) were there before.
- **Not fixed:**
  - The recipe builder still prompts only for density. Products skipped for an item weight get a prompt in phase 3.
  - Failures that the committed code has too:
    - 4 backend session and cookie tests.
    - 9 frontend tests (7 in RecipeWorkflow, Hero and ProductForm).
    - 3 TypeScript errors in the landing page files.
    - 4 backend route suites only load when `DATABASE_URL`, `API_SECRET` and `SESSION_SECRET` are set. With placeholder values they pass.

## Phase 3: item weights

Medium to large.

- [ ] Calculator: give the unit graph two weight nodes, edible grams and grams as bought, joined by one refuse edge, in place of the refuse folded into density. Density and the ingredient's own volume-to-weight conversions join edible grams. Weight units, products and item weights join grams as bought. Do this before the count edges, so they're added to the right node once.
- [ ] Recipe line: "Weighed after peeling or trimming" on weight lines, shown only when the ingredient's refuse is above 0. A marked line starts at edible grams. Lines start unmarked.
- [ ] Data: `ingredient_item_weights`, holding either "1 each is one whole package" or a weight in grams as purchased, with its source (USDA portion and refuse, or typed). Shared defaults for global ingredients, with per-user overrides.
- [ ] USDA: offer SR Legacy per-item portions (sizes, slices, sticks) with refuse applied and shown. The default size follows the item size decision.
- [ ] Calculator: count → grams → the package unit, through density when the package is sold by volume. Report `itemWeightNeeded` like `densityNeeded`.
- [ ] Calculator: where an ingredient has no medium and the line doesn't name a size, apply the size decision by direction. Use the larger size when the recipe counts items, and the lighter weight when the product is sold by the item.
- [ ] Recipe builder: show the assumption on the line ("priced as medium, 122 g · change"). Let a line pick a different size, which overrides the ingredient's default for that line only.
- [ ] Recipe builder: "Can't convert ea…" opens a drawer offering one whole package, a USDA size, or typed grams.
- [ ] Ingredient page: an "Item weight" section next to density, with the same status rules.

**Done when** "1 can tomatoes" against a 28 oz can costs one can, "1 onion" against a 3 lb bag costs about 122 g of it, "1 large onion" on one line costs 167 g, and a medium banana is priced on 184 g. "1 cup onion" costs the same through USDA's density and through the ingredient's own cup-to-gram conversion, and "300 g onion" marked as trimmed is priced on 333 g.

**Known weak spots in USDA's per-item data**, from a sample of 41 ingredients that recipes usually count:

- 30 portions fit well. 9 need care. 2 (shallots, bay leaves) have none.
- **Avocado:** pick the right entry. All varieties come to 272 g as purchased; the California entry is 203 g.
- **Canned tomatoes:** "1 can" is 190 g, which matches no real can. Use the package option instead.
- **Chicken:** a breast is one fixed "piece" of 272 g. The thigh's 25% refuse is skin and fat, which is wrong for skinless thighs.
- **Eggplant:** the portion already describes the whole vegetable, so dividing by refuse overcounts.
- **Broccoli, ginger and herbs:** broccoli is listed as a stalk rather than a crown, ginger only as slices, and herbs in sprigs rather than bunches.

## Phase 4: item units

Small.

- [ ] Add count units: clove, head, bunch, stick, slice, and stalk (also called a rib).
- [ ] Item weights per ingredient and unit: garlic clove 3 g from USDA, with the head entered by the user; celery stalk 40 g from USDA and bunch 1 lb from store listings.
- [ ] Calculator: convert count to count by multiplying only between "ea" and "doz". Specific units such as clove and head go through grams.

**Done when** "2 cloves garlic" against garlic sold by the head is priced by weight.

## Phase 5: product-specific data

Medium.

- [ ] Look up USDA Branded Foods by UPC with one search per product, using the [UPC rule](#upc-rule). This returns the label serving ("0.5 cup, 121 g", "1 slice, 28 g") and the package weight ("14.5 oz/411 g"). Cache the results. The fixtures in `pricing-service/Tests/Fixtures/Usda/branded/` cover a match, two records for one UPC, and no match.
- [ ] Offer the label values as a suggestion on the product. Apply them only after the user confirms. Confirmed product values override the ingredient's values for that product in pricing.
- [ ] Add Branded data to density search for foods with no usable SR Legacy or Foundation portion.
- [ ] Products without a UPC fall back to searching by name.

**Done when** a product with a UPC can confirm a label density or slice weight in one step, and foods that only have Foundation data still have a route.

## Phase 6: preparation variants (optional)

Small to medium. Wait until after phase 5.

- [ ] Allow more than one density per ingredient (sifted, packed, chopped), and let a recipe line pick one, using the per-line override from phase 3.

The error is a few cents per cup, and confirmed product values may make this unnecessary.

## Order

Phases 0 and 1 can start now. Phase 2 comes before 3, and 3 before 4. Phase 5 needs phases 0 and 3. Phase 6 is last, if at all.

## Kroger dependency

This plan adds no Kroger API calls. All conversion data comes from USDA bulk downloads, the FDC API and the user.

- Pricing never calls Kroger. The pricing-service files `Integrations/KrogerClient.cs` and `Workers/PriceRefreshWorker.cs` are empty today.
- Today the backend calls Kroger, through `kroger-service`, only when a user searches for stores, searches products, or looks up a product by UPC. This plan leaves that unchanged.
- **Phase 5 and UPCs:** label lookups need a UPC, and most stored UPCs came from Kroger product searches. Those searches already happen; a UPC typed by hand works the same, and products with no UPC fall back to name search.

**Deferred until Kroger usage expands:**

- [ ] One live request for a produce item sold by weight, to learn what `soldBy` and `regularPerUnitEstimate` mean. Kroger's reference lists both fields but doesn't define them, and `notes/kroger-api-feasibility.md` already recommends using package price and size over per-unit estimates.
- [ ] If the estimate turns out to be Kroger's price for one item of produce, keep it in `kroger-service` and offer it as an item-weight source for that store.

## Sources

- [USDA FoodData Central downloads](https://fdc.nal.usda.gov/download-datasets) and [API guide](https://fdc.nal.usda.gov/api-guide)
- [SR28 ASCII files, with refuse percentages](https://www.ars.usda.gov/ARSUserFiles/80400535/DATA/SR/sr28/dnload/sr28asc.zip)
- [USDA Food Buying Guide](https://foodbuyingguide.fns.usda.gov/Appendix/DownLoadFBG): as-purchased yields, available only as a web tool and PDFs; useful for spot-checking defaults
- [Kroger Products API reference (community copy)](https://www.val.town/embed/x/bgschiller/personalShopper/docs/kroger-products.md)
