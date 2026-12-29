# Independent QA/QC Audit Report — Framework PR #1

> This report was produced against the head recorded below and committed afterwards on the same branch. The audited content is `04b76f4`; this file itself is a later commit on that branch and is metadata, not evidence about the framework.

## 1. Audit identity

| Item | Value |
| --- | --- |
| Pull request | KupipiKuki/coding_assistant_framework_skill#1 (DRAFT) |
| **Reviewed head SHA** | **`04b76f440e80a0a3731edd3c750c336449686b39`** |
| Head branch | `vibe/framework-requirements-cd7487` |
| Base branch | `main` @ `25fecee` ("Initial Release") |
| Head unchanged during audit | Confirmed — PR API reported the same `headRefOid` before and after inspection |
| Audit date | 2026-12-29 02:31 UTC |
| Auditor | Mistral-hosted agent session, QA/QC auditor role, read-only during evidence collection |
| Diff scope | 3 files, +461/−31 |

**Framework files inspected** (full current content, not only the diff): `Coding_Assistant_Skill_Framework_Template.md` (488 lines), `README.md` (30 lines), `docs/handoffs/DeepSeek_Independent_Audit_handoff.md` (222 lines), plus `git show main:` of both substantive files.

**Reference repositories inspected:**

| Repository | HEAD | Files inspected |
| --- | --- | --- |
| `Godot_AI_Coder_Reference` | `6af8ba1` | `AGENTS.md` (full, 45 lines), `README.md` presence, `godot_ref.py`, `godot_4_7_cross_reference.json`, `modules/godot_4_7_testing_debugging.json`, full tree, `scripts/` and `examples/` inventory |
| `milsoft_windmil_lua_coding_assist` | `4faa35c` | `AGENTS.md` (full), `README.md` (full), `windmil_ref.py` (imports and citation format), full tree, `examples/`, `scripts/reference/`; confirmed absence of `manifest.json` and `schemas/` |
| `OpenDSS_AltDSS_Coding_Assist` | `eb6d8c3` | `opendss_altdss_library/skill.md` (64 lines), `manifest.json` (`support_targets` and top-level keys), `docs/release/README.md` (headings and `Unverified`), `docs/implementation_plan.md` (decisions 16–25), `tools/validate_catalogs.py`, `tools/search_catalogs.py`, `references/fixtures.json`, `examples/fixtures/*/golden*.json`, `docs/handoffs/`, `docs/audits/` |

## 2. Verdict

**PASS WITH MINOR FINDINGS**

No Blockers and no Major findings. Seven findings: five Minor, two Observation. All Minor findings are localized wording or structure inconsistencies between co-located sections; none alters the evidence model, the stop gates, or the truthfulness of validation claims.

## 3. Findings

