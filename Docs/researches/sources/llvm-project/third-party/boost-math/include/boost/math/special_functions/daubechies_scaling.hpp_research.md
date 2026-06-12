# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/daubechies_scaling.hpp

## Purpose
This header computes and evaluates Daubechies scaling functions and derivatives. It builds refined dyadic grids from scaling filters, then wraps those grids in interpolation objects selected by the number of vanishing moments.

## Important APIs/Data Structures
- Public function: `daubechies_scaling_dyadic_grid<Real, p, order>(int64_t j_max)`.
- Public class template: `daubechies_scaling<Real, p>`.
- Detail interpolation holders include `matched_holder`, `matched_holder_aos`, `linear_interpolation`, `linear_interpolation_aos`, and higher-order Hermite interpolators from included interpolation detail headers.
- The class stores a `std::shared_ptr<interpolator_type>` selected from a tuple based on `p`.

## Control Flow
The dyadic grid function scales Daubechies filter coefficients by `sqrt(2) * 2^order`, seeds integer-grid values from `detail::daubechies_scaling_integer_grid`, and recursively fills finer dyadic positions. It rejects overly dense float grids. The class constructor chooses default refinement levels by `Real` and `p`, computes value and derivative grids asynchronously, computes higher derivatives for larger `p`, packs arrays-of-structures for Hermite interpolation when needed, and constructs the selected interpolator. Evaluation returns zero outside support and delegates inside support; derivative methods are enabled by `static_assert` constraints.

## Dependencies
Direct dependencies include standard integer/string/math/vector/array/thread/future/iostream/memory headers, `detail/daubechies_scaling_integer_grid.hpp`, `boost/math/filters/daubechies.hpp`, cubic/quintic/septic Hermite detail interpolators, and Boost config for C++17 feature gating.

## Integration Points
`daubechies_wavelet.hpp` depends on this header for scaling-grid computation and shared detail interpolation holders. The class is a public evaluation wrapper for users who need scaling functions, derivatives, support bounds, and memory estimates.

## Risks
This header requires C++17 `if constexpr` outside standalone configurations. Grid size uses shifts like `1 << j_max`, so excessive refinements can overflow or allocate large vectors. Asynchronous construction may expose platform thread/runtime issues. Interpolation choice changes continuity and derivative availability by `p`. Boundary evaluation relies on support checks before indexing.

## Test/Build Signals
Signals include C++17 compile checks, grid sizes and endpoint zeros for several `p`/`order`/`j_max`, float refinement rejection, evaluation inside and outside support, derivative availability static assertions, memory `bytes()` sanity checks, and consistency between grid values and interpolated knot values.
