# Research: sources/newlib-cygwin/config/elf.m4

## Purpose
`config/elf.m4` provides a small conditional helper for target systems that use ELF object format.

## Important APIs/data structures
It defines `ACX_ELF_TARGET_IFELSE([if-elf], [if-not-elf])`. Internal state is the shell variable `target_elf`.

## Control flow
The macro requires `AC_CANONICAL_TARGET`, initializes `target_elf=no`, then matches `$target` against target OS patterns known to be ELF-based. It expands the first argument when the target is ELF and the second argument otherwise.

## Dependencies
It depends on Autoconf canonical target variables and the correctness of `config.sub` target normalization.

## Integration points
Configure scripts use this macro to gate ELF-specific assembler, linker, or object-format features without duplicating target-pattern logic.

## Risks
The target pattern list must track platform evolution. Some systems support multiple object formats, so a triplet-level decision may be too coarse for unusual toolchains.

## Test/build signals
Configure traces should show the correct branch selected for ELF targets such as GNU/Linux. Downstream build failures in object-format-specific code may indicate a bad classification.
