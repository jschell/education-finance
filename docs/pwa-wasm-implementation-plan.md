# PWA and WebAssembly implementation plan

Date: 2026-12-16 (America/Los_Angeles).
Status: proposed implementation sequence; this PR delivers documentation only.
Reviewed base: `0322e92ae96c7a41aa6e219df584cf3a5955ef7a`.
Production baseline: app 0.15.0, model college-funding-12.0.0, schema 5.

## Objective and scope

Make the browser-local college funding planner installable and reliably usable offline. Measure current calculation costs, improve JavaScript where justified, and evaluate an optional WebAssembly numerical backend against that improved baseline.

PWA delivery is independently valuable and must not depend on adopting Wasm. Wasm adoption is conditional on correctness, meaningful end-to-end gains and acceptable mobile startup/memory costs. This plan supplies no measured speedup, device acceptance or implementation completion claim.

Preserve the static GitHub Pages application, relative /education-finance/ URLs, vanilla JavaScript interface, browser-local ownership of plans, and one Calculate action. A checked-in compiled Wasm asset may add a maintainer compilation step; opening or hosting the app must not require a build, server runtime or package installation.

The existing [active work](active-work-plan.md), [decision record](decisions.md), [current model](model.md) and retained research results remain authoritative. This is a separate product/performance workstream. Do not resume failed candidate fitting or change calibration rules as a side effect.

## Current implementation and candidate boundaries

| Component | Current responsibility | Proposed treatment |
| --- | --- | --- |
| [app.js](../site/js/app.js) | Input, session seed, worker lifecycle, UI and exports | Retain JavaScript |
| [worker.js](../site/js/worker.js) | Load/verify historical and calibration evidence; orchestrate assessment | Retain orchestration and verification; dispatch numerical backend |
| [engine.js](../site/js/engine.js) | Compile schedules, monthly ledger, contribution recurrence and repricing | Candidate pure numerical kernels |
| [history.js](../site/js/history.js) | Path evaluation, aggregation, contribution fitting and independent verification | Profile and batch expensive operations |
| [calibration.js](../site/js/calibration.js) | Conditioned economic path construction and assumption cases | Keep source of truth in JS initially; port only after profiling |
| [household.js](../site/js/household.js) | Shared economic paths, earmarked funds, caps and joint targets | Candidate later batch evaluation |
| [savings-target.js](../site/js/savings-target.js) | Target reserves and verification criteria | Preserve mathematical rules and sample independence |
| [decision-scenarios.js](../site/js/decision-scenarios.js) / [deposit-policy.js](../site/js/deposit-policy.js) | Matched-path decision diagnostics | Later integration; preserve their limited meaning |
| site/index.html and site assets | Browser application without current manifest/service-worker setup | Add installation, caching and update lifecycle |

Contribution fitting currently uses 20,000–50,000 paths and a separate 5,000-path verification sample. Assessments already run in a dedicated worker. Main-thread isolation therefore exists; Wasm is being evaluated primarily to shorten calculations, not to claim that existing work is on the UI thread.

Object allocation, path construction, repeated assessments, evidence fetch/parse/hash time and final rendering must be measured separately. Do not assume the monthly ledger is the dominant cost.

## Non-negotiable contracts

- No real family plans in committed fixtures, logs, screenshots, benchmark output or issues.
- Preserve student ownership, no double counting, correlated household economics, dated deposits/bills and cap conservation.
- Preserve PRNG integer wrapping, seed derivation, random consumption and fit/verification separation. Chunking must not resample a world.
- Preserve cent rounding, arithmetic order where decision-sensitive, Infinity/infeasibility and null/unavailable distinctions.
- More paths or faster computation do not establish economic calibration. Existing forecast limitations and rejected candidates remain visible.
- No new cloud service, telemetry, scraping, tax/aid formulas or automatic transfers.
- A crash, offline update or failed backend must not discard edits, silently alter assumptions or display stale results as current.
- Keep model and schema unchanged when semantics are unchanged. Any result-changing proposal requires separate methodology/version review and meaningful financial tests.

## Phase P0 — Freeze workloads and measure the existing app

Deliver a benchmark harness and synthetic fixtures before optimizing or compiling a new implementation. Proposed files: tools or scripts for the runner, tests/fixtures for synthetic plans, and a dedicated performance-results document. Follow existing repository conventions rather than introducing an application framework.

Freeze these workload classes:

1. One student, near enrollment, cash allocation.
2. One student with a long accumulation horizon and changing allocations.
3. Two and four students with staggered enrollment, shared economic paths, earmarked resources and binding household caps.
4. Full scenario comparison across multiple school paths.
5. Required-contribution fitting and independent verification, including infeasible and near-boundary cases.
6. Decision alternatives and proportional versus dated-bill priority diagnostics.

Use 10,000 and 20,000 main trials where supported; retain 20,000–50,000 fit and 5,000 verification behavior. Record exact fixture, seed, model, bundle/data identities, browser, device, source SHA and backend.

