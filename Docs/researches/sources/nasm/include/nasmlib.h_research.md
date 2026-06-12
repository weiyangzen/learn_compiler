# Research: sources/nasm/include/nasmlib.h

## Purpose
`nasmlib.h` declares NASM's common utility library: allocation helpers, assertions, bitfield macros, numeric parsing, string/path helpers, file helpers, endian writers, list macros, alignment helpers, and overflow utilities.

## Important APIs/Data Structures
- `union intorptr` carries private integer or pointer values.
- Bitfield macros: `mk_field`, `getfield`, `fieldval`, `setfield`.
- Allocation/assertion macros: `nasm_new`, `nasm_newn`, `nasm_delete`, `nasm_zero`, static/assert helpers, and panic-backed `nasm_assert`.
- Numeric helpers: `readnum`, `readstrnum`, `numvalue`, `radix_letter`, `numstr`.
- File/path helpers: `nasm_open_read/write`, `nasm_map_file`, `nasm_file_size`, `nasm_realpath`, `nasm_catfile`, `fwritezero`.
- Generic helpers: array/list iteration, alignment, binary search, sign/zero extension, overflow checks, and `zero_buffer`.

## Control Flow
Most helpers are inline or macro utilities. External functions implement parsing, I/O, path handling, mapping, and formatting. Compile-time branches choose case-insensitive string function aliases and missing stdio seek fallbacks.

## Dependencies
It includes `compiler.h` and `bytesex.h`, so it inherits portability, fixed-width integer, endian, and unaligned access support.

## Integration Points
All listed disassembler files use pieces of this library: allocation in `sync.c`, zeroing in `prefix.c`/`disasm.c`, numeric parsing and binary mode in `ndisasm.c`, endian readers via `bytesex.h`, and prefix/register name helpers in formatting.

## Risks
Utility macros can evaluate arguments in subtle ways and are globally visible. Assertion behavior depends on panic/error infrastructure. Overflow helpers intentionally use conservative logic that callers must understand. Missing file-position fallbacks redefine `off_t`, `fseeko`, and `ftello` when necessary.

## Test/Build Signals
Broad unit coverage should include numeric parsing, path manipulation, file opening/mapping, endian writers, overflow checks, assertions in debug builds, and portability builds without optional libc functions.
