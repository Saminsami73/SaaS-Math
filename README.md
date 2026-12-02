---
title: "SaaS formulas: a practical reference"
author: "Samin Yasar Al Sami, also known as Samin Sami"
description: "A self-contained reference to SaaS formulas for recurring revenue, acquisition cost, churn, retention, conversion, pricing, and operations."
---

# SaaS formulas: a practical reference

**Samin Yasar Al Sami, also known as Samin Sami**  
https://saminsami.tech  
samin.sami@10x.ai

## How to use this reference

This reference covers common SaaS calculations. Each entry lists the required inputs, shows the formula, and explains how to use it.

Keep the units and time period consistent. Compare monthly revenue with monthly costs, and use the same customer group and date range throughout a retention calculation.

Some calculations use fixed weights or multipliers. These are parts of the calculation, not universal targets. A result describes the values entered; by itself, it does not show whether a business is performing well.

### Worked example: API uptime

A thirty-day month contains 43,200 minutes. With 60 minutes of downtime, uptime = (43,200 − 60) ÷ 43,200 × 100 ≈ 99.861%.

## SaaS formulas and calculations

Each entry lists its inputs, shows the formula, and explains how to use it. When a calculation refers to an earlier result, use the value already worked out.

### SaaS metrics and unit economics

#### SaaS annual contract value calculator using monthly price in dollars and annual discount as a percent

This calculation works out annual contract value. Inputs: monthly price in dollars, annual discount as a percent, implementation fee in dollars, customer count.

**Formula:**

annual price = monthly price in dollars × 12 × (1 − annual discount as a percent ÷ 100)
ACV = annual price + implementation fee in dollars
ARR = annual price × customer count

**Steps:**

1. To find annual price, use monthly price in dollars × 12 × (1 − annual discount as a percent ÷ 100).
2. To find ACV, use annual price + implementation fee in dollars.
3. To find ARR, use annual price × customer count.


#### SaaS annual contract value calculator using total annual contract revenue in dollars and number of contracts

This calculation works out annual contract value. Inputs: total annual contract revenue in dollars, number of contracts.

**Formula:**

ACV = total annual contract revenue in dollars ÷ number of contracts

**Steps:**

1. To find ACV, use total annual contract revenue in dollars ÷ number of contracts.


#### SaaS ARR calculator for ARR from monthly recurring revenue

This calculation works out ARR. Inputs: monthly recurring revenue MRR in dollars, growth rate as a percent per month.

**Formula:**

ARR = monthly recurring revenue MRR in dollars × 12
projected value = monthly recurring revenue MRR in dollars × (1 + growth rate as a percent per month ÷ 100)^12
projected ARR = projected value × 12

**Steps:**

1. To find ARR, use monthly recurring revenue MRR in dollars × 12.
2. To find projected value, use monthly recurring revenue MRR in dollars × (1 + growth rate as a percent per month ÷ 100)^12.
3. To find projected ARR, use projected value × 12.


#### SaaS burn multiple calculator

This calculation works out SaaS burn multiple. Inputs: monthly net burn in dollars, net new ARR this month in dollars.

**Formula:**

burn multiple = monthly net burn in dollars ÷ net new ARR this month in dollars

**Steps:**

1. To find burn multiple, use monthly net burn in dollars ÷ net new ARR this month in dollars.


#### CAC breakdown

This calculation gives total CAC. Inputs: monthly marketing budget in dollars, new customers per month.

**Formula:**

total CAC = monthly marketing budget in dollars ÷ new customers per month

**Steps:**

1. To find total CAC, use monthly marketing budget in dollars ÷ new customers per month.


#### Customer acquisition cost calculator

This calculation works out customer acquisition cost. Inputs: total marketing spend per month, total sales spend per month, new customers acquired per month, average customer LTV in dollars.

**Formula:**

CAC = (total marketing spend per month + total sales spend per month) ÷ new customers acquired per month
ratio = average customer LTV in dollars ÷ CAC

**Steps:**

1. To find CAC, use (total marketing spend per month + total sales spend per month) ÷ new customers acquired per month.
2. To find ratio, use average customer LTV in dollars ÷ CAC.


#### SaaS CAC payback calculator

This calculation works out CAC payback. Inputs: customer acquisition cost in dollars, monthly revenue per customer in dollars, gross margin as a percent.

**Formula:**

gross profit = monthly revenue per customer in dollars × gross margin as a percent ÷ 100
payback = customer acquisition cost in dollars ÷ gross profit if gross profit > 0; otherwise 0

**Steps:**

1. To find gross profit, use monthly revenue per customer in dollars × gross margin as a percent ÷ 100.
2. If gross profit > 0, use payback = customer acquisition cost in dollars ÷ gross profit; otherwise, use 0.


#### SaaS customer lifetime value calculator

This calculation works out customer lifetime value. Inputs: average revenue per user in dollars per month, gross margin as a percent, monthly churn rate as a percent, customer acquisition cost in dollars.

**Formula:**

CLV = average revenue per user in dollars per month × gross margin as a percent ÷ 100 ÷ (monthly churn rate as a percent ÷ 100)
LTV:CAC = CLV ÷ customer acquisition cost in dollars
months = 1 ÷ (monthly churn rate as a percent ÷ 100)

**Steps:**

1. To find CLV, use average revenue per user in dollars per month × gross margin as a percent ÷ 100 ÷ (monthly churn rate as a percent ÷ 100).
2. To find LTV:CAC, use CLV ÷ customer acquisition cost in dollars.
3. To find months, use 1 ÷ (monthly churn rate as a percent ÷ 100).


#### SaaS customer success health calculator

This calculation works out customer success health. Inputs: total customers, customers at risk, CS team size, net revenue retention as a percent.

**Formula:**

customers per CS = round(total customers ÷ CS team size)
risk percent = customers at risk ÷ total customers × 100
NRR score = min(40, net revenue retention as a percent ÷ 120 × 40)
risk score = max(0, 30 − risk percent)
coverage score = min(30, 50 ÷ customers per CS × 30)
CS score = NRR score + risk score + coverage score

**Steps:**

1. To find customers per CS, use round(total customers ÷ CS team size).
2. To find risk percent, use customers at risk ÷ total customers × 100.
3. To find NRR score, use min(40, net revenue retention as a percent ÷ 120 × 40).
4. To find risk score, use max(0, 30 − risk percent).
5. To find coverage score, use min(30, 50 ÷ customers per CS × 30).
6. To find CS score, use NRR score + risk score + coverage score.


#### SaaS dollar retention calculator

