# Research: sources/llvm-project/llvm/tools/llvm-objcopy/BitcodeStripOpts.td

Source group: `group-007207-2a34be6bab96`
Grouped report: `Docs/researches/groups/group-007207-2a34be6bab96_research.md`

## `sources/llvm-project/llvm/tools/llvm-objcopy/BitcodeStripOpts.td`
Defines the option schema for the `llvm-bitcode-strip` personality using TableGen/libOption. Only a small surface is exposed: `--help`, `--version`, `-r`/`remove`, and `-o` output, matching the later parser’s requirement that an action and explicit output be provided. It integrates by generating `BitcodeStripOpts.inc`, consumed in `ObjcopyOptions.cpp` to build `BitcodeStripOptTable`. Study note: this file expresses CLI contract only; behavior such as which sections/segments are removed lives in the parser/driver, not here.
