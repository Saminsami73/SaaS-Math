---
title: "SaaS formulas: a practical reference"
author: "Samin Yasar Al Sami (Samin Sami)"
description: "A self-contained reference to SaaS formulas for recurring revenue, acquisition cost, churn, retention, conversion, pricing, and operations."
---

# SaaS formulas: a practical reference

**Samin Yasar Al Sami (Samin Sami)**  
https://saminsami.tech  
samin.sami@10x.ai

## How to use this reference

SaaS formulas turn business activity into measures such as recurring revenue, customer acquisition cost, churn, retention, conversion, and cash runway. This reference groups calculations by their purpose and names the inputs used in each equation.

Use the same units and time period throughout a calculation. For example, compare monthly revenue with monthly costs. When a formula divides a percentage by 100, enter the percentage as a number such as 10 for 10 percent. A result depends on the values and definitions used.

Some formulas include fixed weights or multipliers. Those values are part of the stated calculation, not universal business targets. The equations describe how to calculate a measure; they do not establish whether a result is good or bad.

### Reading the notation

| Symbol | Meaning |
| --- | --- |
| `+` | Add values. |
| `-` | Subtract the value on the right from the value on the left. |
| `*` | Multiply. |
| `/` | Divide. |
| `%` | Percentage. A formula may multiply a ratio by 100 to convert it to percent. |
| `^` | Raise a value to a power. |
| `min(a,b)` | Return the smaller value. |
| `max(a,b)` | Return the larger value. |
| `round(x)` | Round to the nearest whole number. |
| `ceil(x)` | Round up to the next whole number. |
| `mod` | Return the remainder after division. |

### Worked example: API uptime

A 30-day month contains `30 * 24 * 60 = 43,200` minutes. With 60 minutes of downtime:

```text
uptime (%) = ((43,200 - 60) / 43,200) * 100
           = 99.861%
```

The result is a percentage for that 30-day period.

## SaaS formulas and calculations

Each entry states what the calculation measures, lists its inputs, and gives the equations in calculation order. Intermediate results named in one line are used by later lines when the formula requires them.

### SaaS metrics and unit economics

#### SaaS annual contract value (ACV) calculator

This formula calculates annual contract value. Inputs: Monthly Price ($), Annual Discount (%), Implementation Fee ($), Customer Count.

**Calculation steps:** Calculate annual price as Monthly Price ($) * 12 * (1 - (Annual Discount (%)) / (100)). Calculate ACV as annual price + Implementation Fee ($). Calculate ARR as annual price * Customer Count.

```text
annual price = Monthly Price ($) * 12 * (1 - (Annual Discount (%)) / (100))
ACV = annual price + Implementation Fee ($)
ARR = annual price * Customer Count
```

#### SaaS annual contract value calculator

This formula calculates annual contract value. Inputs: Total Annual Contract Revenue ($), Number of Contracts.

**Calculation steps:** Calculate ACV as (Total Annual Contract Revenue ($)) / (Number of Contracts).

```text
ACV = (Total Annual Contract Revenue ($)) / (Number of Contracts)
```

#### SaaS ARR calculator: ARR from monthly recurring revenue

This formula calculates ARR. Inputs: Monthly Recurring Revenue (MRR) ($), Growth Rate (%/mo).

**Calculation steps:** Calculate ARR as Monthly Recurring Revenue (MRR) ($) * 12. Calculate projected as Monthly Recurring Revenue (MRR) ($) * (1 + (Growth Rate (% / mo)) / (100))^(12). Calculate projected ARR as projected * 12.

```text
ARR = Monthly Recurring Revenue (MRR) ($) * 12
projected = Monthly Recurring Revenue (MRR) ($) * (1 + (Growth Rate (% / mo)) / (100))^(12)
projected arr = projected * 12
```

#### SaaS burn multiple calculator

This formula calculates SaaS burn multiple. Inputs: Monthly Net Burn ($), Net New ARR This Month ($).

**Calculation steps:** Calculate burn multiple as (Monthly Net Burn ($)) / (Net New ARR This Month ($)).

```text
burn multiple = (Monthly Net Burn ($)) / (Net New ARR This Month ($))
```

#### CAC breakdown

This calculation gives total CAC. Inputs: Monthly Marketing Budget ($), New Customers/Month.

**Calculation steps:** Calculate total CAC as (Monthly Marketing Budget ($)) / (New Customers / Month).

```text
total cac = (Monthly Marketing Budget ($)) / (New Customers / Month)
```

#### Customer acquisition cost calculator

This formula calculates customer acquisition cost. Inputs: Total Marketing Spend (monthly), Total Sales Spend (monthly), New Customers Acquired (monthly), Average Customer LTV ($).

**Calculation steps:** Calculate CAC as (Total Marketing Spend (monthly) + Total Sales Spend (monthly)) / (New Customers Acquired (monthly)). Calculate ratio as (Average Customer LTV ($)) / (CAC).

```text
CAC = (Total Marketing Spend (monthly) + Total Sales Spend (monthly)) / (New Customers Acquired (monthly))
ratio = (Average Customer LTV ($)) / (CAC)
```

#### SaaS CAC payback calculator

This formula calculates CAC payback. Inputs: Customer Acquisition Cost ($), Monthly Revenue Per Customer ($), Gross Margin (%).

**Calculation steps:** Calculate gross profit as Monthly Revenue Per Customer ($) * (Gross Margin (%)) / (100). If gross profit > 0, calculate payback as (Customer Acquisition Cost ($)) / (gross profit); otherwise, use 0.

```text
gross profit = Monthly Revenue Per Customer ($) * (Gross Margin (%)) / (100)
payback = (Customer Acquisition Cost ($)) / (gross profit) if gross profit > 0; 0 if otherwise
```

#### SaaS customer lifetime value calculator

This formula calculates customer lifetime value. Inputs: Average Revenue Per User ($/mo), Gross Margin (%), Monthly Churn Rate (%), Customer Acquisition Cost ($).

**Calculation steps:** Calculate CLV as (Average Revenue Per User ($ / mo) * (Gross Margin (%)) / (100)) / ((Monthly Churn Rate (%)) / (100)). Calculate LTV:CAC as (CLV) / (Customer Acquisition Cost ($)). Calculate months as (1) / ((Monthly Churn Rate (%)) / (100)).

```text
CLV = (Average Revenue Per User ($ / mo) * (Gross Margin (%)) / (100)) / ((Monthly Churn Rate (%)) / (100))
LTV:CAC = (CLV) / (Customer Acquisition Cost ($))
months = (1) / ((Monthly Churn Rate (%)) / (100))
```

#### SaaS customer success health calculator

This formula calculates customer success health. Inputs: Total Customers, Customers at Risk, CS Team Size, Net Revenue Retention (%).

**Calculation steps:** Calculate customers per cs as round((Total Customers) / (CS Team Size)). Calculate risk pct as (Customers at Risk) / (Total Customers) * 100. Calculate NRR score as min(40, (Net Revenue Retention (%)) / (120) * 40). Calculate risk score as max(0, 30 - risk pct). Calculate coverage score as min(30, (50) / (customers per cs) * 30). Calculate cs score as nrr score + risk score + coverage score.

```text
customers per cs = round((Total Customers) / (CS Team Size))
risk pct = (Customers at Risk) / (Total Customers) * 100
nrr score = min(40, (Net Revenue Retention (%)) / (120) * 40)
risk score = max(0, 30 - risk pct)
coverage score = min(30, (50) / (customers per cs) * 30)
cs score = nrr score + risk score + coverage score
```

#### SaaS dollar retention calculator

This formula calculates dollar retention. Inputs: Starting MRR ($), Expansion MRR ($), Contraction MRR ($), Churned MRR ($).