| ID | Severity | Location | Evidence | Impact | Recommended correction |
| --- | --- | --- | --- | --- | --- |
| AUD-01 | Minor | `Coding_Assistant_Skill_Framework_Template.md:89` vs checklist `:447-466` | The `LICENSE` artifact row ("Covers bundled source excerpts and examples.") is listed under "Minimum core (**every skill**)", but the "All releases:" checklist contains no `LICENSE` item. Same class: Design rule 10 (`:40`, "Pin the full stack") is only verified by the *validated*-release item `:470` ("The manifest pins the full dependency stack"). | A minimum-core release can pass the checklist while shipping no `LICENSE` and with unpinned dependencies, although both are stated as requirements for every skill. | Add an "All releases" item for `LICENSE` and one for pinning the full dependency stack in the instruction file. |
| AUD-02 | Minor | Table `:101-102` vs Phase 7 `:257-258` vs checklist `:465` | The table lists "Release record" and `CHANGELOG.md` under "**Validated-release additions**". Phase 7 ("Package and release") requires both unconditionally. The checklist says "CHANGELOG dates match the git history **when a changelog is present**". | Three sections disagree on whether a first, non-validated release must produce a release record and changelog; an author cannot tell what is mandatory. | State maturity explicitly in Phase 7 (for example "for validated releases, also produce …"), or move both to minimum core and drop the conditional checklist wording. |
| AUD-03 | Minor | `:85` and `:110`; `README.md:10` | Instruction-file requirement 1 (`:110`) requires the author to "state the host and loading mechanism in the README", but the minimum-core `README.md` row (`:85`) defines README contents without that item. Separately, `README.md:10` lists minimum core as "(instruction file, README, references, examples, retrieval tool)" and omits `LICENSE`. | Two conflicting definitions of required README content; the repository README misstates the framework's own minimum core. | Add "host and loading mechanism" to the `:85` README requirement; add `LICENSE` to `README.md:10`. |
| AUD-04 | Minor | Copyable skill template `:298` | "Do not claim compatibility beyond the evidence recorded in `[manifest-file]`." The skill template is the starting point for *every* skill, but `manifest.json` is a validated-release-only artifact (`:96`). | A minimum-core author is instructed to point at a file the framework does not require them to create, inviting a dangling reference or a copied placeholder. | Make the target conditional ("…in `[manifest-file]`, or in the version section above when no manifest exists"). |
| AUD-05 | Minor | `:365` status enum; `:225-240`; no solo-author guidance anywhere | `"status": "[draft \| in-review \| released-x.y.z]"` offers no value for a released but not independently reviewed skill, while `:240` forbids claiming "released" or "validated" without independent review and acceptance. The only generic fallback is `:53` ("If an input cannot be obtained, document the gap"), which concerns *inputs*, not unavailable *reviewers*. | A solo author has no way to record an honest released-but-unvalidated state in the manifest; the least-wrong choice (`released-x.y.z`) reads as more assurance than exists. | Add an explicit solo path plus a status value such as `released-x.y.z-unreviewed`, and require the release record's validation-levels section to state that independent review did not occur. |
| AUD-06 | Observation | `:484` | "`Godot_AI_Coder_Reference` … **demonstrates the instruction-file requirements**: a file index and routing map …, a numbered list of non-negotiable version-specific rules, an anti-hallucination cross-reference …, golden reference scripts, and a headless CLI validation workflow." The colon-scoped list is accurate, but Godot's `AGENTS.md` has no validation-language requirement (#6) and no known-limitations or escalation requirement (#7). | A reader may over-read the lead-in as "Godot satisfies all seven instruction-file requirements." Mitigated by the global hedge at `:19` ("not claims that every reference implementation already satisfies every one"). | Narrow the lead-in to "demonstrates several instruction-file requirements", or name the two Godot omits. |
| AUD-07 | Observation | Manifest template `:362-395` vs OpenDSS `manifest.json` | The template's `deferred[]` (item/rationale/reopen_criteria) and `unverified_records[]` arrays, and its lack of `$schema`, match no reference implementation: OpenDSS's manifest has neither array (top-level keys are `$schema, name, status, schema_version, source_check_date, plan, support_targets, catalogs, schemas, validation, known_gaps, phase_2_remediation, phase_status, next_actions`) and carries `$schema` explicitly. OpenDSS instead expresses deferrals as prose in the plan and manifest, and the `Unverified` record in the release record. | The two template fields' usability against a schema is unvalidated; an author may believe they are reference-proven. Permitted by the `:19` hedge, so not a defect in meaning. | Add `$schema` to the template and note that `deferred` and `unverified_records` are framework-proposed fields demonstrated in prose form by OpenDSS, not yet machine-validated by any reference. |

**Note on severity discipline.** AUD-02 is a genuine direct contradiction, which the severity definitions list as Blocker-eligible. It is not escalated because it is not central — it concerns which maturity level owns two artifacts, not the evidence model or a stop gate — and it cannot produce a false validation claim: Phase 6 `:240` and checklist `:463` independently forbid that, and the conditional wording at `:465` resolves the practical case.

## 4. Requirements coverage matrix

