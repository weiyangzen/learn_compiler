# Research: sources/uclibc-ng/ldso/ldso/arc/dl-startup.h

## Purpose
Provides ARC loader entry assembly and bootstrap relocation behavior.

## Important APIs/Data Structures
Defines `_start`, `GET_ARGV`, `PERFORM_BOOTSTRAP_RELOC`, `ARCH_NEEDS_BOOTSTRAP_RELOCS`, `and NO_EARLY_SEND_STDERR`.

## Control Flow
Startup branches to `_dl_start with the stack pointer`, `reads _dl_skip_args`, `adjusts stack/argc`, `loads _dl_fini`, `and jumps to the application entry. Bootstrap relocation handles R_ARC_RELATIVE`, `R_ARC_JMP_SLOT`, `and R_ARC_NONE`, exiting on others.

## Dependencies
Depends on ARC assembly syntax, `_dl_start`, `_dl_skip_args`, `_dl_fini`, `ELF relocation macros`, `and _dl_exit`.

## Integration Points
Included by generic startup for ARC targets. It defines that ARC needs explicit bootstrap relocation processing.

## Risks
Stack adjustment is compact and assumes ARC calling/linker conventions. The bootstrap relocation set is intentionally narrow; unexpected relocations terminate startup.

## Test/Build Signals
ARC dynamic executable startup and direct loader invocation should validate stack adjustment and relocation bootstrap.
