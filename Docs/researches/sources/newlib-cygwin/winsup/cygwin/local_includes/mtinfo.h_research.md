# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/mtinfo.h

Purpose: Declares Cygwin's internal tape-drive bookkeeping classes. It abstracts Windows tape device parameters and operations into per-drive and per-partition state used by the tape fhandler implementation.

Important APIs/data structures: `MAX_PARTITION_NUM` and `MAX_DRIVE_NUM` bound the shared tape tables. `eom_val`, `dirty_state`, and `lock_state` track end-of-media/filemark state, buffered read/write state, and drive lock state. `mtinfo_part` stores logical block, relative block, file number, setmark, and end-marker state. `mtinfo_drive` owns drive number, last error, partition, block, dirty/lock state, Windows `TAPE_GET_*_PARAMETERS`, an application `OVERLAPPED` pointer, status bitfields, and partition array. `mtinfo` is the top-level fixed array of drives.

Control flow: Public methods initialize, open, close, read, write, ioctl, fetch drive/media parameters, and set position. Private helpers implement position changes, partition creation, mark writing, erasure, prepare/load/lock actions, compression/block-size options, status reporting, option parsing, and async write completion.

Dependencies: Relies on Windows tape APIs and types (`HANDLE`, `TAPE_GET_DRIVE_PARAMETERS`, `TAPE_GET_MEDIA_PARAMETERS`, `LPOVERLAPPED`) plus Cygwin's `IMPLEMENT_STATUS_FLAG` macro and `debug_printf`.

Integration points: Tape fhandlers use `mtinfo_drive` to translate POSIX tape operations and ioctls to Windows tape operations. `shared_info.h` embeds `mtinfo mt`, making this state shared among Cygwin tasks.

Risks: Tape positioning is stateful; incorrect `dirty`, `eom`, or partition tracking can corrupt sequential tape semantics. Async write state must be synchronized with close, rewind, and ioctl paths. The fixed drive/partition limits are hard ABI-like assumptions.

Test/build signals: Build requires tape-related Windows declarations and the status flag macro. Functional signals are mt open/close with and without rewind, read/write after filemarks, partition switching, async write completion, media status ioctls, and error propagation through `lasterr`.
