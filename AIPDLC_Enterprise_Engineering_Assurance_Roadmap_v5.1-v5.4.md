# AIPDLC — Enterprise Engineering Assurance Platform
## Enhancement roadmap v5.1–v5.4: knowledge-driven, risk-aware, proof-based engineering

**Status:** Proposed design and implementation backlog | **Date:** 7 December 2026  
**Audience:** Enterprise engineering, application owners, architecture, security, CI/CD platform teams and AI-assisted development teams.

This plan extends, rather than replaces, the existing AIPDLC gate and the following documents:

- [AIPDLC v5.0 engineering handbook](AIPDLC_v5_OKF_Enterprise_Engineering_Handbook.pdf) — historical architecture baseline.
- [Official OKF Skills Integration Plan, revision 1.1](AIPDLC_v5_OKF_Official_Skills_Integration_Plan.md) — authoritative reuse-first amendment.
- [Devin Prompt Pack](AIPDLC_v5_OKF_Devin_Prompt_Pack.md) — master prompt and original development tasks.

The current source code and actual enterprise deployment have not been inspected for this document. All new capabilities are proposed; Task EA-00 must identify existing implementations, gaps and integration points before creating new components. Examples are synthetic and intentionally free of internal application details. Proposed release numbers and numerical targets are not committed delivery dates or measured results.

---

## 1. Executive summary

AIPDLC should become a common enterprise engineering assurance platform that protects human-written and AI-generated software alike. It should learn from verified historical engineering failures, determine which controls apply to a change, validate real execution evidence and prevent unauthorised bypasses.

The principal evolution is from a collection of static checks to a governed, reusable control system with a deterministic execution engine. Do not create twelve independent frameworks. Extend one shared control registry, applicability engine, executor interface, evidence contract, diagnostics and reporting layer.

### Non-negotiable constraints

- No new database, hosted LLM, vector store, embedding service or mandatory AI runtime.
- No mandatory central runtime service. Each application pipeline can execute locally from approved, pinned artifacts.
- All applicable mandatory violations and missing required proof must block the build using a non-zero exit code.
- Untrusted pull-request code cannot change the authority, execution or interpretation of mandatory controls.
- Preserve existing AIPDLC guards and Release Confidence Framework (RCF); do not duplicate their functions.
- Official OKF skills remain agent-side development tools. Deterministic scripts may execute in CI. Reuse official capabilities rather than reinventing them.
- Support offline/restricted-network runners, multiple languages and repository types, immutable inputs, least privilege, backward compatibility and controlled rollback.
- Never fabricate test evidence, approval, attestation, ACU savings, adoption figures or certification outcomes.
- Shared knowledge must be appropriately classified and authorised. No confidential application data in public documentation or unrestricted shared bundles.

## 2. Enhancement portfolio

| ID | Enhancement | Priority | Outcome |
|---|---|---|---|
| EA-01 | Gate Certification Test Kit | P0 | Prove the gate detects intentionally introduced violations |
| EA-02 | Anti-Bypass Guard | P0 | Prevent unauthorised weakening of controls and evidence |
| EA-03 | Evidence Provenance | P0 | Reject forged, stale, replayed or mismatched proof |
| EA-04 | Risk-Based Enforcement | P0 | Select additional checks based on deterministic change risk |
| EA-05 | Policy as Code / Control Registry | P0 | Versioned, independently governed reusable controls |
| EA-06 | Engineering Contract Registry | P1 | Publish and validate cross-service interface compatibility |
| EA-07 | Test Effectiveness Guard | P1 | Detect superficial tests and weak regression protection |
| EA-08 | Technical Debt Ratchet | P1 | Prevent new violations while progressively removing legacy debt |
| EA-09 | Cross-Repository Impact Guard | P1 | Identify affected downstream consumers without cloning every repo |
| EA-10 | Engineering Fitness Functions | P1 | Enforce measurable non-functional engineering obligations |
| EA-11 | Gate Performance Optimisation | P1 | Bound and reduce CI overhead safely |
| EA-12 | Engineering Governance Dashboard | P2 | Measure adoption, control effectiveness and waiver exposure |
| EA-13 | Multi-Repository Federation and Onboarding | P0 foundation / phased rollout | Reuse one gate across many repositories without core changes |

P0 means foundational or high priority; release sequencing still follows dependencies and security approvals.

## 3. Target architecture

```mermaid
flowchart TD
  DEV[Human developer / Devin / other agent] --> DISC[Official OKF consume and task discovery]
  KNOW[Approved enterprise / domain / project knowledge] --> DISC
  DISC --> PR[Implementation and test change]
  PR --> PROF[Repository profiler and change manifest]
  PROF --> RISK[Risk and cross-repository impact]
  POLICY[Protected policy, control registry and pinned versions] --> SELECT[Deterministic control applicability]
  KNOW --> VALID[Official OKF validation and scanning]
  VALID --> SELECT
  RISK --> SELECT
  SELECT --> GATE[Common AIPDLC execution engine]
  GATE --> ANTI[Anti-bypass and knowledge integrity]
  GATE --> ARCH[Architecture Drift Radar and contract checks]
  GATE --> TDD[TDD, defect recurrence and test effectiveness]
  GATE --> SEC[Security, quality and debt ratchet]
  GATE --> RCF[RCF test and fitness-function obligations]
  ANTI --> PROOF[Evidence Guard / trusted provenance]
  ARCH --> PROOF
  TDD --> PROOF
  SEC --> PROOF
  RCF --> PROOF
  PROOF --> DECIDE{All applicable mandatory controls satisfied?}
  DECIDE -->|Yes| PASS[Pass current gate stage]
  DECIDE -->|No| FAIL[Non-zero exit / block progression]
  DECIDE --> REPORT[Structured audit report / existing artifact store]
  REPORT --> METRICS[Static or existing-platform governance reporting]
  REPORT --> LEARN[Verified defect learning candidate]
  LEARN --> GEN[Official OKF generate / draft PR]
  GEN --> REVIEW[Independent review and approved release]
  REVIEW --> KNOW
  CERT[Gate certification suite] --> RELEASE[Approved gate and policy release]
  RELEASE --> GATE
```

