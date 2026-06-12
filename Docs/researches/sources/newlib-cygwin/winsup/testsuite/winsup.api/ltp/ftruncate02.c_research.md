# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/ftruncate02.c

## Purpose

`ftruncate02.c` tests both shrinking and extending a file with `ftruncate(2)`. It verifies that the shrink size is visible, that reading after shrink reaches EOF at the new length, and that extension fills the new range with zero bytes.

## Important APIs/Data Structures

- `TCID="ftruncate02"` and `TST_TOTAL=1`.
- Constants: `FILE_SIZE=1024`, `TRUNC_LEN1=256`, `TRUNC_LEN2=512`, `BUF_SIZE=256`.
- Global descriptor `fd` and shared buffer `tst_buff`.
- Syscalls: `ftruncate`, `fstat`, `lseek`, and `read`.
- Verification variables include `file_length1`, `file_length2`, `read_len`, and `err_flag`.

## Control Flow

Setup creates a temp directory, fills `TESTFILE` with 1024 bytes of `'a'`, and leaves it open read/write. Each iteration first truncates to 256 bytes, verifies size via `fstat`, seeks to start, and reads to EOF while counting bytes. It then extends to 512 bytes, verifies size, seeks to offset 256, reads the new region, and checks every byte is zero. The test passes only if both sizes, EOF length, and zero-fill checks match expectations.

## Dependencies

The test depends on POSIX truncate extension semantics, sparse/zero-filled file behavior, descriptor seek/read state, filesystem metadata, and the LTP harness.

## Integration Points

It exercises Cygwin's truncation, stat, read, and seek layers together, making it a broader filesystem conformance test than `ftruncate01.c`.

## Risks

`read_len` and `err_flag` are initialized before the harness loop and are not reset inside each iteration, so repeated-loop modes can accumulate state. The test assumes reads from the extended region materialize zeroes. Filesystem-specific sparse handling must still present zero bytes to user space.

## Test/Build Signals

Runtime `TPASS` requires two successful truncates, exact sizes 256 and 512, a 256-byte read after shrink, and zero bytes in the extended range. Build requires `ftruncate`, `lseek`, `read`, `fstat`, and LTP symbols.
