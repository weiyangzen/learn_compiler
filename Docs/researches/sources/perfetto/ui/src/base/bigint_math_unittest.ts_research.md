# Research: sources/perfetto/ui/src/base/bigint_math_unittest.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/bigint_math_unittest.ts`
- Purpose: behavioral contract for `BigintMath` utilities from `./bigint_math`; this file is the only visible specification for that module here.
- Important coverage: power-of-two helpers (`bitCeil`, `bitFloor`, `log2`), quantization (`quant`, `quantFloor`, `quantCeil`), scalar helpers (`max`, `min`, `abs`, `clamp`), bit counting (`popcount`), and `ratio`.
- Dependencies: Vitest/Jest-style `describe`/`it`/`expect`; imports `BigintMath as BIM`.
- Integration role: defines edge-case expectations for BigInt-heavy UI math, especially around time/size scaling and bucket rounding.
- Risks: `quantRound` suite actually re-tests `BIM.quant`, so a distinct `quantRound` implementation could regress without detection; `ratio` only tests normal divisors, not divide-by-zero.
- Study notes: negative handling is explicit for many APIs; `popcount` must throw on negative values with a specific message.
