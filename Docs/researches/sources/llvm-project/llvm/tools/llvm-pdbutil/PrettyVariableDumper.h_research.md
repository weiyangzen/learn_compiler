# Research: sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyVariableDumper.h

Source group: `group-007210-88fd7c996784`
Grouped report: `Docs/researches/groups/group-007210-88fd7c996784_research.md`

## `sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyVariableDumper.h`
Declares the variable/data pretty-printer. Notable APIs are overloaded `start()` for `PDBSymbolData` and `PDBSymbolTypeVTable`, `startVbptr()`, and right-side declarator callbacks for arrays/function signatures/pointers. This class is the main bridge between raw PDB type trees and C/C++-style field/global spellings.
