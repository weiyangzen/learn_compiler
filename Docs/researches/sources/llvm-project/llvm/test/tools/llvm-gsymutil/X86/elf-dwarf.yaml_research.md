# Research: sources/llvm-project/llvm/test/tools/llvm-gsymutil/X86/elf-dwarf.yaml

Source group: `group-007002-7091222c7ebe`
Grouped report: `Docs/researches/groups/group-007002-7091222c7ebe_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-gsymutil/X86/elf-dwarf.yaml`
Purpose: broad ELF+x86_64 smoke test covering conversion, address lookup, stdin-driven lookup, verbose lookup, and full GSYM dump for a DWARF-bearing executable. Important configuration is the rich ELF fixture: GNU build-id note, multiple runtime sections, a single DWARF `main` function with line table, and a larger symbol table providing runtime/compiler-generated functions such as `_init`, `_start`, `__libc_csu_init`, and `_fini`. Dependencies are `yaml2obj`, `llvm-gsymutil`, and `FileCheck`; integration-wise it validates that DWARF supplies line info while the symbol table backfills additional functions, and that the dump layout matches GSYM header/address/string-table encoding. Study notes: this fixture is useful as the baseline reference for normal ELF conversion behavior and for understanding pruning of overlapping DWARF/symbol-table entries.