**Separation of planes:**

| Plane | Responsibility |
|---|---|
| Authoring / developer plane | OKF generation and read-only consumption, optional agents, implementation planning, remediation, draft learning |
| Governance plane | Independent policy approval, control registration, waivers, knowledge releases, compatibility matrices and gate release certification |
| Enforcement plane | Trusted runner, explicit applicability, approved executors, evidence verification and deterministic decision |
| Release validation plane | Existing RCF executes applicable functional and non-functional scenarios; AIPDLC verifies proof at the appropriate stage |
| Reporting plane | Structured artifacts, existing authorised telemetry or static reports; no new database |

No LLM output establishes a mandatory PASS. A gate stage cannot report a required release obligation as satisfied merely because execution is planned for later; represent it as deferred to a separately protected release stage and prevent release until required proof exists.

## 4. Enterprise federation and zero-code onboarding (EA-13)

### Central distribution

Use one logical enterprise distribution with independently versioned modules: core engine, protected policy/control library, official OKF skills, shared knowledge and adapters. These may live in one repository initially; split only where ownership and release lifecycle warrant it.

```mermaid
flowchart TD
  CORE[Gate engine / CLI] --> DIST[Approved immutable artifact distribution]
  POL[Protected enterprise policy and control library] --> DIST
  SK[Official skills, validator and scanner] --> DIST
  DIST --> PAY[Domain knowledge and approved profiles A]
  DIST --> MKT[Domain knowledge and approved profiles B]
  DIST --> OTHER[Other domain profiles]
  PAY --> A[Application repo A / local CI]
  PAY --> B[Application repo B / local CI]
  MKT --> C[Application repo C / local CI]
  OTHER --> D[Application repo N / local CI]
  A --> OUT[Versioned reports in existing CI infrastructure]
  B --> OUT
  C --> OUT
  D --> OUT
```

Each repository supplies a small validated configuration, references a protected reusable CI workflow and optionally maintains local knowledge. Application configuration may select legitimate profiles but cannot remove mandatory policies or misrepresent critical capabilities. Derive criticality and restricted classifications from approved inventories; inspect actual manifests and changed paths to detect profile drift.

Illustrative repository:

```text
application/
  src/
  tests/
  AGENTS.md
  .aipdlc/config.yaml
  knowledge/index.md       # optional local knowledge
  .github/workflows/aipdlc.yaml
```

Illustrative configuration (adapt to existing schema):

```yaml
schemaVersion: "1"
application:
  id: example-service
  domain: example-domain
  technology: java
  buildSystem: maven
profiles: [java, messaging, microservice]
knowledge:
  enterprise: enterprise-engineering
  domain: example-domain
  local: knowledge/
distribution:
  release: "<approved immutable release>"
```

The trusted workflow resolves actual package and policy digests from protected configuration. Validate compatibility and integrity before execution. Do not fetch mutable main branches or install arbitrary dependencies during mandatory validation.

### Supported profiles and adapter contract

| Profile | Candidate checks |
|---|---|
| Java / Maven / Gradle / Spring Boot | Architecture rules, JUnit, dependency, concurrency, mutation testing |
| Python | Pytest, dependency, typing, architecture and equivalent mutation testing |
| JavaScript / TypeScript / React | Lint, dependency, unit, applicable accessibility and Playwright |
| Messaging services | Schema compatibility, idempotency, retry and recovery proof |
| Database migrations | Schema compatibility, migration and rollback validation |
| Infrastructure / Terraform / Kubernetes | Configuration, policy, security and deployment checks |
| Documentation-only | Knowledge conformance, links, provenance and policy review |
| Legacy / unsupported | Explicit supported controls and documented gaps; required unsupported control blocks |

Onboarding CLI: inspect, detect, preview, generate, validate, report and rollback. Never overwrite existing files silently. Reuse approved CI templates for GitHub Actions, Jenkins and other runners. Prove onboarding of representative profiles without modifying core code. Prefer automated upgrade PRs, canary repositories and approved rollout rings. Keep centrally tracked compatibility manifests and approved rollback versions in Git/artifacts.

### Cross-repository learning

```mermaid
flowchart LR
  A[Repo A: verified defect and regression] --> G[okf-generate: draft concept]
  G --> R[Independent review and classification]
  R --> C[Approved reusable control and knowledge release]
  C --> B[Repo B: applicable prevention check]
  C --> N[Repo N: applicable prevention check]
  B --> E[Actual pass / fail proof]
  N --> E
```

Do not share confidential root causes, payloads or code outside authorised boundaries. Generalise reusable patterns with source references that respect access control. Local project knowledge remains local where required.

## 5. Gate Certification Test Kit (EA-01)

**Problem:** running the gate does not prove that it detects the defects it claims to detect.

**Design:** establish independent, synthetic fixture repositories and expected-result manifests. Each control has at least a valid case and an intentionally violating case; add near-boundary, unavailable dependency and malicious-input cases. Test the actual packaged CLI/workflow, not only mocks of internal methods. Compare expected and actual control IDs, severities, applicability, diagnostic classes and exit codes.

```mermaid
flowchart LR
  F[Valid and deliberately invalid fixtures] --> G[Packaged gate under test]
  G --> E[Actual reports and exit status]
  O[Independently maintained expected outcomes] --> C[Compare expected vs actual]
  E --> C
  C --> D{All required cases correct?}
  D -->|Yes| R[Eligible for independent release approval]
  D -->|No| B[Block gate release]
```

Fixture matrix:

