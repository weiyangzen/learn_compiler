# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/DebugInfo/LogicalView/BUILD.gn

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/DebugInfo/LogicalView/BUILD.gn`
Builds `DebugInfoLogicalViewTests` with logical-view libs and all-target disassembler deps, reuses DWARF helper sources, and writes `llvm.srcdir.txt` into `target_out_dir`. Role is a test target that needs runtime access to source-relative inputs. Risk/study: comments explicitly flag GN-time file emission and cwd assumptions as non-ideal.
