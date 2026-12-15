# Agent log

Add a dated entry each time you work with your AI coding agent, with the newest entry at the bottom. Each entry records what you asked the agent, what it produced, and what you checked or changed. Paste your key prompts in exactly as you typed them. Include at least one time the agent got something wrong, and how you caught it.

Copy this outline for each entry:

```markdown
## YYYY-MM-DD: What you worked on

- **Asked:** "Paste your prompt here."
- **Agent produced:** What it made or changed.
- **Checked or changed:** How you checked it, and what you fixed.
```

```markdown
## 2026-11-18: Adding a City Median Price Range Table

- **Asked:** "Red AGENTS.md and docs/data_description_sheet.md first. Then replace the placeholder index.html with a page that shows the median sale price for each city, computed from data/college_town_home_sales.csv. Leave out sales under $10,000 and state that rule on the page."
- **Agent produced:** Copilot added a new page to my website, filtering the dataset to sale prices >= 10,000, grouped it by city and state, then calculated their medians.
- **Checked or changed:** No edits were made. This was to ensure that Copilot actually pushed changes to the website.
```

```markdown
## 2026-11-18: Adding Filter Bars

- **Asked:** "Read AGENTS.md and docs/data_description_sheet.md first. Our goal is to then add to index.html a new page that adds a dashboard based on the data found in data/college_town_home_sales.csv. First, work on the filter control bars. It should allow the user to view all 11 campuses at once or filter them up to one market location. It should also add a subtitle noting any data cleaning things the user applies."
- **Agent produced:** Copilot updated the page to have two dropdown selections - one which selected a campus and another which selected specific cities. Selecting a campus limited city selection options.
- **Checked or changed:** Changed the multiple choice selection to drop down menus for cleaner look on webpage and easier navigation.
```

```markdown
## 2026-11-18: Adding Summary Cards

- **Asked:** "Next, we want to work on adding high-level summary cards (KPI rows). They should line up across the top of the page and dynamically update based on the campus or city that the user selected. They should be based on the Median sale price, the total homes sold, the median price per square foot (or median square footage), and the most expensive vs. most affordable city. Each metric card should be stylized together as a unit, but each metric should have it's own card (four in total)."
- **Agent produced:** Copilot updated the page to have four summary cards for Median Sale Price, Total Homes Sold, Median Price/Sq.Ft, and Most Expensive vs. Most Affordable City.
- **Checked or changed:** Updated Most Expensive vs. Most Affordable City card to include Market Range.
```

```markdown
## 2026-11-18: Adding Main Grids

- **Asked:** "Next, we want to work on the main grid. This comes in three total elements.

The first is the campus price comparison, which should be a horizontal bar chart. It should rank all 11 universities or 18 cities from highest to lowest median sale price so that users can see immediately where Champaign-urbana sits in comparison to other college towns.

The second is the price trends over time, which should b e a line chart. This should show how median price sales have changed by year or season across the data set. This will help users quickly spot market spikes or cooling periods.

The third and last is the home size vs the sale price, which should be a scatter plot. This should plot the suqare footage against the sale price to show relationships between property size and cost, as well as quickly highlight outliers to the user."
- **Agent produced:** Copilot updated the page to have three different visualizations that displayed data based on the dropdown filter bars.
- **Checked or changed:** Nothing was changed for this one.
```

```markdown
## 2026-11-18: Updating the Table for Interactivity

- **Asked:** "The last step, the interactive data table, should be on the bottom section of the dashboard. It should be a searchable, sortable summary table that displays the key stats (sales count, median price, average bed/bath) for each of the 18 cities so users can inspect exact numbers instead of the summarized charts."
- **Agent produced:** Copilot updated the existing table to add a search bar. This would allow users to type in specific locations and have only city names that corresponded with what they typed appear on the table. This also added key stats for each city - sales count, median price, average bed/bath.
- **Checked or changed:** Nothing was changed for this one.
```

