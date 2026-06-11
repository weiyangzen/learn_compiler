# Research: sources/llvm-project/llvm/unittests/MC/SystemZ/CMakeLists.txt

Source group: `group-007251-75935e83d3c2`
Grouped report: `Docs/researches/groups/group-007251-75935e83d3c2_research.md`

## `sources/llvm-project/llvm/unittests/MC/SystemZ/CMakeLists.txt`
- Purpose: build definition for SystemZ MC tests.
- Important symbols/configuration: adds a target-private include directory, links `SystemZ`, parser/disassembler/MC/support layers, and builds lexer plus disassembler tests.
- Dependencies/integration/risk/study notes: like AMDGPU, this target reaches into backend internals and depends on target-specific parser support.
