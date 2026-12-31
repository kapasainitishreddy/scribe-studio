# Scribe Studio

**A screenplay-to-previsualization production desk with change intelligence.** Scribe connects a screenplay to its story bible, storyboards, 3D blocking, cast materials, continuity findings and production artifacts. Its distinctive idea is that a script change has a visible, reviewable downstream impact rather than forcing every department to manually reconcile every document.

## Product dossier — 30 December 2026

### Source identity and version status

- This is the nonempty [scribe-studio](https://github.com/kapasainitishreddy/scribe-studio) project, not the separate empty scribe repository. Original public source and license are retained.
- Most recent reviewed working source [7ad1607](https://github.com/kapasainitishreddy/scribe-studio/commit/7ad1607a415399bd40ffb80ba595650f4cc01cb4), 11 September 2026 at 12:52 UTC (08:52 Eastern), branch automation/scribe-provider-budget-20260911. This branch contains ten later commits beyond main by visible ancestry.
- Main: [980416f](https://github.com/kapasainitishreddy/scribe-studio/commit/980416faa94762e70e457aceab75c01220bea946), September 9 at 18:14 UTC. [PR #1](https://github.com/kapasainitishreddy/scribe-studio/pull/1) remains open for bounded paid-agent requests and restored verification. No merging or production change.
- gh-pages [7bfe7c8](https://github.com/kapasainitishreddy/scribe-studio/commit/7bfe7c8223b4bb78bfbe66a802f329fc50f85611) was built from 211ca89, the September 9 submission lock. [Published demo](https://kapasainitishreddy.github.io/scribe-studio/) is an older public build, not the budget-hardening branch. 
- Later branch: adds request-size/schema ceilings, isolated contract tests and repaired dependency/test setup. The source tree has no Claude branch. No December application commit observed in GitHub. This is a documentation-only branch pinned to the latest reviewed working source. Application code, main, open PR, production Pages and Cloud Run configuration are unchanged.

## What exists today

| Workspace | Source-visible functionality | Verification boundary |
|---|---|---|
| Write | Fountain parsing/formatting and 54-line page estimates, title/page structure, scene/cast/location navigation, contextual shortcuts, revisions, line diff, story bible, proposed/approved/locked facts, contextual writing suggestions and approve/reject | Format and import fidelity need large real-script/editorial QA; never silently rewrite author-approved text |
| Visualize | Scene graph, corkboard, 1–6-panel comic/storyboard schematics, scene extraction, camera/lens suggestions, dependency graph and visual change indicators | Procedural schematic render rather than live-action footage or automatic cinematic film generation |
| 3D Stage | React Three Fiber workspace, asset selection/import, object translate/rotate/scale, duplication/deletion and undo/redo, lights, cameras, lens/FOV settings, shot saving, screenshot capture and storyboard linkage; auto-block suggestions | Interactive previs is not physical simulation or production-grade rendering; model licenses and GPU/browser/phone compatibility still need review |
| Perform | Actor packets, preceding cues, knowledge boundaries, rehearsal sides/PDF, table-read speech synthesis and role context | Browser voices/availability differ; not a real hired cast, cloned voice or independently verified performance coaching |
| Produce | Breakdown into 16 categories, producer logistics summaries, director/cinematography and script supervisor boards, coverage and continuity cues, research/evidence review, selective downstream invalidation | Estimates/heuristics and suggestions require department review; not verified shoot budgets or safety advice |
| Change Intelligence | AST line change, dependency graph, before/after provenance, protection of unaffected objects, affected artifact list and human approval/rejection; records change passport and stale state | Tests are fixture-scoped, not proof of zero errors on arbitrary films |
| Research and AI | Google GenAI/ADK and Parallel Search integrations, deterministic offline fallback; distinction between live evidence and unresolved/not-checked claims, abstention on unneeded search, contextual proposals | Live provider keys, service status, source verification and per-user costs not revalidated; no paid calls performed |
| Editing and export | Fountain/FDX/PDF/sides/subtitle and project package ZIP paths; storyboard-to-editorial timeline and animatic video export paths; GLB export | OTIO/EDL/FCPXML listed as schema/roadmap, not production exports. Codec, actual NLE and FDX interchange acceptance remains |
| Data and shell | Browser Dexie/IndexedDB plus local UI state, project JSON backups, offline heuristic, Tauri scaffolding, responsive UI | Browser storage can be cleared, not guaranteed backup; no proof of multi-user cloud collaboration, native iOS or signed desktop release |

The sample original project is **The Obsidian Protocol**, four scripted scenes. The editor, roles, project graph, assets and export code are separate modules, not merely a slide deck. Source references: [implementation status](docs/IMPLEMENTATION_STATUS.md), [architecture](docs/ARCHITECTURE.md), [data model](docs/DATA_MODEL.md), [editorial interchange](docs/EDITORIAL_INTERCHANGE.md), [truth matrix](docs/SUBMISSION_TRUTH_MATRIX.md), [3D walkthrough](docs/3D_STUDIO_WALKTHROUGH.md). These historical documents sometimes describe earlier versions as production-ready or fully certified; the current dossier deliberately separates source implementation and bounded checks from independent acceptance.

### Provider cost, boundaries and privacy

The current frontend provider source uses Google GenAI for configured Google providers; without a key it uses the deterministic heuristic, not a live Gemini response. The optional Express server imports ADK, Gemini and Parallel Search. The latest branch restricts JSON to 1 MB, validates bounded source context, scene/artifact arrays and research inputs, and includes contract-test regression coverage. These controls bound individual request inputs; they are not a monthly spending cap or proof of authorized execution. No verified authentication/tenant billing quota is established at the exposed paid-agent routes. CORS alone is not access control. Before exposing production services, implement authenticated authorization, per-user rate/budget controls, concurrency and timeout limits, provider-side budget alarms and explicit consent to send script content. Keep no-key local flow usable, never embed provider secrets in public assets and never assume offline output is verified research.

### Genuine visual proof

The repository already contains original actual desktop browser captures of the September submission workflows. These are not a newly generated mock or physical phone screenshots.

| Write | Visualize |
|---|---|
| ![Screenwriting workspace](artifacts/screenshots/02-hero-write.png) | ![Visualize](artifacts/screenshots/03-hero-visualize.png) |
| **3D Stage** | **Captured storyboard** |
| ![3D workspace](artifacts/screenshots/04-hero-3d-studio.png) | ![Storyboard panel](artifacts/screenshots/13-storyboard.png) |
| **Perform** | **Produce** |
| ![Perform](artifacts/screenshots/perform.png) | ![Production workspace](artifacts/screenshots/19-produce.png) |

More actual source captures: [asset browser](artifacts/screenshots/asset-browser.png), [inspector](artifacts/screenshots/inspector-panel.png), [transform](artifacts/screenshots/08-transform-rotate.png), [saved shot](artifacts/screenshots/13-save-shot.png). The historical walkthrough test records desktop output, but its live-research section requires a valid Parallel API key and skips when missing in CI. No claim of a live provider video from that skipped path.

Fresh capture from the **already-published September 9 source 211ca89**, reproduced locally from gh-pages commit 7bfe7c8 on 30 December. No outside requests allowed; fonts request blocked, no live AI/Parallel calls. A 30.5-second interaction was screen-captured into 654 genuine browser frames and rendered as a **52.4-second, 800×500 silent captioned MP4** (timeline expanded in video rendering). It demonstrates actual navigation from a scene selection in Write to Visualize, Perform, Produce and back to Write; zero uncaught browser errors in that selected path. This is not a recording of the newer budget branch and not a live provider demo.

[Play/download actual workflow MP4](artifacts/dossier-20261230/workflow.mp4) · SHA-256 219397a13636f8819c198c5bd74dd7b5ad584087c93dbd2ea1fc467c8cbdf3bf

| Current reproduction of older Pages build — desktop | 390×844 mobile-browser viewport, actual failure evidence |
|---|---|
| ![Write desktop](artifacts/dossier-20261230/write-desktop.png) | ![Phone viewport clipping](artifacts/dossier-20261230/write-390x844.png) |

[Fresh actual Visualize capture](artifacts/dossier-20261230/visualize-desktop.png). The 390×844 editor opens but horizontally clips panels and important content. It is **not usable phone acceptance**, not an iPhone emulator or native test; mobile workspace needs substantive adaptive layout work. The separate headless attempt to enter 3D Stage did not complete/render successfully; historical 3D screenshots are retained, but no current renderer success is claimed. The capture only shows public bundled sample, no private user script. No deployment or provider spending.

## Run locally and verify

Stack: React 19, TypeScript 5.7, Vite 6, Tailwind 4, Three.js with React Three Fiber/Drei, Dexie, Zustand, Zod, React Flow, JSZip, Mediabunny, Tauri scaffolding; optional Google ADK/GenAI/Parallel Express server. Node 22, repository lockfile.

- Clone this public repository and check out the reviewed source branch/commit.
- npm ci; npm run dev (local Vite server).
- npm run typecheck; npm test (isolated node contract test + Vitest excluding live and E2E paths); npm run eval; npm run build.
- npm run test:request-budget runs the request contract test; npm run test:e2e requires an installed Playwright browser. Do not assume the live demo test ran without its explicit credentials or make external calls solely to prove a UI.
- Local demo using the bundled original sample and deterministic no-key features is available without creating a cloud account. Backend configuration and deployment are optional and separate; do not put paid provider keys into public browser files. See [deployment architecture](docs/DEPLOYMENT.md).

The latest visible CI result at 7ad1607 is [success](https://github.com/kapasainitishreddy/scribe-studio/actions/runs/34601168279), September 11. It runs frontend install/typecheck/unit/evaluation/build, backend build, browser tests with conditional skip, and artifact upload. Prior main 980416f workflow runs failed. Earlier [clean-clone report](docs/CLEAN_CLONE_VERIFICATION.md) for 707ae88 records 40 tests passing and a 52-scenario evaluation, not current exhaustive accuracy. Different historical test counts are nonadditive. No new full CI/build, live provider API, native app or actual independent professional acceptance at this documentation checkpoint.

## Competitors and realistic differentiation

Public official product prices and selected direct reviews checked 30 December 2026. These are not independent feature tests and prices can change.

| Product and price | Strength | Actual reviewer feedback and opportunity |
|---|---|---|
| [Final Draft 13](https://www.finaldraft.com/products/final-draft-13), $16.99/mo or $99.99/year; [pricing](https://www.finaldraft.com/pricing/) lists other license options | Industry screenplay formatting, production revisions, beat board, broad professional adoption | [G2 public reviews](https://www.g2.com/products/final-draft/reviews) praise formatting and cross-tool compatibility while noting price and learning curve; [G2 review article](https://learn.g2.com/free-scriptwriting-software) cites friction in preserving formatting when exporting into Word. Scribe should prove FDX/PDF roundtrips and plain, easy navigation rather than claim industry parity |
| [WriterDuet](https://www.writerduet.com/pricing), 3-project free plan, Plus $9.99/mo, Pro $11.99, Premium $13.99 | Real-time collaboration, remote backups, flexible exports, mature revisions and mobile access | [iOS reviews](https://apps.apple.com/us/app/writerduet/id1237820649) Sept 26 2024 reviewer praised templates/formatting but reported unreliable external paste; another March review reported device sync problems and loss of work; developer responded with troubleshooting. Local-first recovery, clear export and reliable import are important, but Scribe does not yet match cross-device collaboration |
| [StudioBinder](https://support.studiobinder.com/en/articles/1964209-what-s-included-with-the-free-plan), limited free plan; [Professional](https://support.studiobinder.com/en/articles/10951295-what-s-included-with-the-professional-plan) $99/mo with four seats, additional $25/user | Strong connected production tools, crew coordination, call sheets, scheduling and storyboards | [G2 reviews](https://www.g2.com/products/studiobinder/reviews) praise organized efficient production while some users say full feature pricing rises for smaller projects and ask for more graduated tiers. Scribe could focus on affordable script-to-previs change control, not attempt to replace established scheduling and collaboration tools immediately |

These limited review samples do not establish widespread faults. Scribe’s strongest differentiator is not “AI writes screenplays,” but a change-aware local-first production graph and human control over which downstream materials need revision. Prove time saved and stable data across multiple scenes and revisions, including rejected edits; retain familiar export standards. Competitor strengths remain genuine.

## Monetization — proposed, not active

Keep core writing, local project backups, screenplay format/interchange and deterministic inspection usable without paid APIs. A later optional $9.99/month creator tier could add advanced timeline, larger production packages and richer change-comparison UX; charge for provider-backed usage only with consent, hard budget and real cost evidence. No live payment, actual subscriber count or revenue has been verified. A public-source local application and current demo are not subscription proof. Consider a studio plan only after genuine multi-user identity, roles and sync are implemented.

| Hypothetical scenario | Monthly active creators | Paying conversion | Gross MRR at $9.99 |
|---|---:|---:|---:|
| Low | 500 | 2% (10) | $99.90 |
| Base | 5,000 | 4% (200) | $1,998 |
| High | 25,000 | 6% (1,500) | $14,985 |

Not a forecast or profit; platform/payment fees, tax, refunds, churn, provider, support and storage costs are excluded. Zero revenue remains plausible. No paid tiers, deployment or provider calls were enabled by this dossier.

## Release gates and next priorities

1. Preserve the passed working-branch CI, independently reproduce the latest source and address open PR via separate owner-authorized merge/release; no blanket security or hackathon eligibility claims based on old docs. Confirm no live-purchase/provider expenses during development.
2. Secure paid endpoints, consent/retention and data-deletion settings; prove real/failed/empty research responses and privacy across authorized users with synthetic fixtures. Don't treat an API status flag as proof of factual accuracy.
3. Test 390×844/desktop/tablet layouts, keyboard and screen-reader accessibility, offline persistence/backup recovery, GPU/glTF and native Tauri signing as applicable. Large professional screenplays/production datasets need benchmarks and true timeline/interchange checks.
4. Validate author approval, scene-lock invariants, selective invalidation and export into actual professional tools with filmmaker review. Test failure/recovery and preserve canon plus role knowledge isolation.
5. Future user journey: deeper director/DP/writer/production crew assistance, professional editorial workflow, international localization, accessible mobile and researcher-oriented writing could be evaluated as separate coherent features; do not claim a complete multi-role human film crew, academic research-paper app, full NLE replacement or actual film render.
6. Confirm [third-party assets](docs/THIRD_PARTY_ASSETS.md), [open-source licenses](docs/OPEN_SOURCE.md), source provenance and rights for any user-provided screenplay, voices, images or models before distribution. No external submission or approval implied.


## Security, testing, compliance and cryptographic readiness — Dec 31, 2026

**Status: engineering release gate, not a certification or claim of quantum-safe production.** No new functional change is asserted by this documentation pass.

- Reviewed source pin: [7ad1607a4153](https://github.com/kapasainitishreddy/scribe-studio/commit/7ad1607a415399bd40ffb80ba595650f4cc01cb4); earlier release gate: Scribe Studio active source confirmed, separate empty scribe and screenwriting BlackScythe Scribe; confirm intended product before editing.. Existing test/visual claims are historical unless explicitly labeled fresh.
- No new complete test run or security audit was verified by this documentation pass.

- **Data and trust scope:** Private screenplay/cast materials, imports/exports and media licensing.
- **Required security and regression evidence:** Test role access, malicious file handling, private script provenance, export integrity and authorization; deployment gaps remain. Additionally check dependency vulnerabilities, secrets/configuration, malformed inputs, authorization/permissions where applicable, safe error handling, retention and recovery; record exact commit, actual tests, failed/skipped checks and device/production limitations. [OWASP ASVS 5.0](https://owasp.org/projects/ASVS/) and [MASVS](https://mas.owasp.org/MASVS/) provide relevant verification checklists, not automatic compliance.
- **Post-quantum readiness:** Sensitive long-term creative IP warrants auth/TLS/key inventory; no new crypto absent reviewed use. [NIST's Dec 30 accelerated transition](https://csrc.nist.gov/News/2026/accelerating-cryptographic-algorithm-transition) prioritizes quantum-vulnerable public-key uses. Inventory managed TLS, signatures, public-key exchange and long-lived sensitive data first; choose supported standardized ML-KEM (FIPS 203) or ML-DSA/SLH-DSA (FIPS 204/205) only where appropriate. Do not replace sound symmetric encryption arbitrarily, roll custom crypto, break backup compatibility, or claim quantum resistance until interoperability, key lifecycle, rollback, tamper and recovery tests are independently verified. No cryptographic migration performed by this README change.
- **Release/compliance:** verify privacy disclosures, consent and scope, retention/export/deletion, age and specialist limitations where applicable, accessibility, third-party licenses, actual seller/tax/payment authorization and platform testing. [Apple review](https://developer.apple.com/app-store/review/guidelines/) and [Google Play user data](https://support.google.com/googleplay/android-developer/answer/10144311) apply when distributing there; account deletion if accounts are created. Verify exact production configuration and any relevant jurisdictional obligations before release; no blanket legal, HIPAA, store or security certification. No new deployment, paid service, or account setting changed.
