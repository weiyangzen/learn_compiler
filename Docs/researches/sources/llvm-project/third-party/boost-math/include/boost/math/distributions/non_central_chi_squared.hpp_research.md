# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/non_central_chi_squared.hpp

## Purpose

This header implements Boost.Math's non-central chi-squared distribution. It provides distribution storage, CDF/PDF algorithms, quantile inversion, moment functions, mode finding, and static solvers for degrees of freedom and non-centrality from probability constraints.

## Important APIs/Data Structures

- `boost::math::non_central_chi_squared_distribution<RealType, Policy>` stores degrees of freedom `df` and non-centrality `ncp`.
- `boost::math::non_central_chi_squared` aliases the double specialization.
- Static public solvers include `find_degrees_of_freedom` and `find_non_centrality`, with complemented overloads using `complemented3_type`.
- Detail algorithms include `non_central_chi_square_q`, `non_central_chi_square_p_ding`, `non_central_chi_square_p`, `non_central_chi_square_pdf`, `non_central_chi_squared_cdf`, `nccs_quantile`, `nccs_pdf`, `degrees_of_freedom_finder`, and `non_centrality_finder`.
- Free functions implement range/support, mean, mode, variance, skewness, kurtosis, PDF, CDF, complemented CDF, and both quantile forms.

## Control Flow

Construction validates positive degrees of freedom and non-negative non-centrality. Public `cdf` functions validate `x >= 0`, then delegate to `non_central_chi_squared_cdf`. That helper uses the central chi-squared distribution when non-centrality is zero, computes the complement directly when `x > k + lambda`, uses Ding's method for smaller non-centrality, and uses Krishnamoorthy-style summation for larger non-centrality. It flips signs and inversion state internally so the public result remains lower-tail or upper-tail as requested.

The PDF path uses the central chi-squared density when `lambda == 0`, returns zero at `x == 0`, and otherwise chooses between a Bessel-based formula for moderate cases and a series implementation for larger or numerically dangerous cases. Quantile uses Pearson's approximation to produce an initial guess, falls back to an asymptotic expansion when the guess is too small, and delegates final solving to `detail::generic_quantile`. The parameter-finding helpers build functors over CDF errors and solve with `tools::bracket_and_solve_root`.

## Dependencies

Dependencies include Boost.Math config, tuple and integer helpers, numeric limits, forward declarations, incomplete gamma functions, Bessel functions, rounding, complements, central `chi_squared_distribution`, common error handling, `fpclassify`, root tools, `generic_mode`, `generic_quantile`, and policies. The header finishes with `detail/derived_accessors.hpp`.

## Integration Points

The file is a standalone public distribution header and also participates in generic Boost.Math distribution APIs. It uses central chi-squared behavior for exact central fallback, policy-normalized evaluation types for internal precision, `complement` wrappers for upper-tail calculations, and generic quantile/mode tools shared by other distributions.

## Risks

The CDF has multiple algorithmic branches with different convergence characteristics; threshold edits around `x > k + lambda` and `lambda < 200` can affect accuracy and performance. The PDF's Bessel path can underflow or overflow, which is why it falls back to series in some regimes. Quantile initial approximations can be poor for small probabilities or unusual parameter combinations. The parameter-finding helpers have no answer when the target probability is exactly 0 or 1 and report evaluation errors.

## Test/Build Signals

Strong tests should cover central fallback, CDF and complement agreement, PDF near zero and in large non-centrality regimes, quantiles in both tails, moment formulas, mode search, and the public finders for degrees of freedom and non-centrality. Build coverage should include at least one non-default policy to exercise checked narrowing and iteration-limit behavior.
