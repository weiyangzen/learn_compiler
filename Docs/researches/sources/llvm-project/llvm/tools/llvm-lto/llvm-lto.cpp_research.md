# Research: sources/llvm-project/llvm/tools/llvm-lto/llvm-lto.cpp

Source group: `group-007205-f658d4158197`
Grouped report: `Docs/researches/groups/group-007205-f658d4158197_research.md`

## `sources/llvm-project/llvm/tools/llvm-lto/llvm-lto.cpp`
- Purpose: legacy LTO command-line driver plus ThinLTO stage test harness.
- Important symbols/config: many CLI flags covering optimization, diagnostics, symbol listing, dependent libraries, Mach-O CPU printing, ThinLTO stages (`ThinLTOMode`), cache/temp settings, export/DSO symbol preservation, parallel codegen, save-before/after-opt.
- Dependencies: C LTO API (`llvm-c/lto.h`), legacy `LTOCodeGenerator`, `LTOModule`, `ThinLTOCodeGenerator`, bitcode/index readers, verifier, target option initialization.
- Integration role: supports three broad modes: metadata/query helpers (`list-symbols`, dependent libs, index stats, ObjC check, CPU print), ThinLTO stage execution via `thinlto::ThinLTOProcessing`, and full legacy LTO object generation through `LTOCodeGenerator`.
- Risks: file is large and mode-rich; many mutually exclusive flags are validated ad hoc; several code paths call `exit`/`report_fatal_error`; repeated file loading and index loading can be expensive; output naming conventions differ per ThinLTO stage and are easy to misuse in tests.
- Study notes: `ThinLTOProcessing` encapsulates stage-specific workflows cleanly; `getLocalLTOModule` and `LLVMLTODiagnosticHandler` are useful anchors for understanding per-module diagnostics; bottom-half `main` remains the legacy full-LTO path.
