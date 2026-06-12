# Research: sources/llvm-project/third-party/boost-math/include/boost/math/quadrature/detail/exp_sinh_detail.hpp

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_a75f898a90d3_0001: lines 1-473
- chunk_598255022678_0002: lines 474-515
- chunk_c94ce545409d_0003: lines 516-2002

## Synthesized Findings

### chunk_a75f898a90d3_0001 lines 1-473

# Chunk Research: chunk_a75f898a90d3_0001

Source path: `sources/llvm-project/third-party/boost-math/include/boost/math/quadrature/detail/exp_sinh_detail.hpp`  
Line range: 1-473

## Scope

This chunk is the opening host-side implementation of Boost.Math's exp-sinh quadrature detail class for integration over `(0, infinity)`. It covers the include guard, non-NVRTC host branch, standard/Boost dependencies, namespace opening, the `exp_sinh_detail<Real, Policy>` class declaration, lazy refinement-table generation, the constructor, the full `integrate` algorithm, generic coefficient generation for non-precomputed `Real` types, complete precomputed float and double initializers, and the beginning of the precomputed long-double initializer.

The range ends in the middle of `init(std::integral_constant<int, 3>)`, inside the long-double `m_weights` table. The rest of that initializer, optional `float128` initializer, namespace closure, and NVRTC/CUDA-specific implementation are outside this chunk.

## APIs And Entry Points

- `template<class Real, class Policy> class exp_sinh_detail`: private implementation class in `boost::math::quadrature::detail` for exp-sinh quadrature.
- `exp_sinh_detail(size_t max_refinements)`: allocates `m_abscissas` and `m_weights` vectors with the requested refinement capacity, stores `m_max_refinements`, then dispatches to the compile-time selected initializer.
- `template<class F> integrate(const F& f, Real* error, Real* L1, const char* function, Real tolerance, std::size_t* levels) const`: evaluates the quadrature for callable `f`. The return type `K` is deduced from `f(Real)`, allowing complex-valued integrands as long as `abs(K)` works.
- Private row accessors `get_abscissa_row(n)` and `get_weight_row(n)` lazily call `extend_refinements()` if row `n` is not yet committed, assert that the requested row is available, and return `m_abscissas[n]` or `m_weights[n]`.
- Private initializer overloads are declared for selector values `0`, `1`, `2`, `3`, and conditionally `4` under `BOOST_HAS_FLOAT128`.
- `extend_refinements() const` is the on-demand table builder for rows beyond the precomputed/generic committed rows.

## Initializer Selection

- `initializer_selector` chooses a coefficient source at compile time from `std::numeric_limits<Real>`.
- Selector `0` is used for non-specialized `numeric_limits`, non-binary radix types, or types outside the precomputed precision/exponent ranges; it computes rows at runtime.
- Selector `1` targets float-like binary types with fewer than 30 digits and max exponent at most 128.
- Selector `2` targets double-like types within `double` precision and exponent limits.
- Selector `3` targets long-double-like types within `long double` precision and exponent limit 16384.
- Selector `4` is declared only when `BOOST_HAS_FLOAT128` is enabled and targets 113-bit binary floating types with max exponent at most 16384.

## Control Flow

