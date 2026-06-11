# Research: sources/llvm-project/llvm/test/tools/dsymutil/Inputs/fat-test.c

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/fat-test.c`
Purpose: source for multi-architecture Mach-O/fat-binary dsymutil fixtures. Important content: preprocessor branches define different globals per architecture (`x86_64h_var`, `arm64_var`, etc.), with comments documenting `clang`, `libtool`, and `lipo` commands to build fat objects or dylibs. Dependencies/integration: ensures each slice can be identified in tests. Risks/study notes: architecture macros themselves are the payload.