**Calculation steps:** If Starting MRR ($) > 0, calculate NDR as (Starting MRR ($) + Expansion MRR ($) - Contraction MRR ($) - Churned MRR ($)) / (Starting MRR ($)) * 100; otherwise, use 0.

```text
ndr = (Starting MRR ($) + Expansion MRR ($) - Contraction MRR ($) - Churned MRR ($)) / (Starting MRR ($)) * 100 if Starting MRR ($) > 0; 0 if otherwise
```

#### SaaS dunning recovery rate calculator: recovered and lost revenue

This formula calculates dunning recovery rate. Inputs: Failed Payments, Recovered via Dunning, Avg Payment Value ($), Dunning Emails Sent.

**Calculation steps:** Calculate recovery rate as (Recovered via Dunning) / (Failed Payments) * 100. Calculate revenue recovered as Recovered via Dunning * Avg Payment Value ($). Calculate revenue lost as (Failed Payments - Recovered via Dunning) * Avg Payment Value ($). Calculate email rate as (Recovered via Dunning) / (Dunning Emails Sent) * 100.

```text
recovery rate = (Recovered via Dunning) / (Failed Payments) * 100
revenue recovered = Recovered via Dunning * Avg Payment Value ($)
revenue lost = (Failed Payments - Recovered via Dunning) * Avg Payment Value ($)
email rate = (Recovered via Dunning) / (Dunning Emails Sent) * 100
```

#### SaaS expansion revenue calculator

This formula calculates expansion revenue. Inputs: Current Customers, Current ARPU ($/mo), Upsell Conversion Rate (%), Upsell Value ($/mo per customer).

**Calculation steps:** Calculate expansion as Current Customers * (Upsell Conversion Rate (%)) / (100) * Upsell Value ($ / mo per customer). Calculate new ARPU as Current ARPU ($ / mo) + (expansion) / (Current Customers).

```text
expansion = Current Customers * (Upsell Conversion Rate (%)) / (100) * Upsell Value ($ / mo per customer)
new arpu = Current ARPU ($ / mo) + (expansion) / (Current Customers)
```

#### SaaS freemium conversion funnel

This calculation gives trial starters. Inputs: Free Users (monthly), Trial Starters (% of free), Trial-to-Paid Conversion (%), Average Paid Plan ($/month).

**Calculation steps:** Calculate trial starters as Free Users (monthly) * Trial Starters (% of free). Calculate paid users as trial starters * Trial - to - Paid Conversion (%). Calculate overall conv as (paid users) / (Free Users (monthly)) * 100. Calculate new MRR as paid users * Average Paid Plan ($ / month).

```text
trial starters = Free Users (monthly) * Trial Starters (% of free)
paid users = trial starters * Trial - to - Paid Conversion (%)
overall conv = (paid users) / (Free Users (monthly)) * 100
new mrr = paid users * Average Paid Plan ($ / month)
```

#### SaaS gross dollar retention calculator

This formula calculates gross dollar retention. Inputs: Revenue at Start ($), Revenue Lost to Churn ($), Revenue Lost to Downgrades ($).

**Calculation steps:** Calculate gdr as (Revenue at Start ($) - Revenue Lost to Churn ($) - Revenue Lost to Downgrades ($)) / (Revenue at Start ($)) * 100.

```text
gdr = (Revenue at Start ($) - Revenue Lost to Churn ($) - Revenue Lost to Downgrades ($)) / (Revenue at Start ($)) * 100
```

#### Landing page ROI calculator

This formula calculates landing page ROI. Inputs: Landing Page Cost ($), Monthly Visitors, Conversion Rate (%), Customer Value ($/mo).

**Calculation steps:** Calculate monthly conversions as round(Monthly Visitors * Conversion Rate (%)). Calculate monthly revenue as monthly conversions * Customer Value ($ / mo). Calculate monthly ROI as round((monthly revenue - Landing Page Cost ($)) / (Landing Page Cost ($)) * 100). Calculate payback as (Landing Page Cost ($)) / (monthly revenue). Calculate year revenue as monthly revenue * 12 - Landing Page Cost ($).

```text
monthly conversions = round(Monthly Visitors * Conversion Rate (%))
monthly revenue = monthly conversions * Customer Value ($ / mo)
monthly roi = round((monthly revenue - Landing Page Cost ($)) / (Landing Page Cost ($)) * 100)
payback = (Landing Page Cost ($)) / (monthly revenue)
year revenue = monthly revenue * 12 - Landing Page Cost ($)
```

#### SaaS logo churn calculator: churn and customer growth

This formula calculates logo churn. Inputs: Customers at Start, Customers Churned, New Customers Added, ARPU ($/mo).

**Calculation steps:** Calculate churn rate as (Customers Churned) / (Customers at Start) * 100. Calculate end customers as Customers at Start - Customers Churned + New Customers Added. Calculate net growth as (end customers - Customers at Start) / (Customers at Start) * 100. Calculate revenue impact as Customers Churned * ARPU ($ / mo).

```text
churn rate = (Customers Churned) / (Customers at Start) * 100
end customers = Customers at Start - Customers Churned + New Customers Added
net growth = (end customers - Customers at Start) / (Customers at Start) * 100
revenue impact = Customers Churned * ARPU ($ / mo)
```

#### SaaS magic number calculator: quarterly sales efficiency

This formula calculates magic number. Inputs: Net New ARR (last quarter) ($), Sales & Marketing Spend (last quarter) ($).

**Calculation steps:** Calculate magic as (Net New ARR (last quarter) ($)) / (Sales & Marketing Spend (last quarter) ($)).

```text
magic = (Net New ARR (last quarter) ($)) / (Sales & Marketing Spend (last quarter) ($))
```

#### SaaS MRR calculator

This formula calculates MRR. Inputs: Number of Customers, Average Revenue Per User ($/mo), Annual Plan Discount (%).

**Calculation steps:** Calculate MRR as Number of Customers * Average Revenue Per User ($ / mo). Calculate annual as MRR * 12.

```text
MRR = Number of Customers * Average Revenue Per User ($ / mo)
annual = MRR * 12
```

#### SaaS MRR from customers calculator

This formula calculates MRR from customers. Inputs: Number of Customers, Avg Revenue Per Customer ($/mo), Annual vs Monthly Split (% annual).

**Calculation steps:** Calculate MRR as Number of Customers * Avg Revenue Per Customer ($ / mo). Calculate ARR as MRR * 12. Calculate annual MRR as MRR * (Annual vs Monthly Split (% annual)) / (100). Calculate monthly MRR as MRR * (1 - (Annual vs Monthly Split (% annual)) / (100)).

```text
MRR = Number of Customers * Avg Revenue Per Customer ($ / mo)
ARR = MRR * 12
annual mrr = MRR * (Annual vs Monthly Split (% annual)) / (100)
monthly mrr = MRR * (1 - (Annual vs Monthly Split (% annual)) / (100))
```

#### SaaS monthly recurring revenue (MRR) growth calculator

This formula calculates MRR growth. Inputs: Current MRR ($), New Customers/Month, ARPU ($), Monthly Churn (%).

**Calculation steps:** Calculate new MRR as New Customers / Month * ARPU ($). Calculate churned MRR as Current MRR ($) * (Monthly Churn (%)) / (100).

```text
new mrr = New Customers / Month * ARPU ($)
churned mrr = Current MRR ($) * (Monthly Churn (%)) / (100)
```

#### SaaS net dollar retention calculator: cohort net dollar retention

This formula calculates net dollar retention. Inputs: Starting ARR from Cohort ($), Expansion Revenue ($), Downgrade Revenue ($), Churned ARR ($).

