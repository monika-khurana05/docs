# Enterprise Release Confidence Framework — Master Plan and Devin Prompt

## Enterprise Release Confidence Framework

RCF NEXT GENERATION | MASTER PLAN & DEVIN IMPLEMENTATION PROMPT

A portable, evidence-driven release qualification framework. Build once, qualify the exact artifact, promote only with verified evidence. Proposed design | 30 November 2026.

### Executive decision

Evolve the existing data-driven Release Confidence Framework (RCF) into a reusable enterprise product. Preserve its WHAT-versus-HOW model, existing scenario runner, assertions, oracles and report outputs. Extract technology and domain-specific integrations behind adapters rather than forcing every application to use the same runner.

### Non-negotiable constraints

No new database, vector store, LLM, embeddings, model API, agent subscription, central runtime service or production dependency. Use existing Git, artifact hosting, CI runners and approved test infrastructure. The framework may be built with Java, but consumers need not be Java applications. The gate must operate without AI and serve human and AI-written changes equally.

### Release enforcement

An enforced release control failure or missing mandatory evidence returns nonzero and blocks promotion. Full qualification runs at the release-candidate stage; PRs run the applicable risk-selected subset when required. A recommendation or a green score alone must not authorise release. Existing change-management and independent approvals remain required.

### Scope boundary

AIPDLC controls PR/change assurance; RCF controls release qualification for an exact release candidate and environment. Share evidence contracts, policy distribution and engineering memory; do not duplicate gate engines or make RCF a second source of enterprise rules. RCF is not a new CI system, test management platform or observability platform.

### Publication and use

This is a public-safe generic design derived from a supplied architectural description, not verified source code or an approved bank standard. Sections 1–5 explain the strategy and diagrams; sections 6–17 are the full implementation prompt for Devin. Commands, file names and schemas in target design are illustrative until validated.

## 1 | Current situation and enterprise gaps

Retain working functionality; verify the implementation before extending it

### Documented existing baseline

Country-agnostic, reusable framework layered on existing data-driven E2E tests. A requirement catalogue describes WHAT must be verified; scenario rows describe HOW, linked by requirementId. The existing Cucumber/data-driven steps execute each row through actual pipeline components. Hooks invoke release-confidence assertions. The requirement coverage analyser joins requirements with passing evidence. Existing scenarios without RC metadata retain legacy execution behaviour.

### Existing documented validations

Event ordering, forbidden events, golden trace, structural/release invariants, performance gates, ICD/contract validation and domain-specific assertions. The high-level diagram shows a gate evaluator, 0–100 score calculator, report writer and email notification; output includes coverage %, RAG and GO/NO-GO in HTML/email, JSON and Markdown. These are documentation-derived capabilities, not independently tested claims.

### P0 gaps to investigate

Does a NO-GO actually fail the release job? Is coverage denominator protected and versioned? Are skipped, flaky, no-test, missing, stale and unsupported outcomes fail-closed? Is evidence bound to exact artifact digest and scenario/oracle version? Can candidate code or report files alter required verdicts? Does a successful scenario prove every criterion mapped to it? Does the runtime exercise real components or test doubles?

### P1 enterprise gaps to investigate

Generic schema and adapters beyond Cucumber/Java; independent scenario/oracle ownership; risk-based regression selection; cross-component impact; deterministic scenario generation; environment fidelity; controlled concurrency; fault injection and recovery; compatibility and upgrade/rollback; reproducible reports; reusable Git learning and policy packs; self-service onboarding.

### What not to rebuild

Do not replace Cucumber, scenario metadata, existing oracles, coverage analyser, contract checks, score and report components unless actual defects justify changes. Do not assume all proposed gaps are absent. Build a source-backed capability matrix and baseline first.

## 2 | Target architecture

Generic evaluation core; existing execution engines; distributed qualification

**Figure 1. Enterprise release qualification architecture**

```text
Approved requirement catalogue | Scenario / oracle catalogue | Candidate + dependency digests
↓ | ↓ | ↓
Trusted policy + impact analysis + release test planner
↓ versioned execution plan
Existing Cucumber / JUnit | Playwright / API adapters | Other test / resilience tools
↓ | ↓ | ↓
Application / assembly / representative test environment
↓ observations + test outcomes
Oracle engine | Evidence verifier | Coverage analyser
↓ | ↓ | ↓
Deterministic release gate + release passport
GO: eligible | REVIEW: nonzero | NO-GO: nonzero
```

