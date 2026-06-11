# Research: sources/llvm-project/llvm/utils/lit/tests/xunit-output-report-failures-only.py

Source group: `group-007293-f162c2e81485`
Grouped report: `Docs/researches/groups/group-007293-f162c2e81485_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/xunit-output-report-failures-only.py`
- Purpose: validates XUnit XML generation when lit is asked to report failures only.
- Important symbols/config: `--report-failures-only --xunit-xml-output %t.xunit.xml`; checks only one failing testcase is serialized and failure text is XML-safe via CDATA splitting.
- Dependencies: `%{lit}`, `%{inputs}/xunit-output`, `FileCheck`.
- Integration role: regression coverage for CI/reporting consumers that expect reduced XML output.
- Risks: tightly coupled to XML formatting and escaping strategy for `]]>` inside failure text.
- Study notes: confirms suite/test counts shrink to only included failures, not all discovered tests.
