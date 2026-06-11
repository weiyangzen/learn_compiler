# Research: sources/llvm-project/llvm/tools/llvm-objcopy/llvm-objcopy.cpp

Source group: `group-007207-2a34be6bab96`
Grouped report: `Docs/researches/groups/group-007207-2a34be6bab96_research.md`

## `sources/llvm-project/llvm/tools/llvm-objcopy/llvm-objcopy.cpp`
Main executable entrypoint and runtime dispatcher for the `llvm-objcopy` multi-call binary. Key pieces are `getDriverConfig` (tool-name based personality selection), `executeObjcopy` (input-type dispatch plus output writing and permission/date preservation), and raw-input helpers `executeObjcopyOnRawBinary` / `executeObjcopyOnIHex`; actual transformations are delegated to format-specific libraries such as `elf::executeObjcopyOnRawBinary`, `executeObjcopyOnArchive`, and `executeObjcopyOnBinary`. Dependencies include `ObjcopyOptions.h`, LLVM object/archive readers, file/permission utilities, response-file expansion, and format-specific objcopy backends. Risks/study notes: tool-name heuristics are part of behavior, `SplitDWO` mutates config mid-execution to perform two passes, and raw binary/ihex handling is intentionally limited with documented GNU-compatibility gaps.
