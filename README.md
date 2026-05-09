# Walmart Sales Funnel Analysis

A Python-based analysis of Walmart's e-commerce sales funnel, tracking user behavior across five stages — from page views to completed purchases — over the last 30 days.

---

## Overview

This notebook analyzes user event data to understand how customers move through the purchase funnel, where they drop off, and how revenue breaks down by traffic source. The goal is to surface actionable insights for improving conversion rates.

---

## Dataset

**File:** `walmart_user_events.csv`

| Column | Description |
|---|---|
| `user_id` | Unique identifier per user |
| `event_type` | One of: `page_view`, `add_to_cart`, `checkout_start`, `payment_info`, `purchase` |
| `event_date` | Timestamp of the event |
| `traffic_source` | Channel that brought the user (e.g., organic, paid, email) |
| `amount` | Purchase amount (populated for `purchase` events) |

---

## Analysis Steps

### 1. Funnel Stage Definition
Counts unique users at each of the five funnel stages over the trailing 30 days:
- **Stage 1 – Views:** Users who visited a product page
- **Stage 2 – Cart:** Users who added an item to cart
- **Stage 3 – Checkout:** Users who initiated checkout
- **Stage 4 – Payment:** Users who entered payment information
- **Stage 5 – Purchase:** Users who completed a purchase

### 2. Stage-to-Stage Conversion Rates
Calculates the conversion rate between each consecutive stage, plus the overall end-to-end conversion rate (Views → Purchase).

### 3. Funnel by Traffic Source
Breaks down views, cart adds, and purchases by traffic source, and computes per-source conversion rates to identify the highest-performing acquisition channels.

### 4. Time-to-Conversion Analysis
For each converted user, measures:
- Minutes from first view to cart add
- Minutes from cart add to purchase
- Total journey duration

Summarizes averages across all converted users.

### 5. Drop-off Analysis
Quantifies the number of users lost and the percentage drop-off rate at each stage transition. Visualized as a horizontal bar chart.

### 6. Revenue Funnel Dashboard
Aggregates purchase-level metrics including total revenue, average order value, revenue per buyer, and revenue per visitor. Visualized in a 2×2 dashboard covering funnel stages, conversion rates, drop-off rates, and revenue by traffic source.

---

## Visualizations

![Sales Funnel Analysis](visualization.png)

---

## Key Metrics Produced

- Per-stage user counts
- Stage-to-stage and overall conversion rates
- Drop-off counts and rates per transition
- Average journey time (view → cart → purchase)
- Total revenue, average order value, revenue per visitor
- Conversion and revenue breakdown by traffic source