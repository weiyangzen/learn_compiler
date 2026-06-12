# Research: sources/rust/compiler/rustc_codegen_cranelift/src/abi/comments.rs

## Purpose

`src/abi/comments.rs` annotates generated Cranelift IR with human-readable comments describing argument passing and local storage layout.

## Important APIs/Data Structures

Important APIs are `add_args_header_comment`, `add_arg_comment`, `add_locals_header_comment`, and `add_local_place_comments`. Important data includes `FunctionCx`, `CPlace`, MIR `Local`, Cranelift `Value`, `PassMode`, and `TyAndLayout`.

## Control Flow

Each function first checks `fx.clif_comments.enabled()`. Header functions add table headers. `add_arg_comment` formats kind, MIR local and field, Cranelift params, ABI pass mode, and type. `add_local_place_comments` obtains layout size/alignment and debug-comment data from a `CPlace`, then emits a formatted local storage row.

## Dependencies

Dependencies include `std::borrow::Cow`, `rustc_target::callconv::PassMode`, crate prelude types, Cranelift comment infrastructure, MIR locals, and rustc ABI layout data.

## Integration Points

It integrates with ABI lowering code that calls these helpers while mapping Rust function arguments and locals into Cranelift values/places. The output is diagnostic and debugging-oriented rather than required for codegen semantics.

## Risks

Risks include stale formatting when pass modes or place debug comments change, comments hiding bugs if interpreted as authoritative, and small allocation overhead when comments are enabled. Disabled comments should avoid work beyond the initial guard.

## Test/Build Signals

Signals are successful backend builds and readable `.clif` or diagnostic output containing argument/local tables when Cranelift comments are enabled.
