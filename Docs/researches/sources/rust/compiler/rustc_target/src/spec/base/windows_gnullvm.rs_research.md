# Research: sources/rust/compiler/rustc_target/src/spec/base/windows_gnullvm.rs

## Purpose
Defines common Windows GNU LLVM/Clang target options.

## Important APIs/Data Structures
Exposes `opts() -> TargetOptions`. Important settings include `env: Gnu`, `cfg_abi: Llvm`, `clang` linker, `-nolibc --unwindlib=none`, MinGW library order for LLD, self-contained MinGW CRT objects, COFF/DWARF metadata, TLS enabled, CRT static respected/allowed for dylibs, and `_mcount`.

## Control Flow
Builds pre-link args for clang and late MinGW libraries for both direct and cc-wrapped GNU linker flavors, then returns a target options literal.

## Dependencies
Uses MinGW CRT object helper, linker/env/ABI/binary/debug/split-debug enums, link self-contained defaults, `add_link_args`, and `cvs!`.

## Integration Points
Concrete `windows-gnullvm` targets use this to link with clang/LLD and compiler-rt-style runtimes.

## Risks
Compiler-rt is not searched like libgcc, so default library behavior is unusual. `cfg_abi: Llvm` distinguishes this target from classic GNU ABI assumptions.

## Test/Build Signals
windows-gnullvm link tests with clang, compiler-rt availability checks, TLS tests, and MinGW CRT self-contained tests are relevant.
