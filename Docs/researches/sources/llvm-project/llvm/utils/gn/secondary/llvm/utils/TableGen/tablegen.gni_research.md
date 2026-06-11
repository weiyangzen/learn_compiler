# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/utils/TableGen/tablegen.gni

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/utils/TableGen/tablegen.gni`
Defines template `tablegen` around `compiled_action`, generating `.inc` outputs with depfiles, include paths, `--write-if-changed`, configurable `td_file/output_name/tool`, and a public config exporting `target_gen_dir/root_build_dir`. Role is the GN abstraction for invoking `llvm-tblgen`. Risk/study: include path duplication with CMake is explicitly called out as tech debt.