- Missing mandatory test, failing regression and disabled regression.
- Forbidden dependency and incompatible schema.
- Tampered policy, severity downgrade, unauthorised suppression and expired waiver.
- Forged evidence, stale receipt, incorrect commit and missing executor.
- OKF malformed metadata, required bundle unavailable, unsafe paths and forged approval.
- Valid code, valid approved waiver, unrelated change and expected non-applicability.
- Unsupported required adapter, timeout and corrupted report.
- Cache poisoning, runner failure and workflow bypass attempts in controlled fixtures.

The expected oracle must be protected independently of the implementation. Detect both false negatives and false positives. A required fixture mismatch blocks release of the gate/control package, not merely a warning. Record coverage by control and threat, not just code coverage. Use safe synthetic test environments.

**Acceptance:** actual red/green execution logs; full mandatory-control fixture coverage; failure of the gate's own release when a required case is missed; repeatable compatibility tests across supported profiles; independent approval and documented rollback.

## 6. Anti-Bypass Guard (EA-02)

**Threat model:** an agent or developer attempts to make the build green by changing enforcement instead of fixing the implementation. An untrusted PR must not control the trusted decision.

| Change | Required handling |
|---|---|
| Disable a mandatory guard or change required status checks | Block unauthorised change |
| Reduce a protected coverage or security threshold | Block unauthorised downgrade |
| Delete mandatory regression or mark disabled/ignored | Block unless approved equivalent replacement and proof |
| Add suppression or exclude paths/packages | Check scope, authority and explicit policy |
| Modify CI workflow, gate binary, policy pin or adapter | Independently verify trusted version; require protected approval |
| Change severity, baseline or waiver | Reject unauthorised or expired change |
| Reuse evidence, omit required check or falsify report | Fail closed |

Implementation:
- Compare PR/base and effective configurations, including renames, deletions, test skip markers, exclusion patterns, build profiles, workflow paths and generated artifacts. Treat a heuristic suspicious finding as a review requirement unless a deterministic protected policy makes it blocking.
- Run gate and policy from independently controlled artifacts, never an attacker-modifiable binary or registry from the same PR.
- Require the authoritative workflow's status at merge/release, using platform-supported protected workflows/rulesets, branch protection and independently administered approval. Prevent replacement with a same-named untrusted status where the platform supports identity binding.
- Minimise runner privileges, isolate untrusted code, do not expose signing credentials or secrets to PR jobs. Avoid unsafe privileged execution of untrusted pull-request code.
- Record control ID, old/new values, affected scope, policy origin, approval reference and remediation.
- Support valid time-limited exceptions through protected approval, not app-owned flags.

OpenSSF Scorecard practices can inform CI/workflow hardening; evaluate existing enterprise tooling instead of rebuilding scanners.

**Acceptance:** a controlled negative test proves that modifying application-owned gate settings cannot bypass an independently enforced required check; valid authorised changes work; baseline/waiver manipulations fail; no secrets exposed.

## 7. Evidence Provenance (EA-03)

Extend Evidence Guard rather than creating a second evidence system. Adopt existing approved SLSA/in-toto-compatible provenance mechanisms where appropriate; evaluate capabilities and threat model before introducing new signing infrastructure. A checksum by itself is integrity, not proof of identity or execution.

Illustrative versioned evidence envelope:

```json
{
  "schemaVersion": "1",
  "repositoryId": "example-service",
  "sourceCommit": "<immutable-source-revision>",
  "buildId": "<trusted-run-identity>",
  "controlId": "REGRESSION-001",
  "policyDigest": "<sha256>",
  "knowledgeDigest": "<sha256>",
  "executorDigest": "<sha256>",
  "environmentDigest": "<sha256>",
  "inputDigest": "<sha256>",
  "evidenceDigest": "<sha256>",
  "result": "PASS",
  "issuedAt": "<UTC-time>",
  "attestationRef": "<trusted-reference>"
}
```

Use authenticated CI identity, trusted runner outputs, immutable artifact references and approved signature/attestation verification. Bind the receipt to repository, current commit, run, control, policy, knowledge, executor, environment and relevant inputs. Validate issuer and intended scope; reject untrusted or revoked identities per enterprise policy. Separate signing authority from untrusted workloads. Check expiry or freshness where required. Do not silently reuse proof across builds.

Integrate OKF Attested Computation only for applicable sanctioned computations. Use approved runtime, typed parameters, executor and independent deterministic attester; never run arbitrary bundle code. Suppress failed-attestation values in consumer output, report the reason and block mandatory proof. Ordinary knowledge and established trusted test-runner outputs need not be converted into attested computations unnecessarily.

**Acceptance:** real valid proof passes; edited result, wrong repository/commit, stale or replayed receipt, wrong executor, missing proof, invalid signature and timeout fail. Report exact failure reasons without leaking secrets. Test authorised evidence reuse only when every relevant immutable input and policy matches.

## 8. Risk-Based Engineering Enforcement (EA-04)

**Principle:** risk adds controls; it never removes an otherwise mandatory baseline.

```mermaid
flowchart TD
  X[Change manifest: paths, old/new components, dependencies] --> R[Deterministic risk classification]
  P[Trusted repository criticality and capability profile] --> R
  K[Approved risk rules and OKF references] --> R
  R --> B[Unconditional enterprise baseline]
  R --> A[Additional risk-based obligations]
  B --> U[Union of mandatory obligations]
  A --> U
  U --> G[Execute / verify proof]
```

Use approved factors: application criticality, data sensitivity, public exposure, financial or security impact, affected component, schema/contract changes, dependency upgrades, blast radius and change type. Derive from trusted metadata and actual diff, not AI confidence. Conservative handling of unknown classification or dependency impact; require review or fail where a mandatory determination is impossible.

Illustrative prototype scores only (not calibrated):

| Change | Example score / 100 | Additional checks |
|---|---:|---|
| Documentation | 5 | Knowledge and documentation validation |
| Unit tests | 20 | Test integrity and anti-bypass |
| Business logic | 55 | Architecture, TDD and regression |
| Database schema | 75 | Compatibility, migration, rollback |
| Payment processing | 85 | Idempotency, state transitions, recovery, contracts |
| Authentication | 95 | Security, authorisation, negative tests, independent review |

