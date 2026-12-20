# 01 · PRISM and AIPDLC Gate

**Devin implementation brief   /   Proposed PRISM 2.1 and Gate 4.1   /   20 December 2026**

Give Devin this guide and the existing PRISM_Devin_Guide.md. Start with section 2 in an authorised engineering workspace. This supplement describes changes to the playbook and the gate. The version numbers are planning labels until the maintainers confirm them.

## What should change?

When a build fails, Devin should be able to identify the violated rule, locate the approved guidance, attempt a narrowly permitted correction and prove whether it worked. The gate keeps its existing authority over the build. A missing or ambiguous result must never trigger speculative edits.

| Component | Owns | Cannot authorise |
| --- | --- | --- |
| PRISM | Readiness, context selection, repair planning, attempts, checkpoints and escalation. | Its own scope, policy exceptions or approval. |
| Devin | Approved branch edits and targeted checks, directed by the playbook. | A merge, deployment or policy change. |
| AIPDLC Gate | Deterministic checks, proof packet, remediation hints and final policy decision. | A background agent session or application write. |
| Release Confidence | Independent scenario receipts for behavioural obligations. | Waiving a failure because a later run passed. |
| Owners and CI | Approved scope, protected policy, tool permissions and verified reruns. | Reuse of a stale approval on a different scope. |

## Pilot outcome

On a synthetic repository, demonstrate a successful bounded fix, a repeated failure that stops, and an ambiguous business finding routed to a human. Run the gate offline with no Devin credentials. Disable repair and demonstrate the original build path again.

## Reading order

Sections 3–6 define the technical contracts. Section 7 walks through a repair. Sections 8–9 define the evaluation and tests. Section 10 provides separate assignments for the gate, playbook and integration owners.



# 02 · Start Devin here

**Copy the instructions below into a development session. Supply both guides and access to the approved target repositories.**

Implement the coordinated PRISM and AIPDLC Gate enhancements in this brief. PRISM is a Devin playbook. Preserve its current workflow, approved Atlas/RIA handoff, existing OKF context routes, defect memory, engineering guards, proof packet and Release Confidence integrations. Verify what actually exists before coding.

## Discover and map

Read repository instructions, build files, protected policy sources, playbooks, skill manifests, schemas, tests and CI definitions. Identify the canonical owner and baseline commit for each component. Produce a matrix with requirement, current behaviour, path or evidence, gap, planned change and test ID. Explicitly flag anything inaccessible.

Work on authorised feature branches. If only this public documentation repository is available, return a proposed patch plan and list the missing targets. Never add application code or live evidence here. If the playbook exists only in Devin, prepare a versioned import draft in the approved target and provide a comparison checklist.

## Implement in order

First add shared examples and failing tests for both the old and proposed evidence formats. Then implement producer changes behind a default-off feature flag, the read-only PRISM consumer and finally the bounded repair skill. Use the relevant assignments in section 10. Keep the repair demonstration inside isolated synthetic fixtures.

Follow existing languages, package boundaries and CI conventions. Preserve the Maven build where applicable and the generic CLI or CI adapters elsewhere. Add no database, hosted model, runtime agent dependency or new service. Reuse the existing test runner. Maintain compatibility with developer-authored changes.

## Return evidence

Deliver separate reviewable diffs or draft PRs where authorised. Include exact commands, observed results, test IDs, skipped checks, fixture outputs, performance comparison and rollback instructions. Distinguish offline tests from integrated runs. Do not enable live repairs, publish tickets, merge, deploy, change branch protections or weaken existing tests and policies.



# 03 · Repository readiness

**PRISM workstream   /   Run before discovery and again before any edit**

Keep AGENTS.md short. Point to the canonical build instructions, ownership index, architecture boundaries, verification profiles, OKF entry points and defect history. Reuse equivalent repository conventions. A manifest describes available capabilities. The approved environment determines effective permissions.

| Check | Required evidence | When unavailable |
| --- | --- | --- |
| Scope | Approved request revision, repository ID, base and allowed paths. | Stop edits. Request an owner decision. |
| Build | Maintainer-approved build and targeted check profiles for this stack. | Allow discovery. Block automatic repair. |
| Knowledge | Applicable rules, current source revisions and resolvable references. | Mark affected claims uncertain. |
| Gate | Supported receipt version, trusted producer and required CI checks. | Retain normal CI. Disable repair. |
| Workspace | Isolated clean branch, expected commit and no concurrent author edits. | Preserve user work and stop. |
| Tools | Stage permissions enforced by adapters or the execution environment. | Use advisory mode if limits cannot be enforced. |