This calculation works out dollar retention. Inputs: starting MRR in dollars, expansion MRR in dollars, contraction MRR in dollars, churned MRR in dollars.

**Formula:**

NDR = (starting MRR in dollars + expansion MRR in dollars − contraction MRR in dollars − churned MRR in dollars) ÷ starting MRR in dollars × 100 if starting MRR in dollars > 0; otherwise 0

**Steps:**

1. If starting MRR in dollars > 0, use NDR = (starting MRR in dollars + expansion MRR in dollars − contraction MRR in dollars − churned MRR in dollars) ÷ starting MRR in dollars × 100; otherwise, use 0.


#### SaaS dunning recovery rate calculator for recovered and lost revenue

This calculation works out dunning recovery rate. Inputs: failed payments, recovered via dunning, average payment value in dollars, dunning emails sent.

**Formula:**

recovery rate = recovered via dunning ÷ failed payments × 100
revenue recovered = recovered via dunning × average payment value in dollars
revenue lost = (failed payments − recovered via dunning) × average payment value in dollars
email rate = recovered via dunning ÷ dunning emails sent × 100

**Steps:**

1. To find recovery rate, use recovered via dunning ÷ failed payments × 100.
2. To find revenue recovered, use recovered via dunning × average payment value in dollars.
3. To find revenue lost, use (failed payments − recovered via dunning) × average payment value in dollars.
4. To find email rate, use recovered via dunning ÷ dunning emails sent × 100.


#### SaaS expansion revenue calculator

This calculation works out expansion revenue. Inputs: current customers, current ARPU in dollars per month, upsell conversion rate as a percent, upsell value dollars per month per customer.

**Formula:**

expansion = current customers × upsell conversion rate as a percent ÷ 100 × upsell value dollars per month per customer
new ARPU = current ARPU in dollars per month + expansion ÷ current customers

**Steps:**

1. To find expansion, use current customers × upsell conversion rate as a percent ÷ 100 × upsell value dollars per month per customer.
2. To find new ARPU, use current ARPU in dollars per month + expansion ÷ current customers.


#### SaaS freemium conversion funnel

This calculation gives trial starters. Inputs: free users per month, trial starters percent of free, trial to paid conversion as a percent, average paid plan in dollars per month.

**Formula:**

trial starters = free users per month × trial starters percent of free
paid users = trial starters × trial to paid conversion as a percent
overall conv = paid users ÷ free users per month × 100
new MRR = paid users × average paid plan in dollars per month

**Steps:**

1. To find trial starters, use free users per month × trial starters percent of free.
2. To find paid users, use trial starters × trial to paid conversion as a percent.
3. To find overall conv, use paid users ÷ free users per month × 100.
4. To find new MRR, use paid users × average paid plan in dollars per month.


#### SaaS gross dollar retention calculator

This calculation works out gross dollar retention. Inputs: revenue at start in dollars, revenue lost to churn in dollars, revenue lost to downgrades in dollars.

**Formula:**

gdr = (revenue at start in dollars − revenue lost to churn in dollars − revenue lost to downgrades in dollars) ÷ revenue at start in dollars × 100

**Steps:**

1. To find gdr, use (revenue at start in dollars − revenue lost to churn in dollars − revenue lost to downgrades in dollars) ÷ revenue at start in dollars × 100.


#### Landing page ROI calculator

This calculation works out landing page ROI. Inputs: landing page cost in dollars, monthly visitors, conversion rate as a percent, customer value in dollars per month.

**Formula:**

monthly conversions = round(monthly visitors × conversion rate as a percent)
monthly revenue = monthly conversions × customer value in dollars per month
monthly ROI = round((monthly revenue − landing page cost in dollars) ÷ landing page cost in dollars × 100)
payback = landing page cost in dollars ÷ monthly revenue
year revenue = monthly revenue × 12 − landing page cost in dollars

**Steps:**

1. To find monthly conversions, use round(monthly visitors × conversion rate as a percent).
2. To find monthly revenue, use monthly conversions × customer value in dollars per month.
3. To find monthly ROI, use round((monthly revenue − landing page cost in dollars) ÷ landing page cost in dollars × 100).
4. To find payback, use landing page cost in dollars ÷ monthly revenue.
5. To find year revenue, use monthly revenue × 12 − landing page cost in dollars.


#### SaaS logo churn calculator for churn and customer growth

This calculation works out logo churn. Inputs: customers at start, customers churned, new customers added, ARPU in dollars per month.

**Formula:**

churn rate = customers churned ÷ customers at start × 100
end customers = customers at start − customers churned + new customers added
net growth = (end customers − customers at start) ÷ customers at start × 100
revenue impact = customers churned × ARPU in dollars per month

**Steps:**

1. To find churn rate, use customers churned ÷ customers at start × 100.
2. To find end customers, use customers at start − customers churned + new customers added.
3. To find net growth, use (end customers − customers at start) ÷ customers at start × 100.
4. To find revenue impact, use customers churned × ARPU in dollars per month.


#### SaaS magic number calculator for quarterly sales efficiency

This calculation works out magic number. Inputs: net new ARR from last quarter in dollars, sales and marketing spend from last quarter in dollars.

**Formula:**

magic = net new ARR from last quarter in dollars ÷ sales and marketing spend from last quarter in dollars

**Steps:**

1. To find magic, use net new ARR from last quarter in dollars ÷ sales and marketing spend from last quarter in dollars.


#### SaaS MRR calculator

This calculation works out MRR. Inputs: number of customers, average revenue per user in dollars per month, annual plan discount as a percent.

**Formula:**

MRR = number of customers × average revenue per user in dollars per month
annual = MRR × 12

**Steps:**

1. To find MRR, use number of customers × average revenue per user in dollars per month.
2. To find annual, use MRR × 12.


#### SaaS MRR from customers calculator

This calculation works out MRR from customers. Inputs: number of customers, average revenue per customer in dollars per month, annual vs monthly split percent annual.

**Formula:**

MRR = number of customers × average revenue per customer in dollars per month
ARR = MRR × 12
annual MRR = MRR × annual vs monthly split percent annual ÷ 100
monthly MRR = MRR × (1 − annual vs monthly split percent annual ÷ 100)

**Steps:**

1. To find MRR, use number of customers × average revenue per customer in dollars per month.
2. To find ARR, use MRR × 12.
3. To find annual MRR, use MRR × annual vs monthly split percent annual ÷ 100.
4. To find monthly MRR, use MRR × (1 − annual vs monthly split percent annual ÷ 100).