Use explicit categories or scores only if approved and tested. No automatic exemption for a low score or small diff. Report reason codes, selected controls, non-applicability reasons, unknowns and policy version. Test boundaries, renamed files, mixed-risk changes, missing metadata and attempts to misclassify security-sensitive code.

**Acceptance:** identical immutable input and evaluation time yield same obligations; high-risk change triggers extra tests; low-risk change retains baseline; missing metadata cannot silently bypass a mandatory control.

## 9. Policy as Code and reusable control registry (EA-05)

Represent protected policy separately from advisory OKF knowledge. Evaluate approved existing policy engines (e.g., local OPA/Conftest) before inventing another language; no mandatory policy server. Extend existing AIPDLC conventions and avoid introducing OPA if current deterministic policy implementation already satisfies needs.

Illustrative control record:

```yaml
id: RESILIENCE-001
version: "1.0"
name: Bounded retry validation
severity: BLOCKER
owner: platform-engineering
applicability:
  capabilities: [messaging, dependency-recovery]
knowledge: [DEF-RETRY-001, ARCH-RESILIENCE-003]
executor:
  type: approved-static-analysis
  rule: bounded-retry
evidence:
  required: true
lifecycle:
  status: active
```

Registry fields: ID, version, owner, status, trusted origin, severity, applicability, approved executor ID and version, timeout, evidence schema, stage, dependencies, remediation and optional knowledge links. Define precedence enterprise > domain > project for mandatory constraints, allowing lower scopes to add or strengthen them. Reject conflicts that cannot be resolved by approved rules. Only protected policy may select executable code. No free-form shell commands from application YAML.

Policy lifecycle: draft, tested, independently reviewed, shadow, approved release, canary, enforce, deprecated. Use pinning, signed/approved artifacts, policy tests and compatibility checks. Waivers are narrowly scoped, time-limited, independently approved and audited with risk owner and compensating controls. Unknown or expired mandatory waivers fail closed.

**Acceptance:** deterministic policy resolution, independently protected policy distribution, no silent downgrade, testable rule changes, stable diagnostics and backward-compatible schema migration.

## 10. Engineering Contract Registry (EA-06)

Publish versioned, immutable contract artifacts in existing approved repositories/artifact storage. Support applicable OpenAPI, AsyncAPI, Protobuf, Avro, shared DTOs, message schemas, event semantics and database migration contracts. Do not add a registry service or database just for AIPDLC.

Contract manifest includes provider ID, version/digest, compatibility mode, contract type, consumers, owner, release/deprecation metadata and test evidence references. Distinguish backward/forward/full compatibility, wire vs semantic changes and explicitly supported consumers. A schema diff is not sufficient to prove business semantic compatibility.

Provider PR checks candidate contract against supported released versions and required consumer expectations. Consumer PR validates dependency pin and contract assumptions. Use approved compatibility tools and consumer-driven contract tests where available. Coordinate compatible evolution, deprecation and controlled migration; incompatible required changes block unless approved migration plan and corresponding release policy permit progression.

**Acceptance:** synthetic breaking field/schema change blocked, additive compatible change accepted when appropriate, required consumer unknown reported, supported versions tested, contract manifest pin verified. No cloning all repos per PR.

## 11. Test Effectiveness Guard (EA-07)

High coverage alone does not prove that tests detect regressions. Example: 95% line coverage and 32% mutation score is possible; these are illustrative values, not actual metrics.

Integrate approved language-specific mutation tools (e.g., PIT for Java) and existing test framework output. Evaluate changed-code coverage, assertions, disabled/ignored tests, critical negative scenarios, boundary tests and known-defect reproduction. Static assertion/mocking heuristics should be advisory unless a precise approved policy applies; avoid simplistic assertion-count gates.

For critical known defects, show red/green reproduction using the original faulty behaviour or controlled mutation where practical. Validate selected tests actually run. Mutation score denominator, equivalent mutants, timeouts, exclusions and surviving mutants must be transparent. Run costly checks selectively by risk and stage, with bounded execution budgets and approved baseline. Do not report timeout as pass or inflate scores by dropping cases. Reuse RCF rather than adding competing scenario generation.

**Acceptance:** meaningless test fixture does not satisfy applicable mandatory regression obligation; disabled critical test blocked; meaningful regression detects injected fault; mutation results reproducible with tool/version and scope recorded; false positives reviewed.

## 12. Technical Debt Ratchet (EA-08)

Legacy repos may be unable to satisfy all modern standards immediately. Use an independently approved baseline of existing eligible findings, protected from app PR changes. Prevent new or worsened violations and progressively shrink the baseline.

| Scenario | Decision |
|---|---|
| Existing approved, unexpired eligible debt | Permit with recorded exception/baseline |
| New or worsened unauthorised debt | Fail |
| Existing finding fixed | Remove after verified protected baseline update |
| Fixed issue reintroduced | Fail |
| Baseline edited to conceal new findings | Fail |
| Non-waivable mandatory security/control violation | Fail regardless of baseline |

Store baseline in version-controlled protected files. Use stable finding fingerprints with documented rename/movement matching and tool-version migration strategy. Avoid simple count-only comparison (one fixed issue cannot offset a new unrelated critical finding). Require owner, creation time, expiry/review date, category, scope and remediation plan. Do not automatically expand or reset the baseline on upgrade. Independent approval for exceptions, audit history and controlled rollbacks.

Illustrative debt trend: 100 → 100 → 85 → 85 → 65 → 45. No actual measured reduction implied.

**Acceptance:** old eligible finding accepted, new finding fails even if total count unchanged, moved finding handled correctly, expired entry fails where required, fixed issue cannot reappear, baseline tampering rejected.

