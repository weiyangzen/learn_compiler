# Research: sources/llvm-project/llvm/test/tools/llvm-readtapi/Inputs/mixed-swift-objc.yaml

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readtapi/Inputs/mixed-swift-objc.yaml`
Purpose: YAML fixture for `llvm-readtapi` covering a mixed-language Mach-O dylib with Swift classes, Objective-C classes, Swift metadata, exports, fixups, and runtime compatibility hooks.

Important symbols/configuration: `LC_ID_DYLIB` names `SuggestionsKit.framework`; export trie exposes Swift symbols like `_$s14SuggestionsKit05TrailA0C...`, Objective-C exports like `_OBJC_CLASS_$_Suggestion`, and C helpers `_setupTestSuggestionService`, `_launchOnTestApps`. Sections include Swift reflection/field/type metadata (`__swift5_*`), ObjC metadata (`__objc_*`), chained fixups, and many weak Swift runtime loads including `swiftCompatibility56`.

Dependencies: `libobjc`, `libSystem`, `libc++`, `libswiftCore`, plus weak Swift overlays (`Foundation`, `Dispatch`, `ObjectiveC`, `XPC`, etc.). Also embeds symbols from a static `AvailableServices` archive.

Integration role: Stress input for TAPI extraction from realistic modern Apple binaries that combine Swift ABI surface, ObjC runtime surface, version symbols, and backdeployment/runtime override machinery.

Risks: Very dense fixture; small edits can unintentionally change export trie, symbol table counts, load-command sizes, or Swift metadata offsets. It also bakes in architecture/platform/version details for two `LC_BUILD_VERSION` entries.

Study notes: The string/symbol tables reveal source provenance more clearly than raw code bytes. The key testable API surface is the export trie and named ObjC/Swift metadata sections, not the hex in `__text`.
