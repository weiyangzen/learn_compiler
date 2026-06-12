# Research: sources/llvm-project/polly/test/ScopInfo/same-base-address-scalar-and-array.ll

## Purpose

Checks that a value used both as a memory base and as an escaping scalar gets distinct virtual array modeling. The IR defines `ff_celp_lp_synthesis_filterf`.

## Important APIs/Data Structures

- Lit drives Polly with `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- The important Polly surfaces are ScopInfo printing, isl-style domains/schedules/access relations, and FileCheck prefixes `CHECK`, `CHECK-NEXT`, `RUN`.
- This scalar dependence test observes `Arrays`.
- The relevant IR data structures are `PHI nodes`, `pointer arithmetic through getelementptr`, `loads`.
- memory references include `MemRef_out`, `MemRef_out_addr_0_lcssa`.

## Control Flow

Scalar values flow through PHIs, branches, or virtual scalar memory, and the checks confirm how those values become scalar reads/writes or virtual arrays. The source comments describe the input shape as: Verify we introduce two ScopArrayInfo objects (or virtual arrays) for the %out variable as it is used as a memory base pointer (%0) but also as a scalar (%out.addr.0.lcssa). Function Attrs: nounwind ssp uwtable

## Dependencies

- LLVM `opt` with the new pass manager Polly plugin loaded via `%loadNPMPolly`.
- Polly ScopInfo, SCoP detection, ScalarEvolution, LoopInfo, and region analysis.
- FileCheck matching of the printed textual model.

## Integration Points

The file integrates with the Polly lit suite under `polly/test/ScopInfo` and protects the textual contract consumed by developers reviewing SCoP changes. It provides a regression fixture for ScopInfo's domain, context, and access-relation printers.

## Risks

- Small printer changes can break FileCheck even when semantics are unchanged.
- ScalarEvolution or LLVM IR canonicalization changes may alter names, domains, or access simplification.
- The test is sensitive to Polly's exact legality boundary for valid versus rejected SCoPs.

## Test/Build Signals

- Primary signal is the lit `RUN` line succeeding with FileCheck over `opt` output.
- The file has 29 lines and defines 1 function(s): `ff_celp_lp_synthesis_filterf`.
- Expected output mentions `Arrays`.
