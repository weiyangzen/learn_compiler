# Research: sources/uclibc-ng/include/libc-symbols.h

## Purpose
Defines core symbol, alias, visibility, versioning, and section-placement macros used while building uClibc-ng. It is intended for implicit inclusion by libc compilation units.

## Important APIs/Data Structures
Key macros include `_LIBC`, `_GNU_SOURCE`, `likely()`, `unlikely()`, `attribute_noreturn`, `strong_alias()`, `weak_alias()`, `weak_extern()`, `link_warning()`, `libc_hidden_proto()`, `libc_hidden_def()`, `rtld_hidden_*`, `libm_hidden_*`, `librt_hidden_*`, and related data aliases.

## Control Flow
The header adapts to architecture feature macros from `bits/uClibc_arch_features.h`, `compiler capabilities`, `assembler support`, `ELF/weak-symbol availability`, `shared-library builds`, `and library namespace (libc`, `rtld`, `libm`, `librt`, etc.).

## Dependencies
Depends on `bits/uClibc_arch_features.h`, compiler predefined macros, assembler directives, and `__USER_LABEL_PREFIX__`.

## Integration Points
This is a build-system integration point for almost every libc object. It controls internal calls, exported aliases, hidden PLT avoidance, and weak fallback behavior.

## Risks
Alias macros are ABI- and linker-sensitive. Incorrect visibility or weak symbol handling can create duplicate exports, unresolved symbols, or unwanted PLT relocations.

## Test/Build Signals
Strong signals are full shared and static libc builds, symbol table inspection with `readelf`/`nm`, and tests that internal hidden calls avoid exported interposition where intended.
