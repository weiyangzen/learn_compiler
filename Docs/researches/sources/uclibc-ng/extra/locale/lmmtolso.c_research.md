# Research: sources/uclibc-ng/extra/locale/lmmtolso.c

## Purpose
This small host utility converts a binary `locale.mmap` file into a C source file `locale_data.c` containing the bytes in a static union. The current makefile marks it unused, but it belongs to the older binary-mmap locale generation path.

## Important APIs/Data Structures
`main is the only function. It uses FILE * streams for input/output`, `struct stat to size locale.mmap`, `and emits a generated locale_union_t union with unsigned char buf[size] and __locale_mmap_t lmm` members.

## Control Flow
The program opens `locale.mmap`, stats it, opens `locale_data.c`, writes includes and a union declaration, copies every byte from the mmap file as a hex initializer, then writes `const __locale_mmap_t *__locale_mmap = &locale_union.lmm`. It checks read and write errors before returning.

## Dependencies
It depends on a preexisting `locale.mmap`, POSIX `fileno`/`fstat`, and generated headers `lt_defines.h` and `locale_mmap.h` being valid for the emitted source. It includes standard file, stat, and unistd headers.

## Integration Points
The intended integration is after `gen_mmap.c: generate binary locale data`, `convert it to C`, `compile locale_data.c`, `and expose __locale_mmap. Makefile.in currently states this file is not used and cleans the possible generated lmmtolso`, `gen_mmap`, `and locale.mmap` artifacts.

## Risks
The binary input is copied byte-for-byte, so endian and structure padding are baked into the generated source. Any mismatch between the creator of `locale.mmap`, the compiler compiling `locale_data.c`, and `locale_mmap.h` can break runtime interpretation. The tool always reads and writes fixed filenames in the current directory.

## Test/Build Signals
If used, signals include successful open/stat of `locale.mmap`, successful generation of compilable `locale_data.c`, and a static buffer size equal to the mmap file size. In the active build path, absence from normal generator dependencies is expected.
