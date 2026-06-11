# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/CodeGen/CGPluginTest/Plugin/BUILD.gn

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/CodeGen/CGPluginTest/Plugin/BUILD.gn`
Creates loadable module `CGTestPlugin`, outputs it one directory above `target_out_dir`, and manually sets `-fPIC` on ELF. Role is the plugin artifact consumed by `CGPluginTest`. Risk/study: relative `output_dir` is a tight coupling to the test binary layout.
