# Research: sources/rust/LICENSES/NCSA.txt

## Purpose

`NCSA.txt` stores the University of Illinois/NCSA Open Source License template. It provides permissive licensing with notice preservation and a non-endorsement clause.

## Important APIs/Data Structures

The text includes placeholders for copyright owner, development group, institution, and URL. Its conditions require preserving notices in source redistribution, reproducing notices in binary documentation/materials, and not using organization or contributor names for endorsement without written permission. It ends with warranty and liability disclaimers.

## Control Flow

The legal flow grants broad rights to deal in the software, then branches on source versus binary redistribution for notice obligations. A separate endorsement restriction applies to promotional use of names. The disclaimer allocates risk after the grant and conditions.

## Dependencies

The file is standalone boilerplate. Actual use depends on metadata tying a component to NCSA and on component-specific attribution replacing the placeholders in source headers or notices.

## Integration Points

License metadata collectors and distribution packaging tools should include this text when NCSA-licensed dependencies or bundled code are present. Its non-endorsement clause means generated notices may need to retain institution names accurately when known.

## Risks

The placeholders make it unsuitable as the only attribution record for a concrete component. There is also risk in using project or institution names in marketing language without permission. Editing the conditions can break scanner recognition or weaken required notices.

## Test/Build Signals

No build signal applies. Useful signals are license scanner recognition, generated notice completeness, and manual review that component-specific NCSA attribution exists outside this generic template.