Measure cold first assessment, warm assessment p50/p95, phase times, download bytes, worker startup, data parsing/hashing, Wasm initialization when applicable, peak memory where available, progress/cancellation and failures. Report unsupported memory metrics as unavailable. Keep successful-only and all-attempt timing summaries separate.

Use CI for reproducibility and correctness, not phone performance claims. Freeze a repeat protocol before comparison: at least 30 warm samples per primary workload and 10 cold launches per device/backend, identical workload ordering policy, and documented browser/cache/thermal conditions. Include physical iPhone SE, iPad and desktop measurements; automated mobile WebKit supplements real devices.

Exit: committed baseline protocol/results, complete run/failure accounting and a ranked hotspot profile. If no material calculation delay is present, document that and prioritize PWA delivery.

## Phase P1 — Installable and offline application

P1 may proceed independently after the asset inventory. Proposed additions: site/manifest.webmanifest, local icons, site/sw.js, release asset inventory, registration/update UI and browser tests. Extend existing deployment checks; maintain relative project paths, correct manifest start_url/scope and service-worker scope.

### Release assets and offline readiness

Inventory all transitive modules, styles, icons and data loaded by the worker, including history.json, ACTIVE_CALIBRATION_FILE and all required evidence reports. Determine actual release size before choosing eager caching. No runtime CDN dependencies.

Create a release identity with an exact asset list and content hashes. Cache a coherent complete release in a fresh versioned cache. A failed asset fetch, non-success response or identity mismatch fails preparation; never mark an incomplete cache offline-ready. Test Wasm MIME handling when that asset is introduced.

Expose a simple state such as Preparing offline use / Ready offline / Download incomplete, retry. Readiness follows successful asset and integrity checks, not merely service-worker registration. If the required release is too large, define and test an explicit download step before activation rather than silently omitting worker evidence.

Offline tests must cover a new worker loading all dependencies and completing an assessment after browser/network restart, not just showing cached HTML. Preserve existing evidence verification.

### Updates and persisted plans

Keep a prepared service worker waiting while an old application is active. Do not unconditionally skipWaiting or claim clients, delete caches still required by old tabs, or mix old JS with new evidence. A per-release URL/manifest strategy must keep in-flight old workers on their matching assets.

Offer an update only after edits are saved and active assessments are stopped or completed. Test an open old tab while a new version is deployed, multiple tabs, interrupted install, failed download and offline restart. Clean retired caches only when the lifecycle policy proves they are no longer required.

Keep user data in the existing persistence mechanism. Asset cache cleanup must never erase plans. Retain JSON export/import and request persistent storage opportunistically where supported; storage persistence is not guaranteed and exports remain necessary.

Exit: installation and project-prefix checks, cold offline assessment/export/import, coherent upgrade/rollback tests and physical iOS persistence acceptance. Background calculation after app closure is not promised.

## Phase P2 — Optimize JavaScript against the frozen baseline

Profile before editing. Candidate changes include precomputing invariant schedules/indices, avoiding repeated row objects, using packed typed arrays internally, reusing safe scratch buffers and avoiding duplicate world construction across compatible assessments.

Do not reuse paths across assumption cases or students unless the shared-world contract is preserved exactly. Do not cache results across changed seeds, settings, plans, model or data identities.

Retain an independent reference implementation/fixtures. Compare outputs and existing report reproduction after each change; avoid changing statistical methods while measuring execution.

Exit: improved JS results with complete before/after timings and numerical verification. This becomes the Wasm comparator; do not compare Wasm only with an abandoned slower baseline.

## Phase W0 — Experimental Wasm batch kernel

Start with batched monthly ledger and required-contribution recurrences on precomputed JS paths. This small pure interface isolates numerical portability from economic-model changes.

Proposed layout: engine/wasm/ for source/toolchain records, site/js/numeric-backend.js for dispatch, site/wasm/ for checked-in versioned assets, tests for differential fixtures, and a reproduction script. Final names must fit the repository.

Prefer a small Rust wasm32-unknown-unknown module with minimal generated bindings or a documented numeric ABI. Record why the selected toolchain is preferable after the prototype. Pin compiler/target/binding tooling and dependency lockfiles; record source/build commands, binary digest, licenses and source-to-binary verification. Avoid WASI, threads, shared memory, SIMD requirements and framework migration initially.

Input: flat typed arrays containing needs, gifts, contribution factors, returns, discounts and required schedule metadata. Output: per-path success, shortfall, ending balance and required contribution; detailed ledgers may remain JS initially.

Use f64 where the reference uses Number. Explicitly implement JavaScript rounding and unsigned PRNG semantics if ported; language-default round functions are not interchangeable. Preserve operation order near decision boundaries.

