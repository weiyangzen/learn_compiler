# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llc/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llc/BUILD.gn`
Purpose: builds the `llc` code generator driver. Key symbols: deps on CodeGen/AsmPrinter/MIRParser/SelectionDAG/Passes/Targets/transforms; sources `NewPMDriver.cpp` and `llc.cpp`; exports executable symbols for plugins on non-mac/non-win. Integration: primary IR-to-assembly/object backend driver. Risks/study: plugin support requires linker flag parity with other tools.
