# Research: sources/musl/include/aio.h

## Purpose
This public musl header exposes the libc/POSIX interface for `aio.h`. It provides user-visible declarations, feature-test controlled aliases, constants, and type requests that downstream application code includes directly.

## Important APIs/Data Structures
- Includes: `features.h`, `signal.h`, `time.h`, `bits/alltypes.h`.
- Macros/constants: `_AIO_H`, `__NEED_ssize_t`, `__NEED_off_t`, `AIO_CANCELED`, `AIO_NOTCANCELED`, `AIO_ALLDONE`, `LIO_READ`, `LIO_WRITE`, `LIO_NOP`, `LIO_WAIT`, `LIO_NOWAIT`, `aiocb64`, `aio_read64`, `aio_write64`, `aio_error64`, `aio_return64`, `aio_cancel64`, `aio_suspend64`; plus 3 more..
- Struct references/definitions: `aiocb`, `sigevent`, `timespec`.
- Functions or prototypes: `aio_read`, `aio_write`, `aio_error`, `aio_return`, `aio_cancel`, `aio_suspend`, `aio_fsync`, `lio_listio`, `__REDIR`.

## Control Flow
- There is little or no standalone runtime control flow; the file is consumed at preprocessing/compilation time.
- Conditional macros and feature-test guards select which constants, aliases, and declarations become visible to including translation units.
- Any inline helpers execute only when generic musl code includes this header and calls them.

## Dependencies
- Direct include dependencies are `features.h`, `signal.h`, `time.h`, `bits/alltypes.h`.
- It depends on musl internal type-selection headers through `bits/alltypes.h` requests and on feature-test macros from the including translation unit.

## Integration Points
- Installed as part of the public include tree and consumed by application code as well as musl source files needing the same public API contracts.

## Risks
- Public header changes risk source or binary compatibility regressions for applications and for musl internals compiled against these declarations.
- Macro names and feature-test conditions must avoid exposing nonstandard interfaces in the wrong namespace.

## Additional Notes
- The local scan found 21 distinct macro names; this is a strong indication the file is ABI/namespace sensitive.
- The local scan found callable/prototype names such as `aio_read`, `aio_write`, `aio_error`, `aio_return`, `aio_cancel`, `aio_suspend`, `aio_fsync`, `lio_listio`; plus 1 more., which are the main review anchors.
- Structure names referenced here include `aiocb`, `sigevent`, `timespec`; layout-sensitive consumers should be checked before changing fields.

## Test/Build Signals
- Build signal: compile small translation units including this header under relevant feature-test macro combinations.
- Compatibility signal: check exposed prototypes/types/macros against expected POSIX, BSD, GNU, or historical libc namespace rules for this header.