Process batches inside Wasm rather than crossing the JS boundary for every month. Chunk batches within the worker to bound memory and permit progress/cancellation. Reuse allocations safely; do not materialize all student × trial × month histories just to call the kernel. Measure copy, serialization and initialization costs as part of total time.

Exit: experimental backend, not the production default; complete differential results and end-to-end cost measurements.

## Phase W1 — Numerical equivalence and operational failure handling

Require:

- Exact PRNG integer outputs and sampled donor/path identities wherever randomness is ported.
- Exact classifications: funded/missed bill, first unpaid date, cap conflict, selected contribution and verification acceptance.
- Exact cent-rounded bills, deposits and displayed monetary outputs.
- Explicit predeclared tolerances only for non-decision-sensitive floating aggregates; investigate drift rather than widening tolerance after observing failures.
- Byte-identical reproduction wherever existing scientific/report identity contracts require it; mismatches block adoption.
- Independent checks for zero return, zero deposit, future gifts, negative returns, fee/transition schedules, semester/quarter timing, multiple students and infeasible contributions.
- Stable results across chunk sizes and backend selection, plus preserved independent verification seeds and matched-world policy comparisons.

Run the existing financial suite and frozen report checks for every implementation change. Add differential tests with JS as reference and independent hand-calculated controls so two implementations cannot silently share one error.

Handle missing/unsupported Wasm, failed fetch, compilation/trap, excessive allocation and cancelled work. Use the existing worker lifecycle for hard cancellation; ignore stale replies. Fall back once to the verified JS backend when safe, preserving exact inputs/seed/settings, or show a recoverable error. Prevent fallback loops and retain the existing JS path in supported releases.

Add backend/ABI/binary version to diagnostic assessment metadata without changing plan schema or implying model qualification. Never change economic defaults on fallback.

## Phase W2 — Conditional expansion and adoption decision

Only if profiling justifies it, expand to repricing, economic path generation, aggregation and household batch evaluation. Avoid a large rewrite merely to complete a language port. Keep evidence loading/hashing, orchestration, persistence and rendering in JavaScript.

Proposed adoption gate, to be frozen before comparative runs:

- All numerical, source-identity, offline, cancellation and compatibility checks pass.
- On the designated physical iPhone, representative expensive workloads improve warm end-to-end p95 by at least 30% and at least 250 ms against optimized JS.
- No more than 150 ms added cold first-assessment p95; no reproducible crash, memory-pressure termination or material responsiveness regression on supported devices.
- Publish actual additional download bytes and peak memory; choose numerical budgets from P0 device evidence before running the adoption comparison, and require them to pass.
- No workload class is hidden because it regressed. Retain failures and decide explicitly whether narrower dispatch is warranted.

These are proposed engineering thresholds, not achieved measurements. If the gate fails, retain PWA/JS improvements and record Wasm as deferred; do not relax thresholds after inspecting results.

## Delivery sequence and verification

| PR | Scope | Completion evidence |
| --- | --- | --- |
| 1 | P0 baseline and frozen comparison protocol | Synthetic fixtures, phase timings, real-device report or explicit pending acceptance |
| 2 | P1 installation/offline/update lifecycle | Prefix/browser tests, full cold offline calculations, protected plans, iOS checklist |
| 3 | P2 measured JS improvements | Reference equivalence, unchanged report identities, updated timings |
| 4 | W0/W1 experimental batch engine | Reproducible asset, numerical differential checks, failure/fallback tests |
| 5 | W2 adoption or retained negative result | Frozen gate results and rollback instructions |

P1 and P2 can be delivered independently; W0 follows the optimized baseline. Do not expose experimental backend controls to ordinary users before a meaningful supported feature exists.

Required commands include npm run check and the applicable existing reproduction commands listed in README. PWA changes additionally require browser/mobile/prefix tests; numerical changes require affected frozen financial report reproduction. Never regenerate or modify archived evidence to make a port appear equivalent.

Rollout: keep JS as the initial default; enable Wasm only after acceptance, with deterministic dispatch and backend diagnostics. Rollback changes the backend/release assets, not saved plans or economic assumptions. Test loading an older coherent release with the same supported schema.

## Handoff and first action

This plan does not activate a new model or implement PWA/Wasm. The first implementation action is P0: freeze synthetic workloads, instrument full assessment stages and collect the current JavaScript baseline. In parallel, inventory the complete P1 release dependency graph and cache size. Record exact source SHA, commands, devices, failures and pending physical acceptance in continuity at each checkpoint.

## Primary references

- [WebAssembly reassessment article](https://sarah.dev/blog/recalculating-how-we-use-webassembly/)
- [Emscripten performance and worker guidance](https://emscripten.org/docs/compiling/best_practices.html)
- [PWA offline and background operation](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Offline_and_background_operation)
- [Browser storage quotas and eviction](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria)
- [Wasm Component Model](https://component-model.bytecodealliance.org/) — context, not a requirement for the initial browser kernel.
