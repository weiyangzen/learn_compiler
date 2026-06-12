# Research: sources/rust/compiler/rustc_target/src/spec/base/vxworks.rs

## Purpose
Defines common VxWorks target options.

## Important APIs/Data Structures
Exposes `opts() -> TargetOptions` with VxWorks OS, GNU env, `wrs` vendor, `wr-c++` linker, `.vxe` executable suffix, dynamic linking, Unix family, rpath, TLS, CRT static defaults/respect/dylib allowance, and `_mcount`.

## Control Flow
Returns a `TargetOptions` literal.

## Dependencies
Uses OS/env, target options, and `cvs!`.

## Integration Points
Concrete VxWorks targets inherit Wind River toolchain and profiling symbol behavior.

## Risks
`wr-c++` linker and CRT-static defaults are toolchain-specific. `_mcount` must match profiling runtime expectations.

## Test/Build Signals
VxWorks link tests, `.vxe` artifact checks, TLS tests, and profiling instrumentation checks are relevant.
