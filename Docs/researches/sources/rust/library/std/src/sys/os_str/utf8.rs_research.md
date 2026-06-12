# Research: sources/rust/library/std/src/sys/os_str/utf8.rs

## Purpose
Implements `OsString`/`OsStr` storage for platforms whose OS strings are guaranteed valid UTF-8.

## Important APIs/Data Structures
`Buf { inner: String }` and `Slice { inner: str }` are transparent owned and borrowed wrappers. Methods mirror other OS string backends: encoded byte conversion, string conversion, capacity management, pushing, boxing/leaking, `Arc`/`Rc`, ASCII operations, and boundary checks.

## Control Flow
Most operations delegate directly to `String` or `str`. `from_encoded_bytes_unchecked` uses `String::from_utf8_unchecked` or `str::from_utf8_unchecked`, so callers must uphold UTF-8 validity. Boundary checking uses `str::is_char_boundary`.

## Dependencies
Depends on `TryReserveError`, `Arc`, `Rc`, `CloneToUninit`, shared inner-conversion traits, and transparent-layout transmutes for boxed/shared borrowed forms.

## Integration Points
Selected by `os_str/mod.rs` for Motor OS. It supplies the same `Buf`/`Slice` API expected by higher ffi code while enforcing UTF-8 semantics.

## Risks
Unsafe unchecked byte construction and unchecked extension require valid UTF-8. Public boundary behavior is stricter than byte backends because indexes must be Unicode scalar boundaries. Transmutes rely on transparent representation around `str`.

## Test/Build Signals
Motor-target builds validate selection. General OsStr tests should cover conversion to string always succeeding, boundary panics on invalid UTF-8 split points, and ASCII case APIs.
