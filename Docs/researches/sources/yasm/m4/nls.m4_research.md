# Research: sources/yasm/m4/nls.m4

## Purpose
Adds configure option handling for Native Language Support.

## Important APIs/Data Structures
Defines `AM_NLS` and substitutes `USE_NLS`.

## Control Flow
Processes `--disable-nls`, defaults NLS to enabled, reports the choice, and substitutes it for makefiles.

## Dependencies
Autoconf option parsing.

## Integration Points
Integrates gettext/PO logic with a user-visible enable switch.

## Risks
Risk is downstream makefiles assuming NLS artifacts exist even when disabled.

## Test/Build Signals
Signal is configure output `whether NLS is requested`.