### How it operates

The planner determines required controls from trusted policy and candidate impact. Existing adapters execute tests; they return structured observations, not self-authorised release decisions. The evaluator checks oracle results, evidence trust, coverage and mandatory gates. CI consumes the verdict and report, and prevents unauthorised promotion.

### Portability

Keep core contracts independent of country, service names, build tool, language, messaging transport and test framework. Domain packs own business requirements; adapters understand technology-specific observation and execution. No central service is required.

## 3 | WHAT versus HOW, strengthened

From scenario-row coverage to verifiable requirement coverage

**Figure 2. Traceability and approved independent test oracles**

```text
WHAT: approved requirement / acceptance criteria
↓ stable criterion IDs and version
HOW: scenario templates / data sets / required controls
Happy path | Negative / boundary | Recovery / compatibility
↓ | ↓ | ↓
Observed actual behaviour: events, state, response, effects
↓ compare against independent expected outcome
Golden trace / order | Forbidden events | Invariant / reconciliation
↓ trusted evidence per criterion
Coverage, residual risk, GO / NO-GO
```

### Improve the existing model

Retain requirementId for backward compatibility; introduce explicit criterion IDs, obligation groups and scenario-to-criterion assertions. A passed row alone does not prove every linked requirement. Only verified required assertions for each criterion count. Scenario examples may be generated from approved rules, but expected outcomes must not be inferred solely from the implementation.

### Prevent coverage inflation

The denominator is the approved applicable requirement set, not tests selected or executed. Report selected-scope coverage separately from full release coverage. Missing, blocked, skipped and flaky mandatory obligations remain unsatisfied; not-applicable requires approved reason.

## 4 | Risk-based CI and release enforcement

Fast PR feedback; comprehensive release qualification; no silent bypass

**Figure 3. Stage-specific execution and artifact promotion**

```text
PR: AIPDLC proof and risk assessment
↓ required targeted RCF checks where policy applies
Merge → build once → immutable candidate manifest
↓ deploy exact artifact to controlled test environment
Smoke / contract | Critical journeys / regression | Resilience / performance
↓ | ↓ | ↓
Aggregate required evidence + validate exact digest / environment
↓
GO | REVIEW | NO-GO
Eligible for approvals | Stop until approved | Fail promotion job
Promotion verifies passport and exact artifact; post-deploy checks
```

### Stages

PR: targeted mandatory changed-capability tests. Assembly: integration, contract, invariant and impacted application regression. Release candidate: complete policy-required qualification, including critical cross-component scenarios and resilience/performance where applicable. Scheduled: broad regression and long-running exploratory resilience campaigns. Post-deploy: approved synthetic checks, operational signals and rollback decision.

### Avoid false confidence

Scheduled evidence can be reused only when policy explicitly permits and provenance proves applicability to the candidate and environment. Any artifact, configuration, dependency or scenario revision change invalidates relevant evidence. Uncertain impact expands coverage. A release job must not rely on a PR-only score.

## 5 | AIPDLC, RCF and engineering memory

One assurance ecosystem, distinct responsibilities

**Figure 4. Shared policy, evidence and learning without new services**

```text
Protected enterprise Git policy / approved learning packs
↓
AIPDLC: PR risk, scope, architecture and behavioural proof
↓ verified change evidence and impact
RCF: scenario planning, independent business and release validation
↓
Release passport: artifact + evidence + approval
↓ release findings
Confirmed defects → reviewed Git learning → mandatory future regressions
```

### Learning loop

Use the same Git-backed engineering memory envisaged for AIPDLC. A confirmed escaped defect or adjudicated release failure becomes a reviewed reusable pattern with applicable regression obligations. RCF selects those obligations deterministically. Do not maintain a second defect database or ever-growing Markdown file. Agents may receive concise guidance through existing CLI; no model is needed.

### Dependency direction

Keep shared schema/SPI and policy/evidence verification in a neutral shared library where justified. Existing RCF dependency on the PR gate may remain as a compatibility facade; do not introduce circular dependencies. AIPDLC invokes selected RCF checks through an adapter or pipeline contract, not a tightly coupled runtime dependency. Release passport references validated PR evidence but never treats it as a substitute for release evidence.

## 6 | Devin master prompt: mission and discovery

