# Research: sources/llvm-project/llvm/tools/llvm-objcopy/ExtractBundleEntryOpts.td

Source group: `group-007207-2a34be6bab96`
Grouped report: `Docs/researches/groups/group-007207-2a34be6bab96_research.md`

## `sources/llvm-project/llvm/tools/llvm-objcopy/ExtractBundleEntryOpts.td`
CLI schema for `llvm-extract-bundle-entry`. It only defines help/version, but the help text is substantive: it documents accepted URI forms (`file://...#offset=...&size=...`, `memory://pid#offset=...&size=...`) and the output naming convention for extracted code objects. Integration is via generated `ExtractBundleEntryOpts.inc`, later parsed in `ObjcopyOptions.cpp`; actual extraction is delegated to `object::extractOffloadBundleByURI`. Risk/study note: most semantics are effectively documented here rather than enforced here, so parser/runtime must stay consistent with this user-facing contract.