## 13. Cross-Repository Impact Guard (EA-09)

Complement requirement impact analysis at implementation time; avoid duplicating a requirement-analysis agent. Use published dependency/contract manifests and protected repository/capability mapping. Detect actual changed public APIs, DTOs, events, shared libraries, database contracts and consumer-facing semantics.

```mermaid
flowchart TD
  P[Provider PR / actual changed contract] --> D[Deterministic impact resolver]
  M[Versioned dependency and consumer manifests] --> D
  D --> C1[Consumer A obligations]
  D --> C2[Consumer B obligations]
  D --> CX[Unknown / stale dependency gap]
  C1 --> R[Compatibility and contract proof]
  C2 --> R
  CX --> Q[Review or block per mandatory policy]
  R --> G[AIPDLC decision]
  Q --> G
```

Resolve bounded transitive relationships, handle cycles and stale manifests, report provenance and reason for each impacted consumer. Use published artifacts to run required tests or request protected downstream verification; do not trust developer-declared success. Model explicit missing information. Publish a machine-readable impact report for RCF and release coordination. No whole-estate cloning or model invocation on each PR.

**Acceptance:** provider incompatible change identifies actual affected consumers and blocks required compatibility failure; unrelated change avoids needless obligations; stale/unknown mandatory dependency cannot silently pass; deterministic impact graph and versioned inputs.

## 14. Engineering Fitness Functions (EA-10)

Architecture governance should include measurable quality attributes, not only structural dependency rules.

| Function | Illustrative measurement |
|---|---|
| Latency | Approved percentile threshold under defined workload |
| Throughput | Sustained TPS under documented conditions |
| Recovery | Approved RTO and RPO / replay integrity |
| Resource efficiency | Bounded memory growth, CPU or allocation budget |
| Resilience | Behaviour under dependency outage, retry exhaustion, restart |
| Architecture | Prohibited dependencies and layering |
| Concurrency | Single-writer or other applicable architecture invariant |
| Data integrity | Message loss, duplication and reconciliation under tested scenarios |
| Security | Required scanner and runtime test evidence |

Thresholds must be service-specific and approved; do not impose synthetic TPS/RTO limits across all teams. Define measurement contract, workload, environment, dataset, sample size, warmup, duration, test tool, threshold, tolerance and evidence freshness. RCF runs applicable performance, resilience, model/data-driven, chaos and browser tests; AIPDLC selects obligations and validates evidence. Heavy tests may be release-stage requirements, not necessarily every PR, but release cannot pass without them.

**Acceptance:** approved valid run passes, breached threshold fails at required stage, wrong environment or workload cannot satisfy proof, missing evidence blocks, unrelated repo avoids irrelevant checks.

## 15. Gate Performance Optimisation (EA-11)

At 1,000 repos × 10 builds/day × 3 extra minutes, overhead is 30,000 minutes = 500 aggregate CI execution hours/day (125,000 hours over 250 working days). This is illustrative arithmetic, not measured cost or elapsed wall-clock time.

Optimise only after baseline measurement:
- Profile each stage: startup, artifact provision, OKF validate/scan, policy resolution, executors, evidence/reporting.
- Reuse pinned bundles locally; incremental analysis with complete change detection; deterministic parallel execution of independent controls with bounded worker pool.
- Deduplicate obligations and avoid repeated identical approved execution.
- Cache only when policy permits and relevant immutable inputs match: source/affected content and dependencies, policy, knowledge, tool/executor, environment, parameters, test selection and freshness requirements.
- Protect cache namespace and integrity against untrusted PR writes. On corruption or cache uncertainty recompute; never default to pass. Do not skip mandatory proof to meet a latency budget.
- Use clear timeout classification, deterministic report ordering and configurable resource limits.
- Benchmark 100, 1,000, 10,000 and 50,000 synthetic knowledge concepts and representative repo profiles. Measure cold/warm p50/p95/p99 latency, CPU, peak memory, cache hit rate, failure rate and aggregate compute. Report hardware/runtime, repeat counts and actual evidence.

Set performance budgets after pilot baseline; example proposed goal: keep fast deterministic gate overhead at p95 <= 30 seconds excluding declared heavy RCF/test execution, subject to evidence and existing pipeline requirements.

**Acceptance:** cached/uncached decisions identical for equivalent inputs; mutation of any required cache-key input invalidates reuse; cache poisoning rejected; parallel and serial outcomes equivalent; benchmark and rollback evidence available.

## 16. Engineering Governance Dashboard (EA-12)

Produce a stable JSON report per run, plus existing human-readable diagnostics and compatible SARIF/JUnit output where semantically appropriate. Store in existing CI artifacts or approved telemetry. Generate static HTML or aggregated summaries from authorised artifact sources; no additional database or hosted LLM. Define retention, access control, pagination, redaction and aggregation scope. Avoid central collection of sensitive payloads or source content.

Illustrative dashboard fields:
- Repositories onboarded, eligible estate denominator, profile and version distribution.
- Gate pass/fail/error rates, mandatory control execution completeness, bypass attempts and false-positive rates.
- Verified known-defect recurrences detected; do not count every finding as a prevented production incident.
- Escaped defects / gate misses from verified incident reviews.
- Median/p95 overhead, compute hours, cache effectiveness, onboarding duration.
- Active, expired and soon-to-expire waivers; technical debt trend.
- Knowledge provenance/freshness, migration completeness and approved reusable controls.
- Actual comparable Devin ACU, development duration, PR rework and human review effort where available.

Illustrative UI only: 1,240 onboarded repositories, 94.2% pass rate, 127 recurrence findings, 18s median overhead, 23 active waivers, 3,850 concepts. These are synthetic values, not adoption results.

Report denominator, time window, missing data, duplicate handling, gate version and aggregation method. Avoid optimising teams merely for pass rate: a gate that detects defects may initially fail more often. Use trends and independent review.

