# Research: sources/llvm-project/llvm/utils/gn/secondary/compiler-rt/lib/ubsan/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/compiler-rt/lib/ubsan/BUILD.gn`
This is the main UBSan packaging file: it builds common sources, standalone extras, C++ handlers, runtime thunks, static/shared libraries, version scripts, and dynamic symbol lists. Key integration points are sanitizer_common/interception deps, `gen_version_script`, `gen_dynamic_list`, macOS-specific shared-link weak symbols, and non-mac split between plain, loop-detect, and C++ archives; risks are cross-product complexity and platform asymmetry, especially because macOS folds C++ pieces into `ubsan_static` while other OSes split them.