1. Lines 7-24 open the header guard and include the host implementation only when `BOOST_MATH_HAS_NVRTC` is not defined. Threaded builds include `<mutex>`.
2. Lines 30-142 declare `exp_sinh_detail`, including table state, refinement counters, the optional atomic/mutex synchronization path, and the helper APIs for row access and initialization.
3. Lines 54-78 implement row access. In threaded atomic builds the committed-refinement counter is loaded atomically; otherwise it is read directly. If the requested row is not available, `extend_refinements()` tries to append the next row.
4. Lines 88-129 implement `extend_refinements()`. It optionally locks `m_mutex`, exits if the maximum refinement count is already committed, increments `m_committed_refinements`, computes step size `h = 2^-row`, derives `t_max` from `m_t_min + m_abscissas[0].size() - 1`, then fills the new odd-index refinement nodes with `x = exp(pi/2 * sinh(t))` and weights `cosh(t) * pi/2 * x`.
5. Lines 144-150 construct the object and dispatch to the selected `init` overload.
6. Lines 153-292 implement integration. The algorithm builds two initial estimates from rows 0 and 1, tracks left/right abscissa cutoffs where additional terms no longer change the accumulated sum, halves the previous estimate at each refinement, adds the newly introduced row terms scaled by `h`, checks finite `L1`, and stops when `abs(I0 - I1) <= tolerance * L1_I1` or the table rows are exhausted.
7. Lines 295-371 implement selector `0`. It computes `m_t_min` from the logarithmic average of `min` and `epsilon`, computes `t_max` from `sqrt(max)`, generates rows 0 through 4 at runtime, and leaves commented debug-print code for regenerating coefficient tables.
8. Lines 373-411 implement selector `1` with precomputed `float` abscissa and weight tables, set `m_t_min = -4.18750000f`, update `m_committed_refinements`, and either resize vectors for additional lazy rows or clamp `m_max_refinements` to the table size.
9. Lines 413-451 implement selector `2` with precomputed `double` tables and the same post-initialization pattern, using `m_t_min = -6.164062500000000000`.
10. Lines 452-473 begin selector `3` under `#if LDBL_MAX_EXP == 16384`. This chunk includes the full long-double `m_abscissas` assignment and only the first seven rows of the long-double `m_weights` assignment.

## State And Data Flow

- `m_abscissas` and `m_weights` hold per-refinement vectors of transformed quadrature nodes and derivative weights. Rows 0 and 1 are required immediately by `integrate`; higher rows may be precomputed or lazily generated.
- `m_max_refinements` bounds table growth. Precomputed initializers resize the row vectors to `m_max_refinements + 1` when more rows are requested than bundled tables provide, otherwise they clamp `m_max_refinements` to the last bundled row.
- `m_committed_refinements` records the highest initialized row. It is atomic plus mutex-protected in threaded builds without `BOOST_MATH_NO_ATOMIC_INT`, and a mutable unsigned otherwise.
- `m_t_min` seeds both precomputed and lazy row generation. Runtime selector `0` derives it from floating-point limits; precomputed selector `1` and `2` assign fixed constants; selector `3` assigns it after this chunk.
- `integrate` accumulates `I0`, `I1`, `L1_I0`, `L1_I1`, `err`, `min_abscissa`, `max_abscissa`, and `first_j`. These values prune future rows and drive convergence/error reporting.
- Optional output pointers receive the final error estimate (`error`), L1 norm estimate (`L1`), and refinement level reached (`levels`) when non-null.

## Dependencies

- Standard library: `<cmath>`, `<vector>`, `<typeinfo>`, `std::numeric_limits`, `std::integral_constant`, `std::declval`, and optionally `std::mutex`/`std::lock_guard`.
- Boost.Math constants and tools: `boost::math::constants::{half, half_pi, two_div_pi}`, `boost::math::tools::{max_value, epsilon, log_min_value}`, `boost::math::lltrunc`, `boost::math::isfinite`, `BOOST_MATH_ASSERT`, and `boost::math::detail::atomic_unsigned_type`.
- Boost.Math policy error machinery is referenced through `policies::raise_evaluation_error`; a domain-error check for non-decaying integrands is present but commented out.
- Configuration macros control compilation and behavior: `BOOST_MATH_HAS_NVRTC`, `BOOST_MATH_HAS_THREADS`, `BOOST_MATH_NO_ATOMIC_INT`, `BOOST_HAS_FLOAT128`, and `LDBL_MAX_EXP`.
- The formulas depend on ADL-friendly overloads of `exp`, `log`, `sqrt`, `sinh`, `cosh`, `asinh`, `ceil`, `ldexp`, and `abs` for `Real`/`K`.

## Risks And Edge Cases

