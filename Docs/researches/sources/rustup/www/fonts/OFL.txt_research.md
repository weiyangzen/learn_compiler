# Research: sources/rustup/www/fonts/OFL.txt

## Purpose
This file records the SIL Open Font License 1.1 for bundled website font software, with copyright attribution to Raph Levien and Cyreal.

## Important APIs/data structures
The document is legal text rather than code. Its important structures are the copyright notice, license version, definitions, permission conditions, termination clause, and warranty disclaimer.

## Control flow
There is no executable control flow. Compliance flow is procedural: redistributed font files must retain the notice/license, modified versions must respect reserved names, and font software remains under the OFL.

## Dependencies
It depends on the bundled font assets this license accompanies and on downstream distribution processes preserving license text.

## Integration points
The file integrates with the website asset tree under `www/fonts` and supports legal compliance for serving or redistributing fonts with rustup.rs/rust-www assets.

## Risks
Removing or failing to ship this text can create license-compliance gaps. Modified fonts must not use reserved names without permission, and the font software cannot be relicensed.

## Test/build signals
There is no compile-time signal. The practical signal is packaging or website asset review confirming the license file remains alongside the font software.