```markdown
## 2026-12-12: Implementing Q1 and Global Data Rules

- **Asked:** "Read `docs/data_description_sheet.md`, `AGENTS.md`, and `index.html` first so you follow all project rules and match the existing site setup. We are updating this Part 1 site to meet the Part 2 requirements, starting with Question 1 (Q1) and the global data rules. Please implement the following: 1. Global Data Rules (Strict Enforcement): Load `data/college_town_home_sales.csv` (35,442 rows). Never deduplicate by street address (`listing_id` is the unique key). Define Valid Price Scope as sales where `sale_price` is between $10,000 and $5,000,000, inclusive (this should leave 35,371 valid rows). Define City as `city` and `state` combined and Campus Area as `university`. Ensure Q1 through Q6 always compute from the full dataset under these rules and are NOT altered by any interactive page filters. 2. Build Section Q1 (Highest Median Sale Price by City) with a written answer, sorted horizontal chart for all 18 cities, winner highlighting, dollar labels, and sale-count hover tooltips. 3. Append a brief AGENT_LOG entry."
- **Agent produced:** Copilot added a dedicated Q1 section, explicit full-dataset and valid-price-scope constants, source and valid-row count checks, city/state grouping, winner highlighting, a sorted all-city bar chart, and exact median/sale-count hover tooltips.
- **Checked or changed:** The implementation uses `listing_id` as a parsed row key and does not deduplicate addresses. Browser verification will confirm the loaded row counts, 18-city chart, exact winner value, and unchanged Q1 values after changing the campus and city filters.
```

```markdown
## 2026-12-13: Focusing the Page on Q1

- **Asked:** "Remove the old Part 1 dashboard sections so the page focuses cleanly on Q1."
- **Agent produced:** Removed the Part 1 filters, KPI cards, market charts, city summary table, and their unused styles and scripts. Kept the page title, Q1 answer and chart, and dataset citation.
- **Checked or changed:** Q1 continues to use all 35,371 sales in the inclusive $10,000-$5,000,000 price scope without deduplicating street addresses, and highlights Davis, CA at $889,000.
```

```markdown
## 2026-12-13: Adding the Editorial Hero

- **Asked:** "Add a clean, editorial hero header to the top of `index.html` above the Q1 section that introduces the project and displays four dataset-level summary stats."
- **Agent produced:** Added section navigation, an editorial title and introduction, Google Fonts typography, and a responsive four-stat strip computed from the full CSV.
- **Checked or changed:** Summary stats are derived from all rows and the inclusive valid-price scope, independently of page filters.

## 2026-12-14: Adding Interactive Q10 Campus Proximity

- **Asked:** "Add Question 10 (Q10) directly below the Q9 section on `index.html`."
- **Agent produced:** Added independent campus, maximum-budget, and minimum-bedroom controls; a live multi-criteria proximity summary; and a distance histogram with an exact median marker and subset tooltips.
- **Checked or changed:** Verified the default result against the CSV (2,601 Illinois matches; median 2.80 miles; 25th–75th percentile 2.00–3.40 miles), all 11 campus options, budget clamping, and the zero-match chart state. Browser testing caught and corrected the initial zero-match wording so it explicitly says “0 matching sales” and “N/A”.
```

## 2026-12-13: Adding Q2 Mean-to-Median Price Gap

- **Asked:** "Read `docs/data_description_sheet.md`, `AGENTS.md`, and `index.html` first. Add Question 2 (Q2) directly below the Q1 section on `index.html`, using all 35,442 rows with valid numeric `sale_price`, grouping by city plus state, and calculating median, mean, and percentage gap for all 18 cities. Add the written winner and real-outlier explanation, a sorted connected dot/dumbbell chart with winner highlighting and exact hover values, and append an AGENT_LOG entry verifying the all-rows rule."
- **Agent produced:** Added a Q2 section below Q1 with an all-rows 18-city calculation, an Athens, GA winner answer, an explanatory outlier citation, and a sorted median-versus-mean dumbbell chart with accent highlighting and exact tooltips.
- **Checked or changed:** Verified that the CSV contains 35,442 valid numeric `sale_price` values and 18 city/state groups; Athens, GA has the largest gap at 32.8%, with a mean of $491,376.90 and median of $370,000. The result is driven in part by an $81.51 million outlier and additional multi-million-dollar upper-tail sales. Q2 does not apply the $10,000-$5,000,000 price filter and is unaffected by page filters.

