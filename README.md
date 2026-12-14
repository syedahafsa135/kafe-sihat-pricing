# Kafe Sihat Pricing Model

**Tests three prices for a hospital café snack against a RM6,000 weekly profit target.**

**Case study with a price tool:** <https://syedahafsa135.github.io/projects/kafe-sihat.html>

![Predicted weekly profit at three prices](images/profit-by-price.png)

*Predicted weekly profit at each price, with the range covering about 95% of weeks.*

## The problem

The café sells about 9,500 curry puffs a week at RM1.20 and earns about RM3,600. Management wants at least RM6,000 a week from 2027. The staff committee asks for a price of RM1.50 or less, and the kitchen can't make more than 10,500 puffs a week.

The café is fictional. It comes from a teaching case.

## Context

Phase 1 of a project for a Business Analytics course at UKM.

## What we did

1. **Data.** 104 weeks of prices and sales, and 13 cost records.
2. **Demand.** We fitted a straight line to price and sales (R² 0.926). Each extra RM0.10 loses about 433 puffs a week.
3. **Cost.** The café assumed RM0.38 a puff for processing. That predicted 65% more profit than it really earned, so we rejected it. We compared four cost curves and kept the cubic one (R² 0.996).
4. **Profit model.** Price drives sales, sales drive cost, and both drive profit. Every input sits in one place in Excel.
5. **Testing.** At RM1.20 the model is within 0.2% of actual sales and 1.6% of reported profit. We then tested each price with uncertainty ranges and rising costs.

![Influence diagram](images/influence-diagram.png)

*How the model fits together. Each arrow is a term in the equations.*

## Key results

| Per week | RM1.20 (today) | RM1.50 | RM1.80 |
|---|---|---|---|
| Puffs sold | 9,501 | 8,202 | 6,902 |
| Profit | RM3,544 | RM6,615 | RM8,176 |
| Meets the RM6,000 target | No | Yes | Yes |
| Within the RM1.50 request | Yes | Yes | No |
| Processing cost per puff | RM0.63 | RM0.49 | RM0.40 |
| Cost rise before it misses the target | Already below | 10.8% | 51.2% |

- **RM1.50 meets both requests, but the margin is thin.** A cost rise of about 11% would remove it.
- **RM1.80 earns more but serves fewer people.** It sells about 2,600 fewer puffs a week than today (27%).
- **Selling more was costing more than it earned.** Processing cost per puff rises fast as the kitchen fills up.

![Processing cost curves](images/processing-cost-curves.png)

*Actual processing cost and the curves we compared. The cubic curve fits best.*

![Weekly sales against price](images/demand-vs-price.png)

*104 weeks of sales against price, with the fitted line.*

## Tools

Excel: regression, trendlines, named inputs and sensitivity analysis.

## The workbook

[`workbook/Kafe_Sihat_Pricing_Model.xlsx`](workbook/Kafe_Sihat_Pricing_Model.xlsx)

The 8 sheets go from the sales history and cost records to the demand model, the cost curves and the profit model. Change the price in cell B4 of the `Inputs` sheet to test any price.

## Limitations

- The case and its data are fictional.
- The price response comes from two-week trials. Customers may react differently over a full year.
- We assumed all four outlets accept the same price and that costs stay at 2026 levels.
- This is Phase 1. A smaller puff and changes to other menu items were out of scope.

## Folder structure

```
kafe-sihat-pricing/
├── README.md
├── images/     charts and the influence diagram
└── workbook/   Kafe_Sihat_Pricing_Model.xlsx
```

---

Author: Syeda Hafsa · [Portfolio](https://syedahafsa135.github.io/) · [LinkedIn](https://www.linkedin.com/in/syeda-hafsa-140324224)