**Calculation steps:** Calculate ending ARR as Starting ARR from Cohort ($) + Expansion Revenue ($) - Downgrade Revenue ($) - Churned ARR ($). Calculate NDR as (ending arr) / (Starting ARR from Cohort ($)) * 100. Calculate expansion rate as (Expansion Revenue ($)) / (Starting ARR from Cohort ($)) * 100. Calculate churn rate as (Churned ARR ($)) / (Starting ARR from Cohort ($)) * 100.

```text
ending arr = Starting ARR from Cohort ($) + Expansion Revenue ($) - Downgrade Revenue ($) - Churned ARR ($)
ndr = (ending arr) / (Starting ARR from Cohort ($)) * 100
expansion rate = (Expansion Revenue ($)) / (Starting ARR from Cohort ($)) * 100
churn rate = (Churned ARR ($)) / (Starting ARR from Cohort ($)) * 100
```

#### SaaS net dollar retention calculator: retention between two periods

This formula calculates net dollar retention. Inputs: Revenue from Cohort at Start ($), Revenue from Same Cohort Now ($).

**Calculation steps:** Calculate NDR as (Revenue from Same Cohort Now ($)) / (Revenue from Cohort at Start ($)) * 100.

```text
ndr = (Revenue from Same Cohort Now ($)) / (Revenue from Cohort at Start ($)) * 100
```

#### SaaS net revenue retention calculator

This formula calculates net revenue retention. Inputs: Starting MRR ($), Churned MRR ($), Downgrade MRR ($), Expansion MRR ($).

**Calculation steps:** Calculate gross retention as (Starting MRR ($) - Churned MRR ($) - Downgrade MRR ($)) / (Starting MRR ($)) * 100. Calculate net retention as (Starting MRR ($) - Churned MRR ($) - Downgrade MRR ($) + Expansion MRR ($)) / (Starting MRR ($)) * 100. Calculate expansion rate as (Expansion MRR ($)) / (Starting MRR ($)) * 100.

```text
gross retention = (Starting MRR ($) - Churned MRR ($) - Downgrade MRR ($)) / (Starting MRR ($)) * 100
net retention = (Starting MRR ($) - Churned MRR ($) - Downgrade MRR ($) + Expansion MRR ($)) / (Starting MRR ($)) * 100
expansion rate = (Expansion MRR ($)) / (Starting MRR ($)) * 100
```

#### SaaS NRR calculator: net revenue retention

This formula calculates NRR. Inputs: Starting MRR ($), Expansion Revenue ($), Contraction Revenue ($), Churned Revenue ($).

**Calculation steps:** Calculate NRR as (Starting MRR ($) + Expansion Revenue ($) - Contraction Revenue ($) - Churned Revenue ($)) / (Starting MRR ($)) * 100. Calculate end MRR as Starting MRR ($) + Expansion Revenue ($) - Contraction Revenue ($) - Churned Revenue ($).

```text
NRR = (Starting MRR ($) + Expansion Revenue ($) - Contraction Revenue ($) - Churned Revenue ($)) / (Starting MRR ($)) * 100
end mrr = Starting MRR ($) + Expansion Revenue ($) - Contraction Revenue ($) - Churned Revenue ($)
```

#### SaaS payback period calculator

This formula calculates payback period. Inputs: Customer Acquisition Cost ($), Average Revenue Per User ($/mo), Gross Margin (%), Monthly Churn Rate (%).

**Calculation steps:** Calculate monthly profit as Average Revenue Per User ($ / mo) * (Gross Margin (%)) / (100). Calculate payback as (Customer Acquisition Cost ($)) / (monthly profit). Calculate LTV as (monthly profit) / ((Monthly Churn Rate (%)) / (100)). Calculate LTV:CAC as (LTV) / (Customer Acquisition Cost ($)).

```text
monthly profit = Average Revenue Per User ($ / mo) * (Gross Margin (%)) / (100)
payback = (Customer Acquisition Cost ($)) / (monthly profit)
LTV = (monthly profit) / ((Monthly Churn Rate (%)) / (100))
LTV:CAC = (LTV) / (Customer Acquisition Cost ($))
```

#### SaaS pricing tier optimizer

This calculation gives current revenue. Inputs: Basic Tier Price ($), Pro Tier Price ($), Enterprise Tier Price ($), Current Customers.

**Calculation steps:** Calculate current revenue as Current Customers * 0.6 * Basic Tier Price ($) + Current Customers * 0.3 * Pro Tier Price ($) + Current Customers * 0.1 * Enterprise Tier Price ($). Calculate optimal pro as Basic Tier Price ($) * 2.5. Calculate optimal enterprise as Basic Tier Price ($) * 10. Calculate optimal revenue as Current Customers * 0.6 * Basic Tier Price ($) + Current Customers * 0.3 * optimal pro + Current Customers * 0.1 * optimal enterprise.

```text
current revenue = Current Customers * 0.6 * Basic Tier Price ($) + Current Customers * 0.3 * Pro Tier Price ($) + Current Customers * 0.1 * Enterprise Tier Price ($)
optimal pro = Basic Tier Price ($) * 2.5
optimal enterprise = Basic Tier Price ($) * 10
optimal revenue = Current Customers * 0.6 * Basic Tier Price ($) + Current Customers * 0.3 * optimal pro + Current Customers * 0.1 * optimal enterprise
```

#### SaaS revenue churn calculator: gross churn, net churn, and retention

This formula calculates revenue churn. Inputs: Starting MRR ($), Churned MRR ($), Downgrade MRR ($), Expansion MRR ($).

**Calculation steps:** Calculate gross churn as (Churned MRR ($) + Downgrade MRR ($)) / (Starting MRR ($)) * 100. Calculate net churn as (Churned MRR ($) + Downgrade MRR ($) - Expansion MRR ($)) / (Starting MRR ($)) * 100. Calculate NRR as (Starting MRR ($) - Churned MRR ($) - Downgrade MRR ($) + Expansion MRR ($)) / (Starting MRR ($)) * 100. Calculate end MRR as Starting MRR ($) - Churned MRR ($) - Downgrade MRR ($) + Expansion MRR ($).

```text
gross churn = (Churned MRR ($) + Downgrade MRR ($)) / (Starting MRR ($)) * 100
net churn = (Churned MRR ($) + Downgrade MRR ($) - Expansion MRR ($)) / (Starting MRR ($)) * 100
NRR = (Starting MRR ($) - Churned MRR ($) - Downgrade MRR ($) + Expansion MRR ($)) / (Starting MRR ($)) * 100
end mrr = Starting MRR ($) - Churned MRR ($) - Downgrade MRR ($) + Expansion MRR ($)
```

#### SaaS revenue churn calculator: rate

This formula calculates revenue churn. Inputs: Revenue at Start ($), Revenue Churned ($).

**Calculation steps:** Calculate rate as (Revenue Churned ($)) / (Revenue at Start ($)) * 100.

```text
rate = (Revenue Churned ($)) / (Revenue at Start ($)) * 100
```

#### SaaS revenue per employee calculator

This formula calculates revenue per employee. Inputs: Annual Revenue ($), Number of Employees.

**Calculation steps:** Calculate rpe as (Annual Revenue ($)) / (Number of Employees).

```text
rpe = (Annual Revenue ($)) / (Number of Employees)
```

#### SaaS revenue retention calculator

This formula calculates revenue retention. Inputs: Starting MRR, Churned MRR, Expansion MRR, Contraction MRR.

**Calculation steps:** Calculate net MRR as Starting MRR - Churned MRR + Expansion MRR - Contraction MRR. Calculate NRR as (net mrr) / (Starting MRR) * 100. Calculate gross retention as (Starting MRR - Churned MRR) / (Starting MRR) * 100.

