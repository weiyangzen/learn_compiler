# Research: sources/newlib-cygwin/newlib/libc/ctype/mkcategories

## Purpose
This shell script generates Unicode general-category range data for wide ctype classifiers.

## Important APIs/Data Structures
It reads UnicodeData.txt and writes categories.t initializer records plus categories.cat enum names. Its folding mode currently folds case-related categories when conversion data exists.

## Control Flow
The script emits shell functions that collect contiguous ranges of equal category, handles Unicode range-first/range-last records, filters private-use Co entries in foldcase mode, and derives the enum list from generated table entries.

## Dependencies
It depends on sh, sed, sort, uniq, UnicodeData.txt field layout, and the categories.c/categories.h initializer and enum formats.

## Integration Points
mkunidata invokes this script, categories.c includes categories.t, and categories.h includes categories.cat for all Unicode-aware isw*_l classifiers.

## Risks
The comments state assumptions about foldall=false and foldcase=true; changing those assumptions changes classifier semantics. Category folding can associate undefined code points between same-category endpoints with that category.

## Test/Build Signals
Build signals are regenerated categories.t and categories.cat, then successful compilation of categories.c and all classifiers referencing CAT_* constants.
