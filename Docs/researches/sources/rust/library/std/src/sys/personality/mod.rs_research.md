# Research: sources/rust/library/std/src/sys/personality/mod.rs

## Purpose

This file selects the implementation of the Rust `eh_personality` lang item for each target. It routes to Emscripten, GCC/libunwind, aborting stubs, or no implementation depending on platform unwind support.

## Important APIs/Data Structures

Important modules are `dwarf`, `emcc`, and `gcc`. The file also defines an aborting `#[lang = "eh_personality"]` stub for MSVC, wasm-family, and Motor targets where another personality is actually used.

## Control Flow

Compile-time cfg selection chooses the appropriate module in non-test builds. Some unsupported unwind targets define no personality implementation here because unwinding is not supported.

## Dependencies

The file depends on target cfgs, core abort intrinsics, and sibling personality modules.

## Integration Points

The compiler requires an `eh_personality` lang item even in some panic-abort cases to handle `extern "C-unwind"` foreign exceptions. This module is part of std runtime support rather than a public API.

## Risks

Cfg mistakes can select the wrong ABI signature for a target, causing link or unwind failures. The aborting stub must only be used where native tooling supplies the real personality or unwinding is not expected.

## Test/Build Signals

Build signals are target matrix compilation. Runtime signals include panic unwind/catch tests on supported targets, panic-abort foreign exception tests, and successful linking on MSVC/wasm/Motor stub targets.
