# Research: sources/newlib-cygwin/winsup/cygwin/include/aio.h

## Purpose
Defines Cygwin's POSIX asynchronous I/O public interface and Cygwin-specific fields embedded in `struct aiocb`.

## Important APIs/Data Structures
Constants include `AIO_ALLDONE`, `AIO_CANCELED`, `AIO_NOTCANCELED`, `LIO_NOWAIT`, `LIO_WAIT`, `LIO_NOP`, `LIO_READ`, and `LIO_WRITE`. Cygwin-specific structures `__liocb` and `__wincb` support list I/O completion and Windows status/event storage. `struct aiocb` includes queue linkage, status fields, POSIX request fields, and `struct sigevent`. Prototypes cover `aio_cancel`, `aio_error`, `aio_fsync`, `aio_read`, `aio_return`, `aio_suspend`, `aio_write`, and `lio_listio`.

## Control Flow
This is a declaration header only. Runtime control is implemented by the AIO source files that consume these structures and prototypes.

## Dependencies
It includes feature, queue, signal, type, and limits headers for `TAILQ_ENTRY`, `sigevent`, `ssize_t`, `off_t`, and limit macros.

## Integration Points
Applications include `<aio.h>` for POSIX AIO. Cygwin's implementation depends on the first two `__wincb` fields being adjacent and first, as documented by the comment.

## Risks
`struct aiocb` layout is ABI-sensitive. The header notes `aio_reqprio` is not implemented and must be zero, so accepting nonzero priorities would require implementation work. Changes to `lio_listio` restrict-array annotations affect source compatibility.

## Test/Build Signals
Compile tests should cover C and C++ inclusion and all AIO prototypes. Runtime tests should cover read/write completion, cancellation return codes, `aio_error`/`aio_return`, list I/O wait/nowait modes, and signal notification.
