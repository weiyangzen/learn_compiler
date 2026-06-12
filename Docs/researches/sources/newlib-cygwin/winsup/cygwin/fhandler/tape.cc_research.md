# Research: sources/newlib-cygwin/winsup/cygwin/fhandler/tape.cc

## Purpose

`tape.cc` implements Cygwin's tape-device handler and shared tape-drive state. It maps POSIX/Linux `mtio` operations and raw read/write semantics onto Windows tape APIs, tracking partitions, block/file positions, filemarks/setmarks, end-of-data/media states, buffering, asynchronous writes, drive options, and auto-lock behavior.

## Important APIs/Data Structures

- `mtinfo_part` tracks per-partition logical block, file number, file-block offset, setmark state, and end-marker state.
- `mtinfo_drive` stores one drive's current partition, global block, dirty/write state, lock state, drive/media parameters, and behavior flags such as buffer writes, async writes, two filemarks, fast EOM, auto lock, SYSV semantics, and nowait.
- `mtinfo` owns the shared array of drives in `cygwin_shared->mt`.
- `fhandler_dev_tape` derives from `fhandler_dev_raw`, owns the per-open mutex/event/buffer state, and exposes open/close/raw read/raw write/lseek/fstat/dup/fork/exec/ioctl behavior.
- Windows tape APIs used include `GetTapeParameters`, `GetTapePosition`, `SetTapePosition`, `ReadFile`, `WriteFile`, `WriteTapemark`, `EraseTape`, `PrepareTape`, `SetTapeParameters`, `CreateTapePartition`, and `DeviceIoControl(IOCTL_STORAGE_GET_MEDIA_TYPES_EX)`.

## Control Flow

Opening validates the drive number, creates an operation mutex, maps Cygwin buffering flags to Windows open flags, opens the raw device, reads drive/media parameters, queries position, optionally seeks to the next filemark for append mode, and allocates an internal buffer unless `O_DIRECT` is used. Close serializes access, waits for pending async writes, writes closing filemarks after writes, applies BSD or SYSV read-after-filemark positioning rules, optionally rewinds, unlocks auto-locked media, closes raw resources, and releases the mutex/event.

Reads and writes are serialized by `_lock()`, which honors nonblocking mode for cancelable I/O. `mtinfo_drive::read()` handles no-media, bus reset, pending async writes, cached end-marker states, auto-locking, overlapped `ReadFile`, block/file counter updates, filemark/setmark/EOD/EOM interpretation, and Windows-to-Cygwin error mapping. `raw_read()` additionally implements block buffering and one-variable-block-per-read behavior. Writes handle pending async completion, auto-locking, overlapped `WriteFile`, optional deferred async completion for variable-block writes, position updates, and EOM state.

`ioctl()` dispatches `MTIOCTOP`, `MTIOCGET`, and `MTIOCPOS`. The operation table maps Linux mt operations to Windows position, preparation, mark-writing, erase, compression, partitioning, block-size, and option calls. Status reporting builds `struct mtget` from drive/media parameters, position state, Windows media type data, and Cygwin-specific option bits.

## Dependencies

The file depends on Windows tape and storage headers, Cygwin shared memory, raw-device handling, security attributes, fd/path infrastructure, signal-aware waits, overlapped I/O, and Linux-compatible `sys/mtio.h` structures and flags.

## Integration Points

The tape handler integrates with `/dev/st*` and rewind/non-rewind tape devices through the fhandler device table, raw device open/close/read/write paths, Linux `mt` ioctl consumers, fork/dup handle inheritance, close-on-exec handle flags, and shared drive state visible across Cygwin processes.

## Risks

Tape state is stateful and hardware-sensitive. The code must recover from media changes, bus resets, missing media reported as different Windows errors, and partial knowledge of file/block positions. Shared drive state can be stale if another process or native application moves the tape outside this handler. Async writes complicate close, marks, positioning, and error delivery. Some behaviors intentionally approximate Linux/BSD/SYSV semantics and include FIXME comments around EOM, remote driver quirks, and soft-error accounting. The internal read buffer must stay coherent across block-size changes and EOF/EOD transitions.

## Test/Build Signals

Build signals include availability of Windows tape/storage headers and `sys/mtio.h`. Runtime coverage requires real or simulated tape devices: open valid and invalid drives, fixed and variable block reads, buffered and `O_DIRECT` I/O, async and sync writes, close after write with one/two filemarks, rewind and no-rewind devices, append mode, `MTFSF`/`MTBSF`/`MTFSR`/`MTBSR`/`MTEOM`/`MTSEEK`/`MTTELL`, partition create/select, block-size changes, compression/options, no-media and media-change handling, fork/dup inheritance, and nonblocking lock acquisition returning `EAGAIN`.
