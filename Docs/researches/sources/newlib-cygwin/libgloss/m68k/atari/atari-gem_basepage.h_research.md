# Research: sources/newlib-cygwin/libgloss/m68k/atari/atari-gem_basepage.h

## Purpose

Declares Atari GEMDOS process data structures and file attribute constants used by startup, environment parsing, and file metadata wrappers.

## Important APIs and Data Structures

Defines `FA_READONLY`, `FA_HIDDEN`, `FA_SYSTEM`, `FA_VOLUME`, `FA_DIR`, `FA_ARCHIVE`, `struct DTA`, `struct BasePage`, and external `_BasePage`.

## Control Flow

As a header, it has no runtime flow. Including sources read DTA attributes and basepage fields such as TPA bounds, text/data/BSS segment pointers, environment pointer, parent basepage, and command-line buffer.

## Dependencies

Depends on Atari TOS structure layouts and 32-bit m68k pointer sizes matching the target ABI. It wraps declarations in `extern "C"` for C++ consumers.

## Integration Points

Used by `atari-crti.S`, `atari-environ.c`, `atari-fstat.c`, and trap declarations. It is the shared contract for basepage and DTA interpretation.

## Risks

Any layout mismatch corrupts startup memory sizing or stat data. The header documents reserved areas but does not enforce packing attributes, relying on natural m68k layout.

## Test and Build Signals

Signals include clean compilation in C and C++ modes and correct field offsets when reading basepage command lines, environment pointers, and DTA file length/attributes.
