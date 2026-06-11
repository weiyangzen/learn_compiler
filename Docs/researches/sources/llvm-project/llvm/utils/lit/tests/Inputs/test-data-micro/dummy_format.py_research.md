# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/test-data-micro/dummy_format.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/test-data-micro/dummy_format.py`
Custom `FileBasedTest` implementation reading INI files via `configparser` and producing a `lit.Test.Result` with metrics plus multiple micro-results. Important symbols are `execute`, `result_code`, `result_output`, `addMetric`, and `addMicroResult`; metrics are built from `eval(value_str)` into `IntMetricValue`/`RealMetricValue`. Integration role is testing lit support for micro test results in text/JSON/ResultDB outputs. Risk/study note: `eval()` is unsafe in general but acceptable in controlled fixture input.
