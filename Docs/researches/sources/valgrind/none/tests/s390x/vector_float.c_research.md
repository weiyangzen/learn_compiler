# Research: sources/valgrind/none/tests/s390x/vector_float.c

## Purpose
Tests vector and scalar floating-point vector-facility instructions, including integer/float conversions, load lengthen, sign operations, arithmetic, square root, fused multiply-add/subtract, comparisons, and test-data-class variants.

## Important APIs/Data Structures
Macros `s390_generate_float_test()` and `s390_call_float_test()` expand each operation across rounding/control immediate variants and vector (`v`) versus scalar (`w`) forms. Individual `s390_test_generate()` calls cover comparison CC capture via `S390_TEST_PUT_CC_TO_RESULT`.

## Control Flow
`main()` calls generated tests with selective print masks appropriate to integer, float64, or float32 interpretation. Scalar `w` forms mark result output as zero-only because only element zero is architecturally relevant.

## Dependencies
Depends on `vector.h` for `V128`, generation, random operands, and formatting. Requires s390x vector floating-point mnemonics and compiler support for inline vector registers.

## Integration Points
Integrates with Valgrind's vector floating-point regression coverage and exercises both data results and condition-code results through the shared harness.

## Risks
Floating-point output uses `%a`, so expected output is precise but sensitive to NaN payload/sign and rounding-mode modeling. Reordering generated tests changes random operands. Some instruction variants are expanded by macro and can be hard to map from output back to source.

## Test/Build Signals
Passing output contains deterministic instruction blocks with selected integer/float fields. Failures indicate conversion, arithmetic, scalar-lane, rounding/control-immediate, or CC issues.
