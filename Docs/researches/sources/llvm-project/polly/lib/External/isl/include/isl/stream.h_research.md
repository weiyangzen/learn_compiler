# Research: sources/llvm-project/polly/lib/External/isl/include/isl/stream.h

## Purpose
`stream.h` declares isl's tokenization and parsing stream API. It supports reading tokens and higher-level isl objects from files or strings, including YAML-style structures.

## Important APIs/Data Structures
`enum isl_token_type` defines parser tokens for values, identifiers, comparison operators, lexicographic operators, arrows, logical operators, quantifiers, definitions, infinity/NaN, min/max, rationals, booleans, division/mod/floor/ceil, strings, map/aff markers, implication, and integer division. `struct isl_token` is opaque with accessors for value, string, and type. `isl_stream` is opaque and supports construction from `FILE *` or string, token reading/pushback/flush/eat/skip, keyword registration, object-specific read functions, error reporting, and YAML mapping/sequence helpers.

## Control Flow
Parsing starts by creating a stream, then repeatedly reading or peeking tokens. Higher-level readers consume token sequences and construct owned isl objects such as ids, values, maps, sets, union sets/maps, piecewise qpolynomials, and schedules. Token pushback allows recursive descent parsers to look ahead.

## Dependencies
It includes `stdio.h`, `hash.h`, `aff_type.h`, `obj.h`, `val_type.h`, and `schedule_type.h`. It references ids, values, multi values, multi affines, maps, sets, basic sets, piecewise qpolynomials, union sets/maps, schedules, and generic `isl_obj`.

## Integration Points
This is the input counterpart to `printer.h`. Read-from-string/read-from-file APIs in map, set, polynomial, schedule, and other headers likely use streams internally. `isl_stream_read_obj` connects to the generic object vtable system in `obj.h`.

## Risks
Parser code must handle token ownership, pushback lifetimes, and error recovery carefully. Keyword registration can affect token classification. Object readers consume stream state, so failed parses may leave partially consumed input. YAML helpers require matching start/end sequence or mapping calls.

## Test/Build Signals
Tests should tokenize representative isl syntax, exercise same-line token reads and pushback, parse each supported object kind from strings/files, validate YAML helper behavior, and cover malformed input diagnostics.
