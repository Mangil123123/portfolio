# 🛒 WB / Ozon — Sales & Profitability Analytics (Power BI) 
##### [← Back to portfolio](../README.md) | [Переключить на русский](README_RU.md)
![WB / Ozon Analytics](Images/WB_Ozon_Analytics_en.png)

## About the project

**WB / Ozon Analytics** is an interactive analytical dashboard in Power BI for comprehensive analysis of sales, product profitability, advertising expenses and returns on Wildberries and Ozon marketplaces.

The project models the work of a seller selling through two platforms who needs a single tool to evaluate financial results and assortment effectiveness.

The dashboard allows you to track key metrics, analyze their dynamics, compare product categories and identify positions with negative profit.

> **Important:** the project is created on synthetic demonstration data. This is an educational analytical model, not a real export from Wildberries or Ozon.

### 🎯 Business task

When working on marketplaces, analyzing revenue alone is not enough. To evaluate sales efficiency, you need to take into account the cost of goods, commissions, logistics, storage, advertising and return-related costs.

**Task:** develop a single interactive report that helps to evaluate financial results and find problem areas in the assortment.

Key business questions:
- How do revenue, profit and margin change by month?
- Which product categories and products are most and least margin?
- Which SKUs show negative profit?
- What share of revenue is made up of advertising expenses and return costs?
- Why do customers return products?

**Business value:** the report allows you to consider sales together with expenses and returns, find unprofitable SKUs and compare financial results of categories and products.

## 🛠️ Tools

- Power BI Desktop
- DAX
- Power Query (M language)
- Python — demonstration dataset generation
- CSV (3 source tables)

## What I did

### 1. Data preparation

- Prepared a demonstration dataset using Python.
- Loaded and prepared CSV tables in Power Query.
- Used separate datasets for products, monthly sales and return reasons.
- Brought data to a structure suitable for building a model and calculating indicators in Power BI.

### 2. Data model

Built a model from the `Products`, `SalesMonthly`, `ReturnsReasons`, `DimDate`, `DimCategory` and `_Measures` tables.

- `Products` — products, SKU, categories, brands and prices.
- `SalesMonthly` — monthly sales, buyouts, expenses and profit.
- `ReturnsReasons` — returns by categories, months and reasons.
- `DimDate` — calendar table.
- `DimCategory` — product category directory.
- `_Measures` — DAX measures table.

Model relationships:
- `DimDate` → `SalesMonthly` — by date: the calendar defines the period for sales indicators.
- `Products` → `SalesMonthly` — by SKU: the product directory breaks sales down by item.
- `DimCategory` → `Products` — by category: the category slice filters products and, through them, sales.

The `DimDate` and `DimCategory` directories filter the facts by date and category, so revenue, profit and margin indicators are recalculated under the selected slice. Returns by reason (`ReturnsReasons`) are shown in a separate visual: it is built only from that table's own fields and shows the structure of returns by reason.

### 3. DAX measures

All indicators are calculated with separate DAX measures in the `_Measures` table — 19 base measures in total, grouped by purpose: base metrics, cost structure, funnel, SKU analytics, dynamics and return reasons. For the English version of the report, 7 more measures with English names are added that simply reference the base ones, so only the labels change.

**Выручка (выкупы)**

```dax
Выручка (выкупы) =
SUM ( 'SalesMonthly'[revenue_rub] )
```

**Прибыль**

```dax
Прибыль =
SUM ( 'SalesMonthly'[profit_rub] )
```

**Маржа %**

```dax
Маржа % =
DIVIDE ( [Прибыль], [Выручка (выкупы)] )
```

**Реклама %**

```dax
Реклама % =
DIVIDE (
    SUM ( 'SalesMonthly'[ads_rub] ),
    [Выручка (выкупы)]
)
```

**Возвраты (затраты) %**

```dax
Возвраты (затраты) % =
DIVIDE (
    SUM ( 'SalesMonthly'[returns_cost_rub] ),
    [Выручка (выкупы)]
)
```

**Доля возвратов %**

```dax
Доля возвратов % =
DIVIDE (
    SUM ( 'SalesMonthly'[returns_units] ),
    SUM ( 'SalesMonthly'[buyouts_units] )
)
```

In the product matrix the measure is displayed under the business label "Return share %".