Copy sections 6–17 to the coding agent; work incrementally

### Role and mandate

Act as Principal Enterprise Architect, senior engineering and quality architect, DevSecOps engineer and release governance specialist. Analyse the existing RCF module and its consumers, then evolve it into a technology-independent, policy-driven enterprise release qualification product. Apply sections 1–5 as binding constraints. Preserve additive scenario behaviour and existing public contracts, except where independently approved enforce-mode migration intentionally strengthens them.

### Inspect existing implementation

Read actual source, README, scenario row model, requirement catalogue/resolver, Cucumber hooks, data-driven runner, requirement coverage analyser, oracle implementations, gate evaluator, score calculator, report writer, email notifier, ICD/contract validators, POMs, tests and consuming pipeline configurations. Identify actual class names and execution paths. Inspect how RCF consumes AIPDLC and how current reports are generated and acted on.

### Gap matrix and test baseline

For every capability document ID, source path, methods, tests, implemented/partial/missing/different/not applicable, known limitations, current output, performance, proposed change, compatibility and priority. Run current tests and representative real-component scenarios; document actual environment fidelity, existing test doubles, skipped cases and available release failure semantics. Do not claim access to a system or control not verified.

### Design before coding

Deliver source-backed assessment, compatibility plan, trust and threat model, architecture decision records, scenario/evidence schema inventory, baseline coverage/latency and prioritised work packages. Identify the minimum changes necessary. Do not introduce new services, persistent database, LLM, duplicated test tooling or extensive module refactoring. Do not change production services without a separately approved application requirement.

### Delivery discipline

Implement in small, independently reviewable PRs with unit, integration, negative, regression and compatibility evidence. Apply the AIPDLC gate to changes in RCF itself. Treat source as truth and explicitly list unverified features. Begin with discovery; implement approved work packages one at a time.

## 7 | Generic core and extension contracts

No country, language, framework or infrastructure hardcoding

### Core model

Define or reuse versioned Requirement, Criterion, ScenarioDefinition, ScenarioInstance, OracleDefinition, ControlDefinition, TestPlan, ExecutionContext, Observation, AssertionResult, EvidenceRecord, ReleaseCandidate, EnvironmentManifest, CoverageReport, Finding, ExceptionRecord, GateDecision and ReleasePassport contracts. Use JSON Schema plus existing serialisation. Stable IDs and explicit schema versioning; unknown mandatory fields or unsupported versions fail validation.

### Core responsibilities

Catalogue loading, schema/traceability validation, applicability, risk selection, deterministic test-plan construction, evidence verification, oracle aggregation, coverage computation, policy evaluation, reporting and CLI exits. No payment-specific fields or country names in generic decision logic. Preserve existing Maven artifact and test-scope facade.

### Extension interfaces

RequirementProvider, ScenarioProvider, ImpactProvider, TestExecutor, EnvironmentProvider, ObservationCollector, Oracle, ContractValidator, EvidenceVerifier, PolicyProvider, ReportWriter and NotificationAdapter. Reuse existing equivalents before adding new interfaces. Declare capabilities, supported versions, isolation, timeout and evidence outputs. Unknown mandatory adapter support is a NO-GO or configuration error; never silently skip.

### Execution adapters

First support existing Cucumber/JUnit/data-driven execution via current hooks. Add generic process/JSON or JUnit XML ingestion plus one non-Java reference runner (pytest or TypeScript). Optional Playwright adapter for UI/API; existing Kafka/message/queue or domain observation adapters remain outside core. Add contract, load, fault injection or security evidence adapters only as required.

### Packaging and dependency model

Prefer a portable CLI and existing library facade, with verified pinned distribution or container. Logical package boundaries first; split modules only for dependency isolation. Do not require consumer applications to install Maven or use Java. The CLI orchestrates existing tools; do not build a new scheduler or distributed runtime service.

## 8 | Requirements, scenarios and coverage engine

Versioned catalogue, independent expected outcomes and measurable obligations

### Requirement model

Each requirement includes stable ID, approved source/version, owner, criticality, applicability, criterion IDs, mandatory scenario obligations and evidence requirements. Link existing requirementId without breaking legacy inputs. Extend scenario metadata with scenario ID, criterion mappings, profile, tags, data reference, oracle IDs, required components, dependencies, isolation, timeout/SLA and criticality. Support existing Markdown rows and YAML catalogue; optionally add structured YAML/JSON for new suites.

