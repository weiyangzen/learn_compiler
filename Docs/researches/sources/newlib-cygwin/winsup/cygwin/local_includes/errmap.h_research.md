# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/errmap.h

## Purpose

`errmap.h` provides Cygwin's compile-time lookup table for translating Windows `ERROR_*` status codes into POSIX-style `errno` values. The header is generated from MinGW-w64 `winerror.h` plus prior Cygwin errno mapping data, with comments noting generation on 2022-08-04 and an update on 2024-02-26 using `w32api-headers-11.0.1-1`.

The file is intentionally data-heavy: it defines a dense array indexed directly by Windows error number, so callers can map a small Windows error code to an errno without searching or branching over named cases.

## Important APIs/Data Structures

The main data structure is:

```c++
constexpr uint8_t errmap[] = { ... };
```

Each array index corresponds to the numeric Windows error code shown in the adjacent comment, and each stored value is either an errno macro such as `ENOENT`, `EACCES`, `EINVAL`, `EIO`, `EAGAIN`, or `0` when this table does not define a specific POSIX mapping.

The companion size constant is:

```c++
constexpr unsigned errmap_size = sizeof (errmap) / sizeof (errmap[0]);
```

The table ends at index `8999`, and a static assertion confirms that the public size is exactly `8999 + 1`. Additional static assertions pin selected mappings: `ERROR_INVALID_AT_INTERRUPT_TIME` maps to `EINTR`, `ERROR_FILE_INVALID` maps to `ENXIO`, `ERROR_DEVICE_IN_USE` maps to `EAGAIN`, and `ERROR_DS_GENERIC_ERROR` maps to `EIO`.

## Control Flow

This header contains no functions and no runtime control flow. Its operational model is direct array indexing:

1. A caller obtains a Windows error code.
2. The caller checks that the code is within `errmap_size`.
3. The caller reads `errmap[code]`.
4. A nonzero value is the selected errno; a zero value means no explicit mapping is provided by this table.

The comments embedded beside entries are important because they document the intended Windows symbolic name for many numeric positions.

## Dependencies

The file depends on the including translation unit already having the relevant types and constants available:

- `uint8_t` for the array element type.
- POSIX errno macros such as `ENOENT`, `EACCES`, `EIO`, `EAGAIN`, `ENXIO`, and many others.
- Windows error macros used in the `static_assert` expressions, including `ERROR_INVALID_AT_INTERRUPT_TIME`, `ERROR_FILE_INVALID`, `ERROR_DEVICE_IN_USE`, and `ERROR_DS_GENERIC_ERROR`.

It also depends semantically on MinGW-w64 `winerror.h` numbering. The table layout assumes that the Windows error code numeric values match the index comments and the named constants used by the assertions.

## Integration Points

The integration point is Cygwin's Windows-to-POSIX error conversion path. Code that converts `GetLastError()` or other Windows API error returns into `errno` can include this header and use `errmap` as the fast path for codes from `0` through `8999`.

The generated nature of the table makes it a boundary between imported Windows API definitions and Cygwin behavior. The table also allows manual extensions, according to the opening comment, so maintainers can add mappings on demand without redesigning the lookup mechanism.

## Risks

The file itself warns that some mapping choices are arbitrary. That matters because errno values are observable compatibility behavior: changing a mapping can affect callers that branch on `errno`.

Dense indexing is efficient but sensitive to bounds handling. Any user of `errmap` must compare the Windows code against `errmap_size` before indexing, especially because Windows error spaces extend beyond `8999`.

Zero entries are ambiguous without caller policy. They can represent success at index `0`, unmapped errors at many other indices, or intentionally unsupported mappings. Consumers need a fallback errno for nonzero Windows errors whose table entry is zero.

The `uint8_t` element type assumes all errno macro values used here fit in one byte. The compile-time checks verify only selected positions, not every nonzero entry.

## Test/Build Signals

The strongest local build signals are the static assertions at the bottom of the header. They validate the table length and four representative mappings at compile time, catching accidental drift in table size, Windows constant values, or selected errno choices.

Because this is a generated table, practical validation should include compiling Cygwin code that includes the header with the intended Windows headers and errno definitions. Runtime tests for error conversion should cover representative categories visible in the table, such as file-not-found to `ENOENT`, access-denied to `EACCES`, sharing violations to `EBUSY`, broken pipes to `EPIPE`, and unmapped nonzero errors falling back through the caller's default path.