## 2026-12-13: Adding Q3 City Mean Sale Price Rankings

- **Asked:** "Read `docs/data_description_sheet.md`, `AGENTS.md`, and `index.html` first.

Add **Question 3 (Q3)** directly below the Q2 section on `index.html`. Please follow all specifications carefully:

1. **Q3 Data Scope & Dual Ranking Calculation:**
   - Group by **City** (`city` + `state` combined, all 18 cities). Keep all rows with a valid numeric `sale_price` without deduplicating street addresses (`listing_id` is unique).
   - Compute two separate rankings of the 18 cities by **mean** `sale_price` (where **Rank 1** is the highest mean):
     1. **All Rows Ranking:** Using all rows with a valid numeric `sale_price` (35,442 rows, no price filter).
     2. **Valid Price Scope Ranking:** Using only rows where `sale_price` is between **$10,000 and $5,000,000, inclusive** (35,371 rows).
   - For every city, compute its rank in both lists and the **rank change** (`all_rows_rank - valid_scope_rank`, so a positive number like `+2` means the city moved up 2 spots into a higher rank under the valid price scope, `-3` means it dropped 3 spots, and `0` means no change).

2. **Written Answer:**
   - Create a clearly labeled section: **Q3: City Mean Sale Price Rankings — All Rows vs. Valid Price Scope**.
   - Explicitly list **every city that changes rank** between the two methods, stating its exact All-Rows rank, its Valid-Scope rank, and how many positions it moved (e.g., `"Athens, GA moved from Rank #X to Rank #Y (down Z positions)"`). Also note how many cities remained unchanged.
   - Keep Q3 static (computed from the full dataset, unaffected by any page filters).

3. **Chart (3rd Distinct Chart Type — Slope Chart / Bump Chart):**
   - Since Q1 uses a horizontal bar chart and Q2 uses a dumbbell dot plot, visualize Q3 using a **slope chart (or bump chart)** with two vertical columns: **All Rows Rank (1–18)** on the left and **Valid Price Scope Rank (1–18)** on the right, connected by lines for all 18 cities.
   - Highlight the lines and labels of the **cities that changed rank** in distinct accent colors (for example, one accent for cities that moved up and another for cities that dropped) while keeping cities with unchanged ranks (`0` change) in a muted neutral gray.
   - Label each city cleanly on both sides with its rank number (`#1`, `#2`, etc.) and city name so labels never overlap, and include styled hover tooltips showing the city's All-Rows Rank, Valid-Scope Rank, Position Change, All-Rows Mean Price, and Valid-Scope Mean Price.

4. **Documentation:**
   - Append a brief entry to `AGENT_LOG.md` documenting the addition of Q3 and the dual-ranking calculation."
- **Agent produced:** Added Q3 directly below Q2 with the full-dataset and valid-scope mean rankings, explicit rank-change text for the three changed cities, a 15-city unchanged count, and an 18-city SVG slope chart with up/down/neutral styling and exact hover tooltips.
- **Checked or changed:** Computed both rankings from the CSV: 35,442 all-rows prices and 35,371 valid-scope prices across 18 cities. Verified the changed cities are Athens, GA (down 2, #9 to #11), Madison, WI (up 1, #10 to #9), and State College, PA (up 1, #11 to #10); 15 cities remained unchanged.

## 2026-12-14: Updating Questions Navigation

- **Asked:** "Read `AGENTS.md` and `index.html` first.

Update the top navigation bar in `index.html` to clean up the links and add a dropdown menu for the graded questions:

1. **Remove Standalone `Q3` Link:**
   - Remove the standalone `Q3` link from the top navigation bar so the top-level items are just `Questions`, `Explore`, `Insights`, and `Methods`.

2. **Add Hover Dropdown Menu under `Questions`:**
   - When the user hovers over (or focuses via keyboard on) the `Questions` link in the top navigation bar, display a clean, styled dropdown menu directly underneath it.
   - List each question currently built on the page (`Q1`, `Q2`, `Q3`)—and structure the dropdown so it is easy to add `Q4` through `Q10` as we build them (or automatically populate the dropdown from all graded question sections currently present in the DOM).
   - Display each menu item clearly as `Q1`, `Q2`, `Q3` (with a small subtle chevron `▾` next to `Questions` to indicate a dropdown).
   - Clicking any `Q_` item in the dropdown should smoothly scroll directly to that question's section on the page (with proper scroll-margin offset so the sticky/top header doesn't cover the question title) and close the dropdown.