#### SaaS monthly recurring revenue growth calculator

This calculation works out MRR growth. Inputs: current MRR in dollars, new customers per month, ARPU in dollars, monthly churn as a percent.

**Formula:**

new MRR = new customers per month × ARPU in dollars
churned MRR = current MRR in dollars × monthly churn as a percent ÷ 100

**Steps:**

1. To find new MRR, use new customers per month × ARPU in dollars.
2. To find churned MRR, use current MRR in dollars × monthly churn as a percent ÷ 100.


#### SaaS net dollar retention calculator for cohort net dollar retention

This calculation works out net dollar retention. Inputs: starting ARR from cohort in dollars, expansion revenue in dollars, downgrade revenue in dollars, churned ARR in dollars.

**Formula:**

ending ARR = starting ARR from cohort in dollars + expansion revenue in dollars − downgrade revenue in dollars − churned ARR in dollars
NDR = ending ARR ÷ starting ARR from cohort in dollars × 100
expansion rate = expansion revenue in dollars ÷ starting ARR from cohort in dollars × 100
churn rate = churned ARR in dollars ÷ starting ARR from cohort in dollars × 100

**Steps:**

1. To find ending ARR, use starting ARR from cohort in dollars + expansion revenue in dollars − downgrade revenue in dollars − churned ARR in dollars.
2. To find NDR, use ending ARR ÷ starting ARR from cohort in dollars × 100.
3. To find expansion rate, use expansion revenue in dollars ÷ starting ARR from cohort in dollars × 100.
4. To find churn rate, use churned ARR in dollars ÷ starting ARR from cohort in dollars × 100.


#### SaaS net dollar retention calculator for retention between two periods

This calculation works out net dollar retention. Inputs: revenue from cohort at start in dollars, revenue from same cohort now in dollars.

**Formula:**

NDR = revenue from same cohort now in dollars ÷ revenue from cohort at start in dollars × 100

**Steps:**

1. To find NDR, use revenue from same cohort now in dollars ÷ revenue from cohort at start in dollars × 100.


#### SaaS net revenue retention calculator

This calculation works out net revenue retention. Inputs: starting MRR in dollars, churned MRR in dollars, downgrade MRR in dollars, expansion MRR in dollars.

**Formula:**

gross retention = (starting MRR in dollars − churned MRR in dollars − downgrade MRR in dollars) ÷ starting MRR in dollars × 100
net retention = (starting MRR in dollars − churned MRR in dollars − downgrade MRR in dollars + expansion MRR in dollars) ÷ starting MRR in dollars × 100
expansion rate = expansion MRR in dollars ÷ starting MRR in dollars × 100

**Steps:**

1. To find gross retention, use (starting MRR in dollars − churned MRR in dollars − downgrade MRR in dollars) ÷ starting MRR in dollars × 100.
2. To find net retention, use (starting MRR in dollars − churned MRR in dollars − downgrade MRR in dollars + expansion MRR in dollars) ÷ starting MRR in dollars × 100.
3. To find expansion rate, use expansion MRR in dollars ÷ starting MRR in dollars × 100.


#### SaaS NRR calculator for net revenue retention

This calculation works out NRR. Inputs: starting MRR in dollars, expansion revenue in dollars, contraction revenue in dollars, churned revenue in dollars.

**Formula:**

NRR = (starting MRR in dollars + expansion revenue in dollars − contraction revenue in dollars − churned revenue in dollars) ÷ starting MRR in dollars × 100
end MRR = starting MRR in dollars + expansion revenue in dollars − contraction revenue in dollars − churned revenue in dollars

**Steps:**

1. To find NRR, use (starting MRR in dollars + expansion revenue in dollars − contraction revenue in dollars − churned revenue in dollars) ÷ starting MRR in dollars × 100.
2. To find end MRR, use starting MRR in dollars + expansion revenue in dollars − contraction revenue in dollars − churned revenue in dollars.


#### SaaS payback period calculator

This calculation works out payback period. Inputs: customer acquisition cost in dollars, average revenue per user in dollars per month, gross margin as a percent, monthly churn rate as a percent.

**Formula:**

monthly profit = average revenue per user in dollars per month × gross margin as a percent ÷ 100
payback = customer acquisition cost in dollars ÷ monthly profit
LTV = monthly profit ÷ (monthly churn rate as a percent ÷ 100)
LTV:CAC = LTV ÷ customer acquisition cost in dollars

**Steps:**

1. To find monthly profit, use average revenue per user in dollars per month × gross margin as a percent ÷ 100.
2. To find payback, use customer acquisition cost in dollars ÷ monthly profit.
3. To find LTV, use monthly profit ÷ (monthly churn rate as a percent ÷ 100).
4. To find LTV:CAC, use LTV ÷ customer acquisition cost in dollars.


#### SaaS pricing tier optimizer

This calculation gives current revenue. Inputs: basic tier price in dollars, pro tier price in dollars, enterprise tier price in dollars, current customers.

**Formula:**

current revenue = current customers × 0.6 × basic tier price in dollars + current customers × 0.3 × pro tier price in dollars + current customers × 0.1 × enterprise tier price in dollars
optimal pro = basic tier price in dollars × 2.5
optimal enterprise = basic tier price in dollars × 10
optimal revenue = current customers × 0.6 × basic tier price in dollars + current customers × 0.3 × optimal pro + current customers × 0.1 × optimal enterprise

**Steps:**

1. To find current revenue, use current customers × 0.6 × basic tier price in dollars + current customers × 0.3 × pro tier price in dollars + current customers × 0.1 × enterprise tier price in dollars.
2. To find optimal pro, use basic tier price in dollars × 2.5.
3. To find optimal enterprise, use basic tier price in dollars × 10.
4. To find optimal revenue, use current customers × 0.6 × basic tier price in dollars + current customers × 0.3 × optimal pro + current customers × 0.1 × optimal enterprise.


#### SaaS revenue churn calculator for gross churn, net churn, and retention

This calculation works out revenue churn. Inputs: starting MRR in dollars, churned MRR in dollars, downgrade MRR in dollars, expansion MRR in dollars.

**Formula:**

gross churn = (churned MRR in dollars + downgrade MRR in dollars) ÷ starting MRR in dollars × 100
net churn = (churned MRR in dollars + downgrade MRR in dollars − expansion MRR in dollars) ÷ starting MRR in dollars × 100
NRR = (starting MRR in dollars − churned MRR in dollars − downgrade MRR in dollars + expansion MRR in dollars) ÷ starting MRR in dollars × 100
end MRR = starting MRR in dollars − churned MRR in dollars − downgrade MRR in dollars + expansion MRR in dollars