| Requirement area | Status | Evidence inspected | Finding ID |
| --- | --- | --- | --- |
| Evidence before recall and provenance labels | Confirmed | Design rule 1 `:27`; Evidence model seven labels `:56-62`; shared source index `:69`; WindMil `README.md` "Each result includes a source filename and JSON path"; OpenDSS `references/sources.json` (132 records) | — |
| Explicit version scope and source-check date | Confirmed | Design rule 2 `:28`; Framework inputs `:46-47`; Phase 0 stop gate `:124`; skill template `:294`; OpenDSS manifest `source_check_date` | — |
| Full dependency-stack pinning | Confirmed | Design rule 10 `:40`; `support_targets` template `:369-373`; OpenDSS `support_targets` pins six entries including `dss_python_backend` and `dss_capi` 0.14.5 | AUD-01 (checklist only) |
| Reference routing map: core versus on-demand | Confirmed | Instruction requirement 3 `:113-115`; Godot `AGENTS.md` §1 "Core Context (Load on ALL GDScript Tasks)" and "Specialized Subsystem Modules — Load On-Demand by Task" | — |
| Non-negotiable guardrails and deprecated-to-replacement mappings | Confirmed | Instruction requirement 4 `:116`; Godot `AGENTS.md` §2 (five numbered rules) and `godot_4_7_cross_reference.json` ("CRITICAL Anti-Hallucination Layer … maps deprecated 3.x/4.0 APIs to exact 4.7 replacements") | — |
| Domain invariants and namespace separation | Confirmed | Design rule 8 `:30`; WindMil `AGENTS.md` rules 4–7 (zero-based indexes vs one-based labels; A/B switch pairing with reciprocal GUIDs; consumer's parent is its transformer) | — |
| Minimum-core package versus validated-release artifacts | Partial | Table `:80-103`; Phase 7 `:242-262`; checklist `:447-478`; `README.md:10` | AUD-01, AUD-02, AUD-03 |
| Retrieval lookup, detail, citations, structured output, integrity check | Confirmed | Phase 3 `:161-180`; WindMil `windmil_ref.py` emits `f"{fn}#artifacts/{i}"` and `f"{fn}#{group}/{key}"`, stdlib-only imports; OpenDSS `--check` executed → PASS, exit 0 | — |
| Example catalogs, execution status, task workflow guides | Confirmed | Table `:87`; Phase 2 `:150-155`; validated `docs/workflows/` `:99`; WindMil `execution_status` and `scripts/reference/` | — |
| Schema validation and committed validation harness | Confirmed | Table `:96-97`; Phase 5 "Schema pairing" and "Committed harness" `:213-215`; OpenDSS `validate_catalogs.py` executed → "19/19 schema pairs passed", exit 0 | — |
| Golden fixtures, regression checks, negative and tamper tests | Confirmed | Design rule 11 `:41`; Phase 5 "Golden fixtures" and "Negative tests" `:219-220`; OpenDSS `fixtures.json` `revision: "1"`, `golden_daily.json` "at revision 1"; tamper evidence in `docs/implementation_plan.md` decisions 21, 24, 25 (alias registry corrupted eight ways, tampered fixture copy exits 1) | AUD-07 (template fields) |
| Validation levels and explicit scope limits | Confirmed | Phase 5 seven levels `:201-212`; "**Scope limits:** state what each validation level does not prove" `:221`; OpenDSS decision 20 ("validates the API layer … not independent numerical validation") | — |
| Independent QA/QC, architect review, and owner acceptance | Confirmed | Phase 6 `:225-240`; OpenDSS `docs/audits/` (coder, QA/QC, architect per package) and 25 numbered acceptance decisions | AUD-05 (solo path) |
| Deferrals, known gaps, and named unverified records | Confirmed | Phase 6 `:236-238`; "**Named unknowns**" `:74`; OpenDSS decision 17 (eight classes deferred, "re-opening them needs only a reason to test them") and `docs/release/README.md` naming `Line.epsrmedium` individually | AUD-07 |
| Release record, README non-claims, and changelog | Partial | Table `:101-102`; Phase 7 `:257-258`; checklist `:465`; OpenDSS `docs/release/README.md` has exactly the five named sections; WindMil `README.md` "It does not call an LLM or WindMil" | AUD-02 |
| Maintenance and regression triggers | Confirmed | Phase 8 `:263-273` (six-step trigger loop; "Do not claim continuous monitoring unless an actual scheduled process exists") | — |

**Partial-row justification.** Both `Partial` rows are **minor**, not blocking. Row 7's gaps are co-location inconsistencies (AUD-01, AUD-02, AUD-03) that an attentive author resolves by reading the stricter section; row 15's gap is the changelog conditionality (AUD-02). Neither omits a requirement from the framework — each states it in at least one place — so neither is a Major requirements gap.

## 5. Fact-check log

### Confirmed (26)

**OpenDSS claims**

1. Size gate of 90 lines (`:112`) — `docs/handoffs/Phase_5_Release_Record_Coder_handoff.md:72` "Keep it under 90 lines (it is 63 today)"; `:91` "`skill.md` is under 90 lines". Current `skill.md` is 64 lines, still under.
2. AltDSS-Python **0.2.4** (`:486`) — `manifest.json` `support_targets.altdss_python`.
3. DSS-Python **0.15.7** — `support_targets.dss_python`.
4. DSS C-API **0.14.5** — `support_targets.dss_capi` (and `dss_python_backend` 0.14.5).
5. OpenDSSDirect.py **0.9.4** — `support_targets.opendssdirect_py`.
6. "a schema per catalog with the harness verifying every pairing" — `validate_catalogs.py:8-9` docstring; executed → 19/19 PASS; 19 pairing entries.
7. "committed validation harness (schema runner, example runner, fixture runner, readbacks, cross-interface comparison)" — `tools/` contains `validate_catalogs.py`, `run_examples.py`, `run_fixtures.py`, eight `readback_*.py`, and `compare_interfaces.py`.
8. "revision-1 golden fixtures with tamper tests" — `references/fixtures.json` `"revision": "1"`; decision 19 "`golden_daily.json` at revision 1"; tamper runs recorded in decisions 21, 24 and 25.
9. "a retrieval tool whose `--check` mode re-derives indexes and fails loudly" — `search_catalogs.py:357 check_index`, `:407 check_aliases`, exit 1 on failure; executed → "Object index check: PASS", "Symbol alias check: PASS (1 registered)".
10. "`--check` … counts" — executed output "926 addressable records across 17 files", matching decision 25's recorded figures.
11. "per-package coder/QA-QC handoffs and architect audits with owner acceptance decisions" — `docs/handoffs/` and `docs/audits/` (Coder, QA/QC and architect triples per package); 25 numbered "Owner accepted" decisions.
12. "explicit deferrals with re-open criteria" — decision 17; eight classes deferred on scope grounds, "re-opening them needs only a reason to test them"; `opendss_objects.json` `status: "deferred"` with schema enum `["catalogued","deferred"]`.
13. "release record with the five named sections" — `docs/release/README.md` headings: Package versions, Source check date, Validation levels, Known gaps, Supported tasks (exactly five).
14. "one individually named `Unverified` record" — `docs/release/README.md:44` "The only `Unverified` record is `Line.epsrmedium`"; decision 25 concurs.

**Godot claims**

15. "file index and routing map separating core context (load on all tasks) from on-demand subsystem modules" — `AGENTS.md` §1 headings verbatim.
16. "a numbered list of non-negotiable version-specific rules" — §2, five numbered rules, each marked with its version scope.
17. "anti-hallucination cross-reference mapping deprecated 3.x/4.0 APIs to exact 4.7 replacements" — `AGENTS.md` §1 description of `godot_4_7_cross_reference.json` ("CRITICAL Anti-Hallucination Layer").
18. "golden reference scripts" — `AGENTS.md` "Golden Reference Scripts (`scripts/`)" with 12 scripts present.
19. "headless CLI validation workflow" — `modules/godot_4_7_testing_debugging.json` "The 3-Step Headless CLI Workflow (`--import` -> `-s` -> `--quit-after 600`)"; rule 5.
20. Flat-layout wording (`:104`) — core catalogs (`godot_4_7_basics.json`, `godot_4_7_functions.json`, `godot_4_7_cross_reference.json`) sit at repository root; the claim says "keeps its core catalogs at the repository root", which is accurate for the hybrid layout. Confirmed and correctly worded.

**WindMil claims**

21. "zero-dependency retrieval tool" — `windmil_ref.py` imports only `argparse`, `json`, `re` and `pathlib`.
22. "`filename#JSON-path` citations" — `f"{fn}#artifacts/{i}"`, `f"{fn}#{section}/{group}/fields/{i}"`, `f"{fn}#{group}/{key}"`, `f"{fn}#{section}"`.
23. "Python 3.9+ and no third-party packages" (`:175` example) — `README.md` "Requires Python 3.9+ and no third-party packages" (verbatim match).
24. "minimum core package" — tree has `AGENTS.md`, `README.md`, `references/`, `examples/`, `scripts/reference/`, `windmil_ref.py` and `LICENSE`, with **no** `manifest.json` and **no** `schemas/`, confirming the maturity characterization.

**WindMil evidence-model claims**

25. "an export proves file format, not a successful import" — `AGENTS.md` rule 8 "An exported example is evidence of file format, not proof of a new import."
26. "unconfirmed imports are disclosed in the README" — `README.md` "Import of this latest candidate has not been confirmed in WindMil."

### Disproved

None.

### Not verified

- OpenDSS `run_examples.py` and `run_fixtures.py` execution results. Not run; the handoff exempts the auditor, and no finding depended on them. The framework claims only that these runners exist and are committed, which inspection confirms.
- Whether any committed OpenDSS script reproduces the documented tamper corruptions (the negative tests are evidenced by architect-audit narrative and a fixture-checksum gate rather than a committed tamper script).

### Claim-breadth assessment

No claim was found to be broader than its evidence. The two derivation statements are correctly hedged: `:19` ("cross-checked against three … not claims that every reference implementation already satisfies every one") and `:69` ("drawn from the reference implementations", not "from all three"). No unsupported superlative or causal claim survives in the changed text: `:488` says routing and guardrails "**help prevent** confident generation from unevidenced memory" (hedged), and the removed main-branch wording was replaced. Godot's own "100% error-free" superlative is confined to the reference repository and is not repeated by the framework.

## 6. Verification log

Commands executed (all read-only during evidence collection):

```bash
git -C . log --oneline -5
git -C . branch -vv; git status --short; git remote -v
git -C . fetch origin vibe/framework-requirements-cd7487
git -C . rev-parse HEAD                      # 04b76f4… == PR headRefOid
gh pr view 1 --json number,title,headRefOid,isDraft,files,body
git -C . diff --stat main...HEAD             # 3 files, +461/-31
git -C . diff --check main...HEAD            # clean
git -C . diff main...HEAD -- …Template.md | grep '^-'   # regression scan of 31 removed lines
git -C . show main:Coding_Assistant_Skill_Framework_Template.md   # 308 lines
git -C . show main:README.md
```

Automated document checks:

- **Code-fence balance:** 10 fences, balanced. The 4-backtick outer block at `:280`–`:358` correctly nests the inner 3-backtick `text` block at `:326`/`:329`; then `json` `:362`/`:395`, `yaml` `:401`/`:424`, `yaml` `:428`/`:441`.
- **Manifest template JSON:** extracted from the fenced block and parsed with `json.loads` → parses successfully; keys `name, status, schema_version, source_check_date, support_targets, catalogs, schemas, validation, known_gaps, deferred, unverified_records`.
- **Internal anchor:** `[Reference implementations](#reference-implementations)` resolves to `## Reference implementations` at `:480`.
- **Relative links:** `Coding_Assistant_Skill_Framework_Template.md` and `docs/handoffs/DeepSeek_Independent_Audit_handoff.md` both exist. Eight external GitHub URLs are syntactically well formed and within this session's repository scope.
- **Phase sequence:** headings `Phase 0`–`Phase 8` at `:122, 128, 144, 161, 181, 201, 225, 242, 263` — contiguous, nine phases. Cross-references at `:88` ("see Phase 3", retrieval — correct) and `:272` ("Phase 6 review path" — correct). No stale reference to the former Phase 6 "Package and release" numbering.
- **Phase count:** `README.md:12` "nine-phase … (Phases 0–8)" matches the nine headings.
- **Whitespace:** `git diff --check` clean.

Reference-repository execution (read-only, using committed runners):

```bash
cd OpenDSS_AltDSS_Coding_Assist/opendss_altdss_library
python3 tools/search_catalogs.py --check   # PASS, exit 0, "926 addressable records across 17 files"
python3 tools/validate_catalogs.py         # "19/19 schema pairs passed / RESULT: PASS", exit 0
wc -l skill.md                             # 64 (under the 90-line gate)
```

Fact-source inspections: `manifest.json` (`support_targets` and top-level keys via `json`), `docs/release/README.md` (heading scan and `Unverified` grep), `docs/implementation_plan.md` (decisions 16–25), `references/fixtures.json` (revision extraction), `windmil_ref.py` (imports and `source` f-strings), WindMil `AGENTS.md` and `README.md` (full text), Godot `AGENTS.md` (full text) and its file tree.

## 7. Residual risks and limitations

- **Documentation-only audit.** This audit established that the framework accurately describes the reference skills and that its internal structure is consistent. It did not establish that a new author can succeed with it; no new skill was built end to end against the template, so usability is judged by inspection rather than by construction.
- **Reference repositories are mutable.** Findings are pinned to Godot `6af8ba1`, WindMil `4faa35c` and OpenDSS `eb6d8c3`. If any reference advances, the state claims at `:484-486` need re-checking.
- **OpenDSS runtime claims only partially exercised.** `search_catalogs.py --check` and `validate_catalogs.py` were run. `run_examples.py`, `run_fixtures.py`, the readback tools and the comparison tool were not, so the "19 examples / three fixtures run green" record is accepted from the audit documents rather than reproduced.
- **Tamper and negative-test evidence is documentary.** OpenDSS's negative tests are proven by architect-audit narrative (decisions 21, 24, 25) and a fixture-checksum gate, not by a committed tamper-test script. That satisfies the framework's "demonstrate … and name the failure" requirement as written, but a future reader cannot re-run the tamper proof from `tools/` alone.
- **AUD-05 was reasoned, not tested.** No full solo-author walkthrough was performed, so the practical severity of the missing status value is inferred from the template text.
- **Not a style review.** Prose quality, tone and length were not evaluated; the handoff explicitly excludes general style preferences.
- The framework's own `deferred` and `unverified_records` manifest fields are unvalidated against any reference schema (AUD-07); a future author could find they do not fit a `manifest.schema.json`-style validation.

## 8. Merge recommendation

**Mergeable as-is; the five Minor items are recommended for a follow-up commit on this branch before undrafting.** They are small, self-contained documentation edits:

1. Add `LICENSE` and full-stack-pinning items to the "All releases" checklist (AUD-01).
2. Align Phase 7's release-record and CHANGELOG language with the maturity table and the conditional checklist wording (AUD-02).
3. Reconcile required README content at `:85` with `:110`, and add `LICENSE` to `README.md:10` (AUD-03).
4. Make the `[manifest-file]` reference conditional in the skill template (AUD-04).
5. Add an explicit solo-author path and an honest status value (AUD-05).

AUD-06 and AUD-07 are optional polish and can ship unchanged, because the global hedge at `:19` already limits what the reference section claims.

None of these blocks the framework's central purpose: the evidence model, the nine stop gates, the negative-test rule and the independent-review gate are coherent, internally consistent and faithfully derived from the three references. The author's stated pre-audit corrections are independently verified — the flat-layout wording is now accurate, the phase count matches, the maturity-level checklist no longer contradicts itself on the validated path, the manifest-path placeholder no longer invents a `references/` location, and the unsupported causal wording is gone.

**Caveat on independence.** This auditor is the one the handoff was written for, not a second independent reviewer. The repository owner's review of this report remains the acceptance step, and this report is evidence, not merge approval. The pull request is correctly left in draft.