```text
net mrr = Starting MRR - Churned MRR + Expansion MRR - Contraction MRR
NRR = (net mrr) / (Starting MRR) * 100
gross retention = (Starting MRR - Churned MRR) / (Starting MRR) * 100
```

#### SaaS pricing audit

This calculation gives ARPU. Inputs: Number of Customers, Current Pricing Tier.

**Calculation steps:** If Current Pricing Tier > 0, calculate ARPU as (Number of Customers) / (Current Pricing Tier); otherwise, use 0.

```text
ARPU = (Number of Customers) / (Current Pricing Tier) if Current Pricing Tier > 0; 0 if otherwise
```

#### SaaS pricing calculator: price from cost and gross margin

This formula calculates pricing. Inputs: Monthly Cost Per Customer ($), Target Gross Margin (%), Competitor Average Price ($/mo).

**Calculation steps:** Calculate min price as (Monthly Cost Per Customer ($)) / (1 - (Target Gross Margin (%)) / (100)). Calculate competitor based as Competitor Average Price ($ / mo) * 0.9. Calculate recommended as max(min price, competitor based).

```text
min price = (Monthly Cost Per Customer ($)) / (1 - (Target Gross Margin (%)) / (100))
competitor based = Competitor Average Price ($ / mo) * 0.9
recommended = max(min price, competitor based)
```

#### SaaS sales efficiency calculator

This formula calculates sales efficiency. Inputs: Revenue Generated ($/mo), Number of Sales Reps, Average Rep Cost ($/mo including overhead).

**Calculation steps:** Calculate per rep as (Revenue Generated ($ / mo)) / (Number of Sales Reps). Calculate ROI as (per rep) / (Average Rep Cost ($ / mo including overhead)) * 100.

```text
per rep = (Revenue Generated ($ / mo)) / (Number of Sales Reps)
ROI = (per rep) / (Average Rep Cost ($ / mo including overhead)) * 100
```

#### SaaS sales velocity calculator

This formula calculates sales velocity. Inputs: Open Opportunities, Average Deal Size ($), Win Rate (%).

**Calculation steps:** Calculate pipeline value as Open Opportunities * Average Deal Size ($). Calculate expected revenue as pipeline value * (Win Rate (%)) / (100).

```text
pipeline value = Open Opportunities * Average Deal Size ($)
expected revenue = pipeline value * (Win Rate (%)) / (100)
```

#### SaaS trial conversion calculator: trial revenue and conversion

This formula calculates trial conversion. Inputs: Free Trial Signups/Month, Trial-to-Paid Conversions, Plan Price ($/mo).

**Calculation steps:** Calculate conversion rate as (Trial - to - Paid Conversions) / (Free Trial Signups / Month) * 100. Calculate monthly revenue as Trial - to - Paid Conversions * Plan Price ($ / mo). Calculate annual revenue as monthly revenue * 12. Calculate revenue per trial as (monthly revenue) / (Free Trial Signups / Month).

```text
conversion rate = (Trial - to - Paid Conversions) / (Free Trial Signups / Month) * 100
monthly revenue = Trial - to - Paid Conversions * Plan Price ($ / mo)
annual revenue = monthly revenue * 12
revenue per trial = (monthly revenue) / (Free Trial Signups / Month)
```

#### SaaS trial-to-paid conversion calculator

This formula calculates trial-to- conversion. Inputs: Trial Signups/Month, Trial-to-Paid Conversion (%), Paid Plan Price ($/mo).

**Calculation steps:** Calculate paid as Trial Signups / Month * (Trial - to - Paid Conversion (%)) / (100). Calculate revenue as paid * Paid Plan Price ($ / mo).

```text
paid = Trial Signups / Month * (Trial - to - Paid Conversion (%)) / (100)
revenue = paid * Paid Plan Price ($ / mo)
```

#### Unit economics calculator

This formula calculates unit economics. Inputs: Monthly Revenue ($), Monthly Costs ($), Number of Customers.

**Calculation steps:** Calculate profit as (Monthly Revenue ($) - Monthly Costs ($)) / (Number of Customers). Calculate margin as (Monthly Revenue ($) - Monthly Costs ($)) / (Monthly Revenue ($)) * 100.

```text
profit = (Monthly Revenue ($) - Monthly Costs ($)) / (Number of Customers)
margin = (Monthly Revenue ($) - Monthly Costs ($)) / (Monthly Revenue ($)) * 100
```

### Growth, acquisition, and conversion

#### A/B test results tracker

This calculation gives a rate. Inputs: A Visitors, A Conversions, B Visitors, B Conversions.

**Calculation steps:** Calculate a rate as (Conversions) / (Visitors) * 100. Calculate b rate as (Conversions) / (Visitors) * 100. Calculate improvement as (b rate - a rate) / (a rate) * 100. Calculate min sample as min(Visitors, Visitors). Calculate is significant as min sample >  = 100 AND |improvement| >  = 10.

```text
a rate = (Conversions) / (Visitors) * 100
b rate = (Conversions) / (Visitors) * 100
improvement = (b rate - a rate) / (a rate) * 100
min sample = min(Visitors, Visitors)
is significant = min sample >  = 100 AND |improvement| >  = 10
```

#### SaaS bounce rate calculator

This formula calculates bounce rate. Inputs: Total Visitors, Visitors Who Left Without Action.

**Calculation steps:** Calculate rate as (Visitors Who Left Without Action) / (Total Visitors) * 100.

```text
rate = (Visitors Who Left Without Action) / (Total Visitors) * 100
```

#### SaaS freemium conversion calculator: conversion rate

This formula calculates freemium conversion. Inputs: Free Users at Start, Users Who Converted to Paid.

**Calculation steps:** Calculate rate as (Users Who Converted to Paid) / (Free Users at Start) * 100.

```text
rate = (Users Who Converted to Paid) / (Free Users at Start) * 100
```

#### SaaS lead conversion calculator

This formula calculates lead conversion. Inputs: Total Leads, MQLs (Qualified), SQLs (Sales Qualified), Closed Won.

**Calculation steps:** Calculate conversion as (Closed Won) / (Total Leads) * 100. Calculate MQL rate as (MQLs (Qualified)) / (Total Leads) * 100. Calculate SQL rate as (SQLs (Sales Qualified)) / (MQLs (Qualified)) * 100. Calculate close rate as (Closed Won) / (SQLs (Sales Qualified)) * 100.

```text
conversion = (Closed Won) / (Total Leads) * 100
mql rate = (MQLs (Qualified)) / (Total Leads) * 100
sql rate = (SQLs (Sales Qualified)) / (MQLs (Qualified)) * 100
close rate = (Closed Won) / (SQLs (Sales Qualified)) * 100
```

#### SaaS lead velocity calculator

This formula calculates lead velocity. Inputs: Leads This Month, Leads Last Month.

**Calculation steps:** Calculate velocity as (Leads This Month - Leads Last Month) / (Leads Last Month) * 100.

```text
velocity = (Leads This Month - Leads Last Month) / (Leads Last Month) * 100
```

#### SaaS referral program calculator

This formula calculates referral program. Inputs: Current Users, Referral Rate (%), Avg Referrals per User, Conversion Rate (%).

**Calculation steps:** Calculate k as Referral Rate (%) * Avg Referrals per User * Conversion Rate (%). Calculate new users as round(Current Users * k).

```text
k = Referral Rate (%) * Avg Referrals per User * Conversion Rate (%)
new users = round(Current Users * k)
```

#### SaaS rule of 40 calculator

This formula calculates rule of 40. Inputs: Yo Y Growth Rate (%), Profit Margin (%).

**Calculation steps:** Calculate score as YoY Growth Rate (%) + Profit Margin (%).