**Steps:**

1. To find gross churn, use (churned MRR in dollars + downgrade MRR in dollars) ÷ starting MRR in dollars × 100.
2. To find net churn, use (churned MRR in dollars + downgrade MRR in dollars − expansion MRR in dollars) ÷ starting MRR in dollars × 100.
3. To find NRR, use (starting MRR in dollars − churned MRR in dollars − downgrade MRR in dollars + expansion MRR in dollars) ÷ starting MRR in dollars × 100.
4. To find end MRR, use starting MRR in dollars − churned MRR in dollars − downgrade MRR in dollars + expansion MRR in dollars.


#### SaaS revenue churn calculator for rate

This calculation works out revenue churn. Inputs: revenue at start in dollars, revenue churned in dollars.

**Formula:**

rate = revenue churned in dollars ÷ revenue at start in dollars × 100

**Steps:**

1. To find rate, use revenue churned in dollars ÷ revenue at start in dollars × 100.


#### SaaS revenue per employee calculator

This calculation works out revenue per employee. Inputs: annual revenue in dollars, number of employees.

**Formula:**

rpe = annual revenue in dollars ÷ number of employees

**Steps:**

1. To find rpe, use annual revenue in dollars ÷ number of employees.


#### SaaS revenue retention calculator

This calculation works out revenue retention. Inputs: starting MRR, churned MRR, expansion MRR, contraction MRR.

**Formula:**

net MRR = starting MRR − churned MRR + expansion MRR − contraction MRR
NRR = net MRR ÷ starting MRR × 100
gross retention = (starting MRR − churned MRR) ÷ starting MRR × 100

**Steps:**

1. To find net MRR, use starting MRR − churned MRR + expansion MRR − contraction MRR.
2. To find NRR, use net MRR ÷ starting MRR × 100.
3. To find gross retention, use (starting MRR − churned MRR) ÷ starting MRR × 100.


#### SaaS pricing audit

This calculation gives ARPU. Inputs: number of customers, current pricing tier.

**Formula:**

ARPU = number of customers ÷ current pricing tier if current pricing tier > 0; otherwise 0

**Steps:**

1. If current pricing tier > 0, use ARPU = number of customers ÷ current pricing tier; otherwise, use 0.


#### SaaS pricing calculator for price from cost and gross margin

This calculation works out pricing. Inputs: monthly cost per customer in dollars, target gross margin as a percent, competitor average price in dollars per month.

**Formula:**

min price = monthly cost per customer in dollars ÷ (1 − target gross margin as a percent ÷ 100)
competitor based = competitor average price in dollars per month × 0.9
recommended = max(min price, competitor based)

**Steps:**

1. To find min price, use monthly cost per customer in dollars ÷ (1 − target gross margin as a percent ÷ 100).
2. To find competitor based, use competitor average price in dollars per month × 0.9.
3. To find recommended, use max(min price, competitor based).


#### SaaS sales efficiency calculator

This calculation works out sales efficiency. Inputs: revenue generated in dollars per month, number of sales reps, average rep cost dollars per month including overhead.

**Formula:**

per rep = revenue generated in dollars per month ÷ number of sales reps
ROI = per rep ÷ average rep cost dollars per month including overhead × 100

**Steps:**

1. To find per rep, use revenue generated in dollars per month ÷ number of sales reps.
2. To find ROI, use per rep ÷ average rep cost dollars per month including overhead × 100.


#### SaaS sales velocity calculator

This calculation works out sales velocity. Inputs: open opportunities, average deal size in dollars, win rate as a percent.

**Formula:**

pipeline value = open opportunities × average deal size in dollars
expected revenue = pipeline value × win rate as a percent ÷ 100

**Steps:**

1. To find pipeline value, use open opportunities × average deal size in dollars.
2. To find expected revenue, use pipeline value × win rate as a percent ÷ 100.


#### SaaS trial conversion calculator for trial revenue and conversion

This calculation works out trial conversion. Inputs: free trial signups per month, trial to paid conversions, plan price in dollars per month.

**Formula:**

conversion rate = trial to paid conversions ÷ free trial signups per month × 100
monthly revenue = trial to paid conversions × plan price in dollars per month
annual revenue = monthly revenue × 12
revenue per trial = monthly revenue ÷ free trial signups per month

**Steps:**

1. To find conversion rate, use trial to paid conversions ÷ free trial signups per month × 100.
2. To find monthly revenue, use trial to paid conversions × plan price in dollars per month.
3. To find annual revenue, use monthly revenue × 12.
4. To find revenue per trial, use monthly revenue ÷ free trial signups per month.


#### SaaS trial-to-paid conversion calculator

This calculation works out trial-to- conversion. Inputs: trial signups per month, trial to paid conversion as a percent, paid plan price in dollars per month.

**Formula:**

paid = trial signups per month × trial to paid conversion as a percent ÷ 100
revenue = paid × paid plan price in dollars per month

**Steps:**

1. To find paid, use trial signups per month × trial to paid conversion as a percent ÷ 100.
2. To find revenue, use paid × paid plan price in dollars per month.


#### Unit economics calculator

This calculation works out unit economics. Inputs: monthly revenue in dollars, monthly costs in dollars, number of customers.

**Formula:**

profit = (monthly revenue in dollars − monthly costs in dollars) ÷ number of customers
margin = (monthly revenue in dollars − monthly costs in dollars) ÷ monthly revenue in dollars × 100

**Steps:**

1. To find profit, use (monthly revenue in dollars − monthly costs in dollars) ÷ number of customers.
2. To find margin, use (monthly revenue in dollars − monthly costs in dollars) ÷ monthly revenue in dollars × 100.


### Growth, acquisition, and conversion

#### A/B test results tracker

This calculation gives a rate. Inputs: a visitors, a conversions, b visitors, b conversions.

**Formula:**

a rate = conversions ÷ visitors × 100
b rate = conversions ÷ visitors × 100
improvement = (b rate − a rate) ÷ a rate × 100
min sample = min(visitors, visitors)
is significant = min sample ≥ 100  and  |improvement| ≥ 10

**Steps:**

1. To find a rate, use conversions ÷ visitors × 100.
2. To find b rate, use conversions ÷ visitors × 100.
3. To find improvement, use (b rate − a rate) ÷ a rate × 100.
4. To find min sample, use min(visitors, visitors).
5. To find is significant, use min sample ≥ 100  and  |improvement| ≥ 10.


