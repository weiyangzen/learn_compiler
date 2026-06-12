# Research: sources/rust/library/std/src/sys/os_str/bytes.rs

## Purpose
Implements `OsString`/`OsStr` storage for platforms where OS strings are arbitrary byte sequences.

## Important APIs/Data Structures
`Buf { inner: Vec<u8> }` owns bytes, and `Slice { inner: [u8] }` is the borrowed transparent wrapper. APIs cover conversion to/from encoded bytes, string conversion, capacity management, pushing, boxing/leaking, `Arc`/`Rc`, ASCII operations, lossy display, and boundary checking.

## Control Flow
Most methods directly delegate to `Vec<u8>` or `[u8]`. Borrowed conversions use transparent-layout `transmute`. `try_check_public_boundary` accepts start/end, fast-paths indexes adjacent to ASCII, and otherwise checks nearby UTF-8 boundaries to avoid splitting through a non-ASCII code point in public byte APIs.

## Dependencies
Depends on `ByteStr` for display, UTF-8 chunk debugging, `TryReserveError`, `Arc`, `Rc`, `CloneToUninit`, and shared `AsInner`/`FromInner`/`IntoInner` traits.

## Integration Points
Selected by `os_str/mod.rs` for most non-Windows, non-UEFI, non-Motor targets. It underlies platform `OsString` and `OsStr` behavior.

## Risks
Unsafe transmute operations rely on `repr(transparent)` and identical slice layouts. Boundary checks define which byte indexes can be exposed publicly; changing them can break slicing invariants. `from_encoded_bytes_unchecked` is safe for arbitrary bytes here, unlike UTF-8/WTF-8 backends.

## Test/Build Signals
Local tests verify debug escaping and lossy display. Broader signals include OsStr slicing, raw byte conversion, allocation failure paths, and ASCII case operations on byte-string targets.
