# Research: sources/perfetto/src/trace_processor/metrics/sql/android/composer_execution.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/composer_execution.sql`
A templated helper that reduces HWC per-frame execution to a single duration and validation mode by looking at `HwcPresentOrValidateDisplay`, `HwcValidateDisplay`, and the immediate next `HwcPresentDisplay` on the same display. Key outputs are `raw_hwc_function_spans` and templated `{{output}}`; dependencies are `slice`, `LEAD`, string splitting, and caller-supplied `{{output}}`. Integration role is reusable HWC timing logic for other metrics; risks/study notes: it only inspects the next slice, so unexpected interleaving can misclassify or zero out execution time.