```text
score = YoY Growth Rate (%) + Profit Margin (%)
```

#### SaaS trial conversion calculator: trial-to-paid conversion rate

This formula calculates trial conversion. Inputs: Trial Users, Users Who Converted to Paid.

**Calculation steps:** Calculate rate as (Users Who Converted to Paid) / (Trial Users) * 100.

```text
rate = (Users Who Converted to Paid) / (Trial Users) * 100
```

#### SaaS viral coefficient calculator: invitation and acceptance rates

This formula calculates viral coefficient. Inputs: Current Users, Monthly Invites Sent, Invites Accepted, Referral Signups.

**Calculation steps:** Calculate k factor as (Referral Signups) / (Current Users). Calculate invite rate as (Monthly Invites Sent) / (Current Users) * 100. Calculate accept rate as (Invites Accepted) / (Monthly Invites Sent) * 100.

```text
k factor = (Referral Signups) / (Current Users)
invite rate = (Monthly Invites Sent) / (Current Users) * 100
accept rate = (Invites Accepted) / (Monthly Invites Sent) * 100
```

#### SaaS viral coefficient calculator: coefficient from invitations

This formula calculates viral coefficient. Inputs: Average Invitations Per User, Acceptance Rate (%).

**Calculation steps:** Calculate k as Average Invitations Per User * (Acceptance Rate (%)) / (100).

```text
k = Average Invitations Per User * (Acceptance Rate (%)) / (100)
```

### Pricing, packaging, and monetization

#### SaaS chargeback rate calculator: chargeback rate

This formula calculates chargeback rate. Inputs: Total Transactions, Chargebacks.

**Calculation steps:** Calculate rate as (Chargebacks) / (Total Transactions) * 100.

```text
rate = (Chargebacks) / (Total Transactions) * 100
```

#### SaaS failed payment rate calculator: failed payment rate

This formula calculates failed payment rate. Inputs: Total Payment Attempts, Failed Payments.

**Calculation steps:** Calculate rate as (Failed Payments) / (Total Payment Attempts) * 100.

```text
rate = (Failed Payments) / (Total Payment Attempts) * 100
```

#### SaaS payment retry success calculator: retry success rate

This formula calculates payment retry success. Inputs: Failed Payments Retried, Payments Succeeded on Retry.

**Calculation steps:** Calculate rate as (Payments Succeeded on Retry) / (Failed Payments Retried) * 100.

```text
rate = (Payments Succeeded on Retry) / (Failed Payments Retried) * 100
```

#### SaaS payment success rate calculator: payment success rate

This formula calculates payment success rate. Inputs: Total Payment Attempts, Successful Payments.

**Calculation steps:** Calculate rate as (Successful Payments) / (Total Payment Attempts) * 100.

```text
rate = (Successful Payments) / (Total Payment Attempts) * 100
```

#### SaaS refund rate calculator: refund rate

This formula calculates refund rate. Inputs: Total Transactions, Refunded Transactions.

**Calculation steps:** Calculate rate as (Refunded Transactions) / (Total Transactions) * 100.

```text
rate = (Refunded Transactions) / (Total Transactions) * 100
```

#### SaaS API rate limit calculator

This formula calculates API rate limit. Inputs: Active Users, Actions per User / Hour, API Calls per Action, Rate Limit (requests / minute).

**Calculation steps:** Calculate RPM as round((Active Users * Actions per User / Hour * API Calls per Action) / (60)). Calculate pct as (RPM) / (Rate Limit (requests / minute)) * 100.

```text
RPM = round((Active Users * Actions per User / Hour * API Calls per Action) / (60))
pct = (RPM) / (Rate Limit (requests / minute)) * 100
```

#### Competitive analysis calculator

This formula calculates competitive analysis. Inputs: Your Feature Score (1-10), Competitor Feature Score (1-10), Your Pricing Score (1-10), Competitor Pricing Score (1-10).

**Calculation steps:** Calculate your score as (Your Feature Score (1 - 10) + Your Pricing Score (1 - 10)) / (20) * 100. Calculate comp score as (Competitor Feature Score (1 - 10) + Competitor Pricing Score (1 - 10)) / (20) * 100.

```text
your score = (Your Feature Score (1 - 10) + Your Pricing Score (1 - 10)) / (20) * 100
comp score = (Competitor Feature Score (1 - 10) + Competitor Pricing Score (1 - 10)) / (20) * 100
```

#### SaaS pricing tier generator

This calculation gives multiplier. Inputs: Base Cost per User ($), Target Margin (%).

**Calculation steps:** Calculate multiplier as (1) / (1 - (Target Margin (%)) / (100)). Calculate starter price as ceil(Base Cost per User ($) * multiplier * 2). Calculate pro price as ceil(Base Cost per User ($) * multiplier * 4). Calculate enterprise price as ceil(Base Cost per User ($) * multiplier * 8).

```text
multiplier = (1) / (1 - (Target Margin (%)) / (100))
starter price = ceil(Base Cost per User ($) * multiplier * 2)
pro price = ceil(Base Cost per User ($) * multiplier * 4)
enterprise price = ceil(Base Cost per User ($) * multiplier * 8)
```

#### SaaS chargeback rate calculator: chargeback losses and recovery

This formula calculates chargeback rate. Inputs: Monthly Transactions, Chargebacks This Month, Avg Transaction Value ($), Dispute Win Rate (%).

**Calculation steps:** Calculate chargeback rate as (Chargebacks This Month) / (Monthly Transactions) * 100. Calculate monthly loss as Chargebacks This Month * Avg Transaction Value ($). Calculate annual loss as monthly loss * 12. Calculate recovered as monthly loss * (Dispute Win Rate (%)) / (100).

```text
chargeback rate = (Chargebacks This Month) / (Monthly Transactions) * 100
monthly loss = Chargebacks This Month * Avg Transaction Value ($)
annual loss = monthly loss * 12
recovered = monthly loss * (Dispute Win Rate (%)) / (100)
```

#### SaaS failed payment rate calculator: payment failures and revenue at risk

This formula calculates failed payment rate. Inputs: Monthly Transactions, Failed Payments, Avg Payment Value ($), Current Recovery Rate (%).

**Calculation steps:** Calculate failure rate as (Failed Payments) / (Monthly Transactions) * 100. Calculate monthly at risk as Failed Payments * Avg Payment Value ($). Calculate current recovered as monthly at risk * (Current Recovery Rate (%)) / (100). Calculate potential as monthly at risk * 0.6 - current recovered.

```text
failure rate = (Failed Payments) / (Monthly Transactions) * 100
monthly at risk = Failed Payments * Avg Payment Value ($)
current recovered = monthly at risk * (Current Recovery Rate (%)) / (100)
potential = monthly at risk * 0.6 - current recovered
```

#### SaaS payment retry success calculator: recovery and revenue impact

This formula calculates payment retry success. Inputs: Failed Payments/Month, Avg Payment Value ($), Retry Success Rate (%).

**Calculation steps:** Calculate recovered as round(Failed Payments / Month * (Retry Success Rate (%)) / (100)). Calculate revenue recovered as recovered * Avg Payment Value ($). Calculate revenue lost as (Failed Payments / Month - recovered) * Avg Payment Value ($). Calculate potential as revenue lost * 0.6.

```text
recovered = round(Failed Payments / Month * (Retry Success Rate (%)) / (100))
revenue recovered = recovered * Avg Payment Value ($)
revenue lost = (Failed Payments / Month - recovered) * Avg Payment Value ($)
potential = revenue lost * 0.6
```

#### SaaS refund rate calculator: refund losses and annual impact

This formula calculates refund rate. Inputs: Total Customers, Refunds This Month, Average Plan Price ($/mo).