**Acceptance:** schema versioning, valid aggregate counts against fixture data, duplicate handling, redaction, explicit missing coverage and reproducible static report; no fabricated metrics.

## 17. Shared execution and decision contract

Illustrative logical interfaces, adapted to existing language and build system:

```text
RepositoryProfiler.inspect(repository, base, head) -> ChangeContext
PolicyLoader.load(trustedRelease, evaluationTime) -> EffectivePolicy
KnowledgeAdapter.validateAndDiscover(pinnedBundles) -> KnowledgeContext
RiskAssessor.classify(changeContext, effectivePolicy) -> RiskResult
ImpactResolver.resolve(changeContext, contracts) -> ImpactResult
ApplicabilityResolver.resolve(allContexts) -> ControlObligations
ControlExecutor.execute(approvedControl, immutableInputs) -> RawResult
EvidenceVerifier.verify(rawResult, expectedContext) -> VerifiedResult
GateDecision.evaluate(obligations, verifiedResults, trustedWaivers) -> Decision
Reporter.emit(decision, trace) -> VersionedReport
```

A single explicit UTC evaluation time is used where possible. Preserve actual execution timestamps separately. Each obligation includes control ID, version, stage, source policy, applicability reason, knowledge/contract references, mandatory flag, timeout, proof contract and remediation.

| Result | Meaning |
|---|---|
| PASS | Required check actually satisfied with accepted proof |
| FAIL | Applicable check violated |
| ERROR | Required execution/validation unreliable or unavailable |
| NOT_APPLICABLE | Deterministic documented non-applicability |
| SKIPPED | Not executed; cannot satisfy applicable mandatory obligation |
| WAIVED | Trusted, valid, scoped approved exception; not a passing test |
| DEFERRED | Explicit obligation for a protected later stage; release blocked until resolved |

At each stage, any unresolved applicable mandatory obligation required at that stage returns non-zero. Required missing bundle, tampered policy, invalid evidence, missing executor, unavailable scanner when mandatory, unknown required applicability, unapproved override or expired waiver fail closed. Advisory findings remain visible. Preserve existing exit code conventions.

## 18. Delivery roadmap and dependency ordering

| Release | Proposed scope | Exit checkpoint |
|---|---|---|
| v5.0 | Official OKF reuse, Defect Memory 2.0, deterministic knowledge/control mapping | Existing integration plan and evidence |
| v5.1 | Certification kit, anti-bypass, evidence provenance | Independently protected gate and real negative CI |
| v5.2 | Multi-repo federation, policy registry, risk and onboarding | Representative repo profiles onboard without core changes |
| v5.3 | Contract registry/impact, test effectiveness, debt ratchet | Breaking change and legacy regression pilots |
| v5.4 | Fitness functions, measured optimisation, governance reporting | Scale benchmarks, RCF integration and readiness review |

These are logical milestones, not mandatory separate releases. Policy/registry and minimum federation contracts must be designed early even if full rollout is in v5.2.

```mermaid
flowchart TD
  A[EA-00 gap analysis and architecture approval] --> P[EA-05 shared policy and contracts]
  A --> O[Existing OKF v5.0 workstream]
  P --> C[EA-01 certification]
  P --> B[EA-02 anti-bypass]
  P --> E[EA-03 evidence provenance]
  O --> F[EA-13 federation and onboarding]
  C --> F
  B --> F
  E --> F
  F --> R[EA-04 risk]
  R --> CT[EA-06 contract registry]
  CT --> I[EA-09 impact]
  R --> T[EA-07 test effectiveness]
  R --> D[EA-08 debt ratchet]
  E --> FT[EA-10 fitness functions]
  I --> PERF[EA-11 optimisation]
  T --> PERF
  D --> PERF
  FT --> PERF
  PERF --> DASH[EA-12 reporting]
  DASH --> Z[EA-14 independent readiness and rollout]
```

Incremental deployment stages (illustrative, contingent on evidence):

1. Pilot 3–5 repositories, including a two-repo cross-defect prevention demonstration.
2. Expand to 10–20 across Java, Python, UI and infrastructure.
3. 50–100 within a domain; test automated onboarding, support and version updates.
4. 100–500 across domains; canary release and operational governance.
5. 1,000+ only after measured compatibility, capacity, cost and review readiness.

Use advisory/shadow mode for new controls first; existing mandatory controls remain active. Compare results, resolve false positives, obtain owner/security approval, roll out by protected policy. Roll back to previous approved compatible gate/policy package, not by disabling mandatory enforcement. Maintain support matrix, version deprecation policy and owner.

Suggested three parallel streams after architecture approval: (A) protected policy, evidence and certification; (B) anti-bypass, risk, contract and test controls; (C) federation, onboarding, performance and reporting. Assign independently reviewed PRs; actual staffing is to be confirmed.

## 19. Devin implementation prompt pack

Use the existing master prompt plus the following mandatory instructions. Each task is a focused PR; no self-approval or self-merge. Inspect the actual code first, extend reusable components, provide failing and passing tests, run actual commands, preserve baseline behaviour, document decisions, blockers, migration, rollback and requirement-to-evidence mapping. No DB, hosted LLM, mandatory agent dependency or unrelated rewrite. Follow the official OKF reuse-first plan. Do not claim success without real evidence.

### EA-00 — Existing-state gap analysis and target design

Inspect all relevant repositories and current AIPDLC/RCF code that you are authorised to access. Inventory gate lifecycle, guards, policy and evidence schema, workflow trust boundaries, current adapters, test strategy, defect memory, release process, repository profiles, artifacts and operational constraints. Map every EA-01–EA-13 proposal to actual paths/classes/behaviour; classify already implemented, partial, missing or not applicable. Identify duplication, security gaps, dependency ordering and cost. Produce as-is/to-be diagrams, threat model, ADRs, shared interface and report contracts, migration/compatibility strategy and executable baseline. Evaluate existing approved tools before building custom replacements. No production implementation until independent architecture review. Acceptance: verified inventory, real baseline results, traceable gaps, clear dependencies, no unapproved data/LLM/service introduction.

