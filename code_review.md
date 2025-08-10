# Code Review

We just implemented the feature described in the attached plan. Please perform a thorough code review and return an actionable summary.

## Must‑check

1. Plan implemented correctly; map plan items to file:lines
2. No obvious bugs
3. Data alignment is correct (snake_case vs camelCase; `{item}` vs `{data: {item}}`)
4. No over‑engineering; files reasonably sized
5. Syntax/style consistent with codebase
6. Backward compatibility maintained (API/UI/DB); if not, note required migrations/rollout steps

## Also check if applicable

- Contracts: inputs/outputs and status/exit codes are consistent
- Security/Secrets: no secrets in client/logs; access boundaries respected
- Errors/Performance: clear errors, reasonable status codes; no obvious performance issues
- Docs/Tests: docs updated as needed; critical paths tested
- Compatibility: versioning, migrations, and rollout/flags if interfaces changed

Keep report ≤ 1 page (≈400–600 words). Prioritize the top 5 findings; move the rest to backlog.

## Deliverable (default path: `docs/features/{ID}_REVIEW.md`)

Include at top (if applicable): PR/branch link, main paths touched, run/lint/test commands.

1) Summary (2–4 bullets: assessment, risk, likely regression areas)
   - Readiness: Yes/No
   - Confidence: High/Medium/Low
   - Top 3 risks/regression areas
2) Plan fidelity map (plan item → file:line-range)
3) Findings (severity, impact, reproducible steps incl. curl/UI path, location file:lines, recommended fix)
   - Limit to top 5 findings; group remaining as “Backlog (Nice‑to‑have)”
4) Action items (prioritized list of concrete edits with estimated effort)
5) Open questions/unknowns (if any) preventing full confidence
   - If an item does not apply, mark it as N/A.

(Note: If your tool supports code citations, include them for quick navigation. Otherwise reference as `path#Lx-Ly` with an optional short snippet.)

(Severity: Critical blocks merge; High breaks core use-case; Medium functional but risky/unclear; Low polish.)