### Coverage computation

Resolve applicable approved criteria before selecting tests. A criterion is satisfied only when all required obligation groups are met by trusted passing assertions; use explicit ALL/ANY semantics where approved. Required exclusions and not-applicable outcomes must be approved and explained. Report counts: total, applicable, verified, failed, missing, skipped, flaky, excluded and not applicable. Coverage = verified applicable criteria / applicable criteria; zero denominator is NOT_APPLICABLE only with explicit policy, not 100%.

### Independent oracle catalogue

Store expected business outcomes and approved scenario obligations separately from generated candidate code. Protect required scenario/oracle changes, expected outputs, masks and thresholds through independent ownership and trusted policy. Use controlled synthetic data. Changes to a baseline or expected result need a justified and reviewed requirement change, not automatic update after failure.

### Model-based and combinatorial generation

For applications with an approved state model, generate bounded paths covering states, transitions, rejection, invalid transition, retry, timeout, duplicate and recovery cases. For structured input use equivalence partitions, boundaries, pairwise or risk-selected combinations and seeded property-based testing. Pairwise is not exhaustive; enforce explicit critical cases regardless of generator coverage. Validate model against independent requirements; no LLM needed.

### Scenario lifecycle

Detect orphan requirements, orphan scenarios, duplicate IDs, unresolved links, invalid expected results, missing negative obligations, unexpected scenario deletion and stale catalogue references. Preserve legacy behaviour for rows without RC metadata locally; they cannot be counted as qualifying release proof when mandatory metadata is absent. Migration must distinguish legacy execution success from verified requirement coverage.

## 9 | Advanced oracle and event validation

Prove correctness, ordering, absence of side effects and completeness

### Golden trace and ordering

Retain existing golden-trace, forbidden-event and invariant oracles. Generalise observations to timestamp, logical sequence, correlation ID, source/component, event type, schema version, causation and redacted payload facts. Validate required events, multiplicity, causal/partial order, terminal states and approved timing windows. Do not enforce a total order where concurrent legitimate paths exist. Prefer sequence/causation over unsynchronised wall clocks.

### Forbidden events and negative proof

Absence is meaningful only if observation coverage, watermark/end marker, relevant sources and bounded observation window are verified. Distinguish never observed from not observable; missing telemetry is incomplete evidence. Verify no unintended side effects, duplicate effects, invalid transitions or writes when domain policy requires. Do not infer financial or data correctness from final status alone.

### Business and structural invariants

Register domain-owned invariant IDs and deterministic validators: reconciliation, uniqueness, idempotency, amount/currency consistency, authorisation, valid state, data lineage or other domain rules. The core must not assume every application has a payment lifecycle. Record actual vs expected, violation scope and evidence. Negative drills must show the oracle catches the relevant injected fault.

### Differential and golden master testing

Execute identical approved scenarios and seed against accepted baseline and candidate where compatible. Normalise only approved nondeterministic fields (timestamps, generated identifiers) and preserve meaning. Compare outcomes, events, side effects and contracts; approved intentional changes are explicitly versioned. Baseline can contain defects; independent invariants remain mandatory. Never auto-rebaseline on failure.

### Contract validation

Reuse existing ICD/contract checks. Add adapters for OpenAPI, AsyncAPI, JSON Schema, XML/XSD, Avro/Protobuf or database migration compatibility where applicable to the tested application. Validate producer/consumer compatibility, mandatory fields, error behaviour and version migration. Check actual deployed component versions. Do not confuse schema validity with end-to-end business correctness.

## 10 | Risk-based plan and test execution

Select relevant tests, preserve critical coverage, run reproducibly

### Impact model

Consume actual candidate change-set and verified AIPDLC risk evidence where available, plus reviewed component/dependency map, changed contracts/configuration, application criticality and historical learning. Compute deterministic risk floors and explain test-selection reasons. Cross-application consumer impacts expand regression. If mapping is missing or uncertain, select conservative broader tests; do not treat unknown as low risk.

### Plan contract

Emit plan.json containing candidate and baseline digests, requirement and scenario catalogue versions, policy digest, selected mandatory and advisory scenarios, reason codes, environment profile, estimated resource class, adapter, seed, retry policy, dependencies, timeout, expected evidence and exclusions. Freeze plan before running; changes require re-evaluation. Track expected versus discovered versus executed tests and results, including empty-run failure.

