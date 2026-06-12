# Research: sources/rust/LICENSES/LLVM-exception.txt

## Purpose

`LLVM-exception.txt` stores the LLVM exceptions to the Apache 2.0 License. It is commonly paired with Apache-2.0 to support compiler infrastructure distribution patterns, especially embedded portions in object output and compatibility handling for GPLv2 combined software.

## Important APIs/Data Structures

The exception has two main clauses. The first waives selected Apache-2.0 redistribution conditions for portions embedded into object form as a result of compilation. The second allows certain Apache-2.0 provisions to be deemed waived or excluded for GPLv2 combined software if a competent court determines a conflict.

## Control Flow

A compliance flow first checks that the base license is Apache-2.0 with the LLVM exception. It then determines whether compiled object output embeds portions of the software or whether compiled forms are combined or linked with GPLv2 software. Only those stated scenarios trigger the exception behavior.

## Dependencies

This is not a standalone license. It depends on `Apache-2.0.txt` as the base license and should be represented as an exception in license expressions, typically `Apache-2.0 WITH LLVM-exception`.

## Integration Points

The file integrates with license metadata collection, compiler runtime distribution, and any build artifact that contains LLVM-exception-covered portions. It is particularly relevant in a Rust compiler tree because LLVM-style licensing is common in compiler infrastructure.

## Risks

The risk is treating the exception as a replacement for Apache-2.0 or applying it to code that does not carry the exception notice. Another risk is failing to include the exception text in distributed license bundles, causing an apparent mismatch between SPDX metadata and shipped notices.

## Test/Build Signals

There is no runtime build signal. Useful checks are SPDX expression validation, license bundle generation, and review that Apache-2.0 and LLVM-exception texts are both shipped for components using that combined expression.
