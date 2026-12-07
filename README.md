# FDA Nutrition Facts Daily Values (21 CFR 101.9) Reference & %DV Calculator

A lightweight, open reference for food founders, recipe developers, CPG designers, and dietitians working with the updated **FDA 2020 Nutrition Facts Label** rules under **21 CFR 101.9** (adults and children 4 years and older, based on a 2,000-calorie daily diet).

**Live Interactive Tool & Tables:** [https://15564412316-blip.github.io/fda-nutrition-facts-dv-reference/](https://15564412316-blip.github.io/fda-nutrition-facts-dv-reference/)

## What Is Included

1. **Complete FDA 2020 Daily Values (DRV & RDI) Table** — All mandatory macronutrients, mandatory micronutrients (Vitamin D, Calcium, Iron, Potassium), and voluntary vitamins & minerals with official units.
2. **4 FDA Label Format Dimensions & Thresholds** — Side-by-side comparison of Standard Vertical, Tabular (Horizontal), Linear (String), and Dual-Column label specifications, package surface-area rules, and typography minimums.
3. **Interactive Client-Side `%DV` Calculator** — Instant browser-based calculation applying FDA whole-percent rounding and the 5/20 rule (`≤ 5% DV` low, `≥ 20% DV` high), plus a live mini Nutrition Facts preview.

## Core Mandatory Daily Values (21 CFR 101.9)

| Nutrient | Daily Value (Adults & Children ≥ 4 yrs) | Type | Mandatory on Label |
| --- | --- | --- | --- |
| Total Fat | 78 g | DRV | Yes |
| Saturated Fat | 20 g | DRV | Yes |
| Trans Fat | *No %DV established* | — | Yes (grams only) |
| Cholesterol | 300 mg | DRV | Yes |
| Sodium | 2,300 mg | DRV | Yes |
| Total Carbohydrate | 275 g | DRV | Yes |
| Dietary Fiber | 28 g | DRV | Yes |
| Total Sugars | *No %DV established* | — | Yes (grams only) |
| Added Sugars | 50 g | DRV | Yes |
| Protein | 50 g | DRV | Grams mandatory; %DV if claim made |
| Vitamin D | 20 mcg (800 IU) | RDI | Yes |
| Calcium | 1,300 mg | RDI | Yes |
| Iron | 18 mg | RDI | Yes |
| Potassium | 4,700 mg | RDI | Yes |

## 4 Official FDA Label Formats at a Glance

| Format | Package Trigger | Typical Layout | Minimum Type Guidelines |
| --- | --- | --- | --- |
| **Standard Vertical** | Total surface area `> 40 sq in` | Classic stacked panel with bold hairlines | Base text ≥ 8 pt; Calories 16–22 pt bold; Serving size 10 pt bold |
| **Tabular (Horizontal)** | Surface area `≤ 40 sq in` or vertical height `< 3 in` | Wide multi-column horizontal block | 6–8 pt depending on available package surface area |
| **Linear (String)** | Small packages `≤ 12 sq in` unable to fit tabular | Continuous inline text separated by commas | ≥ 6 pt Helvetica/Arial regular & bold hierarchy |
| **Dual-Column** | Packages with 200%–300% of RACC consumable in 1 or more sittings | Two side-by-side columns: Per Serving & Per Container | Same vertical typography rules with dual numeric columns |

## Print-Ready Label Export & Packaging Tools

This repository focuses on static regulatory reference data and quick `%DV` math. If you need to export print-ready vector PDF, SVG, or high-resolution PNG artwork for packaging:

- Build compliant labels online at [NutritionLabelTool](https://nutritionlabeltool.com/)
- Browse ready-to-edit packaging layouts in the [FDA Nutrition Label Template Library](https://nutritionlabeltool.com/template/)
- Compare and configure vertical, tabular, linear, and dual-column layouts with the [Nutrition Facts Panel Builder](https://nutritionlabeltool.com/panel/)

## Disclaimer

Reference values are compiled from 21 CFR 101.9 (FDA Final Rule on Revision of the Nutrition and Supplement Facts Labels). Always verify final commercial packaging with a qualified food regulatory consultant.

## License

MIT