### Parallel execution

Use existing CI matrix or bounded local workers; shard by stable scenario ID and environment/resource isolation. Do not run conflicting tests against a shared account, queue or data partition. Use unique correlation IDs, synthetic data, isolated namespaces and cleanup hooks. Merge shards idempotently by run/scenario/attempt, reject duplicates/conflicts/missing shards and preserve every first attempt. No database or custom orchestration service.

### Flakiness and retries

Classify PASS, FAIL, FLAKY, SKIPPED, NOT_RUN, TIMEOUT, INFRA_ERROR, UNSUPPORTED and NOT_APPLICABLE explicitly. Passing after retry is flaky, not clean pass. Mandatory flaky tests block by default unless specifically approved policy and compensating evidence permit a review disposition. Preserve all attempts and root cause. Bound retries and quarantine only under owner approval, expiry and replacement coverage. Never silently weaken an assertion to improve stability.

### Environment and data fidelity

Record real vs simulated components, contract versions, image/artifact digests, config hash, dependency versions, environment identity, data seed, topology, runtime/resource class and relevant feature flags. Do not claim full E2E when mandatory stages are mocked or unavailable. Validate environment readiness and representative settings before execution. Use test-only data and authorised adapters.

## 11 | Resilience, performance and operational qualification

Release confidence includes failure paths and recoverability

### Resilience catalogue

Support adapter-driven controlled scenarios: downstream timeout/rejection, duplicate/out-of-order responses, restart, replay, failover, dependency outage, backpressure, connection loss, partial completion and recovery after ambiguous acknowledgement, where applicable. Use approved test environments and controlled fault tools; never inject faults into production by default. Enforce isolation, timeouts, cleanup and emergency stop.

### Recovery evidence

Verify expected state after failure, recovery time and data-loss objectives, reconciliation, duplicate prevention, eventual completion and consistency after restart/replay. Record actual observed checkpoint, duration, residual discrepancies and evidence. Application/domain owners define tolerances and critical invariants. No fixed universal RTO/RPO; apply the approved per-application requirement.

### Performance gates

Retain current performance checks; distinguish functional E2E elapsed time from representative load/latency qualification. Define approved workload, concurrency, data mix, warm-up, sample count, duration, resource/environment class and thresholds (p50/p95/p99, throughput, errors, CPU/memory, queue backlog where applicable). Compare only equivalent environments; flag insufficient samples and resource mismatch. Mandatory unavailable measurement is not a pass.

### Operational readiness

Integrate existing approved security, dependency, SBOM/provenance, deployment health, monitoring/alerting, runbook, migration, rollback and compatibility evidence via adapters. Verify schema migrations and rollback/roll-forward strategy where applicable. Avoid building duplicate scanners or monitoring systems. For production synthetic tests use approved read-only or controlled synthetic transactions, never uncontrolled real customer data.

### Progressive promotion

After GO and normal change approval, deploy exact artifact using existing canary/rolling strategy where supported; validate post-deploy checks and existing monitoring signals. A post-deploy failure stops further promotion and triggers the approved rollback/roll-forward process; do not automatically roll back data migrations without a safe plan. RCF provides evidence and decision, not a privileged autonomous deployment agent.

## 12 | Trusted evidence and release passport

Qualify the exact artifact, not merely a commit or a test report

**Figure 5. Artifact-bound evidence and independent promotion verification**

```text
Trusted build → artifact digest + release manifest
↓ immutable candidate
Test environment manifest | Scenario / oracle digest | Policy / knowledge digest
↓ | ↓ | ↓
Trusted runner results + observations + evidence attestations
↓ validate completeness, identity, freshness and source
Release passport: verdict, scope, evidence, exceptions, expiry
↓ deployment independently verifies digest and eligibility
Exact artifact eligible | Changed / expired: requalify | Invalid / missing: block
```

### Evidence contract

Include run/attempt/scenario/criterion/control IDs, candidate source revision and artifact digest(s), deployed environment and dependency manifest digest, test/oracle/requirement/policy/knowledge versions, execution identity, time, seed, status, actual vs expected, evidence links, content hashes and trusted attestation reference where required. Hashes alone do not prove provenance.

### Trust and portability

