# Research: sources/llvm-project/llvm/test/MC/MachO/osx-version-min-load-command.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/osx-version-min-load-command.s`
Purpose: positive test for plain `.macosx_version_min` producing `LC_VERSION_MIN_MACOSX`. It uses `25.3.1` to isolate encoding from policy. Risk is low but this is a baseline Darwin load-command test.
