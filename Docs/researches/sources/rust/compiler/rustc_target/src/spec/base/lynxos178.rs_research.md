# Research: sources/rust/compiler/rustc_target/src/spec/base/lynxos178.rs

## Purpose
Defines common LynxOS-178 target options.

## Important APIs/Data Structures
Exposes `opts() -> TargetOptions` with disabled dynamic linking, Unix family, no TLS, abort panics, Lynx gcc linker, static relocation, inline stack probes, max 64-bit atomics, and split debuginfo support.

## Control Flow
Returns a `TargetOptions` literal.

## Dependencies
Uses `Cow`, OS, panic strategy, relocation/RELRO/split-debug/stack-probe enums, target options, and `cvs!`.

## Integration Points
Concrete LynxOS-178 targets inherit these safety-critical/static linking defaults.

## Risks
The linker name and disabled EH frame header reflect specific toolchain limitations. TLS disabled and static relocation affect runtime compatibility.

## Test/Build Signals
LynxOS link smoke tests, stack probe codegen, no-TLS tests, and DWARF/split-debug checks are relevant.
