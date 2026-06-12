# Research: sources/nasm/include/ver.h

## Purpose
`ver.h` declares NASM version and build-comment symbols used by command-line tools and generated metadata.

## Important APIs/Data Structures
- Extern strings: `nasm_version`, `nasm_date`, and `nasm_compile_options`.
- Extern `reproducible` flag indicates reproducible-build mode.
- `nasm_comment()` returns the full comment/version string.
- `nasm_comment_len()` returns its length.

## Control Flow
The header contains declarations only. Implementations provide version strings and computed comment data.

## Dependencies
It includes `compiler.h` for types and pure-function attributes.

## Integration Points
`ndisasm.c` prints `nasm_version` and `nasm_date` for `-r`/`-v`. Build scripts and output formats may include `nasm_comment()` in emitted metadata.

## Risks
Version strings must stay consistent with `version.mak` and generated outputs. Reproducible builds should avoid embedding volatile timestamps except where explicitly allowed.

## Test/Build Signals
CLI version tests should verify ndisasm emits the expected version/date. Reproducible-build tests should compare outputs across builds with controlled metadata.
