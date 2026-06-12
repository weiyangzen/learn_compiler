# Research: sources/rust/library/coretests/tests/mem/fn_ptr.rs

## Purpose
`fn_ptr.rs` validates runtime type metadata for function pointer types exposed through `std::mem::type_info`.

## Important APIs/Data Structures
- `Type::of::<T>()` retrieves a `Type` descriptor.
- `TypeKind::FnPtr` identifies function pointer metadata.
- `FnPtr` exposes `unsafety`, `abi`, `inputs`, `output`, and `variadic`.
- `Abi` distinguishes Rust ABI, C ABI, and named ABIs such as `"system"`.
- `TypeId` constants identify expected input and output types.

## Control Flow
Each test pattern-matches `Type::of::<fn type>().kind` against the exact expected `FnPtr` shape. Tests cover plain `fn()`, references as arguments, `unsafe fn`, explicit Rust/C/system ABIs, named and unnamed parameters, non-unit return values, and C variadic function pointers. The reference test runs in a `const` block and inspects pointee type IDs rather than comparing full reference type IDs because lifetime metadata can differ.

## Dependencies
- Depends on `std::any::TypeId` and `std::mem::type_info`.
- Uses const evaluation for several metadata checks.
- Relies on compiler-generated type metadata for function pointer signatures.

## Integration Points
- Included by `mem.rs` through `mod fn_ptr`.
- Verifies the function-pointer branch of the broader `type_info` facility used by core tests.
- Connects ABI lowering, unsafe function qualifiers, variadic signature representation, and `TypeId` identity.

## Risks
- Lifetime-sensitive reference arguments are intentionally handled through pointee inspection; direct `TypeId` comparisons could be brittle.
- ABI names and variadic handling must match compiler metadata exactly.
- The tests assume `extern "C" fn(u8, ...)` metadata is represented as one fixed input plus `variadic: true`.

## Test/Build Signals
- Passing tests show that function pointer type metadata is available in both runtime and const contexts.
- Failures generally indicate a regression in `TypeKind::FnPtr` construction or ABI/signature metadata.
