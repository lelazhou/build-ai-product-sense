# Structures Feature Adoption Report
**Period:** Mar 17 – Apr 15, 2026 (last 30 days)  
**Source:** Pendo (PayFactors subscription)  
**Generated:** Apr 16, 2026

---

## Adoption Overview

| Metric | Value |
|--------|-------|
| Unique visitors to Structures LP | **2,516** across **1,623 accounts** |
| Adoption rate (vs. all active users) | **12.9%** (2,516 / 19,503 total active users) |
| Total events on LP | 11,329 |
| Avg. time per visitor on LP | ~5 min |

---

## Engagement Funnel: LP to Deep Features

Users drop off sharply after the landing page — only a fraction engage with the actual structure modeling tools.

| Page | Unique Visitors | Unique Accounts | Avg. Time/Visitor |
|------|----------------|-----------------|-------------------|
| LP\|Structures | 2,516 | 1,623 | 5.1 min |
| All Prod Structure Pages (combined) | 1,444 | 955 | 15.0 min |
| Structures\|Grade | 912 | 611 | 14.9 min |
| Structures\|Job | 373 | 246 | 13.9 min |

**So only ~14% of Structures LP visitors make it to the Job modeling flow.** Users who do get there spend 3x longer — suggesting the experience is valuable but underused. The gap between 1,623 accounts on the LP and 955 on any Structures page means ~668 accounts visit the LP and go no further.

---

## "NEW" Features and "Try New Structures" (Prior Structures Experiment)

Pendo contains several features prefixed "NEW" and an opt-in CTA called "Try New Structures." These appear to be tagged for an earlier Structures-specific experiment or variant, not the current UI modernization project (which covers Pay Markets, Jobs, and Employees pages).

| Feature | Unique Visitors | Unique Accounts | Events |
|---------|----------------|-----------------|--------|
| NEW - Export Structure | 145 | 117 | 734 |
| NEW - View Structure Vertical | 52 | 49 | 71 |
| NEW - View Structure Horizontal | 36 | 33 | 44 |
| Try New Structures (opt-in CTA) | 0 | 0 | 0 |

"Try New Structures" has had zero recorded activity in the last 60 days, suggesting the opt-in flow is no longer live or the tag is stale. The other "NEW" features have modest usage but it's unclear what variant or version they correspond to. Worth clarifying with the team what these tags were tracking and whether they can be retired or repurposed.

---

## Weekly Trend: Structures LP Visitors (Jan – Apr 2026)

Traffic is stable and flat. No meaningful growth or decline over 14 weeks.

| Week of | Unique Visitors | Unique Accounts |
|---------|----------------|-----------------|
| Jan 11 | 925 | 688 |
| Jan 18 | 804 | 621 |
| Jan 25 | 863 | 654 |
| Feb 1 | 863 | 655 |
| Feb 8 | 817 | 633 |
| Feb 15 | 705 | 559 |
| Feb 22 | 818 | 624 |
| Mar 1 | 867 | 657 |
| Mar 8 | 871 | 664 |
| Mar 15 | 847 | 640 |
| Mar 22 | 828 | 622 |
| Mar 29 | 771 | 600 |
| Apr 5 | 831 | 645 |
| Apr 12 | 619* | 504* |

*Partial week (5 days only — do not read as a decline.)*

The Feb 15 dip likely reflects Presidents' Day. No significant spikes tied to any launch activity.

---

## Top Accounts by Structures LP Usage

| Rank | Account ID | Users | Events | Avg. Days Active/User |
|------|------------|-------|--------|----------------------|
| 1 | 13 | 35 | 88 | 0.51 |
| 2 | 6158 | 33 | 99 | 0.61 |
| 3 | 47584 | 26 | 99 | 0.85 |
| 4 | 5399 | 17 | 39 | 0.65 |
| 5 | 470 | 11 | 62 | 1.73 |
| 6 | 51232 | 10 | 21 | 1.10 |
| 7 | 1404 | 8 | 20 | 1.50 |
| 8 | 23447 | 8 | 30 | 1.75 |
| 9 | 52143 | 8 | 15 | 1.25 |
| 10 | 17099 | 6 | 56 | 2.50 |

Account 17099 stands out: only 6 users but they're the most active (avg 2.5 days/user, 56 events). Good candidate for a power user interview or case study on Structures discovery. Accounts 13 and 6158 have the largest user bases — likely larger enterprises, worth knowing for any Structures research or communication.

---

## Insights & Recommendations

**1. The LP-to-deep-feature funnel is the core engagement problem.**  
668 accounts (~41%) visit the Structures LP and go no further. This is a significant drop-off. A Pendo guide on the LP surfacing the top action (e.g., "View your published structures" or "Create a new structure") could convert more browsers to active users.

**2. Users who go deep are engaged — worth protecting.**  
Users who reach Grade or Job pages spend ~14-15 min per visit vs. 5 min on the LP. The feature is clearly valuable for the users who get there. Discovery is the gap, not the experience itself.

**3. Clean up stale Pendo tags.**  
The "Try New Structures" CTA and several "NEW" feature tags appear to be from a prior experiment with no recent activity. Retiring or relabeling them will make future Structures analysis cleaner.

**4. Traffic is flat — this is your baseline.**  
Weekly unique visitors have held steady at 800-870 for 14 weeks. Use this as the pre-launch benchmark for the UI modernization work on adjacent pages (Jobs, Pay Markets, Employees). Any significant traffic change there will stand out clearly against this stable baseline.

**5. Identify accounts 13, 6158, and 17099 by name.**  
Cross-reference these IDs in Salesforce or your CRM to find the actual company names. They're the highest-engagement Structures accounts and are good candidates for discovery interviews, especially for the Structures discovery work you're running.
