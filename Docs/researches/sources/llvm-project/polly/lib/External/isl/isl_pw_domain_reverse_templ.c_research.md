# Research: sources/llvm-project/polly/lib/External/isl/isl_pw_domain_reverse_templ.c

## Purpose
Implements domain reversal for a piecewise object by reversing the domain space and each piece domain.

## Important APIs and Data Structures
Generates `PW_domain_reverse`. It uses `PW_cow`, `isl_space_domain_reverse`, `isl_set_reverse`, and piecewise space/domain restoration helpers.

## Control Flow
The function copy-on-writes the piecewise object, reverses the overall domain space, then loops over pieces and replaces each domain with its reversed form.

## Dependencies
Includes `isl/space.h` and `isl/set.h`; depends on piecewise helper functions from the active template instantiation. Local file signals: 26 lines; includes `isl/space.h`, `isl/set.h`; defines none declared directly.

## Integration Points
Used where a piecewise object over a map-like domain needs the domain tuple order flipped.

## Risks
Space and per-piece domains must stay synchronized. A failure after updating the global space but before all pieces are updated needs correct cleanup.

## Test and Build Signals
Build instantiation plus tests on map-domain piecewise objects with multiple pieces and named tuple ids are useful signals.
