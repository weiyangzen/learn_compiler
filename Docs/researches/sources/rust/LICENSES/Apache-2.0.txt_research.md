# Research: sources/rust/LICENSES/Apache-2.0.txt

## Purpose

`Apache-2.0.txt` stores the Apache License, Version 2.0 text for reuse by the Rust source tree's license metadata, notices, and distribution artifacts. It provides a permissive software license with explicit copyright and patent grants plus redistribution conditions.

## Important APIs/Data Structures

The important "data structures" are the legal sections. The license defines terms such as `License`, `Licensor`, `Legal Entity`, `You`, `Source`, `Object`, `Work`, `Derivative Works`, `Contribution`, and `Contributor`. Later sections define copyright grant, patent grant, redistribution obligations, contribution handling, trademark limits, warranty disclaimer, liability limit, and optional support/warranty assumptions.

## Control Flow

The document flows from definitions to grants, then to redistribution conditions and disclaimers. A consumer first identifies the licensed work and contributor relationship, then applies the copyright and patent grants, then checks redistribution obligations such as preserving license text, marking modified files, retaining notices, and including notice content when required.

## Dependencies

The file is standalone license text. Its practical use depends on source files, package metadata, or generated license manifests that reference Apache-2.0. It also pairs with `LLVM-exception.txt` when a component uses the common `Apache-2.0 WITH LLVM-exception` expression.

## Integration Points

This text is likely consumed by license collection and distribution tooling named in the workspace, including `collect-license-metadata` and `generate-copyright`. It is also relevant to crates and bundled third-party components whose metadata cites Apache-2.0.

## Risks

The text should not be edited casually because exact license text matters for compliance. Truncation, local wording changes, or mismatches against SPDX expectations could break automated recognition or create legal ambiguity. Apache-2.0 patent termination and NOTICE handling are especially important when redistributing modified binaries or source.

## Test/Build Signals

There is no compile-time signal from this text alone. Signals should come from license scanners, metadata collectors, packaging checks, and diffs that confirm the canonical text remains intact. Any change should be reviewed as a compliance change rather than a normal documentation edit.
