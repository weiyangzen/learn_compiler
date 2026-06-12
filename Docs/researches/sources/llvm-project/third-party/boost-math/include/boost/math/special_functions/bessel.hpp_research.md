# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/bessel.hpp

## Purpose
This header is the public dispatch layer for cylindrical and spherical Bessel functions and selected zero-finding APIs. Most numerical kernels live in detail headers; this file validates domains, chooses integer/non-integer implementations, handles special cases, and applies Boost.Math policy promotion.

## Important APIs/Data Structures
- Public APIs: `cyl_bessel_j`, `sph_bessel`, `cyl_bessel_i`, `cyl_bessel_k`, `cyl_neumann`, `sph_neumann`, `cyl_bessel_j_zero`, and `cyl_neumann_zero`.
- Iterator overloads emit sequences of zeros.
- Detail dispatch uses `bessel_traits`, `bessel_int_tag`, `bessel_maybe_int_tag`, `bessel_no_int_tag`, and `optimisation_tag`/`optimisation_tag128`.
- Small spherical-J support uses `sph_bessel_j_small_z_series_term` with `tools::sum_series`.

## Control Flow
Cylindrical J dispatches negative `x` only for integer order, otherwise raises a domain error. Integer-like order uses `bessel_jn`; non-integer order calls `bessel_jy`. Spherical J handles `n == 0` through `sinc_pi`, `x == 0`, small `x` through a series, and otherwise maps to cylindrical J of half-integer order.

Cylindrical I handles negative `x` for integer order by parity, special-cases zero and half-order, uses `bessel_i0`/`bessel_i1` for supported binary precisions, and otherwise calls small-`z` series or `bessel_ik`. K and Neumann validate positive domains, choose integer kernels where possible, and call the I/K or J/Y detail routines. Zero APIs validate rank/order, compute initial guesses from Bessel zero detail helpers, and refine with Newton-Raphson.

## Dependencies
Direct dependencies include Boost.Math tools, Bessel detail kernels (`bessel_jy`, `bessel_jn`, `bessel_yn`, `bessel_jy_zero`, `bessel_ik`, `bessel_i0`, `bessel_i1`, `bessel_kn`, `iconv`), trigonometric helpers, rounding/truncation, policy error handling, and `math_fwd.hpp`.

## Integration Points
This header is central to other listed files: `airy.hpp` uses Bessel functions for Airy identities, `bessel_iterators.hpp` iterates Bessel recurrences over these APIs, and `bessel_prime.hpp` depends on the same dispatch tags and implementation functions. It also exposes policy-compatible public APIs to downstream Boost.Math users.

## Risks
Domain behavior differs by order integrality, so approximate integer detection is sensitive. Zero handling has multiple exceptional cases for rank zero, negative order, and half-integer order. Large/small argument branch choices can affect overflow and precision. Because most kernels are in detail headers, integration risk is largely in dispatch tags, promotion, and checked narrowing.

## Test/Build Signals
Tests should cover integer and non-integer orders, negative `x`, zero and small arguments, known `J`, `Y`, `I`, and `K` values, spherical wrappers, zero-finding ranks including invalid zero ranks, multiprecision-like nonstandard numeric types, and GPU-annotated builds.
