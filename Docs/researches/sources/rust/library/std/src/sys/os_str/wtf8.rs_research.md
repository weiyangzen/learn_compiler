# Research: sources/rust/library/std/src/sys/os_str/wtf8.rs

## Purpose
Implements `OsString`/`OsStr` storage using WTF-8, primarily for Windows and UEFI where strings may contain surrogate code units not representable as normal UTF-8.

## Important APIs/Data Structures
`Buf { inner: Wtf8Buf }` and `Slice { inner: Wtf8 }` are transparent wrappers. APIs cover encoded byte conversion, fallible conversion to `String`, construction from `String`, capacity and push operations, borrowed and owned conversions, public boundary checks, lossy string conversion, ASCII operations, and `CloneToUninit`.

## Control Flow
Methods delegate to `Wtf8Buf`/`Wtf8`. `from_encoded_bytes_unchecked` assumes valid WTF-8. `extend_from_slice_unchecked` bypasses surrogate joining and documents the extra invariant that adjacent surrogate halves must not be accidentally joined. Boundary checks use WTF-8 UTF-8 boundary validation.

## Dependencies
Depends on `alloc::wtf8`, allocation helpers, `Arc`, `Rc`, clone-to-uninit, and shared inner conversion traits.

## Integration Points
Selected by `os_str/mod.rs` for Windows and UEFI. It bridges platform wide-string behavior to Rust's OsStr abstraction while preserving non-UTF-8 surrogate data.

## Risks
Unchecked byte APIs require valid WTF-8, and unchecked extension has stricter surrogate-boundary requirements. Transmutes rely on transparent wrappers over dynamically sized WTF-8 types. `into_string` can fail when surrogate data is present.

## Test/Build Signals
Windows and UEFI builds validate backend selection. OS string tests should cover surrogate preservation, lossy conversion, `into_string` failure, boundary checks, and conversions through platform wide-string APIs.