#### SaaS bounce rate calculator

This calculation works out bounce rate. Inputs: total visitors, visitors who left without action.

**Formula:**

rate = visitors who left without action ÷ total visitors × 100

**Steps:**

1. To find rate, use visitors who left without action ÷ total visitors × 100.


#### SaaS freemium conversion calculator for conversion rate

This calculation works out freemium conversion. Inputs: free users at start, users who converted to paid.

**Formula:**

rate = users who converted to paid ÷ free users at start × 100

**Steps:**

1. To find rate, use users who converted to paid ÷ free users at start × 100.


#### SaaS lead conversion calculator

This calculation works out lead conversion. Inputs: total leads, mqls qualified, sqls sales qualified, closed won.

**Formula:**

conversion = closed won ÷ total leads × 100
MQL rate = mqls qualified ÷ total leads × 100
SQL rate = sqls sales qualified ÷ mqls qualified × 100
close rate = closed won ÷ sqls sales qualified × 100

**Steps:**

1. To find conversion, use closed won ÷ total leads × 100.
2. To find MQL rate, use mqls qualified ÷ total leads × 100.
3. To find SQL rate, use sqls sales qualified ÷ mqls qualified × 100.
4. To find close rate, use closed won ÷ sqls sales qualified × 100.


#### SaaS lead velocity calculator

This calculation works out lead velocity. Inputs: leads this month, leads last month.

**Formula:**

velocity = (leads this month − leads last month) ÷ leads last month × 100

**Steps:**

1. To find velocity, use (leads this month − leads last month) ÷ leads last month × 100.


#### SaaS referral program calculator

This calculation works out referral program. Inputs: current users, referral rate as a percent, average referrals per user, conversion rate as a percent.

**Formula:**

k = referral rate as a percent × average referrals per user × conversion rate as a percent
new users = round(current users × k)

**Steps:**

1. To find k, use referral rate as a percent × average referrals per user × conversion rate as a percent.
2. To find new users, use round(current users × k).


#### SaaS rule of 40 calculator

This calculation works out rule of 40. Inputs: yo y growth rate as a percent, profit margin as a percent.

**Formula:**

score = yo y growth rate as a percent + profit margin as a percent

**Steps:**

1. To find score, use yo y growth rate as a percent + profit margin as a percent.


#### SaaS trial conversion calculator for trial-to-paid conversion rate

This calculation works out trial conversion. Inputs: trial users, users who converted to paid.

**Formula:**

rate = users who converted to paid ÷ trial users × 100

**Steps:**

1. To find rate, use users who converted to paid ÷ trial users × 100.


#### SaaS viral coefficient calculator for invitation and acceptance rates

This calculation works out viral coefficient. Inputs: current users, monthly invites sent, invites accepted, referral signups.

**Formula:**

k factor = referral signups ÷ current users
invite rate = monthly invites sent ÷ current users × 100
accept rate = invites accepted ÷ monthly invites sent × 100

**Steps:**

1. To find k factor, use referral signups ÷ current users.
2. To find invite rate, use monthly invites sent ÷ current users × 100.
3. To find accept rate, use invites accepted ÷ monthly invites sent × 100.


#### SaaS viral coefficient calculator for coefficient from invitations

This calculation works out viral coefficient. Inputs: average invitations per user, acceptance rate as a percent.

**Formula:**

k = average invitations per user × acceptance rate as a percent ÷ 100

**Steps:**

1. To find k, use average invitations per user × acceptance rate as a percent ÷ 100.


### Pricing, packaging, and monetization

#### SaaS chargeback rate calculator for chargeback rate

This calculation works out chargeback rate. Inputs: total transactions, chargebacks.

**Formula:**

rate = chargebacks ÷ total transactions × 100

**Steps:**

1. To find rate, use chargebacks ÷ total transactions × 100.


#### SaaS failed payment rate calculator for failed payment rate

This calculation works out failed payment rate. Inputs: total payment attempts, failed payments.

**Formula:**

rate = failed payments ÷ total payment attempts × 100

**Steps:**

1. To find rate, use failed payments ÷ total payment attempts × 100.


#### SaaS payment retry success calculator for retry success rate

This calculation works out payment retry success. Inputs: failed payments retried, payments succeeded on retry.

**Formula:**

rate = payments succeeded on retry ÷ failed payments retried × 100

**Steps:**

1. To find rate, use payments succeeded on retry ÷ failed payments retried × 100.


#### SaaS payment success rate calculator for payment success rate

This calculation works out payment success rate. Inputs: total payment attempts, successful payments.

**Formula:**

rate = successful payments ÷ total payment attempts × 100

**Steps:**

1. To find rate, use successful payments ÷ total payment attempts × 100.


#### SaaS refund rate calculator for refund rate

This calculation works out refund rate. Inputs: total transactions, refunded transactions.

**Formula:**

rate = refunded transactions ÷ total transactions × 100

**Steps:**

1. To find rate, use refunded transactions ÷ total transactions × 100.


#### SaaS API rate limit calculator

This calculation works out API rate limit. Inputs: active users, actions per user per hour, API calls per action, rate limit requests per minute.

**Formula:**

RPM = round(active users × actions per user per hour × API calls per action ÷ 60)
percent = RPM ÷ rate limit requests per minute × 100

**Steps:**

1. To find RPM, use round(active users × actions per user per hour × API calls per action ÷ 60).
2. To find percent, use RPM ÷ rate limit requests per minute × 100.


#### Competitive analysis calculator

This calculation works out competitive analysis. Inputs: your feature score from one to ten, competitor feature score from one to ten, your pricing score from one to ten, competitor pricing score from one to ten.

**Formula:**

your score = (your feature score from one to ten + your pricing score from one to ten) ÷ 20 × 100
comp score = (competitor feature score from one to ten + competitor pricing score from one to ten) ÷ 20 × 100

**Steps:**

1. To find your score, use (your feature score from one to ten + your pricing score from one to ten) ÷ 20 × 100.
2. To find comp score, use (competitor feature score from one to ten + competitor pricing score from one to ten) ÷ 20 × 100.


#### SaaS pricing tier generator

This calculation gives multiplier. Inputs: base cost per user in dollars, target margin as a percent.

**Formula:**

multiplier = 1 ÷ (1 − target margin as a percent ÷ 100)
starter price = ceil(base cost per user in dollars × multiplier × 2)
pro price = ceil(base cost per user in dollars × multiplier × 4)
enterprise price = ceil(base cost per user in dollars × multiplier × 8)

**Steps:**