3. **Responsive & Accessible Polish:**
   - Ensure the dropdown has no hover gap (so moving the cursor from `Questions` down into the menu never accidentally closes it), works cleanly with keyboard navigation (`:focus-within`), and adapts smoothly on mobile/tablet viewports without causing horizontal overflow.

4. **Documentation:**
   - Append a brief entry to `AGENT_LOG.md` documenting the updated navigation bar and the `Questions` hover dropdown menu."
- **Agent produced:** Removed the standalone Q3 navigation link and added a keyboard-accessible Questions dropdown with Q1-Q3 links, smooth anchor scrolling, responsive styling, and close-on-selection behavior.
- **Checked or changed:** Browser-checked hover and keyboard focus, Q2 anchor scrolling to its 24px scroll margin, and the closed menu after selection. At 320px wide, confirmed the open dropdown stays within the viewport and the document has no horizontal overflow; reset the Q2 legend's desktop-only left offset on mobile to remove the existing overflow.

## 2026-12-14: Pinning the Top Navigation

- **Asked:** "Read `AGENTS.md` and `index.html` first.

Update the top navigation bar in `index.html` so that it stays pinned at the top of the viewport as the user scrolls down the page:

1. **Sticky Top Navigation Bar:**
   - Make the top navigation bar (`College-Town Home Sales` and the `Questions ▾`, `Explore`, `Insights`, `Methods` links) stick to the top of the screen (`position: sticky; top: 0;`) as the user scrolls down the page, keeping only the slim navigation bar sticky (not the large hero title or 4-card stats strip).
   - Give the sticky bar a solid or subtle frosted-glass background (`backdrop-filter: blur(...)` with an opaque fallback), a clean bottom border/subtle shadow when scrolled, and a high `z-index` so page content, charts, and tooltips scroll cleanly underneath it without overlapping or bleeding through.

2. **Dropdown & Anchor Offset Polish:**
   - Ensure the `Questions ▾` hover/focus dropdown menu stays properly positioned right below the sticky bar at any scroll position and remains clickable.
   - Verify that clicking any `Q_` link in the dropdown or any top-bar anchor link scrolls to the target section with enough `scroll-margin-top` so the sticky navigation bar never covers the section heading.
   - Check mobile and tablet widths to confirm the sticky bar stays compact and causes no horizontal scrolling.

3. **Documentation:**
   - Append a brief entry to `AGENT_LOG.md` documenting the sticky top navigation bar update."
- **Agent produced:** Made the navigation-only header sticky with an opaque fallback and frosted-glass styling, separated the hero and stats so they scroll normally, and increased section anchor margins.
- **Checked or changed:** Browser-checked sticky behavior, dropdown placement and clickability while scrolled, anchor heading visibility, and mobile/tablet overflow.

## 2026-12-14: Adding Q4 Campus-Area Year-over-Year Median Changes

- **Asked:** "Read `docs/data_description_sheet.md`, `AGENTS.md`, and `index.html` first. Add Question 4 (Q4) directly below the Q3 section on `index.html`. Use the valid price scope from $10,000 to $5,000,000 inclusive, group by university, extract 2024 and 2025 from sale_date, calculate median prices and percentage changes, write the largest-increase and all-decrease answers, add a diverging horizontal bar chart for all 11 campus areas, sync Q4 into the Questions dropdown, and append this AGENT_LOG entry."
- **Agent produced:** Added Q4 below Q3 with static full-dataset 2024-versus-2025 campus median calculations, the largest-increase and decrease written answers, an 11-campus diverging SVG bar chart, exact hover tooltip fields, and a Q4 dropdown link.
- **Checked or changed:** Recomputed the valid-scope CSV medians by university and year: University of Illinois Urbana-Champaign has the largest increase at 7.55%, from $245,000 in 2024 to $263,500 in 2025. University of California, Davis decreased 1.67%, and The University of North Carolina at Chapel Hill decreased 4.63%. Browser verification confirmed all 11 bars, the 0% baseline, direct labels, dropdown scrolling, and no horizontal page overflow at 320px.