**Calculation steps:** Calculate refund rate as (Refunds This Month) / (Total Customers) * 100. Calculate monthly loss as Refunds This Month * Average Plan Price ($ / mo). Calculate annual loss as monthly loss * 12. Calculate preventable as annual loss * 0.5.

```text
refund rate = (Refunds This Month) / (Total Customers) * 100
monthly loss = Refunds This Month * Average Plan Price ($ / mo)
annual loss = monthly loss * 12
preventable = annual loss * 0.5
```

### Retention, churn, and customer success

#### SaaS time to value calculator

This formula calculates time to value. Inputs: Setup Time (minutes), First Action Time (minutes), Value Realization Time (minutes).

**Calculation steps:** Calculate TTV as Setup Time (minutes) + First Action Time (minutes) + Value Realization Time (minutes).

```text
ttv = Setup Time (minutes) + First Action Time (minutes) + Value Realization Time (minutes)
```

#### SaaS activation rate calculator: activation rate

This formula calculates activation rate. Inputs: Total Signups, Activated Users (completed key action).

**Calculation steps:** Calculate rate as (Activated Users (completed key action)) / (Total Signups) * 100.

```text
rate = (Activated Users (completed key action)) / (Total Signups) * 100
```

#### SaaS churn rate calculator

This formula calculates churn rate. Inputs: Customers at Start of Month, Customers Churned This Month, New Customers This Month.

**Calculation steps:** Calculate monthly churn as (Customers Churned This Month) / (Customers at Start of Month) * 100. Calculate annual churn as 1 - (1 - (monthly churn) / (100))^(12) * 100. Calculate end as Customers at Start of Month - Customers Churned This Month + New Customers This Month.

```text
monthly churn = (Customers Churned This Month) / (Customers at Start of Month) * 100
annual churn = 1 - (1 - (monthly churn) / (100))^(12) * 100
end = Customers at Start of Month - Customers Churned This Month + New Customers This Month
```

#### SaaS cohort retention calculator: retention at months 1, 3, and 6

This formula calculates cohort retention. Inputs: Cohort Size, Month 1 Retained, Month 3 Retained, Month 6 Retained.

**Calculation steps:** Calculate retention1 as (Month 1 Retained) / (Cohort Size) * 100. Calculate retention3 as (Month 3 Retained) / (Cohort Size) * 100. Calculate retention6 as (Month 6 Retained) / (Cohort Size) * 100.

```text
retention1 = (Month 1 Retained) / (Cohort Size) * 100
retention3 = (Month 3 Retained) / (Cohort Size) * 100
retention6 = (Month 6 Retained) / (Cohort Size) * 100
```

#### SaaS cohort retention calculator: retention over a selected period

This formula calculates cohort retention. Inputs: Users in Cohort (at start), Users Retained After Period.

**Calculation steps:** Calculate rate as (Users Retained After Period) / (Users in Cohort (at start)) * 100.

```text
rate = (Users Retained After Period) / (Users in Cohort (at start)) * 100
```

#### SaaS customer satisfaction score (CSAT) calculator

This formula calculates CSAT. Inputs: Satisfied Responses (4-5), Neutral Responses (3), Dissatisfied (1-2), Total Responses.

**Calculation steps:** If Total Responses > 0, calculate CSAT as (Satisfied Responses (4 - 5)) / (Total Responses) * 100; otherwise, report N/A. If Total Responses > 0, calculate sat pct as (Satisfied Responses (4 - 5)) / (Total Responses) * 100; otherwise, use 0. If Total Responses > 0, calculate neu pct as (Neutral Responses (3)) / (Total Responses) * 100; otherwise, use 0. If Total Responses > 0, calculate dis pct as (Dissatisfied (1 - 2)) / (Total Responses) * 100; otherwise, use 0.

```text
CSAT = (Satisfied Responses (4 - 5)) / (Total Responses) * 100 if Total Responses > 0; N / A if otherwise
sat pct = (Satisfied Responses (4 - 5)) / (Total Responses) * 100 if Total Responses > 0; 0 if otherwise
neu pct = (Neutral Responses (3)) / (Total Responses) * 100 if Total Responses > 0; 0 if otherwise
dis pct = (Dissatisfied (1 - 2)) / (Total Responses) * 100 if Total Responses > 0; 0 if otherwise
```

#### SaaS customer effort score calculator

This formula calculates customer effort score. Inputs: Total Survey Responses, Low Effort (1-2), High Effort (4-5).

**Calculation steps:** Calculate low pct as (Low Effort (1 - 2)) / (Total Survey Responses) * 100. Calculate high pct as (High Effort (4 - 5)) / (Total Survey Responses) * 100.

```text
low pct = (Low Effort (1 - 2)) / (Total Survey Responses) * 100
high pct = (High Effort (4 - 5)) / (Total Survey Responses) * 100
```

#### SaaS customer health score calculator: engagement and satisfaction inputs

This formula calculates customer health score. Inputs: Login Frequency (days/week), Feature Usage (%), Support Tickets (monthly), NPS Score.

**Calculation steps:** Calculate engagement as min(50, Login Frequency (days / week) * 8 + Feature Usage (%) * 0.5). Calculate satisfaction as min(40, (NPS Score + 100) / (5)). Calculate friction as max(0, Support Tickets (monthly) * 5). Calculate health as max(0, engagement + satisfaction - friction).

```text
engagement = min(50, Login Frequency (days / week) * 8 + Feature Usage (%) * 0.5)
satisfaction = min(40, (NPS Score + 100) / (5))
friction = max(0, Support Tickets (monthly) * 5)
health = max(0, engagement + satisfaction - friction)
```

#### SaaS customer health score calculator: usage, activity, and support inputs

This formula calculates customer health score. Inputs: Login Frequency (days/week, 0-7), Feature Usage (% of features used, 0-100), Days Since Last Activity (0-90), Support Tickets (0-10).

**Calculation steps:** Calculate login score as (Login Frequency (days / week, 0 - 7)) / (7) * 25. Calculate feature score as (Feature Usage (% of features used, 0 - 100)) / (100) * 30. Calculate activity score as max(0, 1 - (Days Since Last Activity (0 - 90)) / (30)) * 25. Calculate ticket score as max(0, 1 - (Support Tickets (0 - 10)) / (5)) * 20. Calculate total as login score + feature score + activity score + ticket score.

```text
login score = (Login Frequency (days / week, 0 - 7)) / (7) * 25
feature score = (Feature Usage (% of features used, 0 - 100)) / (100) * 30
activity score = max(0, 1 - (Days Since Last Activity (0 - 90)) / (30)) * 25
ticket score = max(0, 1 - (Support Tickets (0 - 10)) / (5)) * 20
total = login score + feature score + activity score + ticket score
```

#### Customer health score calculator

This formula calculates customer health score. Inputs: Login Frequency (days/week), Feature Usage (% of features), Support Tickets (last 30 days), NPS Score (0-10).

**Calculation steps:** Calculate login score as min((Login Frequency (days / week)) / (7) * 25, 25). Calculate feature score as min((Feature Usage (% of features)) / (100) * 25, 25). Calculate ticket score as max(25 - Support Tickets (last 30 days) * 5, 0). Calculate NPS score as min((NPS Score (0 - 10)) / (10) * 25, 25). Calculate total score as round(login score + feature score + ticket score + nps score).

```text
login score = min((Login Frequency (days / week)) / (7) * 25, 25)
feature score = min((Feature Usage (% of features)) / (100) * 25, 25)
ticket score = max(25 - Support Tickets (last 30 days) * 5, 0)
nps score = min((NPS Score (0 - 10)) / (10) * 25, 25)
total score = round(login score + feature score + ticket score + nps score)
```

