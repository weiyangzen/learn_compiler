# Research: sources/yasm/po/quot.sed

## Purpose
Sed filter that converts ASCII quote conventions to typographic quotes without terminal bold escapes.

## Important APIs/Data Structures
Provides sed substitutions for double-quoted and single-quoted diagnostic text.

## Control Flow
Sed applies substitutions in file order, so earlier quote rewrites affect later cleanup or highlighting substitutions.

## Dependencies
Depends on sed regex behavior and compatible output encoding for typographic quote characters or terminal escapes.

## Integration Points
Integrated into gettext diagnostic formatting support through the PO build infrastructure.

## Risks
Regex-only quote handling can mishandle nested, escaped, or unusual quoted text; terminal escapes may be inappropriate for non-terminal output.

## Test/Build Signals
Run representative diagnostic strings through sed and compare transformed output.
