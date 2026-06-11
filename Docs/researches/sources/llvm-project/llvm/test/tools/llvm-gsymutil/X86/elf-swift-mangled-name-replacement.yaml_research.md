# Research: sources/llvm-project/llvm/test/tools/llvm-gsymutil/X86/elf-swift-mangled-name-replacement.yaml

Source group: `group-007002-7091222c7ebe`
Grouped report: `Docs/researches/groups/group-007002-7091222c7ebe_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-gsymutil/X86/elf-swift-mangled-name-replacement.yaml`
Purpose: Swift analogue of the previous test, ensuring same-range dedup replaces a shortened DWARF name with the full Swift-mangled symbol-table name. Important symbols are DWARF `make_ftype`, source file `main.swift`, and symbol `$s4main10make_ftypeyyF` over the same address range. Dependencies are unchanged; integration role is language-specific coverage for name replacement logic, demonstrating it is not limited to Itanium C++ mangling. Risk/study note: this guards heuristics around preserving line tables while upgrading displayed names to ABI-relevant symbol forms.
