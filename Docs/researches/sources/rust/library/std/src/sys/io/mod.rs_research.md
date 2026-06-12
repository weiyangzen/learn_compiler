# Research: sources/rust/library/std/src/sys/io/mod.rs

## Purpose
This is the top-level sys I/O module, selecting and re-exporting target-specific error handling, vectored buffer types, terminal detection, kernel-copy support, and default buffer sizing.

## Important APIs/Data Structures
It re-exports `errno`, `set_errno` where available, `errno_location` where available, `decode_error_kind`, `error_string`, `is_interrupted`, `IoSlice`, `IoSliceMut`, `is_terminal`, `CopyState`, and `kernel_copy`. It defines `DEFAULT_BUF_SIZE`.

## Control Flow
Nested `cfg_select!` blocks choose an `io_slice` backend and an `is_terminal` backend. It always includes `error` and `kernel_copy`, then re-exports the selected symbols. `DEFAULT_BUF_SIZE` is 512 on ESP-IDF and 8 KiB otherwise.

## Dependencies
It depends on sibling modules `error`, `io_slice`, `is_terminal`, and `kernel_copy`.

## Integration Points
This module is consumed throughout std's sys layer and by higher-level `io` code. It centralizes the target-specific I/O ABI choices behind stable internal names.

## Risks
Cfg selection mistakes can expose the wrong ABI layout for `IoSlice` or wrong terminal implementation. Conditional `set_errno`/`errno_location` exports must remain aligned with target support.

## Test/Build Signals
Target matrix builds and standard I/O tests validate the cfg graph. ESP-IDF builds validate the smaller default buffer setting.