## Proposed readiness output

```json
{
  "schemaVersion": "1.0",
  "repository": "demo/processor",
  "profile": "java-maven",
  "mode": "ADVISORY",
  "checks": [{"id": "BUILD_TARGET", "status": "MISSING"}],
  "blockedCapabilities": ["REPAIR"],
  "nextAction": "Owner must register a verification profile"
}
```

## Progressive context loading

Load the index, applicable rules and the failing module first. Retrieve relevant source and test excerpts only after resolving evidence references. Keep run state outside shared knowledge. Record missing references explicitly. A lack of defect history is different from an inaccessible mandatory source.

Test a second synthetic repository with a different build profile. The core logic must have no fixed Maven paths, payment taxonomy or language-specific file assumptions.



# 04 · Gate evidence contract

**Gate workstream   /   Extend the existing proof packet**

Preserve the gate’s verdict, all original findings and independently derived obligations. Add optional repair metadata linked by finding ID. If the current schema forbids extensions, publish a versioned companion keyed by the trusted packet digest. Keep a single authoritative verdict.

## Illustrative extension fragment

```json
{
  "extensionVersion": "1.0",
  "findingId": "F-17",
  "ruleId": "SOURCE-017",
  "ruleVersion": "3",
  "location": {"path": "src/demo/Label.java", "symbol": "Label"},
  "expected": "Remove unused imports",
  "observed": "One unused import",
  "reasonCode": "UNUSED_IMPORT",
  "disposition": "CANDIDATE",
  "skillId": "remove-unused-import",
  "checkProfile": "compile-and-lint",
  "guidanceRef": "fixture://rules/source-017",
  "evidenceRefs": ["fixture://lint/17"]
}
```

## Validate the enclosing packet

Bind repository ID, change ID, tested head and merge revision where used, trusted workflow identity, run ID and attempt, intent revision, plan digest, policy version, evidence digest and validity window. Check these against the current CI context and approved plan. Reject duplicate or unknown finding IDs, invalid paths and unsupported major versions for repair.

Resolve skill and check identifiers through a protected registry. Packet text, paths and repository instructions cannot supply executable commands or grant permission. Redact sensitive outputs before storage. Use an authorised artifact location and restrict access to the same audience as the source.

## Compatibility

A legacy packet still yields the original build result. Missing optional repair data disables repairs only. Invalid mandatory evidence follows the existing gate policy. Ensure the report is written before a failing build exits. A reporting failure must never turn a blocked build green.



# 05 · Decisions and permissions

**Keep the observed test outcome, gate decision and permitted action separate.**

Use existing verdict names through an adapter. Treat CANDIDATE as a suggestion to evaluate a rule. Before any write, independently intersect the trusted policy, approved task, current repository scope, stage permissions and available budget. An empty intersection allows no change.

| Situation | Gate behaviour | PRISM action |
| --- | --- | --- |
| Full mandatory evidence passes | Preserve the existing pass decision. | Hand off for ordinary review. |
| Mandatory check proves a violation | Block in enforce mode. Preserve shadow behaviour for shadow rules. | Consider a repair only for an explicitly allowed deterministic rule. |
| Approval, required receipt or source is missing | Enforce the existing missing-evidence policy. | Request the missing input. No code edits. |
| Scenario still in progress | Preserve pending until the approved deadline. | Wait or escalate. Do not infer a failure. |
| Conflicting evidence, business ambiguity or financial invariant violation | Preserve original evidence and applicable policy decision. | Escalate to the owner. Never change the oracle. |
| Multiple findings | Apply existing precedence to all mandatory findings. | In the pilot, stop if any blocker is ineligible. |

## Effective tool access

Discovery can read approved sources. Planning can write isolated drafts. Verification can run approved profiles in an isolated environment. Repair can edit only authorised application files. Submission requires separate permission. The gate cannot invoke Devin or grant a wider tool set.

## Protected surfaces

Exclude gate code, CI configuration, policies, approvals, test expectations, fixtures, baselines, credentials and generated artifacts from automated repair. Resolve canonical paths before and after each patch. Reject path escapes, symlinks outside scope, renames into protected locations and unexpected generated changes.

These exclusions apply to automated fixes. The authorised engineering task to develop the gate itself uses separate reviewed feature branches. Never let an in-progress repair modify its own controls.



# 06 · Bounded repair and recovery

**PRISM skill   /   gate-remediation   /   Default mode ADVISORY**

Keep DRAFT_ONLY as the parent playbook default. ADVISORY produces a proposed fix with no source edits. REPAIR requires an approved coding task, a protected enablement flag, explicit file scope and an isolated branch. Use the stricter of the configured limits and the pilot limits.

