# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/crate_level.rs

## Purpose
This file parses crate-level attributes such as crate name/type, compiler limits, runtime/prelude configuration, Windows subsystem, feature declarations, and registered tool names.

## Important APIs and Data Structures
Parser structs include `CrateNameParser`, `CrateTypeParser`, `RecursionLimitParser`, `MoveSizeLimitParser`, `TypeLengthLimitParser`, `PatternComplexityLimitParser`, `NoCoreParser`, `NoStdParser`, `NoMainParser`, `RustcCoherenceIsCoreParser`, `WindowsSubsystemParser`, `PanicRuntimeParser`, `NeedsPanicRuntimeParser`, `ProfilerRuntimeParser`, `NoBuiltinsParser`, `RustcPreserveUbChecksParser`, `RustcNoImplicitBoundsParser`, `DefaultLibAllocatorParser`, `FeatureParser`, and `RegisterToolParser`. Outputs include crate metadata, limit integers, marker attributes, `CrateType`, `WindowsSubsystemKind`, feature identifiers, and registered tool identifiers.

## Control Flow
Single parsers require name-value syntax for string or integer values and return one `AttributeKind`. No-args parsers validate empty syntax and create marker variants. `CrateTypeParser` combines multiple attributes and lints unknown crate types on crate targets with edit-distance suggestions. `FeatureParser` and `RegisterToolParser` require lists, warn on empty lists, require each element to be a bare identifier, and collect identifiers.

## Dependencies
The file depends on HIR crate-level attribute payload types, `UNKNOWN_CRATE_TYPES` lint, symbol edit-distance suggestions, the parser prelude, and local unknown-crate-type diagnostic structs.

## Integration Points
These parsed attributes configure crate identity, output type, runtime linkage, no-std/no-core behavior, feature gate activation, tool namespace registration, and compiler recursion/type/pattern limits. They are consumed early by session/configuration and later compiler phases.

## Risks
Most attributes are valid only on crates, so target classification is critical. Duplicate policy varies by attribute (`Warn`, `WarnButFutureError`, or default). Unknown crate type handling deliberately lints rather than hard errors. In the listed snapshot, there is a visible extra closing brace after `NoBuiltinsParser`, which is a build-risk signal in this file as read.

## Test/Build Signals
Tests should cover valid and invalid crate types with suggestions, duplicate handling for crate name/limits/no_std/no_main/no_builtins, limit integer parsing, Windows subsystem allowed values, empty and malformed `feature`/`register_tool` lists, and a direct compile check because of the observed extra brace.
