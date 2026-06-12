# Research: sources/llvm-project/polly/lib/External/isl/isl_pw_templ.c

## Purpose
Main implementation template for ISL piecewise objects, covering allocation, reference management, piece storage, space access, construction from base expressions, domain restriction, parameter alignment, union/add, gist/coalesce, dimension manipulation, tuple/id metadata, traversal, conversion back to base expressions, scaling, equality, and NaN detection.

## Important APIs and Data Structures
Generates the central `PW` API family: allocation/copy/cow/free, piece add/access/restore, `PW_from_BASE`, dim and tuple/id accessors, `PW_align_params`, `PW_union_add`, `PW_domain`, `PW_params`, restrict/intersect/subtract domain, gist/coalesce, `PW_project_out`, `PW_reset_space`, `PW_foreach_piece`, `PW_as_BASE`, `PW_scale_val`, `PW_scale_down_val`, `PW_plain_is_equal`, and `PW_involves_nan`.

## Control Flow
Objects store a shared space plus an array of domain/base pieces. Most mutators copy-on-write, update the global space first or temporarily take it, then loop over pieces and restore updated domains/bases. Binary operations align parameters, split on shared domains, combine bases on overlaps, and retain non-overlapping pieces. Simplification paths exploit equalities, remove empty domains, sort/coalesce pieces, and normalize scale factors.

## Dependencies
Includes `isl/id.h`, `isl/aff.h`, sorting, value-private, `isl_pw_macro.h`, `opt_type.h`, and many generic templates for checking spaces, aligning parameters, dropping unused parameters, printing, and read support. Local file signals: 1887 lines; includes `isl/id.h`, `isl/aff.h`, `isl_sort.h`, `isl_val_private.h`, `isl_pw_macro.h`, `opt_type.h`, `isl_check_named_params_templ.c`, `isl_align_params_bin_templ.c`; defines `TYPE`, `SUFFIX`, `ARG1`, `ARG2`.

## Integration Points
This is the base implementation included by concrete piecewise types. The smaller files in this group extend the API surface by assuming the storage and helpers defined here.

## Risks
Reference-counting, copy-on-write boundaries, and partial-update failures are central risks. Semantic risks include noncanonical piece order, overlapping domains, parameter misalignment, and accidentally losing tuple/id metadata during space resets.

## Test and Build Signals
Compilation of each concrete instantiation is required. Strong runtime signals include piece insertion/removal, union/add on overlapping domains, gist/coalesce idempotence, equality of normalized objects, and leak checks on failure paths.
