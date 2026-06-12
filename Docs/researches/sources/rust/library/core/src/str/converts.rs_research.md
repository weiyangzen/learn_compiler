# Research: sources/rust/library/core/src/str/converts.rs

## Purpose
Defines core functions for constructing `str` and `mut str` views from byte slices or raw byte parts, with checked and unchecked variants.

## Important APIs/data structures
Public functions are `from_utf8`, `from_utf8_mut`, `from_utf8_unchecked`, `from_utf8_unchecked_mut`, `from_raw_parts`, and `from_raw_parts_mut`. Checked functions return `Result<_, Utf8Error>`.

## Control flow
`from_utf8` and `from_utf8_mut` call `run_utf8_validation`; on success they delegate to the corresponding unsafe unchecked conversion, and on failure return the validation error. Unchecked slice conversions cast the byte slice layout to `str`. Raw-parts functions build raw `str` fat pointers with `ptr::from_raw_parts` or mutable equivalent and dereference them.

## Dependencies
Uses `super::Utf8Error`, `super::validations::run_utf8_validation`, `crate::mem`, and `crate::ptr`.

## Integration points
These functions back public `std::str` and primitive `str` conversion APIs. `lossy.rs` and iterator code also rely on unchecked conversion after proving UTF-8 validity locally.

## Risks
Unchecked and raw-parts functions require caller-guaranteed valid UTF-8 plus normal slice pointer validity. Violating those contracts can create invalid `&str`, which is undefined behavior. Mutable conversion must preserve UTF-8 through later mutation by safe APIs.

## Test/build signals
No local tests. Strong build signals are stability attributes, const-stability attributes, and diagnostic item names. Tests should cover valid/invalid UTF-8, mutable slices, const contexts, and raw-parts feature-gated APIs.