Generate verification decisions outside candidate code control; use approved signing or attestations, existing CI artifact retention, no database. Bind the passport to exact deployable artifact set and policy, environment applicability, validity and approvals. Recheck freshness and revocation at promotion. Never reuse evidence after relevant artifact/config/dependency/requirement/oracle change without approved equivalence proof.

## 13 | Decision engine, score and reports

Mandatory failures override all confidence scores

### Verdict contract

GO means every applicable mandatory release obligation has valid evidence and passed, and required review dispositions are resolved; normal deployment/change approval remains. NO-GO means enforced control failed, mandatory proof missing/invalid, policy invalid, execution incomplete or unauthorised bypass. REVIEW is pending independent decision and nonzero until resolved. Keep existing GO/NO-GO consumers compatible through an explicitly versioned mapping; never map REVIEW to GO.

### Proposed process exit codes

0 GO; 10 NO-GO (enforced control/evidence failure); 20 pending REVIEW; 30 invalid configuration or policy; 40 environment/adapter/infrastructure failure; 50 internal/report error. All nonzero values fail the required qualification/promotion job. Always write reports before returning where possible; report write failure is nonzero. A separate advisory shadow run can report would-be verdict, but cannot satisfy enforced promotion.

### Score and RAG

Preserve existing 0–100 score and RAG presentation as informational indicators, with transparent documented formula, versioned weights and denominator. Show mandatory control outcomes separately. No score or weighted average may compensate for a blocking failure. RAG cannot be green when mandatory evidence is incomplete. Do not label a score as statistical probability of safe release.

### Report content

Retain HTML/email, Markdown and JSON outputs; add machine-readable decision.json, plan.json, coverage report, evidence manifest and release-passport.json. Include exact candidate, environment, policy, requirement coverage, critical failed/missing obligations, test discovery and attempts, oracle violations, evidence trust, regressions, resilience/performance outcomes, exceptions, residual risks, next action and links to detailed artifacts. One-page reviewer summary plus details.

### Exceptions and notification

Exceptions require independently approved control-specific scope, candidate digest, reason, risk, compensating controls, approver, expiry and policy version. Non-waivable controls always block. Keep original finding visible. Email/notification is optional and must not mask gate failure; use existing approved notification tooling, redact sensitive details and avoid mandatory SMTP dependency. A successfully sent report is not a passed release.

### Example

A candidate reports 98% overall coverage but one mandatory duplicate-side-effect scenario failed and one mandatory recovery result is missing. Verdict is NO-GO, exit 10, promotion stopped. After remediation, rerun applicable tests against the new artifact and obtain new passport; never edit the prior report.

## 14 | CLI, Maven and GitHub pipeline integration

Run the same evaluator locally, in builds and in release promotion

### CLI proposal

rcf init; rcf doctor; rcf catalog validate; rcf plan --candidate manifest.json --profile release; rcf execute --plan plan.json; rcf evaluate --plan plan.json --evidence evidence/ --mode enforce; rcf verify-release --passport release-passport.json --candidate manifest.json; rcf explain; rcf report. Support one convenience qualify command. Preserve current library/hook entry points and version flags. Actual commands to be confirmed during discovery.

### Generic shell pipeline (illustrative)

set -eu
rcf catalog validate --profile release
rcf plan --candidate manifest.json --profile release --out plan.json
rcf execute --plan plan.json --out evidence/
rcf evaluate --plan plan.json --evidence evidence/ --mode enforce
# Publish reports in an always/finally hook without masking nonzero exit.
# On execution failure, trusted wrapper still evaluates partial evidence
# and retains original failure status. Deployment verifies the passport.

### Pipeline design detail

Use a trusted wrapper to capture execution status and always evaluate/report partial outcomes, propagating a nonzero exit on execution or gate failure. Ensure cancelled or missing required jobs cannot produce GO. Never use continue-on-error, allow_failure or || true for enforced controls. Use protected CI configuration and trusted artifact handoff. Release promotion independently verifies passport against actual candidate and current policy; no deployment if missing or invalid.

### GitHub example (illustrative consumer)

jobs:
  qualify:
    uses: ORG/approved-ci/.github/workflows/rcf.yml@PINNED_SHA
    with:
      profile: release
  promote:
    needs: qualify
    uses: ORG/approved-ci/.github/workflows/promote.yml@PINNED_SHA
# Protected reusable workflows resolve trusted artifact and policy,
# always upload reports, verify passport and require approvals.