## 2026-12-14: Adding Q5 Median Days on Market by Campus Area

- **Asked:** "Read `docs/data_description_sheet.md`, `AGENTS.md`, and `index.html` first. Add Q5 directly below Q4 using the valid $10,000-to-$5,000,000 price scope and contract_date minus list_date for only rows with both valid, nonblank dates. Group all 11 university areas, report exact median values and valid-date sales, add a sorted IQR and median lollipop chart with fastest/slowest highlighting and tooltips, sync the Q5 dropdown link, and append this AGENT_LOG entry."
- **Agent produced:** Added Q5 below Q4 with strict valid-date filtering, 11-campus median and IQR calculations, a static written answer, and a sorted lollipop chart with green/coral/neutral highlighting.
- **Checked or changed:** Recomputed the valid-price CSV data: 28,028 valid-date sales, no negative contract-minus-list differences, four fastest tie areas at 7 days (University of Illinois Urbana-Champaign, University of Michigan, University of Virginia, and University of Wisconsin-Madison), and University of Georgia as the slowest at 27 days. Verified that blank dates are excluded rather than zero and that street addresses are not deduplicated.

## 2026-12-14: Adding Q6 Effective Property Tax Burden

- **Asked:** "Read `docs/data_description_sheet.md`, `AGENTS.md`, and `index.html` first. Add **Question 6 (Q6)** directly below the Q5 section on `index.html`. Use the inclusive $10,000-$5,000,000 price scope, keep taxes strictly greater than $0 and strictly below 10% of each sale price, group by university, calculate each burden as total annual taxes divided by total sale price, report the highest and lowest campuses and all ties, add a sorted chart with direct labels and exact hover details, sync the Questions dropdown, and document the change."
- **Agent produced:** Added Q6 below Q5 with a static full-dataset calculation, strict valid-tax filtering, ratio-of-sums burdens for all 11 campuses, highest/lowest highlighting, a dataset-wide weighted-rate reference line, and detailed hover tooltips. Added Q6 to the Questions dropdown and documented the tax scope and ratio calculation.
- **Checked or changed:** Independently computed 34,683 valid tax-filtered rows from the 35,371 valid-price sales. Confirmed 11 campuses; the highest burden is University of Illinois Urbana-Champaign (1.929789266469%) and the lowest is Purdue University (0.630093833693%). JavaScript syntax and browser rendering checks verify the calculations, chart, labels, tooltips, and Q6 navigation.

## 2026-12-14: Adding Interactive Q7 Exact-Bedroom City Median

- **Asked:** "Read `docs/data_description_sheet.md`, `AGENTS.md`, and `index.html` first. Add **Question 7 (Q7)** directly below the Q6 section on `index.html` as an interactive exact-bedroom-count question. Use the inclusive $10,000-$5,000,000 valid-price scope, exclude blank/non-numeric bedrooms, match exact integer bedroom values, group city plus state across all 18 cities, update the written winner and total matching sales live, render a sorted horizontal chart and all-city table, sync the Q7 dropdown link, and append this AGENT_LOG entry."
- **Agent produced:** Added Q7 below Q6 with an exact-bedroom dropdown, a live 18-city median/count calculation, tie-aware lowest-median written answer, sorted horizontal SVG chart, direct median-and-count bar labels, exact hover tooltips, and a companion 18-city table. Added Q7 to the Questions dropdown and documented the exact numeric bedroom matching logic.
- **Checked or changed:** Computed Q7 from the 35,371 valid-price rows and confirmed blank/non-numeric bedrooms are excluded. As a focused 3-bedroom check, 17,028 matching sales across all cities produce Champaign, IL as the lowest median at $215,000 with 1,106 sales. Browser verification should confirm live selector changes, zero-sale city handling, chart/table updates, and anchor scrolling.

## 2026-12-14: Adding the Interactive Questions Divider

