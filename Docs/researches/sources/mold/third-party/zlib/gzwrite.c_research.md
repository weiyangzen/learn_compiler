# Research: sources/mold/third-party/zlib/gzwrite.c

Source group: `group-007431-7b2bcbae26f1`
Grouped report: `Docs/researches/groups/group-007431-7b2bcbae26f1_research.md`

## `sources/mold/third-party/zlib/gzwrite.c`
Purpose: implements gzip writing, direct passthrough writing, buffered formatted output, flushing, parameter changes, and close. Key pieces are `gz_init()`, `gz_comp()`, `gz_zero()`, `gz_write()`, exported `gzwrite`, `gzfwrite`, `gzputc`, `gzputs`, `gzprintf/gzvprintf`, `gzflush`, `gzsetparams`, and `gzclose_w`; `gz_comp()` is the central deflate/write loop and handles member reset after `Z_FINISH`. Dependencies are `gzguts.h`, `deflateInit2()`, `deflate()`, `deflateReset()`, and stdarg formatting; risks are interface size truncation checks, dual buffered/direct paths, and subtle behavior around pending seek holes being emitted as zero bytes.
