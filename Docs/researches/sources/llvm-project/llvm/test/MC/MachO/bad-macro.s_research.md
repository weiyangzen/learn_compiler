# Research: sources/llvm-project/llvm/test/MC/MachO/bad-macro.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/bad-macro.s`
Purpose: checks a warning for macros defined with named parameters that are never referenced by name in the body. The body still expands to two `movl` instructions, so this is about user guidance, not expansion failure. Risk: macro parser/pretty-printer changes could drop the warning or alter expansion text.
