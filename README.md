# Case Study: Diagnosing SLA Underperformance in Monzo Customer Support (Jul–Dec 2026)

> **Executive Summary:** Between July and December 2026, customer support handled **15,000 tickets** with a **82.6% SLA compliance rate** missing the **90.0% target** by **7.4 percentage points**. Diagnostic analysis in Tableau shows that breaches cluster sharply during peak intraday hours (crossing the **10.0% breach threshold** repeatedly), concentrate across high-volume operational categories, and trigger a steep **1.71-point CSAT cliff** once wait times pass 60 minutes.

---

## 1. Situation & Business Problem

Monzo's customer support team relies on rapid first response to protect trust in time-sensitive banking moments (frozen cards, login failures, account limits). Over the **Jul–Dec 2026** period, leadership flagged that SLA compliance was falling short of the **≥ 90% benchmark**.

**Business Questions:**

1. Where and *when* are SLA breaches occurring most frequently?
2. Which support categories drive the greatest combination of ticket volume and customer dissatisfaction?
3. At what wait-time threshold does customer satisfaction (CSAT) collapse?

---

## 2. Headline KPIs (Jul–Dec 2026)

| Metric | Actual | Target / Benchmark | Status |
| --- | --- | --- | --- |
| **Total Ticket Volume** | `15,000` | — | Baseline |
| **Median First Response Time (FRT)** | `21.1 min` | `< 30 min` (pre-cliff) | Moderate |
| **SLA Compliance Rate** | `82.6%` | `≥ 90.0%` | **Below Target (-7.4 pp)** |
| **Average CSAT** | `3.88 / 5.00` | `≥ 4.00` | At Risk |

---

## 3. Analytical Approach & Dashboard Design

To move from descriptive reporting to root-cause diagnostics, I built an executive, single-view **Tableau dashboard (`1280 × 820` fixed layout)** designed for weekly operations standups:

* **Design System:** Clean `#F5F6F8` canvas, `#1E293B` headers, `#64748B` muted metadata, and four equal-width BAN KPI cards with zero chart clutter.
* **Key Refactor Decision:** Replaced an initial 24×7 text-heavy breach heatmap (168 dense cells competing for attention) with a **24-hour Hourly SLA Breach Trend** line chart anchored by a **10.0% Target Threshold** reference line—dramatically improving executive scannability.
* **Interactivity:** Enabled **Use as Filter** cross-filtering on the **Category Bottleneck Matrix** (scatter plot) and **Wait Time vs. CSAT Cliff** (bar chart) so leads can isolate any category or wait-time bucket in one click.

---

## 4. Key Diagnostic Findings

### 1. Intraday Capacity Mismatch Drives SLA Breaches

* The **Hourly SLA Breach Trend (24h)** shows breach rates crossing the **10.0% threshold** for sustained portions of the day rather than during isolated one-off incidents.
* This points to a **shift-scheduling and peak-load staffing gap** rather than a uniform understaffing issue across all 24 hours.

### 2. High-Volume Categories Form Distinct Bottleneck Quadrants

* Mapping ticket volume against average CSAT in the **Category Bottleneck Matrix** separates operational issues into clear priority zones—highlighting high-impact categories such as **Card Frozen / Lost**, **App Bug / Login**, **Account Limits & Fees**, and **Savings & Pots**.
* Routing and resolution bottlenecks in these core queues disproportionately drag down overall SLA performance and CSAT.

### 3. The Wait-Time "CSAT Cliff" Hits After 30 Minutes

Average CSAT holds steady under 30 minutes, then collapses sharply:

| Wait-Time Bucket | Avg. CSAT (1–5) | Drop vs. `<15m` |
| --- | --- | --- |
| **`< 15 min`** | **4.42** | Baseline |
| **`15–30 min`** | **4.31** | `-0.11` |
| **`30–60 min`** | **3.72** | `-0.70` |
| **`> 60 min`** | **2.71** | **`-1.71`** |

---

## 5. Strategic Recommendations

1. **Rebalance Shifts Toward Peak Breach Windows**
* *Action:* Shift flexible/part-time agent capacity into the intraday hours consistently breaching the **10.0% target threshold**.
* *Expected Impact:* Reduces peak queue backlog and closes a substantial portion of the **7.4 pp SLA gap**.


2. **Introduce a 30-Minute Early-Warning Escalation Trigger**
* *Action:* Flag any aging ticket approaching **25–30 minutes** in queue and auto-escalate before it crosses into the **30–60m** (`3.72 CSAT`) or **`>60m`** (`2.71 CSAT`) zone.
* *Expected Impact:* Protects CSAT by keeping the bulk of tickets inside the **4.31–4.42** satisfaction band.


3. **Create Dedicated Triage Lanes for High-Volume Bottlenecks**
* *Action:* Route **Card Frozen / Lost** and **App Bug / Login** tickets to specialized fast-track queues with pre-built macros/runbooks to lower handling time.
* *Expected Impact:* Improves both **Median FRT (`21.1 min`)** and customer trust during urgent banking events.



---

## 6. Tools & Artifacts

* **Visualization:** Tableau Desktop
* **Validation & Auditability:** SQL & Python

## 7. Next Steps & Limitations

* **Agent-Level Analysis:** Incorporate agent tenure/shift data to separate staffing volume effects from handling-time variance.
* **Ticket Re-Open Rate:** Pair first-response speed with First Contact Resolution (FCR) so faster replies don't sacrifice resolution quality.
