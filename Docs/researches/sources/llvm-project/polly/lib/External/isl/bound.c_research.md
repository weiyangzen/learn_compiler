# Research: sources/llvm-project/polly/lib/External/isl/bound.c

## Purpose
`bound.c` is a standalone isl command-line tool that computes bounds for piecewise quasi-polynomial folds and can verify the computed bounds by enumerating sampled parameter points.

## Important APIs/data structures
It defines `struct bound_options` with isl options plus `verify`, `print_all`, and `continue_on_error` flags. `struct verify_point_bound` tracks the original polynomial fold, computed bound, exactness, progress counters, and error state. Key functions are `set_bounds`, `verify_point`, `check_solution`, and `main`.

## Control flow
The tool reads an isl object from stdin, accepts either a `pw_qpolynomial` or `pw_qpolynomial_fold`, converts if needed, computes `isl_pw_qpolynomial_fold_bound`, coalesces it, and either prints it or verifies it. Verification derives a bounded parameter context around a sample point, counts up to 200 points, evaluates both original optimum and bound at each point, prints progress or diagnostics, and fails unless `--continue-on-error` is set.

## Dependencies
It depends on isl streams, private map representation, polynomial folds, scan/count APIs, values, printers, and generated command-line option infrastructure.

## Integration points
The script `bound_test.sh.in` exercises this tool against input fixtures. It is part of the embedded isl tooling shipped with Polly's external sources.

## Risks
Verification samples a bounded box around one sample point rather than proving correctness globally. Some code paths are upper-bound specific; lower-bound handling is disabled by constant branches. `std::stoi` is not involved here, but integer counts and exactness are still bounded by isl APIs.

## Test/build signals
The main test signal is running `isl_bound -T --bound=bernstein` and `--bound=range` on the listed `.pwqp` inputs. Build signals include availability of isl polynomial and scan support.
