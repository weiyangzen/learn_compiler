# Research: sources/llvm-project/llvm/test/tools/llvm-gsymutil/ARM_AArch64/macho-gsym-callsite-info-exe.yaml

Source group: `group-007002-7091222c7ebe`
Grouped report: `Docs/researches/groups/group-007002-7091222c7ebe_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-gsymutil/ARM_AArch64/macho-gsym-callsite-info-exe.yaml`
Purpose: same callsite feature as the previous test, but against a full Mach-O executable instead of a dSYM. Important content is the executable’s richer load-command set (`LC_MAIN`, `LC_FUNCTION_STARTS`, `LC_DYLD_INFO_ONLY`, export trie, full symbol table) plus the same external `callsites.yaml` mapping for `func_mainBin_dec_call_everything`. Dependencies remain `split-file`, `yaml2obj`, `llvm-gsymutil`, and `FileCheck`; integration role is proving that callsite augmentation works directly from an executable image and not only from stripped debug bundles. Risk/study note: this fixture exercises symbol/disassembly-derived address layout more heavily, so it is sensitive to exact function start offsets and export/symbol consistency.
