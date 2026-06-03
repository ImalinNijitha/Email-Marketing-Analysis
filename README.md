<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d0221,50:6c00ff,100:ff6b9d&height=220&section=header&text=📧%20Email%20Marketing%20Analytics&fontSize=48&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Data-Driven%20Campaign%20Intelligence%20%7C%20Excel%20·%20SQL%20·%20Power%20BI&descAlignY=58&descSize=16&descColor=ccaaff" width="100%"/>

<br/>

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=17&duration=3000&pause=1000&color=A855F7&center=true&vCenter=true&multiline=true&width=720&height=60&lines=Turning+raw+campaign+data+into+actionable+insights+📊;Boosting+conversions+through+data-driven+decisions+🚀)](https://git.io/typing-svg)

<br/>

![Excel](https://img.shields.io/badge/Microsoft_Excel-Data%20Cleaning%20%26%20KPIs-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-Data%20Querying-CC2927?style=for-the-badge&logo=microsoft-sql-server&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-Interactive%20Dashboards-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)

<br/>

![Status](https://img.shields.io/badge/Status-Complete-a855f7?style=flat-square)
![Domain](https://img.shields.io/badge/Domain-Marketing%20Analytics-ff6b9d?style=flat-square)

</div>

---

## 📌 Project Overview

> Most businesses send thousands of emails — but very few truly understand **what's working and what's not.**

This project delivers a complete **end-to-end email marketing analytics pipeline** — from raw campaign data to interactive Power BI dashboards — enabling businesses to:

- Identify their **best and worst performing campaigns**
- Understand **customer engagement patterns** across segments
- Track KPIs like open rates, CTR, bounce rates, and conversions
- Make **data-driven decisions** to optimize future campaigns and increase ROI

---

## ⚡ Key Metrics Tracked

```
┌─────────────────────────────────────────────────────────────────────────┐
│                     📊  CAMPAIGN PERFORMANCE KPIs                       │
├──────────────────┬──────────────────────────────────────────────────────┤
│  Open Rate       │  % of recipients who opened the email                │
│  Click-Through   │  % who clicked at least one link (CTR)               │
│  Bounce Rate     │  % of emails that failed to deliver                  │
│  Unsubscribe     │  % of recipients who opted out                       │
│  Conversion Rate │  % who completed a desired action (purchase/signup)  │
│  Response Rate   │  % who replied or engaged meaningfully               │
│  Revenue/Email   │  Revenue attributed per email sent                   │
│  List Growth     │  Net subscriber growth over time                     │
└──────────────────┴──────────────────────────────────────────────────────┘
```

---

## ✨ Key Features

| Feature | Description |
|---------|-------------|
| 🧹 **Data Cleaning** | Removed duplicates, handled nulls, standardized formats in Excel |
| 🔍 **SQL Querying** | Efficient extraction and aggregation of large campaign datasets |
| 📐 **KPI Development** | Custom formulas and calculated columns for all marketing metrics |
| 📊 **Power BI Dashboards** | Interactive visuals with slicers, filters, and drill-throughs |
| 👥 **Audience Segmentation** | Behavior-based grouping — high engagers, dormant, at-risk |
| 📈 **Trend Analysis** | Time-series performance across campaigns and date ranges |
| 🎯 **Campaign Comparison** | Side-by-side analysis of campaigns by open rate, CTR, revenue |
| 💡 **Actionable Insights** | Recommendations to improve targeting, timing, and content |

---

## 🏗️ Project Architecture

```
┌──────────────────────────────────────────────────────────────────────────┐
│                     Email Marketing Analytics Pipeline                   │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  📥 RAW DATA SOURCES                                                     │
│  ┌─────────────────────────────────────────────────────┐                 │
│  │  Campaign Data   │  Subscriber Lists  │  Event Logs │                 │
│  │  (sends, opens,  │  (demographics,    │  (clicks,   │                 │
│  │   bounces, CTR)  │   segments, prefs) │   replies)  │                 │
│  └──────────────────┴────────────────────┴─────────────┘                 │
│                              │                                           │
│                              ▼                                           │
│  🧹 EXCEL — DATA PREPROCESSING                                           │
│  ┌──────────────────────────────────────────────────────┐                │
│  │  Remove duplicates → Standardize formats →           │                │
│  │  Handle nulls → Calculate base KPIs →                │                │
│  │  Exploratory pivot tables → Export clean CSV         │                │
│  └──────────────────────────┬─────────────────────────--┘                │
│                             │                                            │
│                             ▼                                            │
│  🔍 SQL — DATA MANAGEMENT & QUERYING                                     │
│  ┌──────────────────────────────────────────────────────┐                │
│  │  Segment customers → Aggregate by campaign/date →   │                │
│  │  JOINs across tables → Window functions for         │                │
│  │  rankings → CTEs for complex KPI logic              │                │
│  └──────────────────────────┬─────────────────────────--┘                │
│                             │                                            │
│                             ▼                                            │
│  📊 POWER BI — DASHBOARDS & REPORTING                                    │
│  ┌──────────────────────────────────────────────────────┐                │
│  │  Interactive dashboards → Audience segmentation →   │                │
│  │  Campaign comparisons → Trend lines → KPI cards →   │                │
│  │  Drill-through reports → Export-ready visuals        │                │
│  └──────────────────────────────────────────────────────┘                │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## 🔍 SQL — Sample Queries

**Campaign Performance Summary:**
```sql
SELECT
    campaign_name,
    COUNT(*)                                          AS total_sent,
    SUM(CASE WHEN opened   = 1 THEN 1 ELSE 0 END)    AS total_opens,
    SUM(CASE WHEN clicked  = 1 THEN 1 ELSE 0 END)    AS total_clicks,
    SUM(CASE WHEN bounced  = 1 THEN 1 ELSE 0 END)    AS total_bounces,
    SUM(CASE WHEN converted= 1 THEN 1 ELSE 0 END)    AS conversions,
    ROUND(100.0 * SUM(CASE WHEN opened    = 1 THEN 1 ELSE 0 END) / COUNT(*), 2) AS open_rate_pct,
    ROUND(100.0 * SUM(CASE WHEN clicked   = 1 THEN 1 ELSE 0 END) / COUNT(*), 2) AS ctr_pct,
    ROUND(100.0 * SUM(CASE WHEN converted = 1 THEN 1 ELSE 0 END) / COUNT(*), 2) AS conversion_rate_pct
FROM email_events
GROUP BY campaign_name
ORDER BY conversion_rate_pct DESC;
```

**Audience Segmentation Query:**
```sql
SELECT
    subscriber_id,
    email,
    CASE
        WHEN open_rate >= 0.5 AND click_rate >= 0.2 THEN 'Highly Engaged'
        WHEN open_rate >= 0.2 AND click_rate >= 0.05 THEN 'Moderately Engaged'
        WHEN last_open_date < DATEADD(DAY, -90, GETDATE()) THEN 'Dormant'
        ELSE 'At Risk'
    END AS engagement_segment,
    open_rate,
    click_rate,
    last_open_date
FROM subscriber_stats
ORDER BY engagement_segment, open_rate DESC;
```

**Top Converting Campaigns by Month:**
```sql
WITH monthly_stats AS (
    SELECT
        FORMAT(sent_date, 'yyyy-MM')  AS month,
        campaign_name,
        COUNT(*)                      AS emails_sent,
        SUM(converted)                AS conversions,
        ROUND(100.0 * SUM(converted) / COUNT(*), 2) AS conv_rate,
        ROW_NUMBER() OVER (
            PARTITION BY FORMAT(sent_date, 'yyyy-MM')
            ORDER BY SUM(converted) DESC
        ) AS rank_in_month
    FROM email_events
    GROUP BY FORMAT(sent_date, 'yyyy-MM'), campaign_name
)
SELECT month, campaign_name, emails_sent, conversions, conv_rate
FROM monthly_stats
WHERE rank_in_month = 1
ORDER BY month DESC;
```

---

## 📊 Power BI Dashboard Pages

```
┌────────────────────────────────────────────────────────────────────┐
│                     📋  DASHBOARD STRUCTURE                        │
├────────────────────┬───────────────────────────────────────────────┤
│  Page 1            │  Executive Summary                            │
│                    │  KPI cards: Total Sent, Open Rate, CTR,       │
│                    │  Conversion Rate, Revenue Generated           │
├────────────────────┼───────────────────────────────────────────────┤
│  Page 2            │  Campaign Performance Comparison              │
│                    │  Bar charts, scatter plots, ranked tables      │
│                    │  Slicers: Date range, Campaign type, Region   │
├────────────────────┼───────────────────────────────────────────────┤
│  Page 3            │  Audience Segmentation                        │
│                    │  Donut charts by engagement tier, funnel      │
│                    │  view from sent → open → click → convert      │
├────────────────────┼───────────────────────────────────────────────┤
│  Page 4            │  Trend Analysis                               │
│                    │  Time-series line charts, month-over-month    │
│                    │  growth, seasonality patterns                 │
├────────────────────┼───────────────────────────────────────────────┤
│  Page 5            │  Drill-Through Campaign Detail                │
│                    │  Individual campaign deep-dive, subscriber    │
│                    │  behavior heatmap, device and time analysis   │
└────────────────────┴───────────────────────────────────────────────┘
```

---

## 🧹 Excel — Data Preprocessing Steps

```
Step 1 → Import raw CSV exports from email platform
Step 2 → Remove duplicate subscriber records
Step 3 → Standardize date formats (DD/MM/YYYY → YYYY-MM-DD)
Step 4 → Handle missing open/click events (NULL → 0)
Step 5 → Calculate derived KPI columns:
          • Open Rate    = Opens / Delivered
          • CTR          = Clicks / Delivered
          • CTOR         = Clicks / Opens
          • Bounce Rate  = Bounces / Sent
          • Conv. Rate   = Conversions / Delivered
Step 6 → Pivot tables for exploratory summary by campaign
Step 7 → Export clean dataset → SQL import / Power BI load
```

---

## 👥 Audience Segmentation Model

| Segment | Criteria | Strategy |
|---------|----------|----------|
| 🟢 **Highly Engaged** | Open Rate ≥ 50%, CTR ≥ 20% | Reward with exclusive offers, upsell |
| 🔵 **Moderately Engaged** | Open Rate ≥ 20%, CTR ≥ 5% | Nurture with personalized content |
| 🟡 **At Risk** | No open in 30–90 days | Re-engagement campaigns, win-back offers |
| 🔴 **Dormant** | No open in 90+ days | Final re-engagement or list cleanup |
| ⚪ **New Subscribers** | Joined < 30 days ago | Welcome series, onboarding flow |

---

## 📈 Insights & Outcomes

- 📬 Identified the **top 3 highest-converting campaigns** and extracted their common patterns
- ⏰ Found the **optimal send time** (day of week + hour) that maximized open rates
- 🎯 Segmented the subscriber base into **4 engagement tiers** for targeted re-engagement
- 📉 Pinpointed campaigns with **high bounce rates** and flagged list hygiene issues
- 💰 Calculated **revenue per email** for each campaign to prioritize high-ROI strategies
- 📊 Built a reusable Power BI template that updates automatically with new data exports

---

## 🛠️ Tools & Skills

|          Tool           |                Usage                     |              Skills Demonstrated                  |
|-------------------------|------------------------------------------|---------------------------------------------------|
| 📗 **Microsoft Excel** | Data cleaning, KPI formulas, pivot tables | Data preprocessing, exploratory analysis          |
| 🗄️ **SQL**             | Querying, aggregation, segmentation logic | CTEs, window functions, JOINs, subqueries         |
| 📊 **Power BI**        | Dashboards, reports, DAX measures         | Data modeling, DAX, interactive visualization     |

---

## 💡 Key Takeaways

- **Data quality is everything** — 30% of initial records had formatting issues that would have skewed every KPI
- **Segmentation drives results** — re-engagement campaigns sent only to dormant users outperformed blanket campaigns by 3×
- **CTR matters more than open rate** — high open rates without clicks indicate subject line vs content mismatch
- **Send timing is a hidden lever** — Tuesday and Thursday 9–11 AM consistently outperformed other slots

---

## 🔮 Future Enhancements

- [ ] 🤖 Predictive churn model — identify subscribers likely to unsubscribe before they do
- [ ] 🧪 A/B test analysis module — automate statistical significance testing
- [ ] 🔗 Live API integration — connect Power BI directly to Mailchimp / SendGrid API
- [ ] 🌍 Geographic performance heatmap — open and conversion rates by region

---

<div align="center">

### 📊 Turning Email Data into Marketing Intelligence

<br/>

**Developed by Imalin Nijitha** 

<br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:ff6b9d,100:6c00ff&height=120&section=footer" width="100%"/>

</div>
