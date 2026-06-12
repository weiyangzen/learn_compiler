# Research: sources/rust/LICENSES/OFL-1.1.txt

## Purpose

`OFL-1.1.txt` stores the SIL Open Font License version 1.1. It is intended for font software rather than normal compiler code, allowing fonts to be used, bundled, embedded, modified, and redistributed under font-specific conditions.

## Important APIs/Data Structures

Key definitions include `Font Software`, `Reserved Font Name`, `Original Version`, `Modified Version`, and `Author`. Conditions address selling font software by itself, bundling with software, reserved font names, endorsement restrictions, keeping font software under OFL, termination, and warranty disclaimers.

## Control Flow

The compliance flow identifies whether an asset is font software, checks whether it is original or modified, preserves copyright/license metadata, avoids unauthorized reserved font names for modified versions, and ensures font software remains under OFL when redistributed. Documents created with the font are explicitly treated differently from the font software itself.

## Dependencies

The license is standalone but depends on font metadata and copyright statements to identify reserved font names and covered files. It should not be assumed to apply to non-font code unless component metadata says so.

## Integration Points

This text integrates with documentation, UI, or website asset packaging if fonts are bundled with the Rust distribution or documentation tooling. License collectors should include it when font assets declare OFL-1.1.

## Risks

Reserved font names are the main practical risk: modified fonts cannot use protected names without permission. Another risk is relicensing modified font software under a different license, which OFL does not allow. Treating generated documents as covered font software would also be an overbroad reading.

## Test/Build Signals

No Rust build signal applies. Useful checks are asset license scans, font metadata review, and generated distribution notices that preserve OFL text and reserved-name information.
