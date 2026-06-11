# Research: sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCMCAsmInfo.cpp

Source group: `group-006544-180bf127c878`
Grouped report: `Docs/researches/groups/group-006544-180bf127c878_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCMCAsmInfo.cpp`
- Purpose: defines PowerPC ELF/XCOFF asm-info properties, specifier spellings, and constant/relocatable evaluation for `MCSpecifierExpr`.
- Important symbols: `elfAtSpecifiers`, `xcoffAtSpecifiers`, `evaluateAsInt64`, `PPC::evaluateAsConstant`, `evaluateAsRelocatable`, `PPCELFMCAsmInfo`, and `PPCXCOFFMCAsmInfo`.
- Dependencies: MC asm-info base classes, MC expr/value evaluation, target triple, and raw_ostream printing.
- Integration: this is where target-specific `@specifier` syntax becomes printable/evaluable MC behavior. It also sets many assembly defaults such as pointer size, endianness, comment syntax, exception style, and directive forms.
- Risks: constant folding for specifier expressions is intentionally limited; when signedness depends on instruction context and there is no assembler context, folding is disabled. XCOFF rejects little-endian targets outright with `report_fatal_error`.
- Study notes: `evaluateAsRelocatable` folds absolute expressions through selected specifiers like `@l`, `@ha`, `@higher`, etc., but otherwise preserves the specifier on the `MCValue` for later relocation selection.