1. To find multiplier, use 1 ÷ (1 − target margin as a percent ÷ 100).
2. To find starter price, use ceil(base cost per user in dollars × multiplier × 2).
3. To find pro price, use ceil(base cost per user in dollars × multiplier × 4).
4. To find enterprise price, use ceil(base cost per user in dollars × multiplier × 8).


#### SaaS chargeback rate calculator for chargeback losses and recovery

This calculation works out chargeback rate. Inputs: monthly transactions, chargebacks this month, average transaction value in dollars, dispute win rate as a percent.

**Formula:**

chargeback rate = chargebacks this month ÷ monthly transactions × 100
monthly loss = chargebacks this month × average transaction value in dollars
annual loss = monthly loss × 12
recovered = monthly loss × dispute win rate as a percent ÷ 100

**Steps:**

1. To find chargeback rate, use chargebacks this month ÷ monthly transactions × 100.
2. To find monthly loss, use chargebacks this month × average transaction value in dollars.
3. To find annual loss, use monthly loss × 12.
4. To find recovered, use monthly loss × dispute win rate as a percent ÷ 100.


#### SaaS failed payment rate calculator for payment failures and revenue at risk

This calculation works out failed payment rate. Inputs: monthly transactions, failed payments, average payment value in dollars, current recovery rate as a percent.

**Formula:**

failure rate = failed payments ÷ monthly transactions × 100
monthly at risk = failed payments × average payment value in dollars
current recovered = monthly at risk × current recovery rate as a percent ÷ 100
potential = monthly at risk × 0.6 − current recovered

**Steps:**

1. To find failure rate, use failed payments ÷ monthly transactions × 100.
2. To find monthly at risk, use failed payments × average payment value in dollars.
3. To find current recovered, use monthly at risk × current recovery rate as a percent ÷ 100.
4. To find potential, use monthly at risk × 0.6 − current recovered.


#### SaaS payment retry success calculator for recovery and revenue impact

This calculation works out payment retry success. Inputs: failed payments per month, average payment value in dollars, retry success rate as a percent.

**Formula:**

recovered = round(failed payments per month × retry success rate as a percent ÷ 100)
revenue recovered = recovered × average payment value in dollars
revenue lost = (failed payments per month − recovered) × average payment value in dollars
potential = revenue lost × 0.6

**Steps:**

1. To find recovered, use round(failed payments per month × retry success rate as a percent ÷ 100).
2. To find revenue recovered, use recovered × average payment value in dollars.
3. To find revenue lost, use (failed payments per month − recovered) × average payment value in dollars.
4. To find potential, use revenue lost × 0.6.


#### SaaS refund rate calculator for refund losses and annual impact

This calculation works out refund rate. Inputs: total customers, refunds this month, average plan price in dollars per month.

**Formula:**

refund rate = refunds this month ÷ total customers × 100
monthly loss = refunds this month × average plan price in dollars per month
annual loss = monthly loss × 12
preventable = annual loss × 0.5

**Steps:**

1. To find refund rate, use refunds this month ÷ total customers × 100.
2. To find monthly loss, use refunds this month × average plan price in dollars per month.
3. To find annual loss, use monthly loss × 12.
4. To find preventable, use annual loss × 0.5.


### Retention, churn, and customer success

#### SaaS time to value calculator

This calculation works out time to value. Inputs: setup time minutes, first action time minutes, value realization time minutes.

**Formula:**

TTV = setup time minutes + first action time minutes + value realization time minutes

**Steps:**

1. To find TTV, use setup time minutes + first action time minutes + value realization time minutes.


#### SaaS activation rate calculator for activation rate

This calculation works out activation rate. Inputs: total signups, activated users completed key action.

**Formula:**

rate = activated users completed key action ÷ total signups × 100

**Steps:**

1. To find rate, use activated users completed key action ÷ total signups × 100.


#### SaaS churn rate calculator

This calculation works out churn rate. Inputs: customers at start of month, customers churned this month, new customers this month.

**Formula:**

monthly churn = customers churned this month ÷ customers at start of month × 100
annual churn = 1 − (1 − monthly churn ÷ 100)^12 × 100
end = customers at start of month − customers churned this month + new customers this month

**Steps:**

1. To find monthly churn, use customers churned this month ÷ customers at start of month × 100.
2. To find annual churn, use 1 − (1 − monthly churn ÷ 100)^12 × 100.
3. To find end, use customers at start of month − customers churned this month + new customers this month.


#### SaaS cohort retention calculator for retention at months 1, 3, and 6

This calculation works out cohort retention. Inputs: cohort size, month one retained, month three retained, month six retained.

**Formula:**

retention1 = month one retained ÷ cohort size × 100
retention3 = month three retained ÷ cohort size × 100
retention6 = month six retained ÷ cohort size × 100

**Steps:**

1. To find retention1, use month one retained ÷ cohort size × 100.
2. To find retention3, use month three retained ÷ cohort size × 100.
3. To find retention6, use month six retained ÷ cohort size × 100.


#### SaaS cohort retention calculator for retention over a selected period

This calculation works out cohort retention. Inputs: users in cohort at start, users retained after period.

**Formula:**

rate = users retained after period ÷ users in cohort at start × 100

**Steps:**

1. To find rate, use users retained after period ÷ users in cohort at start × 100.


#### SaaS customer satisfaction score calculator

This calculation works out CSAT. Inputs: satisfied responses from four to five, neutral responses three, dissatisfied from one to two, total responses.

**Formula:**

CSAT = satisfied responses from four to five ÷ total responses × 100 if total responses > 0; otherwise not applicable
sat percent = satisfied responses from four to five ÷ total responses × 100 if total responses > 0; otherwise 0
neu percent = neutral responses three ÷ total responses × 100 if total responses > 0; otherwise 0
dis percent = dissatisfied from one to two ÷ total responses × 100 if total responses > 0; otherwise 0

**Steps:**

1. If total responses > 0, use CSAT = satisfied responses from four to five ÷ total responses × 100; otherwise, use not applicable.
2. If total responses > 0, use sat percent = satisfied responses from four to five ÷ total responses × 100; otherwise, use 0.
3. If total responses > 0, use neu percent = neutral responses three ÷ total responses × 100; otherwise, use 0.
4. If total responses > 0, use dis percent = dissatisfied from one to two ÷ total responses × 100; otherwise, use 0.


#### SaaS customer effort score calculator

This calculation works out customer effort score. Inputs: total survey responses, low effort from one to two, high effort from four to five.

**Formula:**

