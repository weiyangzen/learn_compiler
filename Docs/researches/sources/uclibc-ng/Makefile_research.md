# Research: sources/uclibc-ng/Makefile

## Purpose

`sources/uclibc-ng/Makefile` is the top-level uClibc make entry point.

## Important APIs and Data Structures

`top_srcdir`, `top_builddir`, `exported CONFIG_SHELL`, `disabled implicit rules via MAKEFLAGS += -r`, `and includes of Makefile.in`, `Makerules`, `and Makefile.help`

## Control Flow

sets the source/build directory roots, exports the shell selection, and immediately delegates real build, config, install, and help targets to the included makefiles

## Dependencies

`make syntax`, `Rules.mak/Makerules through Makefile.in`, `and environment variables such as O and CONFIG_SHELL`

## Integration Points

is the file users invoke directly for `make`, `make menuconfig`, `make all`, and installation targets

## Risks

wrong root variables or include order can break out-of-tree builds and every downstream target; changing `MAKEFLAGS` can also re-enable unwanted implicit rules

## Test and Build Signals

`make help`, `make menuconfig`, `make O=/abs/builddir help`, and the presence of included makefiles are the key signals