- The constructor initializes vectors with `max_refinements` rows, while generic `init(0)` writes rows `0..4` unconditionally. Correct callers must provide enough row capacity for the selected initializer, or construction can index past the vectors.
- `integrate` assumes rows 0 and 1 exist and that row vectors are non-empty. Very small refinement counts or failed initialization would make the first two estimates invalid.
- The loop `while (abscissas_row[j] < min_abscissa) ++j;` has no explicit `j < size` guard. It relies on sorted rows and a valid `min_abscissa` found from prior rows.
- The refinement step calculation `static_cast<Real>(1 << i)` uses an integer shift before conversion. Excessively high `i` can overflow or become undefined before reaching `Real`.
- `auto abscissas_row = get_abscissa_row(i)` and `auto weight_row = get_weight_row(i)` copy whole vectors rather than binding references. This avoids some concurrent mutation hazards after retrieval but can be costly for large generated rows.
- `extend_refinements()` computes only one additional row per call. The accessor asserts immediately after one extension, so access patterns must request rows sequentially or start from an already committed row near `n`.
- Non-atomic builds mutate `m_abscissas`, `m_weights`, and `m_committed_refinements` from `const` methods without synchronization. Concurrent integration on the same object is only guarded in the atomic/threaded configuration path.
- The convergence test uses `err <= tolerance * L1_I1`; if the integrand is exactly or numerically zero across sampled nodes, convergence can occur with low information after the extra zero-integral retry logic.
- `L1_I1` non-finiteness is checked only inside the refinement loop, not during the two initial row sweeps. Singular values encountered before level 2 can propagate differently.
- The long-double initializer is gated by `LDBL_MAX_EXP == 16384`; platforms with different long-double exponent ranges need the later fallback/preprocessor path outside this chunk.

## Unresolved Cross-Chunk References

- The `init(std::integral_constant<int, 3>)` body continues in the next chunk: the final long-double weight row, committed-refinement update, `m_t_min`, resize/clamp logic, and closing brace are not visible here.
- The optional `init(std::integral_constant<int, 4>)` for `BOOST_HAS_FLOAT128` is declared in this chunk but defined after this range.
- The namespace closure, outer `#else` for `BOOST_MATH_HAS_NVRTC`, CUDA/NVRTC coefficient arrays and device implementation, and final include-guard close are outside this chunk.
- Public wrappers that choose `max_refinements`, validate tolerances, or call `exp_sinh_detail::integrate` are not in this file slice, so caller-side invariants cannot be confirmed here.
- The commented domain-error check references behavior for non-decaying integrands but is disabled in this implementation; any active handling for that condition must come from callers or later code outside the chunk.


### chunk_598255022678_0002 lines 474-515

# Chunk Research: chunk_598255022678_0002

Source path: `sources/llvm-project/third-party/boost-math/include/boost/math/quadrature/detail/exp_sinh_detail.hpp`
Line range: 474-515

## Scope

This chunk covers a boundary in `boost::math::quadrature::detail::exp_sinh_detail<Real, Policy>` precomputed quadrature initialization data.

The first part finishes the `init(std::integral_constant<int, 3>)` specialization used for binary `Real` types no wider than the local `long double` category. Line 474 is the final precomputed `m_weights` row for that specialization, line 475 closes the weight table, and lines 476-491 commit the initialized table state.

The second part starts the optional `BOOST_HAS_FLOAT128` specialization, `init(std::integral_constant<int, 4>)`. Lines 497-506 fully initialize `m_abscissas` with eight rows of `Q`-suffixed quad-precision literals, and lines 507-515 begin the matching `m_weights` table through its eighth row. The chunk ends before the float128 specialization commits `m_committed_refinements`, `m_t_min`, or resize/clamp behavior.

## APIs And Data Defined

- Continues the private member function `exp_sinh_detail<Real, Policy>::init(const std::integral_constant<int, 3>&)` from earlier lines. This overload is selected by `initializer_selector` for suitable `long double`-range binary real types.
- Starts the private member function `exp_sinh_detail<Real, Policy>::init(const std::integral_constant<int, 4>&)` under `#ifdef BOOST_HAS_FLOAT128`. This overload is selected for suitable quad-precision binary real types when Boost detects float128 support.
- Writes precomputed coefficient tables into the mutable member vectors:
  - `m_abscissas`, a `std::vector<std::vector<Real>>` of positive transformed abscissas.
  - `m_weights`, a `std::vector<std::vector<Real>>` of corresponding exp-sinh quadrature weights.
- For the float128 abscissas visible in this chunk, the eight row sizes are 19, 19, 37, 72, 143, 286, 571, and 1140 literals. The float128 weights visible in this chunk follow the same row sizes through line 515, but the enclosing initializer is closed after this chunk.
- For the long-double specialization, line 474 is the final visible row of the `m_weights` initializer and contains 1139 `L`-suffixed literals.

## Control Flow

There are no loops or branches inside the literal table assignments themselves. The executable control flow visible in this chunk is:

