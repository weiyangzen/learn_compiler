# Research: sources/rust/library/compiler-builtins/libm-test/build.rs

## Purpose

This build script emits libm-test-specific cfgs using the shared libm configuration module.

## Important APIs/Data Structures

It includes `../libm/configure.rs`, uses `Config::from_env(Library::LibmTest)`, and calls `configure::emit`.

## Control Flow

Cargo runs the script before compiling libm-test, watches the shared configure file, and emits cfgs that gate f16/f128 and other configuration-dependent code.

## Dependencies

Dependencies are the shared configure file and Cargo feature/target environment variables.

## Integration Points

It keeps libm-test aligned with libm and compiler-builtins feature/cfg decisions.

## Risks

The relative path is layout-sensitive. A mismatched `Library::LibmTest` configuration would cause generated operation sets or float support to diverge from dependencies.

## Test/Build Signals

Build signal is successful libm-test compilation across relevant feature combinations.
