# Research: sources/llvm-project/llvm/test/tools/llvm-cov/report.cpp

Source group: `group-006996-22991af24aea`
Grouped report: `Docs/researches/groups/group-006996-22991af24aea_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-cov/report.cpp`
- Purpose/role: End-to-end test for `llvm-cov report` summaries, `-show-functions` filtering, and multi-function listing in `show` output.
- Key content: Defines `foo`, `bar`, `func`, and `main`; coverage expectations explicitly encode region/function/instantiation/line totals. Later RUN lines verify text function views and presence of multiple mangled function sections.
- Risks/study notes: Sensitive to exact summary formatting and symbol names (`_Z3foob`, `_Z3barv`, `_Z4funcv`). Good compact specimen for report-table schema and function filtering behavior.
