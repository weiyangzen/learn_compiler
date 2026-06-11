# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/Inputs/verify_split_dwarf_debug_names_exe.yaml

Source group: `group-006997-75fd351070bb`
Grouped report: `Docs/researches/groups/group-006997-75fd351070bb_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/Inputs/verify_split_dwarf_debug_names_exe.yaml`
Executable-side skeleton for split-DWARF `.debug_names` verification. It defines one `main` symbol, DWARF v5 skeleton sections, a `.debug_names` accelerator table, and a `debug_addr` entry pointing at `main`; `debug_str` supplies `main.dwo`, `.`, `main`, `int`, and `Foo`. Its role is to pair with DWO-side files so `llvm-dwarfdump -verify` can check cross-file name index resolution for split DWARF. Risk is that `.debug_names` payloads are opaque hex blobs, so maintenance requires careful synchronization with DIE/string layouts.