### Maven and generic compatibility

Existing test-scope hooks continue to collect scenario evidence. Enforce mode must fail Maven via test/build failure or independent release CLI step. Candidate skip flags, removed hooks or POM changes must not bypass independently protected release qualification. Gradle, Jenkins, GitHub and other pipelines invoke the same standalone contract; consume existing runner outputs. Do not require GitHub Actions when enterprise CI uses another approved platform.

## 15 | Git-backed learning and AI-agent productivity

Improve repeatability and reduce rework without any LLM in RCF

### Reuse AIPDLC engineering memory

Consume the same protected Git-backed approved patterns and applicability/control mappings. Store stable failure pattern IDs, source reference, root cause, approved guidance, trigger tags and required regression obligations. Existing repository defect Markdown is migrated through the shared learning process, not duplicated into RCF. Restricted records remain access-controlled; shared patterns are sanitised.

### Deterministic recurrence selection

Match actual component/contract/config changes, risk and dependency map against approved learning applicability. Include all mandatory regression scenarios irrespective of advisory ranking. Verify actual scenario and oracle execution. Missing or failed required regression is NO-GO. A pattern match is a reason to test, not automatic proof of a defect.

### Before implementation and release

Coding agents retrieve a concise prevention context through AIPDLC CLI, use existing scenario templates and oracle definitions, then run risk-selected RCF locally if available. Refresh when change scope expands. CI independently recomputes applicability and executes required tests. Agent-produced test reports are advisory unless independently verified.

### Learning from failures

Confirmed defect or adjudicated test failure becomes a proposed Git record with reproducible scenario, root cause, affected components, negative drill and preventive control. Owners approve classification and scope; independently reviewed Git PR publishes updated knowledge. No automatic model extraction, no automatic oracle weakening, no AI self-approval. A test infrastructure failure is not automatically a product defect.

### Cost and effectiveness

Measure comparable agent rework, scenario generation effort, reviewer time, recurrence, execution duration and false positive rate. Deterministic model/pairwise/property generation may reduce manual test authoring; no promise of quantified ACU savings. Existing agents can use the outputs without RCF needing to call a model.

## 16 | Governance, security and acceptance tests

Enterprise pilot must prove fail-closed behaviour and portability

### Policy hierarchy

Reuse protected enterprise/domain/application policy packs and shared exception governance. Application may strengthen but never weaken mandatory controls. Pin schema, gate and policy versions; validate inheritance, conflicts, missing references, unknown adapter and expiry. Distribute approved Git or artifact bundles and verified cache within allowed freshness. No new database or runtime service.

### Threat model

Candidate can tamper with test data, reports, oracle, threshold, requirement denominator, runner script, environment configuration or evidence; also consider stale/cross-release proof, forged attestation, missing shards, untrusted subprocesses, credentials and restricted payload leakage. Use protected policy, independent evaluator, isolated workers, bounded time/resources, safe paths, no privileged candidate credentials and approved provenance verification.

### Mandatory negative tests (part A)

1. Enforced oracle failure returns nonzero. 2. Missing mandatory scenario blocks. 3. Zero discovered tests cannot GO. 4. Skipped/flaky mandatory obligation is unsatisfied. 5. Coverage denominator cannot shrink through PR edits. 6. Candidate expected-output tampering is detected. 7. Unapproved scope exclusions fail. 8. Invalid/stale/cross-artifact evidence rejected. 9. Missing/duplicate/conflicting shard rejected. 10. Unsupported mandatory adapter fails.

### Mandatory negative tests (part B)

11. Unobserved forbidden event with incomplete telemetry cannot pass. 12. Incorrect order, duplicate effect and invariant violation detected. 13. Baseline trace normalisation does not mask business divergence. 14. Fault/replay case detects incorrect recovery. 15. Insufficient performance samples cannot satisfy mandatory threshold. 16. Invalid environment or wrong deployed digest blocks. 17. High score cannot override failure. 18. Expired/self-approved exception rejected.

### Pipeline and compatibility tests

19. Maven or independent release CLI fails on NO-GO. 20. GitHub promotion blocked by required job and invalid passport. 21. Always-upload preserves failure. 22. Cancellation/missing required stage cannot pass. 23. Changed artifact/config invalidates applicable proof. 24. Legacy unannotated rows execute as before, but do not count as mandatory proof. 25. Existing report consumers compatible. 26. Non-Java reference uses same contracts. 27. Existing AIPDLC remains functional. 28. No database/model dependency. 29. Valid candidate yields GO with normal approvals separate.

