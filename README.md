# Customer 360 for a D2C Brand — Salesforce Data 360

**By Khushboo Sharma**

![Salesforce Data 360](https://img.shields.io/badge/Salesforce-Data%20360-00A1E0?style=for-the-badge&logo=salesforce&logoColor=white)
![Customer 360](https://img.shields.io/badge/Customer-360-032D60?style=for-the-badge)
![Identity Resolution](https://img.shields.io/badge/Identity-Resolution-7B2D8E?style=for-the-badge)
![Segmentation](https://img.shields.io/badge/Segmentation-1B7A43?style=for-the-badge)

> A portfolio project showing how scattered customer, order and engagement data can be unified in Salesforce Data 360 to create a single, trusted Customer 360 view for a direct-to-consumer (D2C) brand — ready for smarter segmentation and personalised activation.

---

## 🎯 Problem

A D2C brand collects customer data everywhere: website accounts, online orders, email engagement, carts and campaigns. When those records sit in separate systems, the same person appears as several disconnected records. Marketing teams then struggle to answer basic questions:

- Who are our most valuable customers?
- Who abandoned a cart and never came back?
- Who has gone inactive, and when should we win them back?
- Are we emailing the same person twice under different records?

Without a unified profile, segmentation is guesswork and personalisation falls flat.

## 💡 Solution

Using **Salesforce Data 360**, I brought the brand's customer, order and engagement data together into one place, mapped it to a common data model, resolved identities into unified profiles, calculated customer lifetime value (CLV), and built actionable audience segments.

The result: **60 unified customer profiles** that the business can segment, analyse and activate with confidence.

## 🏗️ Architecture

![Customer 360 architecture — Salesforce Data 360](architecture.png)

*Data flows from source streams through mapping and identity resolution into unified profiles, calculated insights and segments, ready for activation.*

## 🛠️ What I Built

### 1. Data streams ingested

| Data stream | Records |
| --- | ---: |
| 👥 Customers | 60 |
| 🛒 Orders | 150 |
| 📩 Engagement | 200 |

### 2. Data mapping

Mapped source fields to the standardised data model so customer, order and engagement records share consistent attributes and relationships.

### 3. Identity resolution

Configured identity resolution rules to match and merge duplicate records, producing **60 unified profiles** — one trusted profile per customer.

### 4. Calculated insight — Customer Lifetime Value (CLV)

Built a **CLV calculated insight** on the unified profiles to quantify each customer's value from their order history and support value-based targeting.

### 5. Audience segments

| Segment | Customers | Why it matters |
| --- | ---: | --- |
| ⭐ High-Value | 51 | Reward and retain the customers who drive revenue |
| 🛍️ Cart Abandoners | 28 | Recover lost sales with timely, relevant follow-up |
| 💤 Inactive | 4 | Win back customers before they churn for good |

## 🧰 Skills Demonstrated

- Salesforce Data 360 data ingestion and data streams
- Data modelling and field mapping
- Identity resolution and unified profile creation
- Calculated insights (Customer Lifetime Value)
- Audience segmentation for activation
- Customer 360 strategy for a D2C brand

## 🎮 Interactive Ideas

<details>
<summary><strong>🤔 Try this — what segment would you activate first?</strong></summary>

<br>

You can launch only one campaign this week. Which segment do you choose?

- **High-Value (51)** — protect revenue and deepen loyalty
- **Cart Abandoners (28)** — chase the quickest recoverable revenue
- **Inactive (4)** — a small, low-cost win-back test

There is no single right answer — it depends on whether the goal is revenue protection, quick wins or churn prevention. My pick for a first activation: **Cart Abandoners**, because purchase intent is highest and results are measurable fast.

</details>

<details>
<summary><strong>❓ Quiz — which stage unifies profiles?</strong></summary>

<br>

In the Data 360 flow, which stage turns duplicate source records into one trusted customer profile?

1. Data ingestion
2. Data mapping
3. Identity resolution
4. Segmentation

**Answer: 3 — Identity resolution.** Ingestion brings data in and mapping standardises it, but identity resolution is what matches and merges records into unified profiles.

</details>

<details>
<summary><strong>🗺️ Roadmap — activation, journey and dashboard</strong></summary>

<br>

Where this project goes next:

1. **Activation** — publish the High-Value, Cart Abandoners and Inactive segments to marketing and advertising destinations.
2. **Journey** — build personalised journeys, such as a cart-recovery journey for abandoners and a win-back journey for inactive customers.
3. **Dashboard** — create a Customer 360 dashboard tracking unified profiles, CLV distribution and segment sizes over time.

</details>

## 📬 Contact

**Khushboo Sharma**

- 💼 LinkedIn: [linkedin.com/in/khushboosharmasf](https://www.linkedin.com/in/khushboosharmasf)

---

© 2026 Khushboo Sharma. All rights reserved. View-only portfolio: no license granted to copy, reuse or redistribute.
