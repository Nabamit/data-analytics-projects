# 04 · IT Department Spend Dashboard

**Module:** Power BI  **Dataset:** [Microsoft IT Spend Analysis sample](https://github.com/microsoft/powerbi-desktop-samples/blob/main/powerbi-service-samples/IT%20Spend%20Analysis%20Sample-no-PV.xlsx), data © obviEnce  **Column profile:** [DATA_PROFILE.md](DATA_PROFILE.md)

---

## 1. Project description

**Business context.** The CIO of a global company must explain the year's IT spending to the CFO: did IT stay within its plan, which areas overspent, who is accountable, and how good were the mid-year forecasts? Spending is tracked against a **Plan** and three **Latest Estimates (LE1–LE3)** made during the year.

**Objective.** Build a multi-page Power BI report on a star-schema model that compares Actual vs Plan, drills from IT Area down to VP and department, and measures forecast accuracy.

**Stakeholders.** CIO, CFO / finance controllers, VPs who own cost centres.

**Key questions**
1. What is total actual IT spend against plan? What are the variance and variance %?
2. Which IT areas, business areas, regions and cost groups overspent?
3. In which months did the overspend happen?
4. Which VPs and departments are over or under budget?
5. Did the forecasts (LE1 → LE3) get closer to the actual?

## 2. Dataset: a star schema (8 CSVs exported from the workbook's Power Pivot model)

| Table | Rows | Key | Columns |
|---|---|---|---|
| **`Fact.csv`** | 166,216 | (fact) | `Date, Value, Department, Cost Element ID, Country/Region ID, Business Area ID, IT Sub Area ID, Scenario ID` |
| `Date.csv` | 48 | `Date` | `Year, Period, Month` (2011–2014) |
| `Department.csv` | 471 | `Department` | `VP` (63 VPs) |
| `Cost_Element.csv` | 253 | `Cost Element ID` | `Cost element name, Cost Element Group` (7), `Cost Element Sub Group` (25) |
| `Country_Region.csv` | 52 | `Country/Region ID` | `Country/Region, Sales Region` (6) |
| `Business_Area.csv` | 7 | `Business Area ID` | `Business Area` |
| `IT_Area.csv` | 40 | `IT Sub Area ID` | `IT Area` (5), `IT Sub Area` |
| `Scenario.csv` | 5 | `Scenario ID` | Actual, Plan, LE1, LE2, LE3 |

`IT_Spend_Analysis_Sample.xlsx` is the untouched original (its data is in Power Pivot, so it looks empty in plain Excel).

---

## 3. Data cleaning (Power Query)

| # | Step | Why |
|---|---|---|
| 1 | Load all 8 CSVs; **promote headers** | |
| 2 | Change every `… ID` column and `Department` to **Whole Number** | They were exported as `5.0`; relationships fail on text or decimal mismatches |
| 3 | `Date` → Date type in both Fact and Date | |
| 4 | Check for orphan keys: merge Fact with each dimension (Left Anti join) | **0 orphans.** Every fact row matches a dimension |
| 5 | Check duplicate keys in dimensions (Group By key → count > 1) | Dimension keys must be unique for 1:* relationships |
| 6 | Note that **all facts fall in 2014** although `Date` covers 2011–2014 | Filter the report to 2014, or keep the Date table but show 2014 only |
| 7 | Keep negative `Value`s | Credits and reversals are real accounting entries. Don't delete them |
| 8 | Filter Plan to the **Administrative** cost group and total it | It holds **−$84.0 M** in one element (*Administrative Other*) with no actuals against it. Keep it, but report variance with and without it (section 6) |
| 9 | Rename columns to business-friendly names; hide the ID columns in Report view | Clean field list |
| 10 | Add a `Month Name` sort-by-`Period` in Date | Months sort Jan → Dec, not alphabetically |

**Model view.** Create 7 one-to-many, single-direction relationships from each dimension to `Fact`. Mark `Date` as the date table.

---

## 4. Analysis (EDA in Power BI)

**DAX measures**
```DAX
Actual          = CALCULATE(SUM(Fact[Value]), Scenario[Scenario] = "Actual")
Plan            = CALCULATE(SUM(Fact[Value]), Scenario[Scenario] = "Plan")
Variance        = [Actual] - [Plan]
Variance %      = DIVIDE([Variance], [Plan])
Plan (real lines)       = CALCULATE([Plan], Cost_Element[Cost Element Group] <> "Administrative")
Variance (real lines)   = [Actual] - [Plan (real lines)]
Variance % (real lines) = DIVIDE([Variance (real lines)], [Plan (real lines)])
Actual YTD      = TOTALYTD([Actual], 'Date'[Date])
Plan YTD        = TOTALYTD([Plan], 'Date'[Date])
LE1             = CALCULATE(SUM(Fact[Value]), Scenario[Scenario] = "LE1")
LE3             = CALCULATE(SUM(Fact[Value]), Scenario[Scenario] = "LE3")
LE3 Error %     = DIVIDE([LE3] - [Actual], [Actual])
Over Plan Flag  = IF([Variance] > 0, "Over", "Under")
```

**Page 1 – Executive overview:** KPI cards (Actual, Plan, Variance, Var %); monthly Actual vs Plan line; **waterfall** of variance by IT Area; a second KPI row using the "real lines" measures.
**Page 2 – Where the money goes:** treemap of Cost Element Group › Sub Group; map by Country; bar by Business Area; decomposition tree (Variance → IT Area → Sub Area → Cost Element).
**Page 3 – Accountability:** matrix VP › Department with Actual, Plan, Var %, conditional formatting (red = over), Top-N filter.
**Page 4 – Forecast accuracy:** clustered column of LE1, LE2, LE3, Plan vs Actual; error % per LE.
**Interactivity:** slicers (Region, IT Area, Business Area, Month), drill-through IT Area → detail page, tooltips with Var %, bookmarks for "Overspend story".

---

## 5. Testing

**A. Model and measure validation**

| Test | How | Pass condition |
|---|---|---|
| Totals reconcile | Card `[Actual]` vs `SUM` of Value where Scenario ID = 1 in Power Query | Equal (**858.4 M**) |
| Scenarios are never mixed | Table visual with no Scenario filter: `SUM(Value)` ≈ 4.2 B is a **wrong** number | Every measure filters Scenario |
| Relationships work | Slice by IT Area; the total of rows equals the grand total | Equal |
| No blank dimension members | A visual by each dimension shows no "(Blank)" | No blanks |
| Time intelligence | `Actual YTD` in December = full-year Actual | Equal |
| Placeholder isolated | `[Plan (real lines)]` − `[Plan]` | **84.0 M** |
| Cross-check in Excel | Pivot the CSVs and compare 3 numbers | Match |

**B. Analytical checks**
- Is the variance concentrated? A Pareto of variance by IT Sub Area shows what % of overspend comes from the top 3 sub-areas.
- Forecast-accuracy test: first count how many months of each estimate simply repeat the actuals (LE1: 3, LE3: 6, LE2: 9). Then score only the months it had to predict.

---

## 6. Observations (from this data)

1. **IT looks overspent, but the plan is distorted:** Actual **$858.4 M** vs Plan **$811.0 M** gives **+$47.5 M (+5.9%)**. That plan includes **−$84.0 M** in one cost element, *Administrative Other*, with no actuals booked against it. It looks like a savings target nobody was assigned (our reading; the data does not say). On real cost lines the plan is $895.0 M and IT finished **$36.6 M under (−4.1%)**.
2. **Infrastructure is not really 48% over:** as reported it spent $249.9 M against $168.9 M (+$81.1 M, +48%). But $73.0 M of the negative placeholder sits in its plan. Without it the plan is $241.8 M and the overspend is **+$8.1 M (+3.4%)**. Every other IT area is under plan on real lines: Functional −$27.7 M (−9.4%), BU Support −$8.0 M (−3.1%), Enablement −$5.5 M (−11.5%), Governance −$3.6 M (−6.9%).
3. **The same story by business area:** Infrastructure is +$78.5 M (+44%) as reported but only +$5.5 M (+2.2%) on real lines. All six other business areas are under plan on real lines.
4. **Year-end spike:** this one is real. December was **+$29.3 M (+45%)** over as reported and still **+$21.8 M (+30%)** over on real lines. It may be "use it or lose it" spending, but one year of data cannot prove a habit. January was 27% under (32% on real lines). May and November were only 2–3% over on real lines, and September was on plan.
5. **By region:** the USA shows +$43.0 M (+6.3%), but the whole placeholder sits there; on real lines it is **−$41.1 M (−5.4%)**. Europe (+$7.1 M, +6.8%) is over either way. Latin America (−13%) and Canada (−13%) were under. Africa & Asia has $0.2 M of actuals with **no plan at all**.
6. **Forecasting is weaker than it looks:** LE2 landed within 0.1% of the final actual, but it already contained actuals for **9 of 12 months**. On the 3 months it had to predict, it missed by about **17%** on average (by IT area and month). LE3 contains only 6 months of actuals and LE1 only 3. All three estimates, and the plan, missed the December spike.
7. **Accountability:** 30 of the 58 VPs finished more than $50k over plan, and 5 of those 30 have no plan at all. One VP (Jim Wheeler) shows **−$85.9 M actual** against $36.7 M planned. This is an internal transfer: $125.3 M left that cost centre as *Adjustments* and landed with Sara Berg ($105.4 M), Brian Jinx ($17.7 M) and Clark Kent ($2.1 M). It **nets to zero**, so don't rank these four VPs by variance until it is reversed out.
8. **Data oddities:** 8 VPs have actuals with no plan, and LE1 (−$75.2 M), LE3 (−$17.5 M) and LE2 (−$4.8 M) carry the same *Administrative* placeholder as the plan. Flag these for finance.

## 7. Recommendations

1. **Find the owner of the −$84.0 M placeholder,** or take it out of the plan. Do this before asking Infrastructure to cut anything, and show the CFO both variances with the bridge between them.
2. **Investigate the December spike** first. If it is budget-flushing, use quarterly budget release and approval for spend over a threshold in Q4.
3. **Score forecasts only on the months they had to predict.** LE2's 0.1% is mostly hindsight, so it is not evidence that re-forecasting worked.
4. **Fix planning gaps:** every cost centre with actuals (Africa & Asia, VPs with no plan) must have a plan line.
5. **Net out internal transfers** (the $125.3 M of Adjustments) before publishing any VP ranking.
6. **Ask why Functional under-spent** by $27.7 M on real lines: a genuine saving, or delayed projects? If it is a saving, it covers Infrastructure's real $8.1 M overspend more than three times.

## 8. Deliverables

`IT_Spend_Dashboard.pbix` (4 pages) with screenshots in the README, and a 1-page CFO brief. **Required attribution on report pages:** "Data provided by obviEnce (www.obvience.com). obviEnce ©".
