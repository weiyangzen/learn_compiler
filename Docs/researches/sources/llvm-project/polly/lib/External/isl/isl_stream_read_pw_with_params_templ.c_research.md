# Research: sources/llvm-project/polly/lib/External/isl/isl_stream_read_pw_with_params_templ.c

## Purpose
This template implements reading of piecewise isl objects with an already parsed parameter domain. It is instantiated for `isl_pw_<BASE>` types.

## Important APIs and Data Structures
The generated static function is `FN(isl_stream_read_with_params_pw,BASE)`. It operates on an `isl_stream`, an `isl_set *dom` parameter domain, and a `struct vars *v` describing parsed identifiers. It uses generated type macros `TYPE`, `BASE`, and `FN`.

## Control Flow
The function reads one conditional piece with `FN(read_conditional,BASE)`. While semicolons are available, it reads additional conditional pieces over copies of the same parameter domain and merges them with `FN(TYPE,union_add)`.

## Dependencies
It depends on surrounding template context defining `BASE`, `FN`, `read_conditional`, `TYPE`, and `union_add`. It also uses `isl_stream_eat_if_available` and `isl_set_copy`.

## Integration Points
This template is included by type-specific stream readers for piecewise affine-like objects. It provides the common semicolon-separated body parsing behavior after parameter parsing has already happened.

## Risks
Because it is a template fragment, missing or inconsistent macro definitions will generate invalid code. Error propagation depends on `read_conditional` and `union_add` correctly consuming/freeing partially built objects.

## Test/Build Signals
Build success of instantiated piecewise readers is the main signal. Parser tests with one piece, multiple semicolon-separated pieces, and malformed conditional pieces exercise this template.
