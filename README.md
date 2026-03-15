# Integration Architect Portfolio — Den Haag

**Role:** Integration Architect / Integration Lead  
**Client:** Gemeente Den Haag — Municipality Digital Services  
**Stack:** Mendix · OutSystems · TOGAF · ArchiMate · NORA · n8n · REST · Pub/Sub

---

## What this portfolio demonstrates

This portfolio was built to demonstrate hands-on integration architecture capabilities directly aligned with the Den Haag Integration Architect position. Each project maps to a hard requirement in the job description.

---

## Projects

### 1. Live Integration Steering Dashboard
**File:** `integration_steering_dashboard.html`  
**Run:** Open in browser with n8n running on `localhost:5678`

A real-time steering dashboard connected to a live n8n orchestration layer. Polls a REST webhook every 5 seconds and renders:

- KPI cards: API uptime, sync latency, security compliance, open issues
- Vendor progress table: Mendix/OutSystems supplier milestones vs actuals
- Risk heatmap: 10 integration risks across the programme
- Stakeholder alignment panel: live status per team and supplier
- Trend chart: uptime and compliance over time

**Maps to job requirement:** "Ontwikkelt stuurrapportages voor de IT Lead en Lead Architect"  
**Architecture principle demonstrated:** Dashboard is a pure consumer — all logic lives in the n8n orchestration layer. Swapping the data source (mock → real Mendix REST Publisher) requires zero frontend changes.

---

### 2. ArchiMate NORA Architecture — Live
**File:** `archimate_live.html`  
**Run:** Open in browser with n8n running on `localhost:5678`

An interactive ArchiMate diagram across all 5 NORA layers (Strategy → Business → Information → Application → Infrastructure) for the parking permit service. Three tabs:

- **Future state · live** — architecture nodes recolor in real time based on vendor health from n8n. DigiD node turns red when Supplier C is delayed. API Gateway turns amber when latency exceeds 180ms.
- **Current state · degraded** — simulates the as-is manual process with flickering failure indicators driven by live issue count
- **Delta view** — shows exactly what changes, what's new, and what's removed

**Maps to job requirement:** TOGAF, ArchiMate, NORA — "Systeem/Domein Architectuur"

---

### 3. ArchiMate Reference — Static
**File:** `archimate_parking_permit.html`

Static three-tab ArchiMate reference diagram. Same content as above without live data. Use for screenshots, PDFs, or offline presentation.

---

### 4. Low-Code Integration Pattern Guide
**File:** `lowcode_pattern_guide.html`

Five-tab interactive reference guide covering the three core integration patterns in a hybrid Mendix/OutSystems landscape:

- **REST API** — synchronous, citizen-facing, Mendix REST Publisher / OutSystems REST Exposure
- **Pub/Sub** — asynchronous event routing, ESB replacement, Azure Service Bus
- **Data Virtualization** — unified read layer, steering dashboards, GDPR-safe reporting
- **Decision guide** — 10 questions to determine which pattern to apply
- **Side-by-side comparison** — all three patterns with Den Haag use cases

**Maps to job requirement:** "Kennis van Integratie Patronen & Principes", Mendix/OutSystems experience

---

## Live integration layer

The dashboard and ArchiMate diagram connect to a local n8n instance:

```
Webhook: http://localhost:5678/webhook/fa53d827-0a14-429c-81ba-e15c988fb9bf
Poll interval: 5 seconds
Spike probability: 17% per poll
```

To run: ensure Docker Desktop is running, then open `http://localhost:5678` and activate the "Integration Steering KPI Feed" workflow.

In production, the webhook URL would be replaced by the Mendix REST Publisher endpoint or OutSystems REST API — the dashboard and pattern are identical.

---

## Interview talking points

See `TALKING_POINTS.md`

---

## Folder structure

```
den-haag-integration-architect-portfolio/
├── README.md
├── TALKING_POINTS.md
├── integration_steering_dashboard.html
├── archimate_live.html
├── archimate_parking_permit.html
└── lowcode_pattern_guide.html
```