#### SaaS customer satisfaction calculator

This formula calculates customer satisfaction. Inputs: Total Survey Responses, Satisfied (4-5 stars), Neutral (3 stars), Dissatisfied (1-2 stars).

**Calculation steps:** Calculate CSAT as (Satisfied (4 - 5 stars)) / (Total Survey Responses) * 100. Calculate satisfaction rate as (Satisfied (4 - 5 stars)) / (Total Survey Responses) * 100. Calculate dissatisfaction rate as (Dissatisfied (1 - 2 stars)) / (Total Survey Responses) * 100. Calculate neutral rate as (Neutral (3 stars)) / (Total Survey Responses) * 100.

```text
CSAT = (Satisfied (4 - 5 stars)) / (Total Survey Responses) * 100
satisfaction rate = (Satisfied (4 - 5 stars)) / (Total Survey Responses) * 100
dissatisfaction rate = (Dissatisfied (1 - 2 stars)) / (Total Survey Responses) * 100
neutral rate = (Neutral (3 stars)) / (Total Survey Responses) * 100
```

#### SaaS dunning recovery rate calculator: recovery rate

This formula calculates dunning recovery rate. Inputs: Failed Payments, Payments Recovered via Dunning.

**Calculation steps:** Calculate rate as (Payments Recovered via Dunning) / (Failed Payments) * 100.

```text
rate = (Payments Recovered via Dunning) / (Failed Payments) * 100
```

#### SaaS logo churn calculator: customer churn rate

This formula calculates logo churn. Inputs: Customers at Start of Period, Customers Churned.

**Calculation steps:** Calculate rate as (Customers Churned) / (Customers at Start of Period) * 100.

```text
rate = (Customers Churned) / (Customers at Start of Period) * 100
```

#### SaaS NPS calculator: NPS and response shares

This formula calculates NPS. Inputs: Total Responses, Promoters (9-10), Passives (7-8), Detractors (0-6).

**Calculation steps:** Calculate NPS as (Promoters (9 - 10) - Detractors (0 - 6)) / (Total Responses) * 100. Calculate promoter pct as (Promoters (9 - 10)) / (Total Responses) * 100. Calculate detractor pct as (Detractors (0 - 6)) / (Total Responses) * 100. Calculate passive pct as (Passives (7 - 8)) / (Total Responses) * 100.

```text
NPS = (Promoters (9 - 10) - Detractors (0 - 6)) / (Total Responses) * 100
promoter pct = (Promoters (9 - 10)) / (Total Responses) * 100
detractor pct = (Detractors (0 - 6)) / (Total Responses) * 100
passive pct = (Passives (7 - 8)) / (Total Responses) * 100
```

#### SaaS onboarding completion calculator

This formula calculates onboarding completion. Inputs: Trial Signups, Step 1 Complete, Step 2 Complete, Fully Activated.

**Calculation steps:** Calculate completion as (Fully Activated) / (Trial Signups) * 100. Calculate step1 rate as (Step 1 Complete) / (Trial Signups) * 100. Calculate step2 rate as (Step 2 Complete) / (Step 1 Complete) * 100. Calculate activation rate as (Fully Activated) / (Step 2 Complete) * 100.

```text
completion = (Fully Activated) / (Trial Signups) * 100
step1 rate = (Step 1 Complete) / (Trial Signups) * 100
step2 rate = (Step 2 Complete) / (Step 1 Complete) * 100
activation rate = (Fully Activated) / (Step 2 Complete) * 100
```

#### SaaS quick ratio calculator

This formula calculates quick ratio. Inputs: New Customers (last month), Churned Customers (last month), Upgraded Customers (last month), Downgraded Customers (last month).

**Calculation steps:** Calculate gained as New Customers (last month) + Upgraded Customers (last month). Calculate lost as Churned Customers (last month) + Downgraded Customers (last month). If lost > 0, calculate ratio as (gained) / (lost); otherwise, use gained.

```text
gained = New Customers (last month) + Upgraded Customers (last month)
lost = Churned Customers (last month) + Downgraded Customers (last month)
ratio = (gained) / (lost) if lost > 0; gained if otherwise
```

#### SaaS sales funnel calculator

This formula calculates sales funnel. Inputs: Website Visitors, Trial Signups, Activated Trials, Paid Conversions.

**Calculation steps:** Calculate conversion as (Paid Conversions) / (Website Visitors) * 100. Calculate trial rate as (Trial Signups) / (Website Visitors) * 100. Calculate activation rate as (Activated Trials) / (Trial Signups) * 100. Calculate paid rate as (Paid Conversions) / (Activated Trials) * 100.

```text
conversion = (Paid Conversions) / (Website Visitors) * 100
trial rate = (Trial Signups) / (Website Visitors) * 100
activation rate = (Activated Trials) / (Trial Signups) * 100
paid rate = (Paid Conversions) / (Activated Trials) * 100
```

#### SaaS customer support response time calculator

This formula calculates support response time. Inputs: Support Tickets/Day, Target Response Time (hours), Avg Handle Time (minutes), Support Agents.

**Calculation steps:** Calculate total minutes per day as Support Tickets / Day * Avg Handle Time (minutes). Calculate available minutes per day as Support Agents * 8 * 60. Calculate capacity as (total minutes per day) / (available minutes per day) * 100. Calculate sla achievement as max(100 - (capacity) / (2), 20). Calculate agents needed as ceil((total minutes per day) / (8 * 60)). Calculate CSAT as min(95, 100 - Target Response Time (hours) - 1 * 5).

```text
total minutes per day = Support Tickets / Day * Avg Handle Time (minutes)
available minutes per day = Support Agents * 8 * 60
capacity = (total minutes per day) / (available minutes per day) * 100
sla achievement = max(100 - (capacity) / (2), 20)
agents needed = ceil((total minutes per day) / (8 * 60))
CSAT = min(95, 100 - Target Response Time (hours) - 1 * 5)
```

#### SaaS time to first value calculator: activation rate

This formula calculates time to first value. Inputs: Trial Signups, Activated Users.

**Calculation steps:** Calculate activation rate as (Activated Users) / (Trial Signups) * 100.

```text
activation rate = (Activated Users) / (Trial Signups) * 100
```

#### SaaS time to first value calculator: elapsed time to first value

This formula calculates time to first value. Inputs: Sign-up Date, First Value Date (first meaningful action).

**Calculation steps:** Calculate diff as (first value - signup) / (1000 * 60 * 60 * 24).

```text
diff = (first value - signup) / (1000 * 60 * 60 * 24)
```

### Finance, fundraising, and planning

#### Founder equity calculator

This formula calculates founder equity. Inputs: Founder Equity (%), Seed Round Dilution (%), Series A Dilution (%), Option Pool (%).

**Calculation steps:** Calculate post seed as Founder Equity (%) * (1 - (Seed Round Dilution (%)) / (100)). Calculate post series a as post seed * (1 - (Series A Dilution (%)) / (100)). Calculate final stake as post series a * (1 - (Option Pool (%)) / (100)).

```text
post seed = Founder Equity (%) * (1 - (Seed Round Dilution (%)) / (100))
post series a = post seed * (1 - (Series A Dilution (%)) / (100))
final stake = post series a * (1 - (Option Pool (%)) / (100))
```

### Product, strategy, and operations

#### SaaS session duration calculator

This formula calculates session duration. Inputs: Total Session Time (minutes), Number of Sessions.

**Calculation steps:** Calculate duration as (Total Session Time (minutes)) / (Number of Sessions).

```text
duration = (Total Session Time (minutes)) / (Number of Sessions)
```

#### SaaS dau/mau ratio calculator