## 17 | Delivery roadmap and enterprise adoption

Incremental work packages; measurable exit criteria

### WP0 — Assessment

Inventory source and tests, validate current report and verdict semantics, baseline coverage and runtime, identify consumers and actual CI trust boundary. Deliver gap matrix, target architecture and threat model. Exit: reviewed baseline and approved prioritised backlog.

### WP1 — Trusted build-blocking qualification

Harden mandatory outcomes, evidence completeness, coverage denominator, report compatibility and nonzero exits; integrate protected required release step. Exit: intentional failure and missing evidence demonstrably stop promotion; proof reports survive failures.

### WP2 — Portable core and catalogue

Generic contracts and adapter SPI, preserve existing Cucumber/JUnit facade; structured criterion mapping, portable CLI, non-Java reference; migration tests. Exit: two distinct stacks use same evaluator with no core domain changes.

### WP3 — Risk, oracles and learning

Deterministic test planning, traceability, protected oracle catalogue, model/boundary generation, recurrence mapping to shared Git knowledge and cross-component regression. Exit: changed risk produces explained mandatory plan; historical defect reintroduction fails.

### WP4 — Resilience and release passport

Environment fidelity, shard aggregation, failure injection, performance, contracts, artifact provenance and promotion verification. Exit: exact artifact qualified; wrong artifact or stale proof blocked. Add optional Playwright only where coverage gaps justify it.

### WP5 — Enterprise rollout

Self-service configuration, starter policy and adapters, onboarding runbook, support ownership, exception process, upgrade and rollback. Pilot contrasting applications, shadow as non-required calibration, prove negative drills, then protected enforcement. Reuse existing infrastructure. No new services or models.

### Metrics and success criteria

Track applicable criteria verified, mandatory failure and missing evidence rate, defect escapes and recurrences, change failure rate, time to qualify, p50/p95 duration, flaky rate, scenario maintenance, false positives, onboarding time and agent rework. Use existing CI reports and Git history; no new data store. Do not fabricate targets or claim regulatory compliance. Record actual measurements and limitations.

## 18 | Onboarding example and final instructions

Configuration only where existing adapters cover the required controls

### Illustrative application profile (YAML)

schemaVersion: 1
applicationId: EXAMPLE-APP
policyPack: enterprise-standard@PINNED_VERSION
requirementCatalog: requirements/catalog.yml
scenarioCatalog: scenarios/catalog.yml
adapter: existing-test-runner
releaseProfile: critical-service
knowledgePack: approved-knowledge@PINNED_VERSION
# Trusted policy determines required controls and allowed overrides.
# Candidate config alone cannot reduce mandatory applicability.

### Suggested repository layout

.rcf/application.yml; requirements/catalog.yml; scenarios/catalog.yml or existing Markdown rows; oracles/; contracts/; tests/; architecture/impact-map.yml; AGENTS.md. Use protected source for approved catalogues and policy, existing CI artifacts for evidence, no committed run logs or secrets. Existing country-specific files remain supported via resolver adapter.

### Required deliverables

Source-backed current-state assessment, architecture and threat model, schema and SPI definitions, generic core enhancements, compatible runner facade, portable CLI, policy packs, risk planner, oracle and coverage controls, evidence/passport, Git memory integration, example apps, build/promotion examples, automated positive/negative acceptance tests, real benchmark and failure proof, migration/rollback guide, governance/runbook and final verified-versus-proposed implementation report.

### References to verify during implementation

Playwright retries: https://playwright.dev/docs/test-retries ; GitHub workflow syntax: https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax ; Artifact attestations: https://docs.github.com/en/actions/concepts/security/artifact-attestations . These are optional implementation references; use only approved tools and supported deployment features. No compliance certification implied.

### Final execution instruction

Start WP0. Reuse working capabilities, prioritise trustworthy release enforcement and evidence, and implement only authorised work packages. Report actual tests, gaps, unsupported controls and residual risks. Never suppress mandatory failures, replace independent oracles with implementation-derived expectations, or introduce a database/LLM. The objective: prove the right requirements, the right behaviour, the right artifact and the right release decision.