- **Asked:** "Add a break in between questions 6 and 7 to show interactivity in the following questions. The subheader for this section should read 'Interactive Questions'."
- **Agent produced:** Added a styled divider with the subheader "Interactive Questions" directly between Q6 and Q7.
- **Checked or changed:** Verified the divider is placed after Q6 and before Q7 and preserves the existing section spacing and sticky-header anchor behavior.

## 2026-12-14: Applying the #13294B Header Theme

- **Asked:** "Make the header section's background for the webpage the hex color 13294B. Stylize both the sticky header and the top header section around this color."
- **Agent produced:** Applied `#13294B` to the sticky navigation bar and hero/header shell, with contrasting white and pale-blue text and a subtle navy-tinted shadow.
- **Checked or changed:** Verified the sticky header and top hero share the navy theme and remain readable across desktop and mobile widths.

## 2026-12-15: Replacing Q8 Price Presets with a Synced Range Slider

- **Agent produced:** Replaced the four Q8 preset buttons with a dual-handle `$0`–`$5,000,000` slider using `$25,000` steps, axis labels, and synchronized minimum/maximum price fields. Added custom-dollar parsing, bounds and invalid-range feedback, and accessible slider labels and focus styling.
- **Checked or changed:** Slider and price-field edits use Q8's existing live update to refresh its written answer, chart, and city table.

## 2026-12-14: Adding Interactive Q8 Price-Range Days-on-Market Analysis

- **Asked:** "Read `docs/data_description_sheet.md`, `AGENTS.md`, and `index.html` first. Add Q8 directly below Q7 with live minimum and maximum sale-price inputs, $5,000,000 maximum capping, negative and min-greater-than-max validation, quick presets, city plus state grouping, median days on market from valid list_date and contract_date pairs, tied fastest-city answers, a sorted chart and all-18-city table, dropdown navigation, and an AGENT_LOG entry."
- **Agent produced:** Added Q8 below Q7 with live inclusive price-range controls, preset pills, inline validation, tied fastest-city written summaries, valid-date row counts, IQR hover details, a sorted horizontal chart, and an all-city breakdown table. Added Q8 to the Questions dropdown and documented the filtering logic.
- **Checked or changed:** Verified Q8 uses numeric sale_price values inside the active inclusive range and computes days on market only from nonblank, valid list_date and contract_date pairs, with no address deduplication. Confirmed negative values are clamped, maxima are capped at $5,000,000, invalid ranges show helpful no-result states, and chart/table output updates independently of global page filters.

## 2026-12-14: Adding Interactive Q9 Monthly Sales Seasonality

- **Asked:** "Read `docs/data_description_sheet.md`, `AGENTS.md`, and `index.html` first. Add Q9 directly below Q8 as an interactive city-and-year question using every row with a valid, parseable sale_date and no $10,000-$5,000,000 price filter. Add alphabetized city controls and dynamically populated year controls, exact Jan-Dec counts, tie-aware peak logic, a live written answer and 12-month column chart with direct labels and hover details, dropdown navigation, and an AGENT_LOG entry."
- **Agent produced:** Added Q9 below Q8 with an isolated city/year selector pair, all-valid-sale-date monthly grouping by city and state, tie-aware peak and 0-sales written states, and a 12-month accent-highlighted SVG column chart.
- **Checked or changed:** Recomputed the valid-sale-date scope independently of sale_price: 35,436 rows have parseable sale_date values across 2023-2026 and all 18 cities. Champaign, IL in 2024 has 765 sales; browser verification should confirm live city/year updates, all 12 months, tied peak handling, hover percentages, dropdown scrolling, and no use of unrelated filters or address deduplication.

## 2026-12-14: Adding Insights

- **Agent produced:** Added P1 on the impact of the $10,000-$5,000,000 sale-price rule, including CSV-computed before/after counts, Athens mean and rank changes, and Madison and State College rank changes. Added P2 reflecting on coding-agent implementation, human verification, and pandas exploration.
- **Checked or changed:** Confirmed the rule excludes 71 of 35,442 rows and leaves 35,371 valid-price sales. Added the responsive comparison table and Insights section offset for sticky-header navigation. The Insights link now targets a heading styled to match the Interactive Questions divider.

