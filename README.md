# Incident Observability Hub

An observability and incident response workspace that helps teams see what is happening, why it is happening, and what to do next.

## Why this repo exists

Backend engineers are often judged on reliability as much as features. This project shows that I can build the tooling around production systems: metrics, logs, alerts, SLOs, and incident workflow.

## MVP

- Service health overview
- Metrics charts for traffic, latency, and errors
- Centralized log search
- Alert rules and notifications
- Incident timeline and status changes
- SLO tracking with error budget views
- Runbook links for common incidents

## Build plan

### Phase 1: Data model and ingestion

- Model services, incidents, alerts, and log entries
- Build a simple API for ingesting synthetic telemetry
- Store metrics samples and event history
- Seed the app with demo services and incidents

### Phase 2: Operator workflow

- Add a service dashboard with health indicators
- Add searchable logs and error filters
- Add alert creation and acknowledgment
- Add incident lifecycle states: open, investigating, mitigated, resolved

### Phase 3: Reliability features

- Add SLO targets and error budget calculations
- Add deployment markers and annotations
- Add runbooks attached to services and alerts
- Add tests for alert state transitions and incident handling

### Phase 4: Storytelling and polish

- Add a timeline view for incidents
- Add a compact root-cause summary panel
- Add demo screenshots and architecture notes
- Add a small postmortem template for completed incidents

## Stretch goals

- Trace visualization
- Automated anomaly detection
- Slack or email alert delivery
- Public status page

## What success looks like

- The app makes production problems easier to understand
- The UX feels like a real internal ops tool
- The project demonstrates reliability thinking, not just dashboard styling
- I can talk about tradeoffs in observability, alerting, and incident response

## Notes for v1

Start with one service, one dashboard, and one alert path. If that flow feels solid, the rest of the observability surface becomes much easier to trust.
