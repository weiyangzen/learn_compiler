# Research: sources/llvm-project/llvm/utils/lit/tests/xunit-output.py

Source group: `group-007293-f162c2e81485`
Grouped report: `Docs/researches/groups/group-007293-f162c2e81485_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/xunit-output.py`
- Purpose: broader XUnit XML regression test covering pass, fail, skipped/excluded, missing-feature, and unsupported cases.
- Important symbols/config: `UNSUPPORTED: system-windows`; optional `xmllint` well-formedness check; expected attributes for `tests`, `failures`, `skipped`, `time`, and per-test skip messages.
- Dependencies: `%{lit}`, shell `sh`, optional `xmllint`, `FileCheck`, xunit input suite.
- Integration role: stabilizes lit’s XML schema/output contract for test infrastructure.
- Risks: platform exclusion indicates Windows-specific output differences; XML text and time formatting are brittle surfaces.
- Study notes: distinguishes three skip reasons in XML: not selected, missing feature, unsupported configuration.
