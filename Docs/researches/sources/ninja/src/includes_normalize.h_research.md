# Research: sources/ninja/src/includes_normalize.h

## Purpose

Declares the Windows include path normalizer used for compiler dependency paths.

## Important APIs/Data Structures

`IncludesNormalize` stores an absolute `relative_to_` base and its split components, exposes static `AbsPath` and `Relativize`, and provides `Normalize` for public use.

## Control Flow

Construction resolves the base directory; normalization later rewrites input paths relative to that base when possible.

## Dependencies

Depends on strings, vectors, and forward-declared `StringPiece`.

## Integration Points

The class is integrated with Windows/MSVC dependency parsing paths that need stable, canonical include filenames.

## Risks

The header is platform-neutral but implementation is Windows-specific. Constructor failure calls fatal behavior in the implementation rather than returning an error.

## Test/Build Signals

Validated by `includes_normalize_test.cc` on Windows builds.