low percent = low effort from one to two ÷ total survey responses × 100
high percent = high effort from four to five ÷ total survey responses × 100

**Steps:**

1. To find low percent, use low effort from one to two ÷ total survey responses × 100.
2. To find high percent, use high effort from four to five ÷ total survey responses × 100.


#### SaaS customer health score calculator for engagement and satisfaction inputs

This calculation works out customer health score. Inputs: login frequency days per week, feature usage as a percent, support tickets per month, NPS score.

**Formula:**

engagement = min(50, login frequency days per week × 8 + feature usage as a percent × 0.5)
satisfaction = min(40, (NPS score + 100) ÷ 5)
friction = max(0, support tickets per month × 5)
health = max(0, engagement + satisfaction − friction)

**Steps:**

1. To find engagement, use min(50, login frequency days per week × 8 + feature usage as a percent × 0.5).
2. To find satisfaction, use min(40, (NPS score + 100) ÷ 5).
3. To find friction, use max(0, support tickets per month × 5).
4. To find health, use max(0, engagement + satisfaction − friction).


#### SaaS customer health score calculator for usage, activity, and support inputs

This calculation works out customer health score. Inputs: login frequency days per week, zero to seven, feature usage percent of features used, zero to one hundred, days since last activity from zero to ninety, support tickets from zero to ten.

**Formula:**

login score = login frequency days per week, zero to seven ÷ 7 × 25
feature score = feature usage percent of features used, zero to one hundred ÷ 100 × 30
activity score = max(0, 1 − days since last activity from zero to ninety ÷ 30) × 25
ticket score = max(0, 1 − support tickets from zero to ten ÷ 5) × 20
total = login score + feature score + activity score + ticket score

**Steps:**

1. To find login score, use login frequency days per week, zero to seven ÷ 7 × 25.
2. To find feature score, use feature usage percent of features used, zero to one hundred ÷ 100 × 30.
3. To find activity score, use max(0, 1 − days since last activity from zero to ninety ÷ 30) × 25.
4. To find ticket score, use max(0, 1 − support tickets from zero to ten ÷ 5) × 20.
5. To find total, use login score + feature score + activity score + ticket score.


#### Customer health score calculator

This calculation works out customer health score. Inputs: login frequency days per week, feature usage percent of features, support tickets last thirty days, NPS score from zero to ten.

**Formula:**

login score = min(login frequency days per week ÷ 7 × 25, 25)
feature score = min(feature usage percent of features ÷ 100 × 25, 25)
ticket score = max(25 − support tickets last thirty days × 5, 0)
NPS score = min(NPS score from zero to ten ÷ 10 × 25, 25)
total score = round(login score + feature score + ticket score + NPS score)

**Steps:**

1. To find login score, use min(login frequency days per week ÷ 7 × 25, 25).
2. To find feature score, use min(feature usage percent of features ÷ 100 × 25, 25).
3. To find ticket score, use max(25 − support tickets last thirty days × 5, 0).
4. To find NPS score, use min(NPS score from zero to ten ÷ 10 × 25, 25).
5. To find total score, use round(login score + feature score + ticket score + NPS score).


#### SaaS customer satisfaction calculator

This calculation works out customer satisfaction. Inputs: total survey responses, satisfied four to five stars, neutral three stars, dissatisfied one to two stars.

**Formula:**

CSAT = satisfied four to five stars ÷ total survey responses × 100
satisfaction rate = satisfied four to five stars ÷ total survey responses × 100
dissatisfaction rate = dissatisfied one to two stars ÷ total survey responses × 100
neutral rate = neutral three stars ÷ total survey responses × 100

**Steps:**

1. To find CSAT, use satisfied four to five stars ÷ total survey responses × 100.
2. To find satisfaction rate, use satisfied four to five stars ÷ total survey responses × 100.
3. To find dissatisfaction rate, use dissatisfied one to two stars ÷ total survey responses × 100.
4. To find neutral rate, use neutral three stars ÷ total survey responses × 100.


#### SaaS dunning recovery rate calculator for recovery rate

This calculation works out dunning recovery rate. Inputs: failed payments, payments recovered via dunning.

**Formula:**

rate = payments recovered via dunning ÷ failed payments × 100

**Steps:**

1. To find rate, use payments recovered via dunning ÷ failed payments × 100.


#### SaaS logo churn calculator for customer churn rate

This calculation works out logo churn. Inputs: customers at start of period, customers churned.

**Formula:**

rate = customers churned ÷ customers at start of period × 100

**Steps:**

1. To find rate, use customers churned ÷ customers at start of period × 100.


#### SaaS NPS calculator for NPS and response shares

This calculation works out NPS. Inputs: total responses, promoters from nine to ten, passives from seven to eight, detractors from zero to six.

**Formula:**

NPS = (promoters from nine to ten − detractors from zero to six) ÷ total responses × 100
promoter percent = promoters from nine to ten ÷ total responses × 100
detractor percent = detractors from zero to six ÷ total responses × 100
passive percent = passives from seven to eight ÷ total responses × 100

**Steps:**

1. To find NPS, use (promoters from nine to ten − detractors from zero to six) ÷ total responses × 100.
2. To find promoter percent, use promoters from nine to ten ÷ total responses × 100.
3. To find detractor percent, use detractors from zero to six ÷ total responses × 100.
4. To find passive percent, use passives from seven to eight ÷ total responses × 100.


#### SaaS onboarding completion calculator

This calculation works out onboarding completion. Inputs: trial signups, step one complete, step two complete, fully activated.

**Formula:**

completion = fully activated ÷ trial signups × 100
step1 rate = step one complete ÷ trial signups × 100
step2 rate = step two complete ÷ step one complete × 100
activation rate = fully activated ÷ step two complete × 100

**Steps:**

1. To find completion, use fully activated ÷ trial signups × 100.
2. To find step1 rate, use step one complete ÷ trial signups × 100.
3. To find step2 rate, use step two complete ÷ step one complete × 100.
4. To find activation rate, use fully activated ÷ step two complete × 100.


#### SaaS quick ratio calculator

This calculation works out quick ratio. Inputs: new customers from last month, churned customers from last month, upgraded customers from last month, downgraded customers from last month.

**Formula:**

gained = new customers from last month + upgraded customers from last month
lost = churned customers from last month + downgraded customers from last month
ratio = gained ÷ lost if lost > 0; otherwise gained

**Steps:**

1. To find gained, use new customers from last month + upgraded customers from last month.
2. To find lost, use churned customers from last month + downgraded customers from last month.
3. If lost > 0, use ratio = gained ÷ lost; otherwise, use gained.


