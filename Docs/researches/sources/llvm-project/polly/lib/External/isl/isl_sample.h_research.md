# Research: sources/llvm-project/polly/lib/External/isl/isl_sample.h

## Purpose
Declares internal sampling APIs for basic sets and tableaus.

## Important APIs and Data Structures
`isl_basic_set_sample_vec`, `isl_basic_set_sample_with_cone`, `isl_basic_set_from_vec`, `isl_tab_set_initial_basis_with_cone`, and `isl_tab_sample` are exposed with C linkage guards.

## Control Flow
The header has no runtime flow; it provides the contract between sampling implementation and internal users.

## Dependencies
Includes `isl/set.h` and `isl_tab.h`, and uses `isl_vec` through included declarations. Local file signals: 35 lines; includes `isl/set.h`, `isl_tab.h`; defines `ISL_SAMPLE_H`.

## Integration Points
Connects tableau and set code to the sample implementation in `isl_sample.c`.

## Risks
All main APIs transfer ownership of their input basic sets or cones. C++ consumers rely on the extern-C guard for linkage stability.

## Test and Build Signals
Build success for C and C++ consumers plus sampling tests over tableaus/basic sets validate the declarations.
