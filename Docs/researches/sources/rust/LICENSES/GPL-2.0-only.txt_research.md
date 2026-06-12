# Research: sources/rust/LICENSES/GPL-2.0-only.txt

## Purpose

`GPL-2.0-only.txt` stores the GNU General Public License version 2 text for components licensed specifically under GPLv2 only. It provides strong copyleft terms for copying, modifying, and distributing covered programs and derivative works.

## Important APIs/Data Structures

The document defines `Program`, `work based on the Program`, licensee obligations, source code distribution requirements, object-code distribution alternatives, termination, downstream licensing, patent/conflicting-obligation handling, geographical restrictions, version handling, and warranty disclaimers. The `only` designation matters: it does not automatically allow later GPL versions.

## Control Flow

The license flow starts with scope: a covered program contains a GPLv2 notice. It then separates private use from copying, modification, source distribution, and object-code distribution. Distribution triggers requirements to preserve notices, provide license text, license derivative works under GPLv2, and provide corresponding source or a valid source offer where applicable.

## Dependencies

The file is standalone GPLv2 text, but compliance depends on identifying which project files or third-party packages are actually GPL-2.0-only. It may interact with exceptions, but no exception is embedded in this file.

## Integration Points

This text belongs in license bundles when dependencies or bundled artifacts declare GPL-2.0-only. License collection and copyright-generation tools need to preserve it and associate it with the correct component metadata.

## Risks

GPLv2-only is materially different from permissive licenses and from GPL-2.0-or-later. Combining covered code with other components can create redistribution obligations or incompatibilities. Incorrectly labeling a dependency as `only` versus `or-later`, or omitting source-offer obligations for binaries, is a significant compliance risk.

## Test/Build Signals

There is no Rust compile signal. Useful signals are license-expression audits, package notice generation, and review of binary/source distribution workflows to confirm that GPLv2-only components include the required source and license materials.