### EA-01 — Gate Certification Test Kit

Build independent expected-outcome manifests and synthetic valid/invalid fixtures for all mandatory controls and supported profiles. Execute the actual packaged gate and CI integration; verify control IDs, result classes, severity and exit codes. Add bypass, forged evidence, unknown applicability, missing executor, unsafe bundle, cache corruption, waiver and contract cases. Protect expected outcomes from same-PR changes. Integrate a required certification job into gate release. Demonstrate one deliberately broken control implementation blocks release and restoration passes. Deliver fixtures, runner, coverage matrix, actual logs, CI wiring, rollback and maintainer guide.

### EA-02 — Anti-Bypass Guard

Extend existing protected workflow and policy mechanism. Compare base/head effective configuration, test deletion/disable, exclusions, thresholds, workflow and policy changes, suppressions, baselines and waivers. Detect unauthorised weakening and require independent approval for legitimate changes. Ensure untrusted PR cannot replace trusted binary/policy or satisfy required status with unauthorised job identity. Use least privilege and isolated execution. Test attempts to disable guard, downgrade severity, remove regression, forge waiver and modify workflow. Prove independent enforcement blocks bypass in a real controlled CI fixture. Document platform limitations.

### EA-03 — Evidence Provenance

Extend Evidence Guard with versioned evidence envelope and approved CI provenance/signature verification, using existing enterprise standards where suitable. Bind source, repository, run, control, policy/knowledge/executor digests, environment, inputs and freshness. Separate untrusted test code from signing authority. Reject altered, replayed, stale, wrong-scope and missing evidence. Integrate applicable OKF attestation using approved deterministic executor and independent attester; do not execute arbitrary knowledge code. Add real positive/negative fixtures and record red CI for invalid mandatory proof. Preserve existing evidence compatibility or provide a controlled migration.

### EA-04 — Risk-Based Enforcement

Implement deterministic risk classification from trusted application profile, actual changes, data/security sensitivity, capabilities and downstream impact. Use explicit approved rules and reason codes. Always union baseline mandatory obligations with additional risk obligations. Never allow low risk to suppress mandatory checks. Handle renames, mixed changes, incomplete metadata and unknown impact conservatively. Return explainable risk and required proof by stage. Test boundaries, high/low risk, attempted misclassification and deterministic replay. Document calibration, review and shadow rollout.

### EA-05 — Policy as Code / Registry

Inspect existing rule engine; evaluate approved OPA/Conftest or existing alternatives, avoid a new language unless justified. Define versioned protected control registry, schema validation, deterministic precedence, applicability, executor allowlist, evidence schema, stage, owner, lifecycle and waiver. Support independent policy approval, immutable release pinning, compatibility tests, dry-run/shadow and rollback. No arbitrary commands in knowledge or app config. Test enterprise/domain/project conflicts, unknown executor, severity downgrade, malformed/expired waiver and tampered policy. Prove project cannot weaken mandatory enterprise control.

### EA-06 — Engineering Contract Registry

Define immutable provider/consumer contract manifests and adapters for representative OpenAPI and messaging schemas; extend to other formats as needed. Use approved artifact store and existing compatibility tools; no new server/database. Verify supported released versions, wire and required semantic compatibility, ownership and migration/deprecation policy. Publish machine-readable obligations for cross-repo impact and RCF. Test additive vs breaking changes, missing required consumer, version/digest mismatch and explicit migration workflow. Deliver fixtures and actual build-blocking evidence.

### EA-07 — Test Effectiveness Guard

Integrate existing test outputs, selected mutation testing and known-defect reproduction. Evaluate changed-code risk, critical negative scenarios and test integrity; treat heuristic assertion quality carefully. For Java evaluate PIT; provide language adapter contract. Configure scope and runtime budget, report equivalent mutants/exclusions/timeouts transparently. Create synthetic weak test, disabled test, effective regression and surviving mutation cases. Ensure applicable mandatory proof fails when missing, not executed or ineffective under approved rule. Preserve RCF execution boundary. Measure actual overhead and false positives.

### EA-08 — Technical Debt Ratchet

Implement protected baseline model with stable finding fingerprints, severity, scope, owner and review/expiry. Allow only eligible approved existing debt, reject new/worsened findings even if total count falls, remove fixed entries through independently reviewed update, reject reintroduction. Preserve non-waivable mandatory controls. Handle rename and scanner-version migration without resetting baseline. Test forged baseline, expiry, replacement findings and rollback. Provide migration and pilot onboarding examples.

### EA-09 — Cross-Repository Impact Guard

Use approved contract/dependency manifests, actual diff and bounded graph traversal. Resolve direct/transitive impacted consumers and required compatibility proof. Avoid cloning every repo or using LLM inference for mandatory decisions. Report stale/missing manifests and conservatively handle unknown mandatory impact. Connect to EA-06 and RCF. Demonstrate incompatible provider change blocked due to consumer contract, unrelated change unaffected, cycles handled and deterministic output. Provide versioned impact report and fixtures.

### EA-10 — Engineering Fitness Functions

Define service-specific approved measurable obligations for latency, throughput, recovery, memory, resilience, architecture, concurrency and integrity. Reuse RCF test execution; AIPDLC verifies authoritative measurements, workload, environment, threshold, tool and current release evidence. Distinguish PR and release stage; protected release cannot proceed without required later proof. Test threshold breach, wrong workload/environment, missing proof and non-applicability. Provide sample manifests, real measurements from synthetic fixtures, validation reports and rollout guidance.

### EA-11 — Gate Performance Optimisation

