# Research: sources/llvm-project/llvm/lib/TargetParser/CMakeLists.txt

Source group: `group-006639-bd99137d588a`
Grouped report: `Docs/researches/groups/group-006639-bd99137d588a_research.md`

## `sources/llvm-project/llvm/lib/TargetParser/CMakeLists.txt`
- Builds `LLVMTargetParser` from the parser sources in this directory, enables `-Werror=global-constructors` when configured, and links Solaris `kstat` explicitly when needed.
- Integration-wise, this is the component boundary for all target-parser logic; notable configuration dependencies are `Support`, generated `target_parser_gen`, and the fact that `XtensaTargetParser.cpp` is listed even though it is not part of the provided subset.
