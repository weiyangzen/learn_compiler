# Research: sources/nasm/travis/t.json

## Purpose
Template JSON descriptor showing the supported shape for Travis-style NASM test entries and ref-based variants.

## Important APIs/Data Structures
Fields shown are description, id, format, source, option, target/output, ref, and option override.

## Control Flow
The harness can read arrays of descriptors; a first descriptor defines a base case and a later descriptor can inherit through ref.

## Dependencies
Depends on nasm-t.py descriptor parsing, especially expand_templates and prepare_desc.

## Integration Points
Serves as a human template for adding files under sources/nasm/travis/test.

## Risks
It has empty description/id fields, so it is a template rather than a valid runnable descriptor.

## Test/Build Signals
No direct test signal; usefulness is confirmed when copied and filled descriptors are accepted by nasm-t.py.
