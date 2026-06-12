# Research: sources/rust/LICENSES/GCC-exception-3.1.txt

## Purpose

`GCC-exception-3.1.txt` stores the GCC Runtime Library Exception version 3.1. It is an additional permission layered on GPLv3 for runtime library material, allowing target code produced through eligible compilation processes to be conveyed under terms chosen for the independent modules.

## Important APIs/Data Structures

The document defines legal terms that act like interface contracts: `Runtime Library`, `Independent Module`, `GCC`, `GPL-compatible Software`, `Target Code`, `Compilation Process`, and `Eligible Compilation Process`. It then grants an additional permission and clarifies that the exception does not weaken GCC copyleft generally.

## Control Flow

The compliance flow checks whether a file bears the GPLv3-plus-exception notice, whether the output is `Target Code`, whether the code was produced by an eligible compilation process, and whether the combined target code uses independent modules. If those predicates hold, the exception allows propagation under separate terms.

## Dependencies

This exception depends on GPLv3 and is not a standalone software license. It references the GNU Compiler Collection model, runtime libraries, and compilation output. In this license directory it is a reusable text for components that declare the corresponding SPDX expression.

## Integration Points

License metadata collection should pair this exception with the base GPLv3 license expression. It is relevant to runtime or toolchain components where generated/compiled output must not inherit full GPLv3 obligations merely because of linked runtime snippets.

## Risks

The main risk is applying the exception without the required base GPLv3 context or to material that does not bear the correct notice. Another risk is overreading it as a general GPL waiver; the file explicitly limits the additional permission to eligible target-code scenarios.

## Test/Build Signals

Builds do not execute this file. Relevant signals are SPDX/license-expression validation, generated license bundles that include both GPLv3 and the exception, and audits of components that rely on this exception for distribution.
