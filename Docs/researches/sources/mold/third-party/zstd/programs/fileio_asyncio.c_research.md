# Research: sources/mold/third-party/zstd/programs/fileio_asyncio.c

Source group: `group-007448-65a0c6593dba`
Grouped report: `Docs/researches/groups/group-007448-65a0c6593dba_research.md`

## `sources/mold/third-party/zstd/programs/fileio_asyncio.c`
- Purpose: implements asynchronous read/write pools and sparse-write support used by file compression/decompression.
- Important symbols/configuration: `AIO_fwriteSparse()` detects zero runs and converts them into seeks when sparse output is enabled; `IOPoolCtx_t` jobs are created by `AIO_IOPool_init()` and optionally backed by a single-worker thread pool; write side centers on `AIO_WritePool_enqueueAndReacquireWriteJob()`, read side on `AIO_ReadPool_fillBuffer()` and ordered completion tracking via `waitingOnOffset`.
- Dependencies: uses `pool.h` and `threading.h` from libzstd common utilities, plus `fileio_common.h` macros and `FIO_prefs_t`.
- Integration role: provides the buffering/overlap layer beneath `fileio.c`, abstracting whether IO happens synchronously or on helper threads while preserving a simple FILE*-based interface.
- Risks: async support only exists with `ZSTD_MULTITHREAD`; ordering logic is careful but stateful, relying on mutex/cond correctness and offset tracking; sparse writes depend on seeking behavior and can fail on unsupported filesystems; worker functions call `EXM_THROW`, so an IO thread can terminate the process directly.
- Study notes: the design is not generic async IO in the kernel sense; it is a bounded job-pool abstraction with one reader and one writer thread, plus buffer ownership discipline that lets codec code treat input/output as contiguous chunks.