1. The tail of `init(..., int 3)` assigns the last row of `m_weights`.
2. The code closes the table and sets `m_committed_refinements` to `m_weights.size() - 1`.
3. The assignment uses an atomic integer cast when both threading and atomic support are enabled; otherwise it assigns the non-atomic `unsigned` member directly.
4. The code sets `m_t_min` for the long-double table to `-8.8984375000000L`.
5. If the caller-requested `m_max_refinements` is at least the number of precomputed rows, `m_abscissas` and `m_weights` are resized to `m_max_refinements + 1` so later levels can be generated lazily by `extend_refinements()`.
6. Otherwise, `m_max_refinements` is clamped to the highest precomputed row index.
7. Under `BOOST_HAS_FLOAT128`, the code enters the float128 initializer and assigns the complete `m_abscissas` table plus the beginning of the `m_weights` table.

## State And Data Effects

- The long-double specialization leaves `m_abscissas` and `m_weights` populated with precomputed rows from preceding lines and line 474, then records all currently populated rows as committed.
- `m_committed_refinements` is the synchronization boundary used by `get_abscissa_row()` and `get_weight_row()` to decide whether `extend_refinements()` must generate more rows.
- `m_t_min` controls the lower transformed-domain endpoint used later by `extend_refinements()`. The long-double value set in this chunk is part of the invariant that generated rows align with the precomputed table.
- The resize path preserves precomputed rows and appends empty rows. Those empty rows are expected to be filled lazily on demand.
- The clamp path prevents consumers from requesting refinements beyond the precomputed capacity when the caller requested fewer rows than are already embedded.
- The float128 part only assigns member vector contents in this chunk. Its state is incomplete until following lines close the initializer, commit `m_committed_refinements`, set the float128 `m_t_min`, and perform the same resize/clamp logic.

## Dependencies

- Depends on `BOOST_MATH_NO_ATOMIC_INT`, `BOOST_MATH_HAS_THREADS`, and `boost::math::detail::atomic_unsigned_integer_type` for the committed-refinement assignment in threaded builds.
- Depends on `BOOST_HAS_FLOAT128` and compiler support for `Q`-suffixed floating literals for the float128 initializer.
- Depends on the class members declared earlier in this file: `m_abscissas`, `m_weights`, `m_max_refinements`, `m_committed_refinements`, and `m_t_min`.
- Depends on `initializer_selector` in the class definition to route `Real` types to `init(..., int 3)` or `init(..., int 4)`.
- Runtime consumers are `integrate()`, `get_abscissa_row()`, `get_weight_row()`, and `extend_refinements()`, all outside this line range. They assume row counts and abscissa/weight row pairing remain consistent.

## Risks And Invariants

- The coefficient arrays are numeric contracts for the quadrature rule. A single changed literal can alter integration accuracy without causing a compile-time error.
- Each abscissa row must have a matching weight row of the same length. The visible float128 rows preserve this pattern through line 515, but final validation requires the closure after this chunk.
- The long-double commit uses `m_weights.size() - 1`; if table construction above this chunk were changed asymmetrically, committed refinements could expose missing or mismatched abscissa rows.
- `m_t_min` must correspond to the embedded table. Changing it independently would make lazily generated refinement rows incompatible with precomputed rows.
- Threaded builds rely on the committed-refinement update matching the atomic member type. The chunk handles this with a preprocessor split, but surrounding code must preserve the same conditional member declaration.
- The float128 literals use the nonstandard-looking `Q` suffix intentionally. They must remain guarded by `BOOST_HAS_FLOAT128` for portability.
- Extremely long initializer lines make review and merge conflict resolution risky; line-oriented tools can truncate output or hide single-literal edits.

## Unresolved Cross-Chunk References

- The start of `init(..., int 3)`, including the long-double `m_abscissas` table and most of its `m_weights` table, is before line 474.
- The float128 `m_weights` initializer closes after line 515. The later commit of `m_committed_refinements`, float128 `m_t_min`, and resize/clamp logic are outside this chunk.
- The formulas that generated these tables are visible in the generic `init(..., int 0)` and `extend_refinements()` code outside this chunk, not in the literal table itself.
- The public behavior of these tables is only visible through `integrate()`, which is outside this range and determines how row truncation, convergence, errors, and level reporting use the initialized data.


