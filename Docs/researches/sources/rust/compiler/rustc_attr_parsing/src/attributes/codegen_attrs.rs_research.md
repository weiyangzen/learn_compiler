# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/codegen_attrs.rs

## Purpose
This file parses code generation and ABI-affecting attributes, including optimization, coverage, exported symbols, Objective-C metadata, naked functions, caller tracking, symbol mangling, used/linker retention, target features, sanitizers, thread-local storage, EII markers, and patchable function entries.

## Important APIs and Data Structures
Parser structs include `OptimizeParser`, `ColdParser`, `CoverageParser`, `ExportNameParser`, `RustcObjcClassParser`, `RustcObjcSelectorParser`, `NakedParser`, `TrackCallerParser`, `NoMangleParser`, `UsedParser`, `TargetFeatureParser`, `ForceTargetFeatureParser`, `SanitizeParser`, `ThreadLocalParser`, `RustcPassIndirectlyInNonRusticAbisParser`, `RustcEiiForeignItemParser`, and `PatchableFunctionEntryParser`. Outputs are corresponding `AttributeKind` variants carrying `OptimizeAttr`, `CoverageAttrKind`, `UsedBy`, `SanitizerSet`, `RtsanSetting`, target-feature lists, symbol strings, spans, and patchable NOP counts.

## Control Flow
Simple no-arg parsers rely on framework validation and `CREATE`. Single parsers validate list/name-value syntax and construct one attribute kind. `NakedParser` accumulates a span, warns on duplicates, then in `finalize` scans all attributes to reject incompatible ones while permitting known allow-list and tool attributes. `UsedParser` records first compiler/linker/default forms, warns on duplicates/conflicts, and finalizes with precedence. `parse_tf_attribute` parses `enable = "feat1, feat2"` lists for both target-feature parsers. `SanitizeParser` accumulates on/off sanitizer bitsets and optional realtime sanitizer mode. `PatchableFunctionEntryParser` validates unique integer `prefix_nops` and `entry_nops` in `u8` range.

## Dependencies
The file depends on HIR attribute payload types, rustc feature errors, edition information for unsafe attributes, the parser prelude, `AttributeSafety`, custom session diagnostics, and target-checking policy.

## Integration Points
Parsed attributes directly affect later codegen, LLVM symbol emission, instrumentation, sanitizer configuration, ABI handling, target-feature checks, and naked-function validation. Some policy is intentionally shared with later passes, such as `no_mangle` on consts and sanitizer target checks.

## Risks
These attributes have high semantic impact. Safety gating for `export_name` and `no_mangle` is edition-sensitive. Null or empty exported/objective-C names would reach linker/ABI layers if missed. `NakedParser` still checks raw attributes in `finalize`, so migration to fully parsed attributes must preserve diagnostics. Target-feature parsing splits comma-separated strings without trimming, so whitespace semantics depend on downstream handling. Sanitizer on/off conflicts are accumulated rather than resolved here. 

## Test/Build Signals
Tests should cover each parser's syntax, target restrictions, duplicate behavior, unsafe-attribute handling, feature gates for `used(...)` and naked target features, naked incompatible attributes, null/empty symbol names, sanitizer combinations, and patchable-function-entry integer ranges.
