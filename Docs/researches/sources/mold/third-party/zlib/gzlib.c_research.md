# Research: sources/mold/third-party/zlib/gzlib.c

Source group: `group-007431-7b2bcbae26f1`
Grouped report: `Docs/researches/groups/group-007431-7b2bcbae26f1_research.md`

## `sources/mold/third-party/zlib/gzlib.c`
Purpose: shared infrastructure for opening, configuring, seeking, rewinding, and error-reporting on gzip streams. Key symbols are `gz_open()`, `gzopen*()`, `gzdopen()`, `gzbuffer()`, `gzrewind()`, `gzseek*()`, `gztell*()`, `gzoffset*()`, `gzeof()`, `gzerror()`, `gzclearerr()`, `gz_error()`, and on Windows CE `gz_strwinerror()`. Dependencies are `gzguts.h` and OS file APIs (`open`, `lseek`, wide-char variants); main study points are mode-string parsing, delayed buffer allocation, deferred seek handling via `state->seek/skip`, and careful separation of user-visible errors from internal `gz_state` state.