## 2026-12-15: Adding Explore Markets with Interactive City Map Filter

- **Asked:** "Add an Explore Markets section (`id=\"explore\"`) and build Part 3, Feature 2: Interactive Campus & City Map Filter."
- **Agent produced:** Added responsive Explore KPIs, an 18-city marker map with Carto light/dark basemaps and an interactive SVG fallback, plus a location-filtered median-price chart and table. The map filter is isolated from Q1–Q6. Updated the README with the new Days on Market and price-per-square-foot scopes.
- **Checked or changed:** Browser-tested all 18 markers and breakdown rows, city selection/toggle/reset, computed KPIs, unchanged Q1 and Q6 results, Explore navigation offset, and no horizontal page overflow at 320px, 375px, or 768px. The test browser could not resolve external CDN hosts, so the SVG fallback provided and passed the marker interaction checks.

## 2026-12-15: Fixing Explore Map Basemap and Sticky Header Overlap

- **Asked:** "The map doesn't seem to be displaying an actual map, though the data points are present. It also overlaps the sticky header when scrolling up. Can you fix these two issues?"
- **Agent produced:** Added a bundled Natural Earth state-outline SVG basemap to the fallback and tile-error paths, and raised the sticky header above Leaflet's panes and controls.
- **Checked or changed:** Browser-verified the basemap asset renders with all market markers and that the sticky header stacks above the map while scrolling.

## 2026-12-15: Replacing CARTO Map Tiles with Keyless OpenStreetMap

- **Asked:** "Read `index.html` first. Even when Leaflet loads from the CDN, CARTO's tile layer currently renders `\"API KEY REQUIRED\"` placeholder tiles on the live GitHub Pages site. Replace the CARTO tile URL with standard keyless OpenStreetMap tiles or render the bundled SVG directly, keep the basemap clean in light and dark modes, and document the tile fix."
- **Agent produced:** Replaced CARTO tile requests with the standard keyless OpenStreetMap tile endpoint and required contributor attribution. Added dark-mode styling for map tiles and the bundled SVG fallback while retaining the offline fallback on tile errors.
- **Checked or changed:** Verified the configured OSM tile URL and attribution, dark-mode filters on map basemaps, successful rendering of the bundled fallback with all 18 markers, and no remaining CARTO basemap references. External CDN access was unavailable in the test browser.

## 2026-12-15: Adding Explore Basement Feature Filter

- **Asked:** Add Part 3, Feature 4 to Explore with explicit Any, Yes, No, and Unknown choices, live Explore updates, filter counts, reset behavior, and no impact on Q1–Q6.
- **Agent produced:** Added an accessible `has_basement` filter with counts for the selected market scope. `has_basement` values of 1/true/yes and 0/false/no map to Yes and No; blanks, nulls, empty strings, and explicit "Unknown" map only to Unknown, never No.
- **Checked or changed:** Applied the selection alongside the map's city filter to all Explore KPI cards, chart, and results table. Reset / Show All Markets clears both controls; Q1–Q6 continue to use their original unfiltered inputs.

## 2026-12-15: Adding Shareable Explore Filters

- **Agent produced:** Added URL query-parameter syncing and restoration for Explore city and basement filters, with invalid filter values ignored and reset returning to the base URL while retaining the page hash. Added a Copy Filtered Link button with brief copy confirmation.
- **Checked or changed:** Browser-tested restored city/basement state, invalid-value cleanup, filter updates without history entries, reset with the hash preserved, copy confirmation, and unchanged Q1–Q6 results.

## 2026-12-15: Completing Explore Filters, Themes, and Methods

- **Agent produced:** Added campus, city, year, bedroom, price, and synced distance filters; dark mode; Data & Methods documentation; and sortable Explore results.
- **Checked or changed:** Browser-tested filter combinations, URL restore/reset, map-city sync, both distance controls, table sorting, the empty state, dark-mode persistence, and unchanged Q1–Q6 outputs. Verified responsive layouts at 320px and 768px; external CDN requests were unavailable, so the bundled map fallback was used.
