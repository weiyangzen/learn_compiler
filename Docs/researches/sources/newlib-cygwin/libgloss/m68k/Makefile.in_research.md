# Research: sources/newlib-cygwin/libgloss/m68k/Makefile.in

## Purpose

Defines the m68k libgloss build for classic M68K boards, ColdFire, Fido, hosted/unhosted semihosting libraries, and Atari TOS support.

## Important APIs and Data Structures

Key variables include `TARGET`, `OBJS`, `CF_OBJS`, `FIDO_OBJS`, `HOSTED_OBJS`, `UNHOSTED_OBJS`, and `ATARI_SRC_LIBGLOSS`. Rules build crt objects, BSP archives such as `libcf.a`, `libfido.a`, `libatari-tos.a`, board libraries, linker scripts, tests, install targets, and clean targets.

## Control Flow

Configure substitutes tool paths and `@M68K_TARGET@`; vendor logic appends `_atari` for Atari targets. `all_*` targets select the relevant object/library set. Pattern rules compile Atari, hosted/unhosted, ColdFire ISR, and Fido handler variants. Script rules generate ColdFire and Fido linker scripts from shell templates.

## Dependencies

Depends on Autoconf substitution, target compiler/binutils tools, source-side linker templates (`cf.sc`, `fido.sc`, board `.ld` files), and all listed object sources. It assumes GNU make features such as `patsubst`, `foreach`, and conditional blocks.

## Integration Points

This file is the primary integration map for the listed source subset. It decides which runtime files become crt startup objects, target BSP archives, semihosted I/O libraries, installed linker scripts, and Atari TOS support libraries.

## Risks

A missing source in the object lists causes archive or install failures. Vendor/target selection changes output names and can silently select the wrong runtime family. Generated linker scripts depend on memory-size variables remaining consistent with board definitions.

## Test and Build Signals

Signals include `all_m68k`, `all_cf`, `all_fido`, and `all_m68k_atari` producing their expected objects/archives; `test` producing `.x`, `.srec`, and `.dis` files; and `install_*` placing crt objects, libraries, and scripts under the target lib directories.
