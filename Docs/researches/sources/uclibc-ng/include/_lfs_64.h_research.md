# Research: sources/uclibc-ng/include/_lfs_64.h

## Purpose
This internal helper forces Large File Support 64-bit interfaces while preventing transparent `_FILE_OFFSET_BITS=64` renaming.

## Important APIs/Data Structures
It includes `<features.h>`, normalizes `_FILE_OFFSET_BITS` to `64` if it is defined differently, defines `__USE_LARGEFILE64`, and undefines `__USE_FILE_OFFSET64`.

## Control Flow
There is no runtime control flow; preprocessing conditionals shape the feature macro environment.

## Dependencies
It depends on feature macro conventions established by `<features.h>`.

## Integration Points
Headers that need explicit `*64` APIs without silent symbol renaming can include this helper before declaring interfaces.

## Risks
It deliberately mutates feature-test macros and can surprise code that expected transparent redirection. Include order matters.

## Test/Build Signals
Preprocessor checks should show `__USE_LARGEFILE64` defined and `__USE_FILE_OFFSET64` undefined after inclusion.
