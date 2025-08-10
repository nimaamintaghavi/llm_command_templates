# Technical Implementation Plan (no code, strictly engineering)

From the user's feature description, produce a concise, accurate technical plan that maps the request to concrete repository changes. The plan must enable an engineer to implement without guessing.

## Guardrails
- Keep it ≤ 1–2 pages (≈500–900 words). Prefer bullets over prose.
- **Strictly technical**: no PM sections (no success criteria, roadmap/timeline, migration plan, business KPIs).
- **No code**: do not include code blocks, SQL, shell, JSON payloads, or snippets. Describe shapes/algorithms in words or pseudo-notation (e.g., “object with fields: id, status, updated_at”).
- Quote **verbatim** phrases from the user where precision matters (put quotes around them).

## Research workflow (summarize findings in the plan)
1) Parse the user description → extract key entities, actions, states, and triggers (use their exact terms).  
2) Repo scan → identify modules, files, and functions likely to change (controllers/handlers, services, jobs, components, routes, models/types, config).  
3) Confirm data sources and contracts → models/types, external APIs, events/queues, feature flags, permissions.  
4) Note risks/edges → concurrency, idempotency, pagination, partial failure, retries, caching.

## Must-include sections (in this order)
1) **Metadata (top block)**  
   - Feature ID, title (use user’s wording), doc owner, date, repo(s) and baseline commit/branch  
   - Source links (ticket/spec/PR) and the user’s description

2) **Context (2–3 sentences)**  
   - What we’re building and why, using selective **verbatim** user quotes for accuracy.

3) **Scope**  
   - **In scope (P0/P1)**: bullet the behaviors we will implement.  
   - **Out of scope / Anti-goals**: name likely misconceptions to prevent scope creep.

4) **Repo Impact Map (evidence-based)**  
   - Table of **file → function(s)/region(s) → reason for change**.  
   - If known, include reference style `path#Lx–Ly` (no code).

5) **Functional Behavior & Algorithms (step-by-step)**  
   - Describe request/response flow, state transitions, error handling, retries/timeouts, background work.  
   - Include preconditions/postconditions and edge cases (empty/invalid input, rate limits, race conditions).

6) **Data Layer Plan**  
   - Describe schema/type deltas in prose (new fields, constraints, indexes).  
   - Storage/reading patterns (write path, read path, caching), permissions.

7) **Interfaces & Contracts**  
   - What interfaces change or are introduced (handlers, services, jobs, events).  
   - Describe inputs/outputs and validation rules in words; reference existing interfaces by file/function.

8) **Phasing (only if truly large)**  
   - **Phase 1 – Data layer**: define/prepare types and storage changes (descriptive only).  
   - **Phase 2A – API/Service**, **2B – UI**, **2C – Background/Jobs** (parallelizable).  
   - List dependencies between phases; no timelines.

9) **Test & Verification Considerations (technical)**  
   - Key unit/integration/e2e cases; fixtures needed; observability/telemetry events for verification.

10) **Open Questions (max 5)**  
    - Only include if blockers remain. Ask targeted questions. After answers, **update** the plan.

## Clarifications policy
- If requirements remain unclear **after repo research**, you may ask up to **5** clarifying questions **before** writing the plan. Incorporate answers verbatim where relevant.

## Style & precision
- Be concise and unambiguous. Prefer exact nouns from the user’s description.  
- Use consistent terminology; add a 1–2 line glossary if the user’s terms differ from codebase naming.

## Deliverable (default path: `docs/features/{ID}_PLAN.md`)
- Determine **{ID}** as the next available 4-digit number starting at `0001`.  
  - Scan existing files matching `docs/features/*_PLAN.md`; take `max(ID)+1`; zero-pad to 4 digits.  
- File header should include: `Feature ID`, `Title`, `Owner`, `Date`, `Repo`, `Baseline`.

(Do not include any product/PM content, timelines, or migration plans. Do not include code.)
