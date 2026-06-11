# Research: sources/llvm-project/llvm/unittests/XRay/FDRRecordPrinterTest.cpp

Source group: `group-007271-5f24d0aaefa7`
Grouped report: `Docs/researches/groups/group-007271-5f24d0aaefa7_research.md`

## `sources/llvm-project/llvm/unittests/XRay/FDRRecordPrinterTest.cpp`
- Purpose: tests human-readable formatting of XRay FDR records via `RecordPrinter`.
- Coverage/integration: template helpers generate record instances and expected strings for generic record kinds; explicit tests cover `FunctionRecord` enter/exit/tail-exit/enter-arg variants; risk is limited to formatting churn, but this file fixes the intended CLI/debug text surface.
