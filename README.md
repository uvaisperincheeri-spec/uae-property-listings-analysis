# UAE Property Listings Analysis (Tableau)

An interactive business analysis project examining **3,000 UAE property listings** (1,641 for Sale, 1,359 for Rent) across 20 areas and 3 emirates (Jan–Aug 2024) to uncover pricing drivers, market supply patterns, and listing quality gaps.

![UAE Real Estate Market Dashboard](Screenshot%202026-11-19%20091055.png)

## Executive Summary
* **Total Listings Analyzed:** 3,000 (1,641 Sale | 1,359 Rent)
* **Sale Listings Verified:** 68.7% (Rent verified: 68.9%)
* **Average Price per Sqft (Sale):** AED 1,278
* **Location Drives Price:** Palm Jumeirah averages AED 3,028/sqft—5.5x International City (AED 546/sqft)
* **Size Drives Total Price:** Size and asking price correlate at 0.78, while price per sqft stays steady (AED 1,173–1,405) across bedroom counts
* **Dubai-Led Supply:** Dubai holds 69% of Sale listings, Abu Dhabi holds 21% at similar pricing (AED 1,362/sqft vs. Dubai's AED 1,325/sqft), and Sharjah offers a lower entry point (AED 740/sqft)

## Business Questions Answered
1. **Where is pricing highest?** Compared average price per sqft across 20 areas to separate premium and value markets.
2. **What drives price?** Evaluated how bedrooms and property size (`size_sqft`) correlate with asking price (`price_aed`).
3. **What does supply look like?** Mapped listing volume by emirate, property type, and monthly listing activity (averaging ~205 Sale listings/month; peaking in June with 231).
4. **How reliable are listings?** Measured verification rates (`Verified %`) and furnishing status (44% of Sale listings are unfurnished).

## Key Recommendations
* **Price by Micro-Market:** Benchmark asking prices against local area rates (e.g., Palm Jumeirah at AED 3,028/sqft vs. the AED 1,278 overall average).
* **Scale Larger Units by Size:** Keep price per sqft consistent across bedroom counts and scale total asking price with square footage.
* **Close the Verification Gap:** 31% of Sale listings remain unverified—prioritize areas with lower verification rates such as Dubai Marina (63.5% on Rent).
* **Expand Beyond Dubai:** Leverage Abu Dhabi for comparable pricing and Sharjah for lower entry-point inventory.

## Files in This Repository
* `tabluee.xlsx` — Cleaned dataset (3,000 rows, 15 fields, no missing values)
* `TABLUE_PROJECT_fixed_2.twb` — Interactive Tableau workbook containing 11 worksheets and `Dashboard 1`
* `UAE_Property_Analysis_Internship.pptx` — 14-slide executive presentation deck
* `Screenshot 2026-11-19 091055.png` — Dashboard preview image

## Tools & Skills Used
* **Tableau:** Calculated fields (`Verified %`), interactive dashboard actions, context filters, KPI scorecards
* **Microsoft Excel:** Data cleaning and structuring
* **Business Analysis:** Pricing analysis, correlation analysis, stakeholder recommendations

## Author
**Mohammed Uvais P**  
[LinkedIn Profile](https://www.linkedin.com/in/mohammeduvaisp)
