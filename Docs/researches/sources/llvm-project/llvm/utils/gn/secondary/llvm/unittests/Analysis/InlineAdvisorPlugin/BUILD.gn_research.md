# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/Analysis/InlineAdvisorPlugin/BUILD.gn

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/Analysis/InlineAdvisorPlugin/BUILD.gn`
Defines non-Windows `loadable_module("InlineAdvisorPlugin")` placed next to `AnalysisTests` via `output_dir = rebase_path(get_label_info(..., "target_out_dir"))`. It intentionally links only header targets and manually adds `-fPIC` on ELF. Risk/study: plugin/load path assumptions and manual PIC are GN-specific maintenance points.
