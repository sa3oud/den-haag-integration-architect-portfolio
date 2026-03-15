# Interview Talking Points — Integration Architect Den Haag

---

## Opening — when Miranda asks "tell me about yourself"

> "I'm an Integration Architect with a background in system and domain architecture. I work at the intersection of architecture and delivery — I don't write the code, I define the patterns and principles that the development teams follow. To prepare for this conversation I built a live integration portfolio specifically for this role — may I share my screen?"

---

## Project 1 — Steering Dashboard

**When to show it:** Early in the interview, when discussing reporting or stakeholder management.

> "I've built a sample steering dashboard connected to a live orchestration layer. The data refreshes every five seconds. What you're seeing here — uptime, latency, vendor progress, stakeholder alignment — is exactly what I'd put in front of the IT Lead and Lead Architect each sprint. The architecture principle behind it is that the dashboard is a pure consumer. It speaks JSON. Whether that JSON comes from a Mendix REST Publisher endpoint, an OutSystems API, or this n8n mock — the dashboard doesn't change. That separation is the integration pattern."

**If they ask: is this real data?**
> "The orchestration layer is real and live — n8n is running and generating data on a schedule, exactly as it would in production. In the real programme, I'd replace this webhook with the Mendix REST Publisher module or the OutSystems REST API exposure. The pattern is identical."

**If they ask about the spike banner:**
> "That's a 17% probability anomaly injected by the orchestration layer to simulate real integration incidents. When it fires, the latency card turns red, the relevant architecture nodes turn red on the ArchiMate diagram, and the note at the bottom tells you which vendor is affected. That's what I'd want the IT Lead to see before it becomes an escalation."

---

## Project 2 — ArchiMate NORA Architecture

**When to show it:** When discussing TOGAF, ArchiMate, or NORA experience.

> "This is a Current State vs Future State architecture for the parking permit service across all five NORA layers — Strategy, Business, Information, Application, and Infrastructure. Let me click through the tabs. The delta view shows exactly what changes: four new components, one removed. The key principle is that the API Gateway decouples the Mendix frontend from the backend services. Swapping Mendix for another low-code platform — or replacing the legacy database — requires zero changes to the integration layer."

**If they ask about the live nodes:**
> "The Application layer nodes are connected to the same n8n data feed as the dashboard. When Supplier C's DigiD integration is delayed, that node turns red here too. The architecture and the operations view are synchronized — that's the single source of truth principle."

**If they ask about NORA specifically:**
> "NORA defines five architecture layers for Dutch government IT. I've mapped the parking permit service across all five — from the Digital Services Act mandate at strategy level down to PKI-overheid certificates at infrastructure level. The Integration Architect operates primarily at the Application and Information layers, ensuring the contracts between components are well-defined and compliant."

---

## Project 3 — Low-Code Pattern Guide

**When to show it:** When they probe your Mendix/OutSystems experience.

> "I want to be transparent — I haven't built in Mendix or OutSystems directly. But as an Integration Architect, that's not the role. My job is to define how Mendix connects to everything else. I've built a pattern guide that maps the three core integration patterns — REST, Pub/Sub, and Data Virtualization — to specific Mendix and OutSystems implementation modules. REST via the Mendix REST Publisher. Pub/Sub via the Azure Service Bus connector. Data Virtualization via OData exposure. The development teams implement; I define the contract."

**If they push on Mendix experience:**
> "What I understand deeply is the integration layer that Mendix sits on top of. The Mendix REST Publisher generates OpenAPI-compliant endpoints — I define the spec, the Mendix team implements it. The integration pattern is the same whether the backend is Mendix, OutSystems, or a Node.js service."

---

## On the ESB decommission (Platform Team milestone)

> "The ESB decommission is the highest-risk item in the programme. ESBs create point-to-point coupling — when you remove one integration, others break. My approach is to replace it with a Pub/Sub pattern using Azure Service Bus. Each system publishes events to a topic; subscribers register independently. You can decommission the ESB incrementally — one integration at a time — without touching the others."

---

## On stakeholder management (the "human side")

> "The alignment panel in the dashboard isn't just a nice visual. It's a governance tool. Supplier C is misaligned — there's an open escalation. That needs to be in front of the stuurgroep, not buried in a status email. My job is to make sure the IT Lead has the information to make decisions before they become crises. That's what 'sturing op basis van rapportages' means in practice."

---

## Closing — if they ask why you want this role

> "Government integration is where architecture decisions have the most impact. A poorly designed integration between DigiD and a Mendix portal doesn't just cause a technical incident — it delays a citizen getting a permit. I want to work at that level of consequence. And I want to bring the kind of structured, pattern-based thinking to this programme that makes the difference between a stuurgroep that's always firefighting and one that's actually steering."
