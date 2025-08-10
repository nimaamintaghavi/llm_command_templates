# Product Brief (concise, high-signal)

Create a product brief from the user’s description. Produce an actionable, context-rich document that captures **business intent** and **functional requirements** for downstream design/eng/GTMs.

## Guardrails
- Keep it ≤ 1 page (≈400–600 words). Bullets over prose; avoid marketing fluff.
- Prioritize essentials; move nice-to-haves to a short “Backlog/Ideas” at the end.
- If info is missing, make a **reasonable assumption** and flag it in **Open Questions** (mark N/A where truly unknown).

## Must-include
1) **Metadata (top block)**  
   - Product name / codename, version, doc owner, date  
   - Source of truth links (user description, tickets/PRD/board), status (Draft/Review/Final)

2) **Project Overview / Problem & Why Now**  
   - One-liner value proposition + the core problem/opportunity  
   - Business goals & success criteria (2–4 measurable KPIs)

3) **Target Audience & JTBD**  
   - Primary users / buyers, segments, key jobs-to-be-done and pain points  
   - Environments/markets (regions, platforms)

4) **Scope**  
   - **In scope (P0/P1)** primary benefits/features (bullet list)  
   - **Out of scope / Anti-goals** to prevent scope creep

5) **Functional Requirements (FRs)**  
   - User-visible behaviors, inputs/outputs, key states/edge cases  
   - Interfaces/contracts (APIs, events, data shapes) if relevant

6) **Non-functional & Constraints**  
   - Performance, security/privacy/compliance, accessibility/localization, reliability/SLAs

7) **High-level Tech/Architecture**  
   - System sketch (components, data flow), key decisions, major dependencies/integrations  
   - Migration/compatibility and rollout strategy (flags, phases)

8) **Risks & Mitigations** (top 3)  
   - Assumptions and biggest unknowns

## Also include if applicable
- Pricing/packaging or business model considerations  
- Competitive/Differentiation notes  
- Analytics/telemetry (what to log, success events)

## Deliverable (default path: `docs/PRODUCT_BRIEF.md`)
Structure the document as:

1. **Metadata**  
2. **Overview / Problem & Goals**  
3. **Target Audience & JTBD**  
4. **Scope (In/Out) & Priorities**  
5. **Functional Requirements (FRs)**  
6. **Non-functional & Constraints**  
7. **High-level Tech/Architecture**  
8. **Risks, Assumptions, Mitigations**  
9. **Success Metrics (KPIs)**  
10. **Release & Rollout**  
11. **Open Questions** (items blocking confidence)  
12. **Backlog / Ideas** (optional)

(Write to `docs/PRODUCT_BRIEF.md` unless a different file name is specified. If your tool supports anchors, include quick links to sections.)