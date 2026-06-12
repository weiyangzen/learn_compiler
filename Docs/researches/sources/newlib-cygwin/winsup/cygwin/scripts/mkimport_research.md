# Research: sources/newlib-cygwin/winsup/cygwin/scripts/mkimport

## Purpose
This Perl script creates or rewrites an import library for a DLL. It inspects symbols in an input import archive/DLL archive, creates architecture-specific jump thunks for functions with import pointers, removes or replaces object sections as needed, and archives the resulting object set.

## Important APIs/Data Structures
- Options: `--cpu`, `--ar`, `--as`, `--nm`, `--objcopy`, and repeated `--replace=sym=newsym`.
- `%text` maps object members to text/global symbols.
- `%import` maps object members to `__imp_` import symbols.
- `%symfile` maps symbol names back to object members.

## Control Flow
The script canonicalizes arguments, reads `nm -Apg --defined-only` output, and classifies each member's text and import symbols. Replacement options synthesize or retarget import symbols. For every text member with a matching import symbol, it emits a small assembly thunk: RIP-relative indirect jump on x86_64, `adrp/ldr/br` on aarch64, and absolute indirect jump otherwise. It extracts the original archive to a temp directory, removes unneeded members or strips `.text`/data sections with `objcopy`, then creates a deterministic archive when `SOURCE_DATE_EPOCH` is set.

## Dependencies
It depends on Perl, `File::Temp`, `File::Spec`, `Getopt::Long`, and toolchain commands passed via options. Architecture handling currently distinguishes `x86_64` and `aarch64`, with a fallback path for other CPUs.

## Integration Points
The generated archive feeds Cygwin DLL import/link steps and must stay synchronized with runtime import-address code noted in `mm/malloc_wrapper.cc` for aarch64.

## Risks
Parsing `nm` output by regex is sensitive to tool output changes. Wrong architecture thunk syntax breaks linking or runtime calls. Replacement mappings can synthesize object names that collide with real members. Section removal with `objcopy` must preserve the import metadata needed by the linker.

## Test/Build Signals
Signals include successful archive creation, deterministic archive mode under `SOURCE_DATE_EPOCH`, expected thunk disassembly per CPU, and link tests using symbols with normal imports, missing imports, and replacement mappings.