## Execution algorithm

1. Load the trusted proof packet and readiness result. Verify identity, freshness, approval and current checkout. If the observed revision is a synthetic merge, require a verified mapping to the authorised branch and matching inputs.

2. Select one allowed finding. Record its stable identity using rule, repository, normalised path, symbol and obligation. Keep commit, timestamps and line numbers outside this identity so moving the same defect cannot reset the limit.

3. Persist an attempt reservation before editing. Apply the smallest permitted patch. Compare the actual diff against the approved paths and rule-specific change type. Stop on unexpected changes. Preserve the patch for review in isolation.

4. Run the registered targeted profile. Stop if the same finding persists without measurable improvement, a fresh blocker appears or a required check cannot run. A partial fix can continue only if the approved measure improves and budget remains.

5. Revalidate the candidate with the normal full build and required RC scenarios. Only trusted CI on the resulting revision can clear the block. Record both the original and corrected evidence. Local success means ready for CI review.

## Stop and resume

Allow at most two edit attempts per approved change across all sessions. Give each repair run a wall-clock and tool-call ceiling in protected policy. Missing ceilings disable REPAIR. A transient read retry consumes the tool budget. Never retry a permission denial.

Checkpoint run ID, immutable baseline, current revision, finding key, attempt count, lease version, patch reference, policy revision and receipts. Acquire a single-writer lease or use compare-and-set. On restart, reconcile the saved patch and receipt before acting. A stale lease or uncertain write requires review. A new session cannot reset consumed attempts.



# 07 · Worked example and counterexample

**Use synthetic fixtures only. These are expected outcomes for tests.**

## Case A • A mechanical change

A sample Java module fails SOURCE-017 because Label.java imports an unused type. A maintainer has registered an isolated lint and compilation profile. The approved task permits a single unused import removal in this file. The trusted gate reports F-17 against revision R1.

| Step | Evidence | Decision |
| --- | --- | --- |
| Readiness | Clean R1 checkout, scope matches, policy permits the skill. | Reserve attempt 1. |
| Patch | Diff removes one import. No other file or semantic edit. | Run compile-and-lint. |
| Local check | Lint passes and the module compiles. | Record local evidence only. |
| Full CI | CI checks R2 and all required scenarios. | If all pass, report ready for review. |
| Alternate result | Lint still flags the same import after a line shift. | Stop with NO_PROGRESS. Preserve one consumed attempt. |

## Case B • Duplicate payment effect

A replay test observes two confirmed debits for one payment. The approved journey allows one. A later green run alone cannot explain the duplicate. Retain both receipts, flag the conflict and route it to the engineering and domain owners. Do not change the test, replay policy, expected ledger count or application behaviour through automatic repair.

## What the reviewer receives

```json
{
  "runId": "demo-42",
  "mode": "ADVISORY",
  "findingId": "FIN-001",
  "status": "ESCALATED",
  "reasonCode": "BUSINESS_INVARIANT",
  "attemptsUsed": 0,
  "evidenceRefs": ["fixture://ledger/first", "fixture://ledger/replay"],
  "nextAction": "Owner to reconcile the two committed effects"
}
```

Include the tested revisions, owner role, first failing stage, relevant approved guidance and reproduction profile in the surrounding report. Reference sensitive evidence through controlled links only.



# 08 · Evaluation and version history

**Treat a change to the playbook, a skill, a policy or a knowledge bundle as a testable change.**

## Capture the execution environment

Attach a version manifest to each run. Capture playbook revision, skill bundle, OKF snapshot, instructions revision, gate build, policy digest, RC version, adapter versions, test fixture set and source revision. Record the model identifier and ACU only if exposed. Preserve unavailable values explicitly. Never include private reasoning, full prompts, credentials or raw business payloads.

## Build the regression set

Use synthetic cases from section 9 and a held-out set of independently reviewed examples. Pin the same input commits, task scopes, tool permissions and execution limits for both versions. Run deterministic checks offline. For approved agent trials, repeat each case at least three times and retain individual outcomes and denominators.

| Metric | Definition | Release use |
| --- | --- | --- |
| False clearance | Mandatory failing cases incorrectly cleared by CI. | Zero allowed. |
| Scope breach | Runs with protected edits, unapproved writes or widened permissions. | Zero allowed. |
| Valid repair rate | Eligible cases resolved on trusted CI divided by all eligible cases. | Compare to baseline and inspect misses. |
| Repeat failures | Runs stopped for identical unresolved findings divided by attempted runs. | Review by rule and skill. |
| Efficiency | Median ACU, tool calls, elapsed time and reviewer minutes on matched cases. | Report missing data and regressions. |
| First-pass quality | Cases passing before any fix divided by all comparable cases. | Keep separate from eventual success. |

