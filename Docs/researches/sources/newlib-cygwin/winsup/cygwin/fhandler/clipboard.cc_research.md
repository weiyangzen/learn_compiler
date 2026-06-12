# Research: sources/newlib-cygwin/winsup/cygwin/fhandler/clipboard.cc

## Purpose

This file implements Cygwin's `/dev/clipboard` character-device handler. It bridges POSIX-style reads, writes, seeks, stats, dup, close, and exec fixups to the Windows clipboard API while preserving a Cygwin-native binary clipboard format when possible and falling back to Unicode text for interoperability with Windows applications.

## Important APIs and Data Structures

- `fhandler_dev_clipboard` is the per-open file handler. Its local state is `pos`, `membuffer`, and `msize`, tracking the current logical offset and accumulated write buffer.
- `cygcb_t`, from `<sys/clipboard.h>`, is the Cygwin-native clipboard payload. It stores a timestamp, byte count, and raw byte data.
- `cygnativeformat` is initialized with `RegisterClipboardFormatW(CYGWIN_NATIVE)` so Cygwin processes can round-trip arbitrary byte data without text conversion.
- `open_clipboard()` and `close_clipboard()` wrap `OpenClipboard(NULL)` and `CloseClipboard()`. `open_clipboard()` retries briefly because reopening immediately after a close can fail on Windows.
- Windows clipboard and global-memory APIs are central: `EmptyClipboard`, `SetClipboardData`, `GetPriorityClipboardFormat`, `GetClipboardData`, `GlobalAlloc`, `GlobalLock`, `GlobalUnlock`, and `GlobalSize`.
- Charset conversion uses `sys_mbstowcs` and `sys_wcstombs`. Read-ahead support uses inherited `get_readahead()` and `puts_readahead()`.

## Control Flow

- Construction opens the clipboard long enough to register the private Cygwin clipboard format, then closes it.
- `dup()` resets the child handler's offset and memory buffer before delegating to `fhandler_base::dup()`, so duplicate descriptors do not share partially written clipboard state.
- `write()` appends new bytes to `membuffer`, then calls `set_clipboard()` with the full accumulated buffer. Successful writes advance `pos` to `msize`; failed writes leave a noted risk that `membuffer`, `pos`, and the external clipboard can diverge.
- `set_clipboard()` first writes a native `cygcb_t` object to the private format, emptying the clipboard in that path. It then converts the same data to wide characters and writes `CF_UNICODETEXT`, giving Windows GUI programs a standard text representation.
- `read()` opens the clipboard, prefers the native Cygwin format over `CF_UNICODETEXT`, locks the selected global object, and copies from the current `pos`. Native reads copy raw bytes. Unicode text reads convert wide characters to the current multibyte encoding, with special handling for small caller buffers, read-ahead bytes, and separated UTF-16 surrogate pairs.
- `fstat()` reports a character-device mode and uses the native clipboard metadata, when available, to fill size and access/modify times.
- `lseek()` only accepts `SEEK_SET` as meaningful; it updates `pos` and clears pending write memory. `SEEK_CUR` returns `0` without moving, and other modes fail with `EINVAL`.
- `close()` frees `membuffer` unless the process is in exec transition. `fixup_after_exec()` clears state for descriptors that survive exec.

## Dependencies

- Cygwin fhandler infrastructure: `fhandler.h`, `fhandler_base`, inherited read-ahead methods, `fhandler_base::dup()`, and `fhandler_base::close()`.
- Cygwin errno and conversion helpers: `cygerrno.h`, `__seterrno`, `set_errno`, `sys_mbstowcs`, and `sys_wcstombs`.
- Process and descriptor state: `have_execed`, `close_on_exec()`, `dtable.h`, `cygheap.h`, and `child_info.h`.
- Windows user/global memory APIs for clipboard ownership and data transfer.

## Integration Points

- Exposes `/dev/clipboard` as a Cygwin device endpoint while still interoperating with native Windows clipboard consumers through `CF_UNICODETEXT`.
- `fstat()` lets POSIX callers observe a byte size and timestamp when the clipboard contains Cygwin-native data.
- `read()` integrates clipboard reads with the common fhandler read-ahead mechanism so multibyte conversions can satisfy short buffers safely.
- Exec and dup paths integrate with Cygwin descriptor lifecycle rules and prevent inherited descriptors from holding stale heap pointers.

## Risks

- Clipboard ownership is global and timing-sensitive. `open_clipboard()` retries, but failure currently causes silent zero-length reads or skips a write stage depending on path.
- `set_clipboard()` empties the clipboard when writing the native format, then separately writes Unicode text. If the second stage fails, the clipboard may contain only the native format.
- Writes repeatedly publish the entire accumulated buffer, so large or many incremental writes cause repeated allocation, conversion, and clipboard replacement.
- Arbitrary seeking is explicitly incomplete. `lseek(SEEK_CUR)` does not implement normal offset semantics.
- Unicode conversion must avoid splitting UTF-16 surrogate pairs and must coordinate class read-ahead with caller buffer sizes; regressions would appear as dropped or malformed bytes.

## Test and Build Signals

- Build coverage should compile this file with Windows headers, `<sys/clipboard.h>`, and the fhandler class declarations that define `cygnativeformat`, `pos`, `membuffer`, and read-ahead methods.
- Runtime tests should cover native Cygwin copy/paste of arbitrary bytes, Windows text interoperability through `CF_UNICODETEXT`, repeated short reads, small read buffers, invalid multibyte data, dup behavior, `lseek(SEEK_SET)`, and close/exec cleanup.
- Useful negative signals include clipboard-open contention, failed global allocations, conversion errors returning `EILSEQ`, and reads after non-Cygwin clipboard changes.