Profile actual stages before changing them. Add safe immutable artifact reuse, bounded parallelism, incremental analysis, deterministic deduplication and protected content-addressed cache only when allowed. Include every relevant immutable input in cache key and verify cached proof. Recompute on corruption/unknown validity. Test poisoning, version/input changes, timeout, serial/parallel equivalence and no mandatory omission. Benchmark representative profiles and 100/1k/10k/50k concepts with actual p50/p95/p99 and resource data. Report baseline, changes, trade-offs, reproducible scripts and rollback.

### EA-12 — Engineering Governance Reporting

Extend existing structured report with adoption, control outcomes, traceability, overhead, waivers, verified recurrence and escaped-defect review references. Aggregate from existing authorised CI artifacts or telemetry; generate static report where suitable. No DB or new runtime service. Handle pagination, deduplication, access, redaction, retention, missing data and denominators. Distinguish synthetic demo values from actual metrics. Verify aggregation against fixtures and document collection limitations. Include actual ACU only if available.

### EA-13 — Enterprise Multi-Repository Federation and Onboarding

Create configuration-driven onboarding and reusable trusted CI templates using common gate/control/knowledge distribution. Reuse official OKF skills, validator and scanner at approved immutable revision. Implement approved profile detection, preview/dry-run, no silent overwrite, compatibility validation, pinning, offline provisioning, version-update PR workflow, canary and rollback. Preserve knowledge confidentiality and separate enterprise/domain/project authority. Demonstrate at least three representative technology profiles and cross-repo defect reuse, with zero core modification for new supported repo. Document unsupported profiles and required fail-closed behaviour.

### EA-14 — Independent readiness and E4 evidence

Review all changes against approved requirements and actual source. Run certification kit, security-negative cases, green/red CI, offline operation, cross-repo learning, multi-profile onboarding, compatibility, attestation, risk baseline, cache equivalence, waiver expiry, debt and release-stage evidence. Independently assess maintainability, architectural decisions, performance, security, operations, rollback and adoption. Report actual evidence and unresolved blockers. Produce READY / READY WITH CONDITIONS / NOT READY recommendation; never claim enterprise approval or E4 certification without independent decision.

## 20. Management acceptance matrix and evidence pack

| Requirement | Mandatory evidence |
|---|---|
| No additional DB/LLM/runtime service | Dependency and deployment inventory; offline execution |
| Mandatory failures block | Real non-zero CI runs and protected status enforcement |
| Gate validates itself | Certification fixture with intentional missed violation blocks gate release |
| Anti-bypass | Independent trusted workflow rejects unauthorised disable/downgrade |
| Evidence authenticity | Positive proof and forged/replayed/mismatched proof rejection |
| OKF reuse | Official skills and scripts demonstrated; no duplicate implementation without ADR |
| Cross-repo learning | Verified defect in repo A, applicable control fails in repo B |
| Configuration-only onboarding | Multiple supported profiles; no core change for new repo |
| Risk | Additional obligations without removing mandatory baseline |
| Contract and impact | Incompatible provider change blocks required consumer obligation |
| Test effectiveness | Known regression actually detects fault; missing/disabled test rejected |
| Debt | New/reintroduced finding fails despite approved legacy baseline |
| Fitness | Threshold breach and wrong evidence rejected at required stage |
| Performance | Reproducible baseline and safe optimisation evidence |
| Reporting | Verified schema, counts, redaction and transparent denominators |
| Governance | Independent approvals, version pins, waiver lifecycle and rollback |

Prioritise five demonstrators for engineering review/E4 evidence:

1. Gate Certification Test Kit: demonstrate a bad gate release blocked by its own tests.
2. Anti-Bypass: demonstrate an agent/developer cannot weaken mandatory rules.
3. OKF cross-repository learning: one verified defect becomes a reusable prevention control.
4. Evidence provenance: tampered or stale proof fails independently.
5. Zero-code onboarding: demonstrate multiple technologies using the same engine.

Collect before/after comparable task duration, actual ACU where available, recurrence findings, false-positive/negative rates, PR rework, human review effort, onboarding duration, CI overhead and proof completeness. Previously proposed targets (30% ACU reduction, 50% known-defect recurrence reduction, 40% exploration reduction, 30% PR rework reduction, 100% applicable mandatory control traceability/enforcement) are hypotheses, not results. Establish baseline, sample size and experiment design before asserting gains.

Certification portfolio: problem statement, architecture diagrams, alternatives/ADRs, code and PR references, threat model, actual execution logs, defect prevention demonstration, metrics methodology, compatibility matrix, independent review, limitations and rollout/rollback. E4 criteria and outcome remain subject to the relevant independent certification process.

## 21. External reference material for implementation evaluation

- [Open Knowledge Format](https://github.com/open-knowledge-format/open-knowledge-format) — use pinned baseline in linked official-skills plan.
- [OpenSSF Scorecard](https://github.com/ossf/scorecard) — evaluate workflow and supply-chain practices.
- [SLSA](https://slsa.dev/) and [in-toto](https://in-toto.io/) — provenance and attestation standards.
- [Open Policy Agent](https://www.openpolicyagent.org/) and [Conftest](https://www.conftest.dev/) — policy-as-code candidates.
- [PIT](https://pitest.org/) — Java mutation-testing candidate.
- [OpenAPI](https://www.openapis.org/), [AsyncAPI](https://www.asyncapi.com/) — interface specification candidates.

These are evaluation references, not claims that specific versions have been approved or installed. Verify current versions, licences, availability and enterprise security approval before adoption.

## 22. Final decision

One enterprise AIPDLC engine, independently protected policies, technology-specific approved adapters and multiple versioned knowledge profiles. Official OKF skills and deterministic scripts provide a reusable knowledge foundation; they do not replace executable enforcement. Release Confidence provides actual functional/non-functional validation. The gate consumes and verifies proof, never agent claims.

Start with EA-00 and the existing OKF Task 001/002A, agree on common policy/evidence contracts, then deliver the certification kit, anti-bypass and provenance before broad rollout. Avoid expanding the gate into an unmaintainable collection of separate frameworks.