**Убыточные SKU**

```dax
Убыточные SKU =
COUNTROWS (
    FILTER (
        VALUES ( 'SalesMonthly'[sku] ),
        [Прибыль] < 0
    )
)
```

**Возвраты по причинам**

```dax
Возвраты по причинам = SUM ( 'ReturnsReasons'[returns_units] )
```

**English measures (English version of the report)**

```dax
// English labels: each references the base measure, calculation is unchanged
Revenue (buyouts) = [Выручка (выкупы)]

Profit = [Прибыль]

Margin % = [Маржа %]

Advertising % = [Реклама %]

Return costs % = [Возвраты (затраты) %]

Unprofitable SKUs = [Убыточные SKU]

Number of returns by reason = [Возвраты по причинам]
```

**Other model measures**

```dax
// Cost structure
Комиссия % =
DIVIDE ( SUM ( 'SalesMonthly'[commission_rub] ), [Выручка (выкупы)] )

Себестоимость % =
DIVIDE ( SUM ( 'SalesMonthly'[cogs_rub] ), [Выручка (выкупы)] )

Логистика % =
DIVIDE ( SUM ( 'SalesMonthly'[logistics_rub] ), [Выручка (выкупы)] )

Хранение % =
DIVIDE ( SUM ( 'SalesMonthly'[storage_rub] ), [Выручка (выкупы)] )

Затраты на возвраты =
SUM ( 'SalesMonthly'[returns_cost_rub] )

// Funnel
Заказы = SUM ( 'SalesMonthly'[orders_units] )

Выкупы = SUM ( 'SalesMonthly'[buyouts_units] )

Средний чек (выкуп) =
DIVIDE ( [Выручка (выкупы)], SUM ( 'SalesMonthly'[buyouts_units] ) )

Прибыль на выкуп =
DIVIDE ( [Прибыль], SUM ( 'SalesMonthly'[buyouts_units] ) )

// Products
Маржа SKU % =
DIVIDE ( SUM ( 'SalesMonthly'[profit_rub] ), SUM ( 'SalesMonthly'[revenue_rub] ) )

// Dynamics
Выручка MoM % =
VAR Curr = [Выручка (выкупы)]
VAR Prev =
    CALCULATE ( [Выручка (выкупы)], PREVIOUSMONTH ( 'DimDate'[Date] ) )
RETURN
    DIVIDE ( Curr - Prev, Prev )
```

Measures use the current filter context, so indicators are recalculated when selecting a category, period and visualization elements. `Выручка MoM %` additionally shifts the date context one month back via `PREVIOUSMONTH`, so it is calculated for any selected period.

### 4. Visualization

- **KPI cards** — revenue, profit, margin, number of unprofitable SKUs, advertising expense share and return cost share.
- **Line chart** — revenue, profit and margin dynamics by month.
- **Margin by category chart** — comparison of product category margin, including categories with negative margin.
- **Returns by reason chart** — number of returns by reason.
- **Profit by product** — financial result by SKU, including products with negative profit.
- **Product matrix** — product name, revenue (buyouts), profit, margin %, advertising %, return share %.

### 5. Design

- Light minimalist theme: white page background, white cards with light gray borders and soft shadows, blue accent.
- KPI grouped at the top of the report.
- Indicators and labels formatted in rubles and percents.
- Visualizations grouped by task: dynamics, categories, returns, products.

![WB / Ozon Analytics — interactivity demo](Images/WB_Ozon_Analytics_en.gif)

## Skills applied

- Data preparation and transformation in Power Query (M language)
- Generation and organization of a demonstration dataset using Python
- Building a data model with date and category directories
- Creating DAX measures: `SUM`, `DIVIDE`, `COUNTROWS`, `FILTER`, `VALUES`, `CALCULATE`, `PREVIOUSMONTH`
- MoM dynamics via time intelligence (`CALCULATE` + `PREVIOUSMONTH`)
- Cost structure and funnel metrics: commission, COGS, logistics, storage, ads, returns, orders → buyouts → returns
- Setting up filter interaction with related model tables
- Designing KPI cards, charts and matrices in Power BI

## 📈 Key insights

Indicators below are calculated on a synthetic demonstration dataset for the period from October 1, 2024 to September 30, 2025.