This formula calculates dau/mau ratio. Inputs: Daily Active Users (DAU), Monthly Active Users (MAU).

**Calculation steps:** Calculate ratio as (Daily Active Users (DAU)) / (Monthly Active Users (MAU)) * 100.

```text
ratio = (Daily Active Users (DAU)) / (Monthly Active Users (MAU)) * 100
```

#### SaaS error rate calculator

This formula calculates error rate. Inputs: Failed Requests, Total Requests.

**Calculation steps:** Calculate rate as (Failed Requests) / (Total Requests) * 100.

```text
rate = (Failed Requests) / (Total Requests) * 100
```

#### SaaS feature adoption calculator: users not yet using the feature

This formula calculates feature adoption. Inputs: Total Active Users, Users Who Used Feature (%).

**Calculation steps:** Calculate not using as Total Active Users * (100 - Users Who Used Feature (%)) / (100).

```text
not using = Total Active Users * (100 - Users Who Used Feature (%)) / (100)
```

#### SaaS feature adoption calculator: feature adoption rate

This formula calculates feature adoption. Inputs: Total Users, Users Who Used Feature.

**Calculation steps:** Calculate rate as (Users Who Used Feature) / (Total Users) * 100.

```text
rate = (Users Who Used Feature) / (Total Users) * 100
```

#### SaaS feature prioritization matrix

This calculation gives rice. Inputs: Impact (1-10), Effort (1-10, 10=hard), Confidence (%).

**Calculation steps:** Calculate rice as (Impact (1 - 10) * Confidence (%)) / (Effort (1 - 10, 10 = hard)).

```text
rice = (Impact (1 - 10) * Confidence (%)) / (Effort (1 - 10, 10 = hard))
```

#### Feature request template

This calculation gives rice. Inputs: Impact (1-10), Effort (1-10).

**Calculation steps:** Calculate rice as round((100 * Impact (1 - 10) * 0.8) / (Effort (1 - 10))).

```text
rice = round((100 * Impact (1 - 10) * 0.8) / (Effort (1 - 10)))
```

#### SaaS feature velocity calculator

This formula calculates feature velocity. Inputs: Features Shipped (last 30 days), Development Team Size.

**Calculation steps:** Calculate velocity as (Features Shipped (last 30 days)) / (Development Team Size).

```text
velocity = (Features Shipped (last 30 days)) / (Development Team Size)
```

#### SaaS product usage calculator

This formula calculates product usage. Inputs: Total Users, Daily Active Users, Core Feature Users, Power Users (5+ features).

**Calculation steps:** Calculate dau rate as (Daily Active Users) / (Total Users) * 100. Calculate feature adoption as (Core Feature Users) / (Total Users) * 100. Calculate power rate as (Power Users (5 + features)) / (Total Users) * 100. Calculate engagement as min(100, dau rate * 1.5 + feature adoption * 0.5 + power rate * 2).

```text
dau rate = (Daily Active Users) / (Total Users) * 100
feature adoption = (Core Feature Users) / (Total Users) * 100
power rate = (Power Users (5 + features)) / (Total Users) * 100
engagement = min(100, dau rate * 1.5 + feature adoption * 0.5 + power rate * 2)
```

### Engineering, infrastructure, and security

#### SaaS API uptime calculator

This formula calculates API uptime. Inputs: Total Downtime (minutes/month).

**Calculation steps:** Calculate minutes in month as 30 * 24 * 60. Calculate uptime as (minutes in month - Total Downtime (minutes / month)) / (minutes in month) * 100.

```text
minutes in month = 30 * 24 * 60
uptime = (minutes in month - Total Downtime (minutes / month)) / (minutes in month) * 100
```

#### SaaS infrastructure cost calculator

This formula calculates infrastructure cost. Inputs: Server Instances, Cost Per Server ($/mo), Database Cost ($/mo), CDN / Bandwidth ($/mo), Other Services ($/mo).

**Calculation steps:** Calculate total as Server Instances * Cost Per Server ($ / mo) + Database Cost ($ / mo) + CDN / Bandwidth ($ / mo) + Other Services ($ / mo).

```text
total = Server Instances * Cost Per Server ($ / mo) + Database Cost ($ / mo) + CDN / Bandwidth ($ / mo) + Other Services ($ / mo)
```

#### SaaS sales quota attainment calculator

This formula calculates sales quota attainment. Inputs: Quarterly Quota ($), Closed Won ($), Commission Rate (%), Accelerator Threshold (%).

**Calculation steps:** Calculate attainment as (Closed Won ($)) / (Quarterly Quota ($)) * 100. Calculate gap as max(0, Quarterly Quota ($) - Closed Won ($)). Calculate base amount as Quarterly Quota ($) * (Accelerator Threshold (%)) / (100). Calculate accel amount as Closed Won ($) - base amount. Calculate commission earned as (base amount * Commission Rate (%)) / (100) + (accel amount * Commission Rate (%) * 2) / (100). Calculate commission earned as (Closed Won ($) * Commission Rate (%)) / (100).

```text
attainment = (Closed Won ($)) / (Quarterly Quota ($)) * 100
gap = max(0, Quarterly Quota ($) - Closed Won ($))
base amount = Quarterly Quota ($) * (Accelerator Threshold (%)) / (100)
accel amount = Closed Won ($) - base amount
commission earned = (base amount * Commission Rate (%)) / (100) + (accel amount * Commission Rate (%) * 2) / (100)
commission earned = (Closed Won ($) * Commission Rate (%)) / (100)
```

#### SaaS response time calculator

This formula calculates response time. Inputs: Total Response Time (ms across all requests), Number of Requests.

**Calculation steps:** Calculate response as (Total Response Time (ms across all requests)) / (Number of Requests).

```text
response = (Total Response Time (ms across all requests)) / (Number of Requests)
```

#### SaaS ticket resolution calculator

This formula calculates ticket resolution. Inputs: Total Resolution Time (hours), Number of Tickets Resolved.

**Calculation steps:** Calculate time as (Total Resolution Time (hours)) / (Number of Tickets Resolved).

```text
time = (Total Resolution Time (hours)) / (Number of Tickets Resolved)
```

### Research, feedback, and customer discovery

#### SaaS pipeline coverage calculator

This formula calculates pipeline coverage. Inputs: Quarterly Quota ($), Pipeline Value ($), Weighted Pipeline ($).

**Calculation steps:** Calculate coverage as (Pipeline Value ($)) / (Quarterly Quota ($)). Calculate weighted coverage as (Weighted Pipeline ($)) / (Quarterly Quota ($)). Calculate gap as max(0, Quarterly Quota ($) * 3 - Pipeline Value ($)).

```text
coverage = (Pipeline Value ($)) / (Quarterly Quota ($))
weighted coverage = (Weighted Pipeline ($)) / (Quarterly Quota ($))
gap = max(0, Quarterly Quota ($) * 3 - Pipeline Value ($))
```

### Templates, messaging, and enablement

#### SaaS pipeline velocity calculator

This formula calculates pipeline velocity. Inputs: Number of Opportunities, Average Deal Value ($), Win Rate (%), Sales Cycle (days).

**Calculation steps:** Calculate velocity as (Number of Opportunities * Average Deal Value ($) * (Win Rate (%)) / (100)) / (Sales Cycle (days)).

```text
velocity = (Number of Opportunities * Average Deal Value ($) * (Win Rate (%)) / (100)) / (Sales Cycle (days))
```

#### SaaS support cost calculator

This formula calculates support cost. Inputs: Total Support Costs ($/mo), Number of Customers.

**Calculation steps:** Calculate per customer as (Total Support Costs ($ / mo)) / (Number of Customers).

```text
per customer = (Total Support Costs ($ / mo)) / (Number of Customers)
```
