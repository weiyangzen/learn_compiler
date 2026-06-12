# Research: sources/llvm-project/polly/lib/External/isl_config.h.cmake

## Purpose
CMake configure-time template that emits generated source/configuration content for the vendored isl build.

## Important APIs/Data Structures
- Preprocessor/configuration symbols: `GCC_WARN_UNUSED_RESULT`, `HAVE_DECL_FFS`, `HAVE_DECL___BUILTIN_FFS`, `HAVE_DECL__BITSCANFORWARD`, `HAVE_DECL_STRCASECMP`, `HAVE_DECL__STRICMP`, `HAVE_DECL_STRNCASECMP`, `HAVE_DECL__STRNICMP`, `HAVE_DECL_SNPRINTF`, `HAVE_DECL__SNPRINTF`

## Control Flow
- There is little runtime control flow in this file; it supplies declarations, macros, or configure-time substitutions consumed elsewhere.

## Dependencies
- Direct includes: `isl_config_post.h`

## Integration Points
- Integration point is local to the listed source path and its configured build/test consumer.

## Risks
- Configure-time placeholders and shell quoting are fragile across source/build directory layouts.

## Test/Build Signals
- Validated during CMake configure and subsequent compilation of generated files.

## Local Notes
- Source footprint: 56 lines in `isl_config.h.cmake`.
- Local comment signal: cmakedefine HAVE___ATTRIBUTE__ /**/
- Local comment signal: most gcc compilers know a function __attribute__((__warn_unused_result__))
- Local comment signal: Define to 1 if you have the declaration of `ffs', and to 0 if you don't.
