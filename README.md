# Rolling Forecast Builder

A 12 month rolling forecast built from visits, staffing, overtime, pay and price.

![Screenshot of the app](docs/screenshot.png)

**All the data is made up.** No employer data is used anywhere.

## Problem

A forecast that grows last year by a few percent can't answer the next question. If visits go up, can the team cover them? What does the overtime cost? Did we miss the budget, or did the budget ask for too much?

## Why I built it

Finance job posts ask for rolling forecasts, drivers, scenarios and variance analysis. I wanted one page where they all use the same math, and where the forecast has to show how wrong it has been.

## Live demo

[Open the app](https://abishekrajesh.netlify.app/rolling-forecast-builder/)

I also wrote a story about it on Medium: [The Forecast Is $185,178 Short of Budget. I’d Question the Budget First.](https://abishekrajeshh.medium.com/the-forecast-is-185-178-short-of-budget-id-question-the-budget-first-c66976d96d58)

## What it does

- Upload or paste at least 30 months of totals, or use the sample.
- Forecasts demand three ways, tests each one on past months, and uses the one that missed by the least.
- Follows demand through to staff hours, overtime, unfilled visits, revenue, costs and operating margin.
- Runs six scenarios side by side, with sliders to try your own.
- Bridges the forecast to the budget or last month's forecast by driver, with favorable and unfavorable variances.
- Checks whether the budget is realistic against the last 12 months.
- Shows a P&L by quarter, what each extra hire is worth, and what margin is most sensitive to.
- Downloads an Excel file with working formulas.

## How to run

Download the folder and open `index.html` in a browser. There is nothing to install. The page loads its font from Google Fonts. What you type stays in the browser tab and is gone when you close it.

## What I learned

- Growth isn't always good news. In the sample, losing 5% of visits costs more margin than gaining 5% adds, because the extra visits need overtime.
- A miss against budget isn't always a miss. In the sample, the budget asks for visits to grow almost twice as fast as they did the year before.
