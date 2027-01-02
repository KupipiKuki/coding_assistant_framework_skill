# Coding Assistant Skill Framework Template

## Purpose

This framework turns a working, program-specific coding assistant into a reusable skill that produces correct, reviewable work against a defined version of a platform. It treats platform knowledge as maintained evidence, not model memory.

A skill built with this framework should help an assistant:

- Identify the user’s actual platform, version, runtime, and task context.
- Find authoritative current API and format evidence before proposing code.
- Use verified examples and domain rules where the API documentation is incomplete.
- Generate code that fits the target runtime and workflow.
- Validate claims at the level the available environment supports.
- State assumptions, unknowns, and compatibility limits plainly.
- Update efficiently when the platform changes.

This is a framework and copyable template. Replace every bracketed placeholder before publishing a skill.

The requirements below were cross-checked against three working reference implementations (see [Reference implementations](#reference-implementations) at the end): `Godot_AI_Coder_Reference`, `milsoft_windmil_lua_coding_assist`, and `OpenDSS_AltDSS_Coding_Assist`. They make explicit the routing, guardrail, manifest, validation, review, and release artifacts demonstrated by those skills; they are requirements for this framework, not claims that every reference implementation already satisfies every one.

## Design rules

1. **Evidence before recall.** Use searchable, versioned reference material for API names, arguments, return behavior, schemas, and domain rules. Do not rely on model memory for platform-specific details.
2. **Currentness is explicit.** Record the supported version range, source release/version, source-check date, and known compatibility boundaries.
3. **Examples prove patterns, not universal rules.** Label what each example demonstrates and whether it was executed against the target application.
4. **Unknown stays unknown.** When evidence is missing or conflicting, search primary sources, test safely if possible, and mark the unresolved point. Never fill gaps with plausible API names.
5. **Validation claims match the evidence.** Static review, unit tests, sandbox execution, and target-application import/run are different levels. Report the level actually completed, and state what that level does not prove.
6. **Keep user work reviewable.** Prefer minimal, explainable changes; preserve the user’s conventions and data; identify generated or changed files.
7. **Minimize repeated investigation.** Index knowledge, expose practical search tools, cross-reference related concepts, and save lessons from verified failures.
8. **Separate layers.** Distinguish API methods, object fields, configuration, persisted formats, database fields, and UI labels. Similar names do not imply interchangeable behavior.
9. **Route, don’t dump.** The instruction file must tell the assistant which reference files to load for which tasks, distinguishing core (all-task) material from on-demand modules. An unrouted corpus is effectively unread; the assistant will either skip it or overflow its context.
10. **Pin the full stack.** Record exact versions of the target platform and of every dependency, wrapper, library, and backend the skill’s evidence relies on. Evidence captured on one backend does not transfer to another.
11. **Prove the guards fail.** Validation harnesses and retrieval integrity checks must be shown to fail on deliberately corrupted inputs, not only to pass on correct ones. A check that has never failed is unverified.
12. **Review independently.** Work that claims a validated status must be re-run and re-derived by someone other than its author, with findings recorded and corrected before acceptance.

## Framework inputs

Before drafting a skill, gather and record:

| Input | Required information |
| --- | --- |
| Target platform | Product, module, edition, runtime, host environment |
| Version scope | Exact tested versions and broader intended support range |
| Dependency stack | Every wrapper, library, backend, and tool version the evidence depends on |
| User tasks | Common requests the skill should support and tasks out of scope |
| Primary sources | Official documentation, release notes, schemas, source code, vendor examples |
| Local evidence | Working scripts, exports, fixtures, configuration, databases, error logs |
| Validation access | Whether the target runtime/application is available and how results can be verified |
| Distribution constraints | Skill host format, instruction-file name and size limits, supported tools, offline or network requirements |
| Review resources | Whether independent QA/QC and architect/owner review are available, and who fills each role |
| Risk boundaries | Operations that can modify production data, trigger external effects, or require explicit user review |

If an input cannot be obtained, document the gap and its effect on confidence. Do useful work that does not depend on the missing information; do not imply compatibility that was not checked.

## Evidence model

Use a consistent evidence label in reference catalogs and implementation notes:

- **Official-current:** official docs, schemas, or release notes for the supported version; source version/date recorded.
- **Official-versioned:** official material for a named older or otherwise specific version.
- **Observed-working:** executed successfully in a named target version or environment; include a reproducible context when possible.
- **Observed-export:** captured from a real application export or runtime inspection; proves representation in that example, not necessarily all valid cases.
- **Example-only:** supplied example or tutorial not independently executed.
- **Inferred:** derived from multiple evidence items; explain the reasoning and confidence.
- **Unverified:** plausible lead only; do not present as established behavior.

When sources conflict, prefer the source that applies to the exact target version and task. Record the conflict and chosen interpretation. Preserve source links, titles, versions, access dates, and relevant section or record paths so claims can be rechecked.

Additional evidence-model requirements drawn from the reference implementations:

- **Shared source index.** When records use shared `source_ids`, keep one source index (for example `references/sources.json`) that every catalog and example resolves those ids against, instead of duplicating citations per record.
- **Target support flag.** Mark properties excluded from the pinned target with `supported_in_target: false` so the assistant never generates calls for them.
- **Symbol alias registry.** Maintain names that differ across interfaces or versions (for example `TapNumber` vs `TapNum`) as validated registry data with its own schema, not as hard-coded branches inside tools.
- **Named unknowns.** In release records, name each `Unverified` record individually rather than rounding unknowns into a total.

## Required package structure

A successful skill package has a minimum core and, once it claims validated status, additional release artifacts.

**Minimum core (every skill):**

| Artifact | Requirement |
| --- | --- |
| Instruction file | Exactly the filename the host loads (`AGENTS.md`, `SKILL.md`, `skill.md`, ...). Contains the routing map, guardrails, evidence-first workflow, and validation language. |
| `README.md` | What the package is, the host and loading mechanism, runtime requirements, quick start, contents, recommended assistant workflow, review status, and explicit non-claims (what it does not do and what its validation does not prove). |
| Catalogs | Searchable reference material in `references/` or an equivalent routed location; include a shared source index when records use shared `source_ids`. |
| `examples/` and/or `scripts/` | Working artifacts with execution status per example. |
| Retrieval tool | Searches catalogs and returns source-labeled records (see Phase 3). |
| `LICENSE` | Covers bundled source excerpts and examples. |

**Validated-release additions (required before claiming tested/validated status):**

| Artifact | Requirement |
| --- | --- |
| `manifest.json` | Machine-readable release metadata pinning the full dependency stack (template below). Required for validated releases; optional for an unreviewed release. |
| `schemas/` | One machine-readable schema per catalog, plus a manifest schema; the harness verifies every declared catalog has a schema pairing. |
| `tools/` validation harness | Committed, re-runnable commands for schema validation, example execution, fixture comparison, and readbacks. |
| Golden fixtures | Pinned fixture inputs and golden outputs at a recorded revision, where output comparison is possible. |
| `docs/workflows/` | One workflow guide per supported task: ordered steps, ordering constraints, units, defaults, caveats, and links to catalogs, examples, and runtime evidence. |
| `docs/handoffs/` and `docs/audits/` | Coder handoffs, independent QA/QC reports, and architect/owner review records per work package. |
| Release record | Five named sections: package versions, source check date, validation levels, known gaps, supported tasks. |
| `CHANGELOG.md` | Repository-root changelog whose dates the git history supports. |

Flat packages are acceptable (for example, `Godot_AI_Coder_Reference` keeps its core catalogs at the repository root); the requirement is that each artifact exists and is routed from the instruction file, not that a specific directory layout is used.

## Instruction file requirements

The instruction file is the skill’s operating interface; weaknesses here can make an otherwise useful evidence base difficult to use. It must:

1. **Use the exact host filename** and state the host and loading mechanism in the README. Do not assume a generic `SKILL.md` frontmatter format unless the host requires it.
2. **Stay within a concrete size budget** (the OpenDSS release gate was 90 lines). Keep long catalogs and examples in bundled reference files; the instruction file routes to them.
3. **Open with a reference routing map** that separates:
   - *Core context — load on all tasks*: each file with a one-line description of what it contains and why it matters.
   - *On-demand modules — load by task*: each module mapped to the task types that need it.
4. **State non-negotiable guardrails** as a numbered list: version-specific breaking behavior, domain invariants, and timing/lifecycle constraints that generated code violates at its peril. Include a deprecated-to-replacement mapping for prior-version APIs (an “anti-hallucination” cross-reference).
5. **Prescribe the evidence-first workflow**: search before writing nontrivial code, open full records, inspect a relevant example’s tested status, and cite the source filename and record path in the response.
6. **Define validation language**: the exact wording for claims, requiring the validation level and environment to be named, and requiring an explicit statement when the target application was unavailable.
7. **List known limitations and escalation behavior** for missing versions or evidence.

## Development workflow and stop gates

### Phase 0 — Define the contract

Write a one-page scope statement with target users, supported tasks, platform/version matrix, inputs/outputs, and explicit exclusions.

**Stop gate:** Do not call a skill “current” or “compatible” until the version scope and evidence-check date are stated. If the exact version is unknown, design a version-detection question or a safe compatibility branch.

### Phase 1 — Build the source inventory

Collect official docs, release notes, API references, schemas, SDK/package references, and authoritative examples. Inspect local working projects and exports when provided. Create an inventory containing:

- Source title and publisher
- URL or local path
- Applicable platform/version
- Date accessed or captured
- Evidence type
- Topics and API areas covered
- Known omissions or caveats

Use primary sources for technical behavior. Search secondary sources only to discover leads or known issues, then confirm important claims against primary evidence or a reproducible target test.

**Stop gate:** Every API surface used by a sample must have a traceable source or an explicit “observed-working” record. Uncovered areas are marked as gaps.

### Phase 2 — Normalize the knowledge base

Organize the source material so the assistant can retrieve exact information efficiently. Choose formats that preserve structure and provenance:

- API catalog: exact name, signature, receiver/type, arguments, return values, errors, version range, source path.
- Data/schema catalog: field name, type, constraints, relationships, defaults, version range, provenance.
- Example catalog: task, full source, dependencies, expected context, target version, execution status.
- Cross-reference catalog: where a function/field/type appears, related concepts, and deprecated-to-replacement mappings.
- Troubleshooting catalog: symptom, cause, diagnostic evidence, safe fix, affected versions.
- Workflow guides: one per supported task, with ordered steps, property-ordering constraints, units, defaults, and caveats.
- Change log: added, changed, deprecated, removed, and unverified items by release.
- Record schemas for validated releases: a machine-readable schema per catalog defining record shape, required fields, and enum values, plus a manifest schema.

Keep source text or excerpts where legally and operationally appropriate; otherwise record concise paraphrases with precise citations/paths. Never flatten distinct namespaces into one ambiguous list.

**Stop gate:** A reviewer can search for a named API and inspect the full signature, version, provenance, and a relevant example without reading the whole corpus. For validated releases, every catalog validates against its declared schema.

### Phase 3 — Implement retrieval and guardrails

Provide small, predictable search commands or an equivalent retrieval interface. It should support:

- Exact lookup by symbol/name
- Search by concept or task
- Filtering by artifact type, version, and evidence level
- Full detail for a selected record
- Source/path output for every result, in a stable citation format (for example `file.json#/artifacts/3`)
- Structured output for automation when useful (for example `--json`)
- An integrity self-check mode (for example `--check`) that re-derives indexes and counts from the catalogs and exits nonzero, naming the stale or corrupted record

Additional requirements:

- Prefer a zero-dependency implementation (standard library only) unless the host guarantees otherwise; document runtime requirements (for example “Python 3.9+, no third-party packages”).
- Resolve symbol aliases from a validated registry, not from hard-coded branches in the tool.
- Document commands and sample results. Ensure the skill can be used from an arbitrary working directory if that is expected. Treat paths and filenames as data; avoid commands that can modify user projects during reference search.

**Stop gate:** Try representative lookups for functions, fields, examples, formats, and a known edge case. Each should return the intended source and enough context to avoid guessing. Run the integrity check, then run it against a deliberately corrupted scratch copy to prove it fails and names the corrupted record.

### Phase 4 — Draft the skill instructions

Write concise operational instructions that tell the assistant when to use the skill, how to search evidence, how to handle uncertainty, how to generate code, how to validate, and how to report sources and limitations. Keep long catalogs and examples in bundled reference files rather than overloading the main instructions.

Include:

- Skill name and a task-specific description
- Supported platform/version scope and currentness metadata
- Reference routing map (core vs on-demand)
- Non-negotiable guardrails and deprecated-to-replacement mappings
- Required evidence lookup before nontrivial code
- Namespace distinctions and naming constraints
- Runtime, selection, object, and project assumptions
- Safe edit and data-preservation behavior
- Validation procedure and truthful result wording
- Escalation behavior when the target version or evidence is missing
- Known caveats and unsupported tasks

**Stop gate:** A new user request should lead the assistant to gather the minimum necessary version/context, search exact evidence, generate a scoped result, and report what was verified. The instruction file stays within its size budget.

### Phase 5 — Validate knowledge and behavior

Validate at several separate levels. Mark each result independently:

1. **Package validation:** required files, metadata, links, parsable JSON, script syntax.
2. **Retrieval validation:** exact and concept searches return correct records and provenance.
3. **Generation validation:** representative tasks produce code using evidenced signatures and correct object/field distinctions.
4. **Static validation:** syntax/lint/type/schema checks appropriate to the language and formats.
5. **Isolated execution:** run against a sandbox, mock, or non-production fixture where available.
6. **Target validation:** import, execute, or inspect output in the supported application/runtime.
7. **Regression validation:** replay past failures and version-sensitive cases.

Capture test inputs, version/environment, commands or steps, expected result, actual result, and evidence artifact. Do not describe a generation review as a target-application test.

Additional validation requirements:

- **Schema pairing:** every catalog declared in the manifest must have a schema pairing, and the harness must check the pairing itself.
- **Committed harness:** validation commands live under `tools/` and can be re-run by the assistant and by reviewers; record the environment with each result.
- **Golden fixtures:** where outputs can be compared, pin fixture inputs and golden outputs at a recorded revision. Golden values change only through a new revision with a recorded reason; fixture bytes are fixed reference data.
- **Negative tests:** demonstrate that each guard fails on deliberately corrupted input (tampered catalog, stale index count, moved golden value) and names the failure.
- **Scope limits:** state what each validation level does not prove. For example, agreement between wrappers that share one engine backend validates the API layer, not engine numerics; a single-fixture daily profile does not cover year-long or harmonic studies.

**Stop gate:** Core tasks pass at the highest available validation level. Any missing target runtime is a visible limitation in the release metadata and skill instructions. Every guard has a recorded negative test.

### Phase 6 — Independent review and acceptance

Validated status requires review by someone other than the author. Separate the roles:

- **Coder:** builds the package; produces a handoff describing what was built, the commands to reproduce it, and the evidence artifacts.
- **Independent QA/QC:** re-runs the harnesses, re-derives every published count from the files they name, runs the negative tests, and reports findings.
- **Architect/owner:** reviews findings, records required corrections and observations, and accepts or rejects the package.

Requirements:

- Keep one coder handoff and one QA/QC handoff per work package, plus audit records, under version control.
- Record findings as required corrections or observations; remediate them and verify by re-running the harnesses, not by reading the diff.
- Record owner acceptance with a decision identifier before applying validated status flags or tags.
- Record out-of-scope items as explicit **deferrals** with rationale (including measured evidence where available) and the criteria that would re-open them. A retrieval query that lands on a deferred item must return a truthful “deferred” answer, not silence or a guessed record.

If independent review is unavailable, a solo author may publish an **unreviewed release**, not a validated release. If a manifest is used, label it `released-x.y.z-unreviewed`. State in both the README and instruction file that independent QA/QC and owner acceptance did not occur. List the validation actually performed and its limits; do not use “validated,” “accepted,” or equivalent assurance claims. If a release record is produced, its validation-levels section must state that independent review did not occur. Remove the unreviewed label only after Phase 6 review and acceptance.

**Stop gate:** Do not claim “validated” or “accepted” status without recorded independent review and owner acceptance. A public release without that review must be labeled unreviewed. Name each `Unverified` record individually in the release record when one is produced.

### Phase 7 — Package and release

Package the skill in the platform’s required structure. Verify metadata, references, scripts, dependencies, examples, and relative paths from a clean location. Every release must state its full dependency stack in the instruction file or README, and must state its review status in both the instruction file and README.

For validated releases, keep a machine-readable release manifest (template below) containing:

- Skill version and release date
- Supported target versions and the full pinned dependency stack
- Documentation/source check date
- Tested target versions and validation levels, with scope limits
- Files, catalog paths, and reference dataset versions
- Schema pairings and harness commands
- Known issues, unsupported behavior, deferrals, and migration notes
- Reviewer or validation record where applicable

An unreviewed release may optionally use the same manifest with `released-x.y.z-unreviewed` status; the manifest is required only for validated releases.

Validated releases must also produce:

- A **release record** with five named sections: package versions, source check date, validation levels, known gaps, and supported tasks. Every supported task names a workflow guide plus an example id or fixture run that exercises it.
- A repository-root **CHANGELOG.md** whose dates the git history supports.

Every release must include a **README.md** stating explicit non-claims: what the package does not do (for example “it does not call an LLM or the target application”) and what its validation does not prove.

**Stop gate:** Install or load the packaged skill in its intended host and perform at least one end-to-end representative task.

### Phase 8 — Maintain for platform change

Use platform release notes, deprecation notices, SDK changes, schema changes, and verified user-reported failures as update triggers. For each trigger:

1. Identify affected API/data records and dependent examples.
2. Confirm the change from primary sources for the target version.
3. Update catalogs, retrieval indexes, examples, and compatibility rules.
4. Re-run impacted retrieval, harness, and regression cases, including negative tests.
5. Update version metadata and change log.
6. Publish a new skill version with compatibility notes through the Phase 6 review path, or use the explicit unreviewed-release path when independent review is unavailable.

Do not claim continuous monitoring unless an actual scheduled process exists. If updates are manual, state that source currency is checked as of the recorded date.

## Copyable skill file template

Use this as the starting point for the main instruction file. Name the file exactly what the host loads (`AGENTS.md`, `SKILL.md`, `skill.md`); include the frontmatter block only for hosts that require it. Keep the file within its size budget; put detailed evidence in references.

````markdown
---
name: [lowercase-skill-name]
description: [What the skill does, for which platform/version, and when to use it.]
---

# [Skill display name]

## Supported platform and version

- Product/module: [name]
- Supported versions: [exact range; distinguish tested from intended]
- Dependency stack: [every wrapper/library/backend version, pinned]
- Runtime/environment: [language, host, operating system, deployment context]
- Source checked: [date]
- Skill/reference release: [version]
- Validation: [highest completed level and exact tested versions, with scope limits]
- Review: [independent QA/QC and owner acceptance status, or “not performed”]

If the user’s target version is outside this range or unknown, establish it before using version-sensitive APIs. Do not claim compatibility beyond the evidence recorded in `[manifest-file]`, or in the version and validation sections above when no manifest exists.

## Reference routing

Core context — load on ALL tasks:
- `[file]`: [what it contains and why it matters]

On-demand modules — load by task:
- `[file]`: [which tasks need it and what it contains]

## Non-negotiable rules

1. [Version-specific breaking behavior, stated as a rule]
2. [Domain invariant, stated as a rule]
3. [Deprecated API] → [exact replacement] (full mapping in `[cross-reference file]`)

## Use the references first

Before writing or changing nontrivial code:

1. Search for the exact API/type/field and the user’s task pattern.
2. Open the full record, including signature, version, return behavior, constraints, and source path.
3. Inspect at least one relevant example and its tested status.
4. Check cross-references, deprecations, and known issues.
5. If evidence conflicts or is missing, investigate the supported primary sources or ask for the missing runtime/version context. Keep unresolved behavior explicit.

Search interface:

```text
[command] [query] --kind [api|field|example|schema|format|issue] [--version VERSION] [--detail]
[command] --check    # integrity self-check; exits nonzero naming stale records
```

Always report the evidence files/record paths used. Never invent API names, arguments, return values, defaults, or format rules.

## Coding rules

- Preserve exact spelling, receiver/type, argument order, return behavior, and version scope from the catalog.
- Keep [API methods], [object/data fields], [configuration], and [serialized/export fields] distinct.
- Follow the target runtime’s required context, lifecycle, permissions, and error handling.
- Preserve existing project conventions and unrelated data.
- Make assumptions visible, especially [domain-specific sizing, units, identity links, defaults, or destructive behavior].
- Prefer the smallest change that satisfies the request.
- Never generate calls for records marked `supported_in_target: false` or `Unverified`.

## Validation and response

Validate using the strongest available applicable level: [package / retrieval / static / isolated / target / regression]. State the exact level and environment, and state what that level does not prove. If the target application was unavailable, say that the result is not target-validated.

For generated or edited work, summarize:
- What changed and where
- Key evidence sources and catalog paths
- Validation performed and outcome
- Remaining assumptions, limitations, and follow-up checks

## Known limitations

- [Known version-specific behavior]
- [Unsupported tasks or data, including deferred items]
- [Validation gaps]
````

## Copyable manifest template

```json
{
  "$schema": "schemas/catalogs/manifest.schema.json",
  "name": "[lowercase-skill-name]",
  "status": "[draft | in-review | released-x.y.z-unreviewed | released-x.y.z]",
  "schema_version": "[version]",
  "source_check_date": "[YYYY-MM-DD]",
  "support_targets": {
    "[platform]": "[exact version or version note]",
    "[wrapper_or_library]": "[exact pinned version]",
    "[backend]": "[exact pinned version]"
  },
  "catalogs": {
    "[group]": ["references/[catalog].json"]
  },
  "schemas": {
    "records": "schemas/records/",
    "catalogs": "schemas/catalogs/"
  },
  "validation": {
    "harness": ["python tools/validate_catalogs.py", "python tools/run_examples.py"],
    "levels_completed": "[levels, exact tested versions, environment, and scope limits]",
    "negative_tests": "[what was corrupted and how the guard failed]"
  },
  "known_gaps": ["[gap and its effect on confidence]"],
  "deferred": [
    {
      "item": "[deferred API/class/task]",
      "rationale": "[why deferred, with measured evidence where available]",
      "reopen_criteria": "[what would re-open it]"
    }
  ],
  "unverified_records": ["[each Unverified record named individually]"]
}
```

Use `released-x.y.z` only after Phase 6 acceptance. An unreviewed release may optionally use this manifest with `released-x.y.z-unreviewed` status. Adjust the schema path and status values to the adopting host’s schema. The `deferred` and `unverified_records` arrays are framework-proposed machine-readable fields: OpenDSS demonstrates the underlying practices in prose and release records, but its manifest does not use these arrays. Validate these fields against the adopting host’s manifest schema before publishing.

## Copyable evidence record templates

### API or behavior record

```yaml
id: [stable-record-id]
kind: api | field | schema | behavior | format
name: [exact name]
namespace_or_type: [receiver/type/module]
signature_or_shape: [exact signature or schema]
arguments: [names, types, required/optional, constraints]
returns_or_effects: [documented behavior]
errors_or_edge_cases: [known conditions]
version_range: [from/to or unknown]
supported_in_target: [true | false]
evidence_level: Official-current | Official-versioned | Observed-working | Observed-export | Example-only | Inferred | Unverified
source_ids: [ids resolving in the shared source index]
source:
  title: [source title]
  url_or_path: [URL or local path]
  section_or_record: [anchor, page, JSON path, line, etc.]
  accessed_or_captured: [YYYY-MM-DD]
tested:
  target_version: [exact version or null]
  environment: [runtime/environment or null]
  result: [pass/fail/not-run]
notes: [scope limits and conflicts]
```

### Example record

```yaml
id: [stable-example-id]
task: [what it demonstrates]
file: [path]
language_or_format: [name]
platform_version: [exact version or unknown]
dependencies: [required libraries, equipment data, configuration, model context]
evidence_level: [label]
execution_status: [executed-pass | executed-fail | inspected-only | example-only]
expected_result: [specific observable outcome]
known_limits: [what the example does not establish]
source_ids: [ids resolving in the shared source index]
source: [provenance]
```

## Release audit checklist

Before publishing a skill or version update, verify the applicable items below.

**All releases:**

- [ ] Skill metadata describes actual supported tasks and platform scope.
- [ ] Tested versions are separated from intended but untested versions.
- [ ] Source check date and release/version metadata are present.
- [ ] `LICENSE` is present and covers bundled source excerpts and examples.
- [ ] The instruction file or README records the full dependency stack.
- [ ] Both the instruction file and README record whether independent review occurred.
- [ ] Every used API and format rule has provenance and a version label.
- [ ] Current official docs and relevant release notes were checked.
- [ ] Namespaces, fields, methods, schemas, and UI labels remain distinct.
- [ ] Examples identify dependencies and execution status.
- [ ] The instruction file uses the exact host filename and stays within its size budget.
- [ ] A routing map distinguishes core (all-task) references from on-demand modules.
- [ ] Non-negotiable guardrails and deprecated-to-replacement mappings are present.
- [ ] Retrieval supports exact lookup, full-record inspection, stable source citations, and structured output when offered.
- [ ] The retrieval integrity self-check was run and proven to fail on a corrupted scratch copy.
- [ ] Search paths and references work from a clean install.
- [ ] Core tasks and prior failure cases were replayed.
- [ ] Validation claims match captured evidence.
- [ ] Any public release without independent review is labeled unreviewed and makes no validated or accepted claim.
- [ ] Known gaps, unsupported cases, and migration notes are visible.
- [ ] The README states the host and loading mechanism and explicit non-claims.
- [ ] The packaged skill completed an end-to-end task in its intended host.

**Validated releases:**

- [ ] The manifest pins the full dependency stack, not only the target platform.
- [ ] Every catalog has a schema, and the harness verifies each manifest/catalog schema pairing.
- [ ] The validation harness is committed and re-runnable, with environment recorded per result.
- [ ] Golden fixtures are revision-pinned where output comparison is possible; any golden change has a new revision and recorded reason.
- [ ] Negative tests prove each guard fails loudly and names the failure.
- [ ] Validation scope limits state what was not proven.
- [ ] Independent QA/QC and architect/owner acceptance are recorded, with findings and corrections verified by re-running harnesses.
- [ ] The release record contains the five named sections; repository-root `CHANGELOG.md` exists and its dates match the git history.
- [ ] Deferred items carry rationale and re-open criteria, and retrieval answers them truthfully.
- [ ] Each `Unverified` record is named individually in the release record.

## Reference implementations

Three working skills in this repository family demonstrate the framework at different maturity levels. Use them as concrete patterns, not as substitutes for the phases above.

- **`Godot_AI_Coder_Reference`** (Godot 4.7 / GDScript 2.0) demonstrates several instruction-file requirements: a file index and routing map separating core context (load on all tasks) from on-demand subsystem modules, a numbered list of non-negotiable version-specific rules, an anti-hallucination cross-reference mapping deprecated 3.x/4.0 APIs to exact 4.7 replacements, golden reference scripts, and a headless CLI validation workflow.
- **`milsoft_windmil_lua_coding_assist`** (Milsoft WindMil Lua) demonstrates the minimum core package: a zero-dependency retrieval tool returning `filename#JSON-path` citations, domain invariants captured as instruction rules (open-switch A/B pairing with reciprocal GUIDs, consumer-parent transformer relationships, zero-based export indexes vs one-based column labels), and honest evidence labels — an export proves file format, not a successful import, and unconfirmed imports are disclosed in the README.
- **`OpenDSS_AltDSS_Coding_Assist`** (OpenDSS / AltDSS-Python) demonstrates the full validated-release path: a `manifest.json` pinning the entire stack (AltDSS-Python 0.2.4, DSS-Python 0.15.7, DSS C-API 0.14.5, OpenDSSDirect.py 0.9.4), a schema per catalog with the harness verifying every pairing, a committed validation harness (schema runner, example runner, fixture runner, readbacks, cross-interface comparison), revision-1 golden fixtures with tamper tests, a retrieval tool whose `--check` mode re-derives indexes and fails loudly, per-package coder/QA-QC handoffs and architect audits with owner acceptance decisions, explicit deferrals with re-open criteria, and a release record with the five named sections and one individually named `Unverified` record.

A new skill should start from the minimum core package, then add the manifest, schemas, harness, fixtures, and independent review as it begins to claim validated status. Do not skip the instruction-file requirements at any maturity level: routing and guardrails help prevent confident generation from unevidenced memory.