### chunk_c94ce545409d_0003 lines 516-2002

# Chunk Research: chunk_c94ce545409d_0003

Source path: `sources/llvm-project/third-party/boost-math/include/boost/math/quadrature/detail/exp_sinh_detail.hpp`
Line range: 516-2002

## Scope

This chunk is the final segment of Boost.Math's `exp_sinh_detail.hpp`. It starts at the tail of the host-side `BOOST_HAS_FLOAT128` initializer, then closes the non-NVRTC host implementation block. The rest of the range is the CUDA-specific implementation enabled by `BOOST_MATH_ENABLE_CUDA`.

The CUDA portion contains no dynamically generated refinement tables. Instead, it defines fixed `__constant__` device-memory coefficient tables for exp-sinh quadrature in `float` and `double`, plus a device-only integration routine that uses those tables. The file ends in this chunk with the closing namespace braces and include-guard `#endif`.

## APIs And Data Defined

### Host float128 initializer tail

Lines 516-541 finish `exp_sinh_detail<Real, Policy>::init(const std::integral_constant<int, 4>&)`, guarded by `BOOST_HAS_FLOAT128` and by the enclosing non-NVRTC block. The visible portion:

- Sets `m_committed_refinements` to `m_weights.size() - 1`, using `boost::math::detail::atomic_unsigned_integer_type` when both atomics and Boost.Math thread support are available.
- Sets `m_t_min` to the float128 literal `-8.916559006047578828258918121202852111589Q`.
- Resizes `m_abscissas` and `m_weights` up to `m_max_refinements + 1` if the caller requested more rows than the precomputed float128 initializer supplied.
- Otherwise clamps `m_max_refinements` to `m_abscissas.size() - 1`.
- Leaves a commented-out diagnostic block for printing `m_t_min`, abscissas, and weights.

This is a continuation from earlier lines; the actual float128 `m_abscissas` and `m_weights` table literals begin before this chunk.

### CUDA coefficient tables

Lines 551-2000 are enabled only when `BOOST_MATH_ENABLE_CUDA` is defined. They include Boost.Math headers needed by the device implementation and reopen `boost::math::quadrature::detail`.

The CUDA data API is a set of device constant arrays:

- `m_abscissas_float_1` through `m_abscissas_float_8` store eight precomputed `float` abscissa rows. Their row sizes are 9, 8, 16, 33, 66, 132, 263, and 527.
- `m_weights_float_1` through `m_weights_float_8` store matching `float` weights.
- `m_abscissas_float[8]` and `m_weights_float[8]` are pointer tables that index the eight row arrays.
- `m_abscissas_double_1` through `m_abscissas_double_8` store eight precomputed `double` abscissa rows. Their row sizes are 13, 12, 25, 49, 98, 196, 393, and 786.
- `m_weights_double_1` through `m_weights_double_8` store matching `double` weights.
- `m_abscissas_double[8]` and `m_weights_double[8]` are pointer tables for the double rows.
- `float_coefficients_size[8]` and `double_coefficients_size[8]` record the row lengths and are used as bounds by the device integration loop.

The comment at lines 564-565 explains the storage shape: CUDA uses separate fixed-size arrays plus pointer tables because a dense two-dimensional array would waste too much memory.

### Type-to-coefficients selector

Lines 1829-1846 declare and specialize `coefficients_selector<T>` for the CUDA path:

- `coefficients_selector<float>` exposes `abscissas()`, `weights()`, and `size()` device functions returning the float pointer table, weight pointer table, and size table.
- `coefficients_selector<double>` does the same for double.

There is only a forward declaration for the primary template. No CUDA selector is provided here for `long double`, `__float128`, arbitrary precision types, or complex-valued real domains. The result type of the integrand may still be non-`Real`, but the quadrature abscissa type must be exactly `float` or `double` in this CUDA implementation.

### CUDA integration routine

Lines 1849-1993 define:

```cpp
template <typename F, typename Real, typename Policy = policies::policy<> >
__device__ auto exp_sinh_integrate_impl(
    const F& f,
    Real tolerance,
    Real* error,
    Real* L1,
    boost::math::size_t* levels)
```

