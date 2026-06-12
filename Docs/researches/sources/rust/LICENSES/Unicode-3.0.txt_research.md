# Research: sources/rust/LICENSES/Unicode-3.0.txt

## Purpose

`Unicode-3.0.txt` stores the Unicode License version 3 text. It covers Unicode data files and software, which are highly relevant to compiler, standard library, parser, documentation, and tooling behavior involving character properties and text processing.

## Important APIs/Data Structures

The document defines covered `Data Files` and `Software`, grants permission to use, copy, modify, merge, publish, distribute, and sell copies, and requires the copyright/permission notice to appear with copies or associated documentation. It also contains warranty/liability disclaimers and a restriction on using copyright-holder names for promotion without authorization.

## Control Flow

The legal flow starts when a user downloads, installs, copies, or otherwise uses covered data files or software. Redistribution must carry the copyright and permission notice either with copies or associated documentation. Promotional use of names remains restricted.

## Dependencies

The file is standalone license text but depends on metadata identifying which Unicode data or software files are covered. In the Rust workspace, Unicode-related tooling and generated tables may rely on Unicode data, so correct attribution matters even when the data is transformed into generated Rust artifacts.

## Integration Points

This license integrates with Unicode table generation, parser/text tooling, documentation generation, and license bundle creation. The workspace member `src/tools/unicode-table-generator` listed in `Cargo.toml` is a direct signal that Unicode data handling is part of the build ecosystem.

## Risks

Generated artifacts can obscure their data origin, so notice preservation is the key risk. Another risk is using Unicode's name in advertising or promotion beyond what the license allows. Because this is Unicode License v3, scanners and metadata should not collapse it into older Unicode license identifiers without review.

## Test/Build Signals

No compiler test directly validates this license text. Signals should come from license metadata checks, generated notice files, and audits of Unicode-derived generated tables or data bundles to confirm the notice remains present in source or documentation distributions.
