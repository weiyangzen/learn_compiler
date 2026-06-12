# Research: sources/rust/library/core/src/num/shells/legacy_int_modules.rs

## Purpose

This file defines deprecated legacy integer constant modules such as `std::u32` and `std::i64`. Each module exists only as a compatibility shell that reexports `MIN` and `MAX` constants, while directing new code to use associated constants like `u32::MIN` and `u32::MAX`.

## Important APIs/Data Structures

- `legacy_int_module!`: macro that emits one public module for a primitive integer type.
- Generated modules: `i128`, `i16`, `i32`, `i64`, `i8`, `isize`, `u128`, `u16`, `u32`, `u64`, `u8`, and `usize`.
- Generated constants inside each module: `MIN` and `MAX`, both deprecated and equal to the primitive associated constants.
- Diagnostic items: each module and each constant gets a `rustc_diagnostic_item` name built from the primitive type.

## Control Flow

The macro has a default arm for Rust 1.0-era types and a second arm that accepts a custom stability attribute. For each primitive, it emits a deprecated public module with generated rustdoc and two deprecated constants. The constants are direct aliases to `$T::MIN` and `$T::MAX`.

The macro is invoked once for each integer type. `i128` and `u128` use the newer `#[stable(feature = "i128", since = "1.26.0")]` attribute; the others use the default Rust 1.0 stability attribute.

## Dependencies

The file depends on primitive integer associated constants and compiler attributes for stability, deprecation, generated documentation, and diagnostic item registration. It has no imports and no runtime dependencies.

## Integration Points

These modules integrate with the public `std::<int>` and likely `core::<int>` compatibility surface through inclusion from surrounding numeric modules. They preserve old paths such as `std::u8::MAX` while steering diagnostics and documentation toward `u8::MAX`.

The `rustc_diagnostic_item` annotations give the compiler stable handles for linting, suggestions, and diagnostics involving deprecated legacy modules and constants.

## Risks

The deprecation metadata uses `since = "TBD"`, so downstream tooling or stabilization workflows may need a concrete version before release. Generated documentation examples intentionally show deprecated and intended forms; if primitive constant paths or module exposure changes, these docs need synchronized updates.

Because the modules are compatibility shells, removal or renaming would be a breaking change for old code. Adding new constants here would also run against the file's stated purpose of keeping the modules redundant.

## Test/Build Signals

Build validation should ensure every generated module compiles, every `MIN` and `MAX` constant has the correct type and value, and deprecation warnings point users to associated constants. Rustdoc output is also important because most of the file is generated documentation.

Relevant test signals include compile tests for old paths, diagnostics/lint tests for deprecation notes, rustdoc checks for generated links, and stability checks for the special `i128`/`u128` attributes.
