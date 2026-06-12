# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-511.rs

## Purpose
validates extern static pointer declarations with const and mut pointee/variable combinations.

## Important APIs/Data Structures
extern statics `a`, `b`, `c`, and `d` covering `static mut` vs immutable static and `*mut c_char` vs `*const c_char`.

## Control Flow
there is no Rust-side execution; consumers would access the statics through unsafe extern linkage.

## Dependencies
depends on `std::os::raw::c_char` and external C symbols.

## Integration Points
integrates bindgen variable generation for global C string pointers.

## Risks
risks include losing mutability on the static, losing constness on the pointee, or requiring unsafe access incorrectly.

## Test/Build Signals
successful compilation of all four extern static declarations is the signal.