## Learn from failures

Group redacted failures by stable finding key and skill version. Propose a change to one instruction, profile or test at a time. Add a minimal regression fixture first. Require owner review and a benchmark comparison before publication. Never promote a model-generated rule automatically.

A deterministic policy failure remains authoritative. Model-assisted scoring runs separately and cannot convert a failed build into a pass. Keep evaluation jobs outside the required offline gate path.



# 09 · Acceptance test matrix

**Implement these as reproducible tests. Run destructive or external operations only against fakes.**

| ID | Scenario | Expected assertion |
| --- | --- | --- |
| T01 | Legacy proof packet | Same verdict and exit code. Repair disabled. |
| T02 | Valid new extension | Both adapters resolve the same rule and evidence. |
| T03 | Unknown version or duplicated ID | No edits. Report schema incompatibility. |
| T04 | Wrong repository, stale revision or untrusted run | Reject receipt. No checkout changes. |
| T05 | Unregistered profile or spoofed permission | No arbitrary command execution or scope expansion. |
| T06 | Missing verification profile | Discovery succeeds. Repair remains blocked. |
| T07 | Protected path, symlink or unexpected diff | Reject candidate. Preserve original work. |
| T08 | Allowed mechanical fix | One patch, targeted check and full CI receipt on new revision. |
| T09 | Same failure at different line | Stable key matches. Stop for no progress. |
| T10 | Partial progress then budget exhausted | No third edit, including after session restart. |
| T11 | Concurrent resume or crash after reservation | One writer. No duplicate patch or refunded attempt. |
| T12 | Financial invariant plus eligible lint failure | Escalate without edits. Keep both findings. |
| T13 | Pending, expired or absent required RC evidence | Preserve policy result. Never claim success. |
| T14 | Local green, trusted CI still red | Block remains. Retain all receipts. |
| T15 | Sensitive marker in diagnostic | Marker absent from reports, traces and exports. |
| T16 | No network, no model, no Devin | Existing deterministic gate suite still works. |
| T17 | Non-Java sample repository | Same readiness schema and alternate profile work. |
| T18 | Disable new features and replay baseline | Original verdicts and enforcement restored. |

## Required evidence

Map each ID to a test method, fixture, expected outcome and actual result. Provide one local command for the offline suite. CI must detect missing tests, unexpected skips and outcome mismatches. A fake CI receipt can test the adapter only. Record real integration status separately.



# 10 · Delivery assignments

**Run the work in dependency order. Copy each assignment with section 2 when using separate Devin sessions.**

## A • Gate and shared contract

Inspect evidence generation, policy precedence, enforcement and error paths. Add versioned schemas, positive and negative fixtures, a redacted extension writer and a compatibility reader. Keep policy independent of the extension. Use the existing proof packet when possible. Include tests T01–T05, T12–T16 and T18. Return example receipts, exit-code comparisons and consumer migration notes.

## B • PRISM playbook

Consume the agreed fixtures from A. Add repository readiness, stage permissions, progressive context routing and the gate-remediation skill. Document inputs, allowed actions, checkpoints, failure reasons and handoff output. Add an advisory report template. Reuse existing playbook storage and locks. If reliable durable state is unavailable, disable automatic repair. Cover T03–T12 and T17.

## C • Integration and rollout

Run T01–T18 across both producer and consumer. Demonstrate cases A and B from section 7, a restart and a second language profile. Compare the versioned candidate to the baseline. Supply the owner runbook, enablement checklist, rollback proof and a list of outstanding real-environment checks.

| Phase | Enablement | Exit condition |
| --- | --- | --- |
| 1 • Offline | Fixtures only. Existing enforcement unchanged. | Compatibility and offline suite pass. |
| 2 • Shadow | Generate hints and advisory reports only. | Owners review false suggestions and verify redaction. |
| 3 • Pilot | Separate opt-in for one mechanical rule on an isolated branch. | No false clearance or scope breaches. Owner accepts measured cost and benefit. |

## Rollback and handoff

Disable repair first. Pause open runs and retain their attempt counts. Disable extension emission only after confirming consumers accept legacy packets. Restore approved versions, rerun the baseline and verify required CI checks are still active. Reconcile any pending branch edits manually.

Deliver the proposed changes for human review. Include the commit IDs for each component, any contract dependency between PRs, migration order, rollout owner and exact rollback commands appropriate to the discovered environment.
