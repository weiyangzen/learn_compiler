# Research: sources/yasm/po/boldquot.sed

## Purpose
Sed filter that converts ASCII quotes to typographic quotes and wraps quoted text in terminal bold/reset escapes.

## Important APIs/Data Structures
Provides ordered sed substitutions for double quotes, backtick/single quote pairs, empty quotes, and bold escape injection.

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
