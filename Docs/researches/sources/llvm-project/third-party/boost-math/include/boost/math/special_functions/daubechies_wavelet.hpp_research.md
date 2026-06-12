# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/daubechies_wavelet.hpp

## Purpose
This header computes and evaluates Daubechies wavelets and derivatives. It derives wavelet dyadic grids from scaling grids and wraps them in interpolation objects based on the number of vanishing moments.

## Important APIs/Data Structures
- Public function: `daubechies_wavelet_dyadic_grid<Real, p, order>(int64_t j_max)`.
- Public class template: `daubechies_wavelet<Real, p>`.
- The class uses a `vector_type` of `std::array<Real, 2/3/4>` depending on derivative requirements.
- Interpolator selection reuses `detail::null_interpolator`, `matched_holder_aos`, `linear_interpolation_aos`, and cubic/quintic/septic Hermite detail interpolators.

## Control Flow
The dyadic-grid function rejects `j_max == 0`, computes a scaling dyadic grid at one lower refinement, builds alternating signed wavelet filter coefficients, and sums supported scaling-grid contributions for each wavelet grid point. The class constructor validates `p`, chooses default grid refinements by type and `p`, asynchronously computes value and derivative grids, computes higher derivative grids for `p >= 6` and `p >= 10`, packs derivative arrays, and constructs the chosen interpolator. Evaluation handles Haar (`p == 1`) explicitly and otherwise delegates to interpolation inside support.

## Dependencies
Direct dependencies include standard vector/array/math/thread/future/iostream headers, constants, Daubechies scaling integer-grid and scaling function headers, Daubechies filters, Hermite interpolation details, and Boost config/C++17 gating.

## Integration Points
This header layers on `daubechies_scaling.hpp` and shares its interpolation helpers. It provides public support, `bytes()`, value, first derivative, and second derivative APIs for wavelet users.

## Risks
The implementation is C++17-dependent and can allocate large vectors for high refinements. The wavelet grid depends on scaling-grid correctness and filter sign conventions. Haar behavior is piecewise and discontinuous, while derivative methods are statically restricted to smoother wavelets. Asynchronous work captures `grid_refinements` by reference but joins before constructor exit; changes to that lifetime pattern would be risky.

## Test/Build Signals
Tests should cover invalid `j_max`, invalid `p`, Haar piecewise values, support endpoints, knot values against dyadic grids, derivative availability for `p > 2`, second derivative for `p >= 6`, default refinement choices for float/double, and C++17 build enforcement.
