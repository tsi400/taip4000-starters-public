# TAIP-4000 Lab Starter Assets

Public mirror of starter code for the **TAIP-4000 — Programming with AI** course (Technology Services, Inc.).

Students enrolled in the course will see each starter zip linked from the corresponding lab on [Learning In Stride](https://lms.plotka.me). This repo exists so those links resolve to a publicly-fetchable file without requiring authentication.

## Per-lab starters

| Zip | What's inside | Lab |
|---|---|---|
| `lab-03-starter.zip` | `semver.spec.ts` — test suite for the BMAD Build Phase semver-validator exercise | Wk 3 — Tools + Prompt Library |
| `lab-05-starter.zip` | `mockup-fallback.md` — offline-Figma fallback spec | Wk 5 — Design-to-Code |
| `lab-06-starter.zip` | `api-skeleton/` — Hono + Zod skeleton with full Idempotency-Key handling | Wk 6 — API Design & Implementation |
| `lab-07-starter.zip` | `pnpm-workspace-skeleton/` — shared `@taip4000/api-schemas` package + apps/web with three-states + AbortController patterns | Wk 7 — Full-Stack Integration |
| `lab-08-starter.zip` | `templates/security-audit.md` + `templates/exploit-template.md` — OWASP audit + exploit PoC templates | Wk 8 — Application Security |
| `lab-09-starter.zip` | `verdaccio-sandbox/` — Docker config + simulation walkthroughs (typosquat + dependency-confusion) | Wk 9 — Supply Chain & Threat Modeling |
| `lab-10-starter.zip` | `stryker.conf.json` + `sample-tests/discount.{ts,spec.ts}` with intentional surviving mutants | Wk 10 — Testing Strategy |
| `lab-11-starter.zip` | `terraform/`, `playwright.config.ts`, `e2e/auth.spec.ts`, `.github/workflows/deploy.yml` — production-readiness starter | Wk 11 — Production Readiness |

## How to use

1. From your lab's StrideLMS page, click the starter-zip attachment.
2. Unzip into a fresh `taip4000-lab-NN-<student-id>` repo.
3. Follow that lab's `lab.md` for what to build on top of the starter.

## License

Course materials owned jointly by Richard Plotka and Technology Services, Inc. Cohort participants receive a limited license for the duration of their cohort + 90 days. See the syllabus for terms.

## Source

These zips are built from `manifest/week-NN/lab-assets/` in the (private) course-authoring repo `tsi400/taip4000`.
