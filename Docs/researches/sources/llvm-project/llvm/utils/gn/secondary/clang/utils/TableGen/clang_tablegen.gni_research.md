# Research: sources/llvm-project/llvm/utils/gn/secondary/clang/utils/TableGen/clang_tablegen.gni

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang/utils/TableGen/clang_tablegen.gni`
Defines the `clang_tablegen` template as a wrapper over generic `tablegen`, injecting `//clang/include` into include paths and selecting `//clang/utils/TableGen:clang-tblgen` as the generator. This is core build-system abstraction for all Clang-specific codegen. Study it when adding any new generated Clang header/source.
