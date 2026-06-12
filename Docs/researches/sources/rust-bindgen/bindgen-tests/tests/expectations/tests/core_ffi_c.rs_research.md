# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/core_ffi_c.rs

## Purpose
This expectation verifies that configured C primitive aliases are routed through `::core::ffi` rather than `std::os::raw`.
The file is a generated Rust expectation with 14 line(s), 0 struct(s), 0 union(s), 0 enum(s), 13 type alias(es), 0 constant(s), 0 static item(s), and 0 public function/helper declaration(s).

## Important APIs/Data Structures
- Type aliases: `c_char`, `c_double`, `c_float`, `c_int`, `c_long`, `c_longlong`, `c_schar`, `c_short`, `c_uchar`, `c_uint`, `c_ulong`, `c_ulonglong`, and 1 more.

## Control Flow
- The file is mostly declarative: structs, aliases, constants, and layout assertions are consumed by compilation rather than by runtime Rust logic.

## Dependencies
- `::core::ffi` C primitive aliases.

## Integration Points
- Type aliases (`c_char`, `c_double`, `c_float`, `c_int`, `c_long`, `c_longlong`, `c_schar`, `c_short`, and 5 more) preserve C typedef and enum-module names for call signatures and constants.

## Risks
- The main risk is expectation drift: regenerated bindgen output may differ in names, literal types, derives, or layout constants even when the source header intent is unchanged.

## Test/Build Signals
- Successful parsing/type-checking of the generated Rust is the primary signal for this expectation.
- As an expectation file, any diff in emitted symbol names, derives, ABI strings, or literal types is a meaningful bindgen regression or intentional baseline update.
