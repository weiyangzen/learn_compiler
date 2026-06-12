# Research: sources/newlib-cygwin/newlib/libm/test/math2.c

## Purpose

`math2.c` supplements the fixed vector tests with randomized and identity-based checks for selected libm functions. It tests `frexp`/`ldexp`, `frexpf`/`ldexpf`, `modf`, `modff`, `pow`, and `powf` by verifying mathematical relationships rather than comparing against static vector tables.

The file is a test harness component, not a libm implementation. Its tests are deterministic because the local pseudo-random generator has static state initialized by default C zero-initialization.

## Important APIs/Data Structures

- `randi(void)` is a simple linear congruential generator returning 16-bit chunks.
- `randx(void)` fills a union of four `short` parts and a `double` until it obtains a finite double.
- `randy(void)` biases random finite values toward magnitudes near zero by applying `frexp` and `ldexp` with a small random exponent.
- `test_frexp(void)` checks that `frexp` plus `ldexp` reconstructs the input and verifies manual cases for `64.0` and `96.0`.
- `test_mod(void)` checks that the integer and fractional parts recombine to the original input for `modf` and `modff`.
- `test_pow(void)` compares `pow(n1, n2)` with `exp(log(n1) * n2)` and similarly compares `powf` with `expf(logf(n1) * n2)`.
- `test_math2(void)` runs the three test groups.

## Control Flow

`test_math2()` calls `test_mod`, `test_frexp`, and `test_pow` in sequence. Each test group announces the function under test through `newfunc`, iterates 1000 generated inputs per relevant precision path, records the iteration with `line(i)`, filters out inputs that are not representable or not meaningful for the identity, and checks the result with `test_mok` or `test_iok`.

`test_frexp` has two paths selected by a `t` loop: double precision and float precision. `test_mod` runs separate double and float loops. `test_pow` runs separate double and float loops, resetting `errno` before each float case and skipping the comparison when `powf` or its component calls set `errno`.

## Dependencies

- Local dependency: `test.h`, including declarations for math functions, `FLT_MIN`, `FLT_MAX`, `finite`, `finitef`, `newfunc`, `line`, `test_mok`, and `test_iok`.
- Header dependency: `<errno.h>`.
- Math dependencies: `frexp`, `ldexp`, `frexpf`, `ldexpf`, `modf`, `modff`, `pow`, `powf`, `exp`, `log`, `expf`, `logf`, `fabs`, and finite checks.
- Representation dependency: `randx` uses a union of `short[4]` and `double`, so generated values depend on platform layout and strict-aliasing tolerance.

## Integration Points

- `test_math2(void)` is the public aggregate entry point for this file.
- The shared reporting helpers `newfunc` and `line` integrate randomized failures with the same test framework used by vector tests.
- `test_mok` provides approximate floating-point comparison with requested bit thresholds: 63/62 for double identities, 32 for float reconstruction/modf checks, and 28 for `powf`.
- `errno` gates the float `powf` comparison, avoiding known domain/range cases from being treated as ordinary accuracy failures.

## Risks

- `randx` constructs doubles through raw `short` storage, which is highly platform-dependent and can behave differently across endianness, `short` width, or compiler aliasing assumptions.
- `test_pow` uses one libm identity to test another; correlated defects in `pow`, `exp`, or `log` can mask each other.
- The `powf` path passes double-generated `n1` and `n2` to `powf`; implicit conversion is part of the test but may make failures harder to attribute.
- Randomized coverage is deterministic but not documented by seed constants beyond the LCG expression.
- Filters such as `nd < FLT_MAX` do not explicitly check lower negative float overflow in the same form, relying on other predicates and casts.

## Test/Build Signals

- The file has 232 lines and defines `test_math2()` at the end.
- Runtime signals come from `test_mok` and `test_iok` failures under labels `modf`, `modff`, `frexp/ldexp`, `frexpf/ldexpf`, `pow`, and `powf`.
- A build must provide the float libm entry points and finite predicates used here through the included test environment.
