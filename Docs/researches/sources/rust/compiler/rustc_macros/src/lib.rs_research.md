# Research: sources/rust/compiler/rustc_macros/src/lib.rs

## Purpose

`lib.rs` is the crate root for rustc's procedural macros. It enables required unstable features, declares macro implementation modules, and exports function-like, attribute, and derive macros used throughout the compiler.

## Important APIs and Data Structures

- Function-like macros: `current_rustc_version`, `rustc_queries`, `symbols`, and `msg`.
- Attribute macro: `extension`.
- Derives include `StableHash`, `StableHash_NoContext`, many encoding/decoding derives, `TypeFoldable`, `TypeVisitable`, `Walkable`, `Lift`, `Diagnostic`, `Subdiagnostic`, and `PrintAttribute`.
- `synstructure::decl_derive` registers derive handlers and accepted helper attributes.

## Control Flow

Each exported proc macro is a thin dispatcher into its implementation module. Derive declarations specify the derive name, helper attributes, documentation comments where useful, and the function that receives a `synstructure::Structure`. The diagnostics derives list their accepted struct, variant, and field attributes explicitly so rustc accepts them during macro expansion.

## Dependencies

The crate root depends on `proc_macro::TokenStream`, `synstructure`, and local modules for current version, diagnostics, extension traits, lifting, printing, queries, serialization, stable hashing, symbols, fold/visit derives, and walk derives.

## Integration Points

All compiler crates that use these macros depend on this crate. The exported helper-attribute lists are part of the macro contract: missing attributes cause compiler errors before implementation code can process them.

## Risks

Adding or renaming helper attributes must be reflected in `decl_derive!` declarations. The crate uses unstable proc-macro features and is guarded by bootstrap policy. Because many derives are compiler-wide, changes here can affect metadata encoding, hashing, query definitions, diagnostics, and type traversal at once.

## Test and Build Signals

Signals include a full rustc workspace build, targeted compile tests for each derive, UI tests for diagnostic macro errors, query macro expansion checks, and bootstrap builds with the required proc-macro feature gates.
