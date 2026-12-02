# Product Requirements Document: Product Pulse
 
| | |
|---|---|
| **Status** | Draft v0.1 |
| **Author** | Shweta |
| **Last updated** | October 2026 |
 
## 1. Problem statement
 
Early-stage teams need to understand how users behave (who signs up, where they drop off, who comes back) but the standard tools (Mixpanel, Amplitude) are costly, closed, and heavy to set up. Teams often fall back on ad-hoc SQL queries that are slow to write, inconsistent between people, and impossible to audit.
 
**Product Pulse** is a self-hosted analytics dashboard that turns raw product events into a small, trustworthy set of health metrics (activity, funnels, retention, and churn) in minutes.
 
## 2. Target users
 
| Persona | Needs | Pain today |
|---|---|---|
| **Maya, early-stage PM / founder** | A weekly view of product health to decide what to build next | Waits on engineers for every data question; metric definitions differ between people |
| **Arjun, junior data analyst** | Reliable, documented metric definitions he can query and extend | Rewrites the same cohort SQL for every request |
| **Dev, backend engineer** | A simple way to send events and verify they arrive | Does not want to adopt a heavy SaaS SDK for a small product |
 
## 3. Goals
 
1. A new user can run the project and see a populated dashboard in **under 5 minutes** (Docker Compose + seeded data).
2. Every metric has a **written, tested definition** (see `metrics-definitions.md`).
3. Answer the four core questions: *Are people active? Where do they drop off? Do they come back? Who leaves?*
4. Support **segmenting** every metric by acquisition channel, plan, and country.
5. Stay fast: dashboard queries return in **under 2 seconds on 1M events**.
## 4. Non-goals (v1)
 
- Real-time streaming analytics (batch/near-real-time is enough)
- Session replay, heatmaps, or user-level tracking UI
- A/B testing and experimentation
- Multi-tenant SaaS, billing, or user management
- Predictive modeling (churn prediction is a possible v2+)

## 5. User stories and acceptance criteria
 
**US-1: See activity over time**
*As Maya, I want to see DAU, WAU, and MAU so I can tell whether engagement is growing.*
- Chart shows DAU/WAU/MAU for a selectable date range
- Stickiness (DAU/MAU) is displayed as a single headline number
- Values match the definitions in `metrics-definitions.md`
  
**US-2: Find funnel drop-off**
*As Maya, I want to define a funnel of ordered steps so I can find where users abandon.*
- I can choose 2 to 6 event steps in order
- Each step shows user count and step-to-step and overall conversion
- A conversion window (e.g. 7 days) can be set
- Users must complete steps in order to count

**US-3: Measure retention**
*As Maya, I want a cohort retention table so I can see if newer users stick better than older ones.*
- Weekly cohorts by signup week, columns Week 0 to Week 12
- Cells show % of the cohort active in that week, shaded as a heatmap
- Cohorts with incomplete weeks are visually marked

**US-4: Understand churn**
*As Maya, I want a churn rate so I know how fast we lose users.*
- Churn is shown per week/month with the definition visible on the page
- Users can be listed for a chosen period (user IDs only)

**US-5: Compare segments**
*As Arjun, I want to filter every metric by channel, plan, or country so I can find which users behave differently.*
- Filters apply consistently across all dashboard views
- Segment comparison view shows two segments side by side

**US-6: Ingest events (v2)**
*As Dev, I want to POST events to an API so I can use real data.*
- `POST /events` accepts a single event or a batch, validated against a schema
- Requests require an API key
- Invalid events return clear error messages

## 6. Success metrics
 
| Metric | Target |
|---|---|
| Time from `git clone` to populated dashboard | < 5 minutes |
| Metric accuracy vs. hand-computed fixture dataset | 100% match in tests |
| Dashboard p95 query latency at 1M events | < 2 seconds |
| Test coverage on metric logic | > 90% |
| Documentation: every metric has a definition and an example | 100% |
 
## 7. Scope by release
 
| Release | Scope |
|---|---|
| **MVP** | Seed generator, events/users schema, DAU/WAU/MAU and funnel endpoints, basic dashboard |
| **v1** | Retention cohorts, churn, segment filters, tests, CI, Docker Compose |
| **v2** | Event ingestion API with API keys, CSV upload, anomaly flags (e.g. DAU drops > 20% week over week) |
