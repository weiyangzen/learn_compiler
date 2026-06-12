# Research: sources/yasm/m4/po.m4

## Purpose
Provides gettext PO directory prerequisite and postprocessing macros.

## Important APIs/Data Structures
Defines `AM_PO_SUBDIRS`, `AM_POSTPROCESS_PO_MAKEFILE`, `AM_XGETTEXT_OPTION_INIT`, and `AM_XGETTEXT_OPTION`.

## Control Flow
Checks for translation tools (`msgfmt`, `xgettext`, `msgmerge`), prepares `POTFILES`, `LINGUAS`, and Makefile substitutions, and supports xgettext option accumulation.

## Dependencies
Autoconf, gettext command-line tools, sed, install/mkdir/make helpers, and `AM_NLS`.

## Integration Points
Integrates translation catalog generation and distribution into the build.

## Risks
Risk is tool-version detection and generated Makefile fragments drifting from gettext macro version.

## Test/Build Signals
Signal is configure finding gettext tools and generating PO makefiles.
