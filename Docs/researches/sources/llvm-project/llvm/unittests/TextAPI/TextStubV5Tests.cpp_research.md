# Research: sources/llvm-project/llvm/unittests/TextAPI/TextStubV5Tests.cpp

Source group: `group-007268-f58f5881dc01`
Grouped report: `Docs/researches/groups/group-007268-f58f5881dc01_research.md`

## `sources/llvm-project/llvm/unittests/TextAPI/TextStubV5Tests.cpp`
Purpose: validates JSON-based TBD v5 read/write/merge/extract/remove/inline behavior. This is the main coverage for richer v5 concepts such as `target_info`, `min_deployment`, `rpaths`, text vs data symbol partitions, and inlined `libraries`.

Important symbols/configuration: tests cover `tapi_tbd_version`, `main_library`, `libraries`, `flags`, `install_names`, current/compatibility versions, `swift_abi`, `allowable_clients`, `reexported_libraries`, exported/reexported/undefined symbol sections, ObjC symbol encodings, `sim_support`, `not_for_dyld_shared_cache`, RISCV target parsing, and unknown-target skipping. They also assert canonical min deployment rewriting for unsupported target/OS combinations.

Dependencies/integration: uses the same `InterfaceFile`/`TextAPIReader`/`TextAPIWriter` stack as v4, but exercises v5-specific JSON schema and `InterfaceFile` transforms like `merge`, `extract`, `remove`, and `inlineLibrary`. The tests compare semantic equality after round-tripping rather than raw string identity in many cases, which better matches integration behavior.

Risks: v5 semantics include normalization that is not obvious from input text, especially deployment version clamping/defaulting and target/platform canonicalization. Because symbols are split into `data`/`text` buckets and ObjC kinds, regressions can silently affect ABI classification rather than only syntax.

Study notes: `ReadFile` is the densest single test; it shows how v5 JSON maps onto `InterfaceFile` state. `MergeIF`, `ExtractIF`, and `RemoveIF` document the expected behavior of set-like operations over targets while preserving metadata and pruning target-specific symbols/rpaths.
