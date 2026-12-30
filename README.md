# coding_assistant_framework_skill

A framework and copyable templates for building an evidence-based coding-assistant skill for a specific programming language, platform, or application version. It treats platform knowledge as maintained, versioned evidence rather than model memory, and defines the requirements a skill must meet to produce correct, reviewable, and honestly validated work.

## Contents

- [`Coding_Assistant_Skill_Framework_Template.md`](Coding_Assistant_Skill_Framework_Template.md) — the full framework:
  - Design rules (evidence before recall, explicit currentness, routing, pinned stacks, negative tests, independent review).
  - Evidence model with provenance labels and a shared source index when shared `source_ids` are used.
  - Required package structure: minimum core (instruction file, README with host/loading details, catalogs, examples, retrieval tool, LICENSE) and validated-release additions (manifest, schemas, validation harness, golden fixtures, workflow guides, review artifacts, release record, changelog).
  - Instruction-file requirements: exact host filename, size budget, reference routing map, non-negotiable guardrails, evidence-first workflow, and truthful validation language.
  - A nine-phase development workflow (Phases 0–8) with stop gates, from scope contract through independent review and maintenance.
  - Copyable templates: skill instruction file, `manifest.json`, API/example evidence records.
  - A release audit checklist.
- [Independent DeepSeek audit handoff](docs/handoffs/DeepSeek_Independent_Audit_handoff.md) — a read-only assignment for a separate auditor session, with evidence paths, a coverage matrix, severity definitions, and a required report format.
- [Independent QA/QC audit report](docs/audits/Independent_QAQC_Audit_04b76f4.md) — DeepSeek’s `PASS WITH MINOR FINDINGS` report against head `04b76f4`.
- [Audit remediation record](docs/audits/Independent_QAQC_Audit_04b76f4_remediation.md) — dispositions and verification for the report’s five minor findings and two observations.

## Reference implementations

The framework is derived from three working skills; each demonstrates a different maturity level:

- [Godot_AI_Coder_Reference](https://github.com/KupipiKuki/Godot_AI_Coder_Reference) — routing map, non-negotiable version rules, and deprecated-to-replacement anti-hallucination mappings for Godot 4.7.
- [milsoft_windmil_lua_coding_assist](https://github.com/KupipiKuki/milsoft_windmil_lua_coding_assist) — minimum core package with a zero-dependency retrieval tool, domain invariants, and honest export-vs-import evidence labels for Milsoft WindMil Lua.
- [OpenDSS_AltDSS_Coding_Assist](https://github.com/KupipiKuki/OpenDSS_AltDSS_Coding_Assist) — full validated-release path: pinned dependency manifest, schema-per-catalog harness, golden fixtures with tamper tests, independent QA/QC and owner acceptance, and a five-section release record.

## How to use

1. Copy `Coding_Assistant_Skill_Framework_Template.md` into your project.
2. Complete Phase 0 (scope contract) and gather the framework inputs, including the host’s instruction-file name and size limits.
3. Build the minimum core package first. If independent review is unavailable, label any public release `released-x.y.z-unreviewed`; add the manifest, schemas, harness, and independent review before claiming validated status.
4. Replace every bracketed placeholder, then run the applicable release audit checklist items before publishing.