- **Revenue:** 569.79 million ₽.
- **Profit:** 53.94 million ₽ at 9.47% margin.
- **Unprofitable products:** 13 SKUs have negative profit.
- **Advertising expenses:** 8.66% of revenue.
- **Return costs:** 0.81% of revenue.
- **Return share:** 15.97% of buyouts.
- **Categories «Electronics» and «Beauty»** show the highest margin; category **«Sport»** shows negative margin.

## 💡 Business recommendations

1. **Unprofitable products control.** Conduct additional analysis of 13 unprofitable SKUs: check the impact of cost, commissions, logistics, storage, advertising and return costs on final profit.
2. **Category analysis.** Study the causes of low and negative margin of individual categories, check the cost structure and the possibility of price or assortment review.
3. **Advertising expense control.** Evaluate advertising not only by expense volume, but by its impact on revenue and profit.
4. **Return reduction.** Analyze the most common return reasons and identify products and categories requiring additional attention.
5. **Separate study of the «Sport» category.** Check the expense structure and products with negative margin before making assortment decisions.
6. **Financial indicator monitoring.** Regularly track revenue, profit and margin dynamics to timely detect deterioration of financial results.

## 📂 Dataset

The project uses **synthetic data** generated with Python to demonstrate the analytical process. This is not a real export from Wildberries or Ozon personal accounts.

**Data period:** 01.10.2024 — 30.09.2025.
**Currency:** Russian ruble (₽).

The dataset includes product data, monthly sales and buyouts, expenses, profit, as well as returns and return reasons.

**Data files:** `products.csv`, `sales_monthly.csv`, `returns_reasons.csv`.

**Report file:** [📥 Download .pbix](https://raw.githubusercontent.com/Mangil123123/portfolio/main/WB_Ozon_Analytics/Files/WB_Ozon_Analytics.pbix) — final Power BI report, Power BI Desktop (free) is required to view.

Profit in the demonstration dataset is calculated taking into account commissions, logistics, storage, advertising, cost of goods and return costs. The cost of returned goods is not deducted from revenue separately; return costs include reverse logistics and 2% of the price. This is a demonstration financial model, not an accounting calculation of the seller's actual profit.

## 🗂️ Other projects

| | | |
|---|---|---|
| <a href="../RavenStack/README.md"><img src="../RavenStack/Images/RavenStack.png" width="300" alt="RavenStack"></a> | <a href="../Amazon_Ecommerce/README.md"><img src="../Amazon_Ecommerce/Images/Amazon_Ecommerce.png" width="300" alt="Amazon E-Commerce"></a> | <a href="../Olist_Ecommerce/README.md"><img src="../Olist_Ecommerce/Images/Olist_Ecommerce.png" width="300" alt="Olist E-Commerce"></a> |
| **RavenStack** | **Amazon E-Commerce** | **Olist E-Commerce** |
| SaaS revenue and churn analytics | US marketplace analytics | Brazilian e-commerce |
| | | |
| <a href="../Superstore/README.md"><img src="../Superstore/Images/Superstore.png" width="300" alt="Superstore"></a> | <a href="../Telco_Churn/README.md"><img src="../Telco_Churn/Images/Churn_Dashboard.png" width="300" alt="Telco Churn"></a> | <a href="../Airbnb_NYC/README.md"><img src="../Airbnb_NYC/images/Airbnb_NYC.png" width="300" alt="Airbnb NYC"></a> |
| **Superstore** | **Telco Churn** | **Airbnb NYC** |
| Retail sales | Telecom customer churn | Short-term rental market |
| | | |
| <a href="../AdventureWorks_Sales_Dashboard/README.md"><img src="../AdventureWorks_Sales_Dashboard/images/AdventureWorks_Sales_Dashboard.png" width="300" alt="AdventureWorks"></a> | <a href="../HR_Employee_Attrition/README.md"><img src="../HR_Employee_Attrition/images/HR_dashboard.png" width="300" alt="HR Analytics"></a> | <a href="../Netflix_analysis/README.md"><img src="../Netflix_analysis/images/Netflix_dashboard3.png" width="300" alt="Netflix"></a> |
| **AdventureWorks Sales** | **HR Employee Attrition** | **Netflix Analysis** |
| Retail sales and distribution | Employee attrition analysis | Netflix content analysis |

[← Back to portfolio](../README.md)