#### SaaS sales funnel calculator

This calculation works out sales funnel. Inputs: website visitors, trial signups, activated trials, paid conversions.

**Formula:**

conversion = paid conversions ÷ website visitors × 100
trial rate = trial signups ÷ website visitors × 100
activation rate = activated trials ÷ trial signups × 100
paid rate = paid conversions ÷ activated trials × 100

**Steps:**

1. To find conversion, use paid conversions ÷ website visitors × 100.
2. To find trial rate, use trial signups ÷ website visitors × 100.
3. To find activation rate, use activated trials ÷ trial signups × 100.
4. To find paid rate, use paid conversions ÷ activated trials × 100.


#### SaaS customer support response time calculator

This calculation works out support response time. Inputs: support tickets per day, target response time hours, average handle time minutes, support agents.

**Formula:**

total minutes per day = support tickets per day × average handle time minutes
available minutes per day = support agents × 8 × 60
capacity = total minutes per day ÷ available minutes per day × 100
sla achievement = max(100 − capacity ÷ 2, 20)
agents needed = ceil(total minutes per day ÷ (8 × 60))
CSAT = min(95, 100 − target response time hours − 1 × 5)

**Steps:**

1. To find total minutes per day, use support tickets per day × average handle time minutes.
2. To find available minutes per day, use support agents × 8 × 60.
3. To find capacity, use total minutes per day ÷ available minutes per day × 100.
4. To find sla achievement, use max(100 − capacity ÷ 2, 20).
5. To find agents needed, use ceil(total minutes per day ÷ (8 × 60)).
6. To find CSAT, use min(95, 100 − target response time hours − 1 × 5).


#### SaaS time to first value calculator for activation rate

This calculation works out time to first value. Inputs: trial signups, activated users.

**Formula:**

activation rate = activated users ÷ trial signups × 100

**Steps:**

1. To find activation rate, use activated users ÷ trial signups × 100.


#### SaaS time to first value calculator for elapsed time to first value

This calculation works out time to first value. Inputs: sign-up date, first value date first meaningful action.

**Formula:**

diff = (first value date first meaningful action − sign-up date) ÷ (1000 × 60 × 60 × 24)

**Steps:**

1. To find diff, use (first value date first meaningful action − sign-up date) ÷ (1000 × 60 × 60 × 24).


### Finance, fundraising, and planning

#### Founder equity calculator

This calculation works out founder equity. Inputs: founder equity as a percent, seed round dilution as a percent, series a dilution as a percent, option pool as a percent.

**Formula:**

post seed = founder equity as a percent × (1 − seed round dilution as a percent ÷ 100)
post series a = post seed × (1 − series a dilution as a percent ÷ 100)
final stake = post series a × (1 − option pool as a percent ÷ 100)

**Steps:**

1. To find post seed, use founder equity as a percent × (1 − seed round dilution as a percent ÷ 100).
2. To find post series a, use post seed × (1 − series a dilution as a percent ÷ 100).
3. To find final stake, use post series a × (1 − option pool as a percent ÷ 100).


### Product, strategy, and operations

#### SaaS session duration calculator

This calculation works out session duration. Inputs: total session time minutes, number of sessions.

**Formula:**

duration = total session time minutes ÷ number of sessions

**Steps:**

1. To find duration, use total session time minutes ÷ number of sessions.


#### SaaS dau/mau ratio calculator

This calculation works out dau/mau ratio. Inputs: daily active users DAU, monthly active users mau.

**Formula:**

ratio = daily active users DAU ÷ monthly active users mau × 100

**Steps:**

1. To find ratio, use daily active users DAU ÷ monthly active users mau × 100.


#### SaaS error rate calculator

This calculation works out error rate. Inputs: failed requests, total requests.

**Formula:**

rate = failed requests ÷ total requests × 100

**Steps:**

1. To find rate, use failed requests ÷ total requests × 100.


#### SaaS feature adoption calculator for users not yet using the feature

This calculation works out feature adoption. Inputs: total active users, users who used feature as a percent.

**Formula:**

not using = total active users × (100 − users who used feature as a percent) ÷ 100

**Steps:**

1. To find not using, use total active users × (100 − users who used feature as a percent) ÷ 100.


#### SaaS feature adoption calculator for feature adoption rate

This calculation works out feature adoption. Inputs: total users, users who used feature.

**Formula:**

rate = users who used feature ÷ total users × 100

**Steps:**

1. To find rate, use users who used feature ÷ total users × 100.


#### SaaS feature prioritization matrix

This calculation gives rice. Inputs: impact from one to ten, effort one to ten, ten means hard, confidence as a percent.

**Formula:**

rice = impact from one to ten × confidence as a percent ÷ effort one to ten, ten means hard

**Steps:**

1. To find rice, use impact from one to ten × confidence as a percent ÷ effort one to ten, ten means hard.


#### Feature request template

This calculation gives rice. Inputs: impact from one to ten, effort from one to ten.

**Formula:**

rice = round(100 × impact from one to ten × 0.8 ÷ effort from one to ten)

**Steps:**

1. To find rice, use round(100 × impact from one to ten × 0.8 ÷ effort from one to ten).


#### SaaS feature velocity calculator

This calculation works out feature velocity. Inputs: features shipped last thirty days, development team size.

**Formula:**

velocity = features shipped last thirty days ÷ development team size

**Steps:**

1. To find velocity, use features shipped last thirty days ÷ development team size.


#### SaaS product usage calculator

This calculation works out product usage. Inputs: total users, daily active users, core feature users, power users with five or more features.

**Formula:**

DAU rate = daily active users ÷ total users × 100
feature adoption = core feature users ÷ total users × 100
power rate = power users with five or more features ÷ total users × 100
engagement = min(100, DAU rate × 1.5 + feature adoption × 0.5 + power rate × 2)

**Steps:**

1. To find DAU rate, use daily active users ÷ total users × 100.
2. To find feature adoption, use core feature users ÷ total users × 100.
3. To find power rate, use power users with five or more features ÷ total users × 100.
4. To find engagement, use min(100, DAU rate × 1.5 + feature adoption × 0.5 + power rate × 2).


### Engineering, infrastructure, and security

#### SaaS API uptime calculator

This calculation works out API uptime. Inputs: total downtime minutes per month.

**Formula:**

minutes in month = 30 × 24 × 60
uptime = (minutes in month − total downtime minutes per month) ÷ minutes in month × 100

**Steps:**

1. To find minutes in month, use 30 × 24 × 60.
2. T