The return type is deduced as `K = decltype(f(static_cast<Real>(0)))`, so the integrand can return a scalar or another type supporting the arithmetic used in the routine. The routine computes an exp-sinh quadrature estimate over `(0, infinity)` using the precomputed CUDA tables. It optionally writes the absolute error estimate, L1 norm estimate, and final refinement level through nullable output pointers.

The device implementation is structurally similar to the host `exp_sinh_detail<Real, Policy>::integrate` implementation earlier in the file, but it is table-limited to eight precomputed refinement levels and does not lazily extend refinements.

## Control Flow

The host-side visible control flow is only initializer finalization:

1. Store the committed refinement count according to the thread/atomic configuration.
2. Store the float128 `m_t_min`.
3. Either resize coefficient vectors to the requested max-refinement capacity or clamp `m_max_refinements` to the amount of precomputed data.
4. Close the non-NVRTC namespaces and guard.

The CUDA integration flow is more substantial:

1. Select the coefficient tables for `Real` through `coefficients_selector<Real>`.
2. Initialize the abscissa window as `[0, max_value<Real>]`, the first estimate `I0 = 0`, and the first L1 estimate `L1_I0 = 0`.
3. Iterate row 0. For each abscissa, evaluate `f(x)`, accumulate `I0 += y * weight`, and accumulate `L1_I0 += abs(y) * weight`. If adding a term no longer changes a nonzero sum, set `max_abscissa` to the current abscissa and stop scanning the row.
4. Initialize `I1` from `I0`, then scan row 1 up to `max_abscissa`. This builds a second estimate while also tracking the left-side cutoff:
   - If leading terms do not change the sum, update `min_abscissa` and `first_j`.
   - Once a term does change the sum, mark `have_first_j` so later skipped leading terms are not reconsidered.
5. If `I0` is still zero after row 0, reset the abscissa window to the full domain so the next level can determine whether the integral is truly zero or the sampled range simply missed the contribution.
6. Halve `I1` and `L1_I1`, then compute `err = abs(I0 - I1)`.
7. For refinement levels `i = 2` through `7`:
   - Promote the previous `I1` and `L1_I1` to `I0` and `L1_I0`.
   - Start the new estimate from half the previous estimate.
   - Compute `h = 1 / (1 << i)`.
   - Choose the current coefficient row and approximate the starting index from the previous `first_j` with `first_j == 0 ? 0 : 2 * first_j - 1`.
   - Advance `j` until the row reaches `min_abscissa`.
   - Accumulate new row samples while `j < m_size[i]` and `abscissas_row[j] < max_abscissa`.
   - Add the weighted row contribution scaled by `h`.
   - Update the L1 estimate and error estimate.
   - Raise an evaluation error if `L1_I1` is not finite.
   - Stop if `err <= tolerance * L1_I1`.
8. Store optional outputs and return `I1`.

The loop bound `i < 8U` is hard-coded and documented inline as the number of precomputed levels. Unlike the host path, there is no `m_max_refinements` setting and no call to `extend_refinements()`.

## State And Data Effects

The CUDA coefficient arrays are global device constant state. They are immutable from device code and shared by all callers compiled with this header. The pointer tables and size tables are also `__constant__`, so the routine only reads coefficient state.

`exp_sinh_integrate_impl` itself is stateless except for local accumulators and optional pointer outputs:

- `error`, when non-null, receives the last `abs(I0 - I1)` estimate.
- `L1`, when non-null, receives the accumulated L1 norm approximation `L1_I1`.
- `levels`, when non-null, receives the final level index `i`. If convergence occurs before exhausting the precomputed rows, this is the breaking level; otherwise it can be `8` after the `for` loop terminates naturally.

The function repeatedly invokes the supplied callable `f` with positive abscissas drawn from the exp-sinh transform. Any side effects, memory accesses, device restrictions, or exceptions/error behavior inside `f` are external to this chunk. The routine assumes `f` is callable from device code because `exp_sinh_integrate_impl` is marked `__device__`.

The host initializer tail mutates object members of `exp_sinh_detail<Real, Policy>`: `m_committed_refinements`, `m_t_min`, `m_abscissas`, `m_weights`, and possibly `m_max_refinements`.

## Dependencies

This chunk depends on earlier declarations and implementation details in the same header:

