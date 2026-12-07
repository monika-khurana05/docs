# AIPDLC v5.0 — Official OKF Agent Skills Integration
**Design revision 1.1 | 7 December 2026 | Proposed implementation, not deployed**

This document is the authoritative reuse-first amendment to the original [engineering handbook](AIPDLC_v5_OKF_Enterprise_Engineering_Handbook.pdf) and [Devin prompt pack](AIPDLC_v5_OKF_Devin_Prompt_Pack.md). Where the original proposes implementing parsing, validation, migration or discovery from scratch, this amendment takes precedence. The original PDF is retained as a historical architecture baseline. The source repository for AIPDLC has not been inspected; Task 001 remains mandatory.

## 1. Verified upstream baseline

Inspected the official repository at immutable commit `527e81aff55992be21507e97004286789126f88c` (18 November 2026), retrieved on 7 December 2026. This is a candidate baseline for enterprise approval, not an assertion that its dependencies or licence have been approved internally.

| Component | Verified upstream location | Reuse |
|---|---|---|
| OKF v0.3 | [SPEC.md](https://github.com/open-knowledge-format/open-knowledge-format/blob/527e81aff55992be21507e97004286789126f88c/SPEC.md) | Normative format and consumer semantics |
| Generate | [skills/okf-generate/SKILL.md](https://github.com/open-knowledge-format/open-knowledge-format/blob/527e81aff55992be21507e97004286789126f88c/skills/okf-generate/SKILL.md) | Agent authoring, updating, migration and verification recording |
| Consume | [skills/okf-consume/SKILL.md](https://github.com/open-knowledge-format/open-knowledge-format/blob/527e81aff55992be21507e97004286789126f88c/skills/okf-consume/SKILL.md) | Read-only answers, source citations, trust, freshness and runtime attestation |
| Validate | [skills/okf-generate/scripts/validate.py](https://github.com/open-knowledge-format/open-knowledge-format/blob/527e81aff55992be21507e97004286789126f88c/skills/okf-generate/scripts/validate.py) | Deterministic conformance findings |
| Scan | [skills/okf-consume/scripts/scan.py](https://github.com/open-knowledge-format/open-knowledge-format/blob/527e81aff55992be21507e97004286789126f88c/skills/okf-consume/scripts/scan.py) | Deterministic concept discovery and metadata summaries |

Both skill manifests declare version 0.1.0 and Apache-2.0; verify the complete repository licence, notices and dependency obligations during intake. The scripts require Python 3.9+ and PyYAML according to upstream skill instructions. Use an enterprise-approved, supported Python runtime and pinned dependencies. No Python server is needed. The validator is **inside the generate skill**, not at repository-root scripts/validate.py.

The Agent Skills are instructions for coding agents, not self-contained CI executables. Do not promise native Devin support until the installed environment's discovery mechanism is demonstrated. The scripts are directly executable without an LLM. Never require Devin, an LLM endpoint, a database, vector store or online dependency installation during CI execution.

## 2. Architecture and boundaries

```mermaid
flowchart TD
  SRC[Approved source material] --> GEN[Official okf-generate]
  GEN --> DRAFT[Draft OKF knowledge PR]
  DRAFT --> REVIEW[Independent human review]
  REVIEW --> BUNDLES[Pinned approved OKF bundles]
  BUNDLES --> CON[Official okf-consume]
  CON --> DEV[Devin or other coding agent]
  DEV --> CODE[Code and test PR]
  BUNDLES --> VAL[Official validate.py and scan.py]
  POLICY[Protected AIPDLC policy and registry] --> GATE[Deterministic AIPDLC gate]
  VAL --> GATE
  CODE --> GATE
  GATE --> DECISION{All applicable mandatory controls passed?}
  DECISION -->|Yes| RC[Release Confidence checks]
  DECISION -->|No| FAIL[Non-zero exit / build blocked]
  GATE --> LEARN[Verified defect learning candidate]
  LEARN --> GEN
```

Separate two planes. **Agent plane:** generation/consumption, optional AI, advisory context, draft PRs. **Enforcement plane:** protected binary and policies, deterministic scripts, applicability, approved executors and evidence checks. The latter must work even if no coding agent is installed. Knowledge may point to a control but cannot create or disable mandatory policy. Do not execute arbitrary code referenced by an untrusted bundle.

| Capability | Reuse or extend |
|---|---|
| Format, trust and lifecycle semantics | Adopt pinned specification |
| Knowledge authoring, migration, repair | Reuse okf-generate; add reconciliation and review workflow |
| Consumption and citations | Reuse okf-consume; add enterprise context envelope |
| Conformance and discovery | Wrap validate.py / scan.py; test upstream security and completeness |
| Mandatory applicability | Build/extend protected AIPDLC selector registry |
| Approval and inheritance | Extend enterprise governance; separate from metadata trust tier |
| Evidence and attestation | Extend Evidence Guard with trusted execution/attestation adapters |
| Build enforcement, reporting | Extend existing engine; no duplicate gate |
| Agent skill orchestration | Thin wrappers; avoid duplicating official instructions |

A custom parser, validator or indexer is only acceptable if a demonstrated gap cannot be satisfied by the upstream implementation, a documented ADR is approved, and differential fixture tests establish compatibility. Do not fork merely to align naming or technology preferences.

## 3. Phase A — upstream adoption and supply chain (Task 001, then 002A)

- Inspect existing AIPDLC source, execution engine, guards, build contracts, agent instructions, DefectMemory and Release Confidence interfaces. Record actual paths and baseline runs.
- Review the exact upstream commit, skill reference files, scripts, fixtures, dependencies and licence. Inventory files and checksums. Pin full revision, artifact SHA-256, Python runtime and PyYAML in a lock manifest; keep provenance and notices.
- Package the complete required skill trees, including references/scripts, in an approved artifact or protected mirror. Use reproducible offline provisioning; do not download upstream code at CI runtime.
- Run scripts under least privilege, restricted filesystem, no unnecessary network, CPU/memory/time/output limits. Review duplicate-key handling, parser limits, symlink/path escapes and subprocess behaviour. Add independent security preflight where upstream lacks enforcement. Do not change conformance semantics through preflight; classify security failures separately.
- Verify Devin can discover and follow the actual installed skills. If native skill discovery is unavailable, use a repository instruction that directs the agent to read the pinned SKILL.md and reference files. No proprietary agent API required.
- Record upstream upgrade procedure: proposed revision, diff and supply-chain review, conformance fixtures, differential outputs, shadow test, independent approval, immutable release, rollback to previous approved digest.

### Candidate lock manifest (illustrative; no fabricated digests)
```yaml
okf:
  specification: "0.3"
  upstreamCommit: "527e81aff55992be21507e97004286789126f88c"
  artifactSha256: "<computed-and-approved>"
  pythonRuntime: "<approved-version>"
  dependenciesLock: "<approved-lock-file>"
  skills:
    - okf-generate
    - okf-consume
  validator: skills/okf-generate/scripts/validate.py
  scanner: skills/okf-consume/scripts/scan.py
```

## 4. Phase B — deterministic adapter and knowledge resolution (Tasks 002–003)

Use the approved local skill directory; validate the executable path against the protected package, not application PR content. Example invocations confirmed against the pinned scripts:

```bash
python3 skills/okf-generate/scripts/validate.py /approved/bundle --json --now "$BUILD_TIME_UTC"
python3 skills/okf-consume/scripts/scan.py /approved/bundle --json --now "$BUILD_TIME_UTC"
python3 skills/okf-consume/scripts/scan.py /approved/bundle --tag resilience --json
```

Validator exit 0 means no blocking conformance findings under the selected mode; 1 is validation failure (warnings also fail under --strict); 2 is input/tool error. Use --strict only under approved policy. Capture stdout, stderr, exit, version, duration and input digests. Validate JSON shape; timeout, crash, invalid JSON or missing mandatory validator must produce gate ERROR and non-zero final result, not PASS. Upstream conformance, security and enterprise-profile findings remain separately classified. A consumer may read imperfect content best effort; a mandatory CI policy can require stronger validation. Never treat the skill's manual fallback as successful mandatory CI validation.

Reuse scan results for concept IDs, metadata and trust/freshness discovery, then deterministic selection over trusted component/path selectors and control registry. Text/tag matching is advisory unless the selector itself is an approved deterministic rule. Use one explicit UTC evaluation time per run for repeatability. Compare scanner output against required bundle inventory; an empty or partial scan must not erase mandatory controls. Include rename old/new paths, unknown components, conflicting policies, bounded relationship traversal, stable sort and deduplication. No silent truncation of mandatory obligations.

### Proposed adapter contract

- validate(bundleRef, evaluationTime) -> conformance findings, execution status, package/input digest.
- discover(bundleRef, query, evaluationTime) -> concept summaries and coverage diagnostics.
- resolve(taskContext, protectedPolicy, bundleRefs) -> mandatory obligations, bounded advisory context, applicability reasons, gaps and conflicts.
- All functions deterministic for the same immutable inputs and evaluation time. No network calls or LLM invocation during gate execution.
- Schema version all JSON contracts; preserve raw upstream findings and adapt diagnostic codes without losing meaning.

## 5. Phase C — generate, migrate and review (Task 004)

```mermaid
flowchart LR
  A[Legacy defect memory / approved sources] --> B[okf-generate]
  B --> C[Draft concepts + indexes + log]
  C --> D[validate.py]
  D --> E[Reconciliation and duplicate report]
  E --> F[Review PR]
  F --> G[Approved knowledge]
  G --> H[Protected control mapping]
```

Use the official generator for agent-assisted authoring, not for unsupervised policy changes. Write only sourced facts; attach source IDs and claim footnotes, record real authorship and generation timestamps, preserve unknown keys, human-authored text and verification history. A meaningful change updates generated.at and invalidates older verifications for trust purposes. Do not claim verification of self-generated work. Record human verification only with genuine confirmation, stated identity and authorised workflow; independent protected review remains necessary for mandatory policy. Missing facts are explicit gaps. New incomplete or review-needed concepts are drafts.

Use path-based OKF concept IDs and optionally a stable x-aipdlc-id for cross-repository control linkage. Keep one concept per file; reserve index.md/log.md; follow root metadata and index/log conventions. Preserve superseded files as deprecated with replacement links where appropriate. Use upstream migration guidance for older OKF versions; custom DefectMemory migration must preserve the original source and provide a reconciliation report, idempotent reruns, dry-run, duplicate candidates, partial-failure handling and rollback. No automatic deletion of the legacy file. No unapproved source content leaves the authorised environment.

For each known defect link verified root cause, trigger, affected components, prevention, regression scenario, source reference and control candidate. Non-automatable lessons remain advisory until an approved executable check exists.

## 6. Phase D — consume and use knowledge (Tasks 003, 005, 008)

Before coding, Devin uses okf-consume to locate relevant bundles and indexes, scan/filter where useful, open only relevant concepts and check for competing claims. It reports the answer, concepts used, supporting source citations and gaps; label general knowledge separately. Consumption is read-only. Enforce read-only mount or isolated worktree where possible; test that files and Git status are unchanged.

For each concept, include path ID, bundle revision, source citations, trust tier, lifecycle, freshness, conflicts and mapped control references. Where a value comes from Attested Computation, include applicable attestation status and receipt reference. Ordinary Markdown concepts do not require runtime attestation. Keep upstream trust terms:

- unverified: no current verification event.
- machine-confirmed: current verification events exist, none from human actors.
- human-reviewed: current event from a human actor.
- Current event means verified.at >= generated.at, or generated absent. Retain older events as history.
- Missing status means stable; draft is still readable, deprecated is not current and should follow superseded_by; unknown status is not current.
- Freshness depends on stale_after, including equality at the boundary; date-only means start of UTC day. Malformed stale_after is stale with a diagnostic. Stale means recheck, not false.
- Consumer conflict order: current status, higher trust tier, not stale, later generated.at; explain conflicts. Enterprise mandatory-policy precedence is separate, not determined by that heuristic.

Add protected approval verification to enterprise policy: a human-reviewed metadata claim alone does not prove organisational authorisation. Never use model output to determine whether an applicable mandatory control passes.

## 7. Phase E — attested computation and Evidence Guard (Tasks 005–007)

```mermaid
flowchart TD
  D[Sanctioned computation and typed parameters] --> E[Protected allowlisted executor]
  E --> R[Authoritative receipt and result]
  D --> A[Protected deterministic attester]
  R --> A
  A --> V{Attester verdict}
  V -->|Pass| P[Bind evidence to commit/build/control]
  V -->|Fail| F[Suppress value; report reason]
  P --> G[Evidence Guard]
  F --> G
  G --> Q{Mandatory proof valid?}
  Q -->|No| B[Break build]
  Q -->|Yes| C[Continue]
```

Verification confirms a definition; attestation confirms an individual execution used the sanctioned computation and faithfully reported its result. Do not equate them. OKF defines concepts and interfaces, not a universal runtime or attester ABI. Adopt enterprise-approved adapters rather than inventing an upstream standard.

For an applicable computation, copy the sanctioned definition exactly from an approved source; if none exists, describe the metric and report the gap. Agent supplies declared typed parameter values only; no query rewrites, extra filters or substitute executor/attester. Gate verifies approved executable/artifact digest, runtime, parameters, receipt schema, authoritative runner identity and execution fidelity. Attester independently verifies the sanctioned bound artifact and value against authoritative evidence, and returns actual boolean ok plus optional reason. Bind CI evidence to exact commit, build, control, policy/bundle revisions and receipt. Reject replay, modified receipt, changed dependency, wrong parameters, forged proof, missing executor/attester or timeout when mandatory. Use isolation and allowlists before following upstream executor references; refuse unsafe requests rather than modifying the sanctioned computation.

When attestation fails, suppress the computed value entirely in consumer output (including failure explanation); report the reason. If execution cannot occur, clearly report not executed/not attested; never fabricate a result. Staleness remains a separate warning or enterprise policy block. Without runtime and attester, never label a value attested. Do not mandate attestation for every ordinary concept or existing test result: use trusted CI evidence where that is the established control contract.

Initial pilot: one approved file-based metric such as required regression-test execution summary from trusted CI artifacts. No database needed. Define sanctioned calculation, approved executor, authoritative runner receipt, independent attester, tamper tests and mandatory proof mapping. Do not replace established coverage, scanner or test-runner output with agent-generated metrics.

## 8. Phase F — gate policy, release and agent onboarding (Tasks 006–009)

Use existing gate and protected controls. Load pinned policy and knowledge; security preflight; upstream validation; resolve explicit mandatory applicability; run allowlisted checks; validate trusted evidence/attestation if required; aggregate existing guards; emit report and exit. Evidence trace: requirement -> concept -> trusted control -> source revision -> execution -> proof -> verdict.

| Condition in enforcement mode | Result |
|---|---|
| Required bundle missing, digest mismatch, unsafe contents | ERROR/block |
| Mandatory conformance error | FAIL/block |
| Upstream validator/scanner required but cannot run or results incomplete | ERROR/block |
| Mandatory control fails, is skipped, times out or lacks evidence | FAIL or ERROR/block |
| Mandatory attestation missing, failed or unverifiable | FAIL or ERROR/block |
| Unauthorised override or invalid waiver used | FAIL/block |
| Advisory concept stale/unverified | Report advisory; block only under explicit approved policy |
| Optional attestation not applicable | Explicit NOT_APPLICABLE; no blanket failure |
| All applicable mandatory controls pass or have valid scoped waivers | Gate decision per trusted policy; waivers remain auditable |

Advisory and shadow modes for *new* controls must not weaken existing mandatory enforcement. Distinguish PASS, FAIL, ERROR, SKIPPED, NOT_APPLICABLE, WAIVED. Use stable exit codes compatible with current gate. Export applicable regression/resilience and contract obligations to Release Confidence; Playwright only for browser-specific scenarios. No duplicate testing framework.

Install official skills as approved packages or supported repository skill paths. Thin wrappers: discovery, planning, regression intelligence, remediation -> consume; defect learning and knowledge maintenance -> generate. Preserve existing AGENTS.md and use same deterministic CLI for human developers. If skill invocation is unavailable, the direct instructions fallback is advisory only, not a waiver for CI requirements.

## 9. Devin execution prompts

Use master prompt from the amended prompt pack. Execute one focused PR per task; no self-approval. All tasks require actual execution logs, negative tests, known limitations and rollback.

### Task 002A — official skills adoption and reuse assessment (after Task 001, before Task 002)
You are enhancing existing AIPDLC. Inspect the pinned upstream baseline and existing source. Propose a reuse matrix, upstream artifact packaging/lock, licence/dependency inventory, threat model and compatibility evidence. Install both official skill trees in the supported Devin environment or document the explicit read-SKILL.md fallback. Demonstrate generate on a synthetic sourced concept, consume read-only with source citations, exact trust/freshness status, and run both upstream scripts without LLM or network. Capture actual commands, exit codes and outputs. Inspect script security, add sandbox/preflight requirements, and produce ADR for any missing functionality. No competing OKF implementation unless separately approved. Deliver approved integration contracts, sample bundle, offline packaging and tests. Acceptance: pinned immutable package; both skills demonstrated (or explicit platform blocker); validator/scanner run deterministically; no unapproved code execution or fake review; no DB/hosted LLM. Submit one PR before continuing.

### Task 002B — upstream deterministic adapter (subtask of 002–003)
Implement the validate/discover/resolve contracts above using pinned official scripts, JSON, explicit evaluation time, protected tool path, timeout and bounded output. Reuse existing policy/diagnostics. Add security preflight only for demonstrated gaps. Separate conformance, enterprise policy and security findings. Validate coverage completeness; fail closed for required execution error. Test valid/invalid bundles, warning vs strict, exit 2, timeout, malformed JSON, stale boundary, invalid timestamp, unknown keys, missing optional metadata, duplicate IDs, symlink/traversal, parser exhaustion, stable selection and missing inventory. Produce fixtures, CLI documentation, actual baseline and negative execution proof. No whole-bundle LLM scan in CI.

### Task 004A — generate/migrate and governance (subtask of 004–005)
Use official okf-generate to create and update synthetic defect concepts from approved sources. Preserve existing content/history and unknown fields; record claim-level provenance and truthful author. Migrate legacy DefectMemory through dry-run, stable IDs, reconciliation and idempotent rerun. Keep originals; flag ambiguity, source gaps and duplicate candidates. Draft PR reviewed by an independent owner; no self-verification. Implement trusted policy hierarchy independently from OKF trust tiers. Demonstrate meaningful edits invalidate old verification and unchanged formatting does not. Verify approval claim forgery, lower-scope override, expired waiver, tampered artifact and stale policy cases. Deliver migration report, rollback, review process and executable tests.

### Task 007A — attestation pilot (subtask of 006–007)
Read pinned SPEC sections 10–11 and skill references. Select a sanctioned file-based CI metric and document its definition, typed parameters, runtime, executor, receipt and deterministic attester. Implement allowlisted protected execution and independent validation against authoritative receipt evidence. Preserve existing Evidence Guard contracts; add explicit verification vs attestation status and receipt/commit/build bindings. Refuse arbitrary code, parameter rewriting and forged or replayed proof. Suppress failed-attestation values in consumer output. Prove valid run passes and mandatory failed/missing/replayed/tampered attestation breaks the build. No database or LLM; ordinary concepts retain non-attestation status. Deliver fixtures, threat model, real failure evidence and one focused PR.

### Task 008A — Devin orchestration and adoption (subtask of 008–009)
Install supported skill paths or repository fallback; extend AGENTS.md without overwriting. Before each coding task, consume relevant concepts and report source, trust, lifecycle, freshness, applicable attestation, conflicts and gaps; use bounded context and deterministic mandatory obligations. After verified defect fix, generate a draft concept/PR with regression proof. Never mutate bundle during consumption, self-approve knowledge or bypass gate. Demonstrate agent workflow and human-only offline CI on representative repo profiles; report actual ACU if available, not invented savings. Provide onboarding/upgrade/rollback guide, templates and tests.

### Task 010A — independent readiness (subtask of 010)
Run conformance and differential fixtures against pinned upstream, test skill discovery and read-only consume, generation provenance, migration completeness, security boundaries, all exit conditions, forged verification, stale-time boundaries, conflict handling, attestation value suppression and failure enforcement. Run actual green and red CI. Benchmark 100/1k/10k/50k concepts for script and resolver overhead; compare agent tasks with/without skills, capturing actual ACU and PR effort where available. Document licence review, supply chain, compatibility, offline operation, independent review and E4 evidence. State READY / READY WITH CONDITIONS / NOT READY with blockers. Do not claim deployment or certification.

## 10. Amendment mapping to the ten existing tasks

| Task | Mandatory correction |
|---|---|
| 001 | Review official upstream first; approve reuse ADR and pin baseline |
| 002 | Execute 002A first; adapter 002B, not a default custom parser/validator |
| 003 | Reuse scan.py and consume semantics; add deterministic enterprise applicability only |
| 004 | Use okf-generate with legacy migration reconciliation |
| 005 | Upstream trust/freshness/lifecycle separate from independent enterprise approval |
| 006 | Actual upstream validator results, protected control execution and fail-closed evidence |
| 007 | Attestation pilot 007A; extend Evidence Guard and RCF contracts |
| 008 | Use official skills with thin wrappers; read-only consume and draft generate |
| 009 | Pinned offline distribution, compatible installation and deterministic CI |
| 010 | Upstream regression fixtures, security, attestation and measured readiness |

Dependency order: 001 -> 002A -> 002/003 (002B) and 004/005 (004A) -> 006/007 (007A) -> 008/009 (008A) -> 010 (010A). Parallelise independent fixtures after contracts are approved, not incompatible implementation changes.

## 11. Review and rollout

Pilot one repository and one known defect with real regression proof. Baseline current AIPDLC; enable new checks in shadow while current controls remain active; review false positives/negatives, migration loss and runtime overhead; enable approved mandatory rules after independent review. Expand through multi-language adapters and pinned shared bundles. Track actual ACU, elapsed time, PR rework, recurring known defects, coverage of mandatory proof, CI latency and reviewer effort. Proposed targets from the original handbook are hypotheses, not results.

Acceptance: official skills and scripts demonstrably reused; deterministic CI without agent/DB/LLM; real mandatory failure blocks build; protected registry cannot be overridden; read-only consumption reports exact terms and source gaps; all migrated entries reconciled; approved attestation pilot verified and failure suppressed; actual offline run and independent review; existing consumers remain supported. Record any blocked platform capability, unsupported runtime, unapproved dependency or unavailable source explicitly. No confidential source material in this public documentation repository.
