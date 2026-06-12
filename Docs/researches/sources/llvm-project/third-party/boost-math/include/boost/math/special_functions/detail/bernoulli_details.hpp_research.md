# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/bernoulli_details.hpp

## Purpose
This detail header implements Bernoulli and tangent number generation beyond unchecked static tables. It provides asymptotic formulas, overflow-limit discovery, a fixed-capacity vector, and a cache with optional thread-safe growth.

## Important APIs/Data Structures
- Numeric helpers: `b2n_asymptotic`, `t2n_asymptotic`, `max_bernoulli_root_functor`, `find_bernoulli_overflow_limit`, `b2n_overflow_limit`, and `tangent_scale_factor`.
- Container: `fixed_vector<T>` allocates once and tracks used size.
- Cache class: `bernoulli_numbers_cache<T, Policy>` with `copy_bernoulli_numbers` and `copy_tangent_numbers`.
- Factory: `get_bernoulli_numbers_cache<T, Policy>()` returns thread-local or static cache storage depending on configuration.

## Control Flow
Overflow-limit discovery solves for the largest index whose Bernoulli number fits the target type, unless table variants already define a range. The cache grows tangent numbers and Bernoulli numbers on demand, using asymptotic formulas or series recurrences as appropriate. Copy operations first satisfy requests from available cached/table values, then grow the cache if needed, with branches for no-thread, atomic, and mutex-protected configurations. Tangent generation uses scaling to avoid underflow/overflow during recurrence.

## Dependencies
Direct dependencies include atomic tools, TOMS748 root solving, C++03 warnings, throw exception, config, floating-point classification, `<vector>`, `<type_traits>`, and conditionally `<mutex>`.

## Integration Points
`bernoulli.hpp` calls this cache for public `bernoulli_b2n` and `tangent_t2n` APIs. The implementation depends on metadata from `unchecked_bernoulli.hpp` that is included before this header by the public facade.

## Risks
Thread-safety paths are complex and macro-dependent; unsupported configurations intentionally trigger static assertions unless unthreaded behavior is opted in. Cache capacity exhaustion throws or returns false depending on exception support. Overflow-limit estimation uses floating approximations and root solving, so off-by-one errors would affect boundary behavior. Static or thread-local storage can have lifecycle and memory implications.

## Test/Build Signals
Signals include first known Bernoulli/tangent values, cache growth across repeated calls, requests crossing table/cache/overflow boundaries, threaded concurrent calls, builds with and without mutex/atomic/thread-local support, no-exception behavior, and overflow-limit boundary checks.