- The class template `exp_sinh_detail<Real, Policy>`, its member variables, and the overload declaration for `init(std::integral_constant<int, 4>)` are defined before this chunk.
- The host `integrate` routine earlier in the file provides the conceptual counterpart for the CUDA implementation, including the same adaptive estimate structure, `min_abscissa`/`max_abscissa` cutoffs, L1-based convergence test, and non-finite L1 error path.
- The beginning of the float128 initializer, including the `m_abscissas` and `m_weights` literals being finalized at line 516, is outside this chunk.

The visible CUDA portion directly depends on:

- CUDA language support for `__constant__` and `__device__`.
- `boost/math/tools/cstdint.hpp` and `boost/math/tools/precision.hpp` for Boost.Math integer/size and numeric helpers.
- `boost/math/constants/constants.hpp` for constants such as `half`; `half_pi` is imported in the device routine but is not used by the visible code after table precomputation.
- `boost/math/special_functions/fpclassify.hpp` for `boost::math::isfinite`.
- `boost/math/policies/error_handling.hpp` for `policies::policy<>` and `policies::raise_evaluation_error`.
- `boost::math::tools::max_value<Real>()` for initial abscissa upper bound.
- Unqualified `abs`, which must be available for the integrand result type `K` and for `Real`; CUDA overload resolution and any user-defined return type must support the expressions used here.

The CUDA path is excluded unless `BOOST_MATH_ENABLE_CUDA` is defined. The host path above it is excluded under `BOOST_MATH_HAS_NVRTC`, so this final chunk participates in several build-mode combinations.

## Risks And Invariants

- The coefficient tables are numeric contract data. Abscissas, weights, pointer-table order, and size-table entries must remain synchronized. A row-size mismatch would cause skipped samples or out-of-bounds device reads.
- The CUDA implementation supports only `float` and `double` `Real` types because only those `coefficients_selector` specializations are visible. Instantiating it for another real type will fail at compile time.
- The hard-coded eight-level refinement limit is an accuracy and convergence invariant. Difficult integrands that require more than the precomputed rows cannot be refined further on this path.
- The loop `while (abscissas_row[j] < min_abscissa)` does not check `j < m_size[i]` before indexing. The algorithm relies on `first_j`, `min_abscissa`, and the monotone abscissa rows being consistent enough that `j` remains valid.
- The convergence test uses `err <= tolerance * L1_I1`. A zero or very small L1 estimate can make convergence strict; a non-finite L1 triggers an evaluation error only inside refinement levels 2-7, not during the initial two table scans.
- `I0 == static_cast<Real>(0)` compares the potentially non-`Real` return type `K` against `Real`. This assumes `K` can be compared with `Real`; complex or custom return types must satisfy the operations used by this device routine.
- `abs(y) * weight` is stored into `Real` accumulators for L1 estimates. This assumes `abs(K)` is convertible to `Real`.
- The error path in CUDA uses the literal function name `"exp_sinh_integrate"` because the device function does not accept the host path's `const char* function` parameter.
- The host float128 tail uses `Q` literals and is guarded by `BOOST_HAS_FLOAT128`. Builds without float128 skip that initializer; builds with compilers lacking compatible suffix support rely on the guard being correct.
- Device constant memory footprint is large because both float and double tables are present in this header when CUDA is enabled. The file's split-array design avoids wasted 2D padding but still embeds all precomputed rows.

## Unresolved Cross-Chunk References

- The requested range begins after the float128 table literals have already started. The full contents of `m_abscissas` and `m_weights` for `std::integral_constant<int, 4>` must be read from the previous chunk.
- The declaration of `exp_sinh_detail`, the meaning of `initializer_selector`, the class members finalized at lines 517-530, and the non-CUDA lazy refinement mechanism are all before this chunk.
- The public host API that calls `exp_sinh_detail<Real, Policy>::integrate` is outside this file or earlier in the file; this chunk only shows the final host initializer tail and the CUDA helper.
- The caller of CUDA `exp_sinh_integrate_impl` is not visible in this chunk. The public CUDA-facing wrapper, if any, must determine `Real`, pass `tolerance`, and provide nullable output pointers.
- The source or generation procedure for the precomputed CUDA coefficient tables is not visible here. Earlier comments in the host initializer include diagnostic code for printing tables, but there is no table-generation script in this range.
- Behavior of `policies::raise_evaluation_error` in CUDA device code, including whether it is usable for all compilation modes, depends on Boost.Math policy/error-handling definitions outside this chunk.

