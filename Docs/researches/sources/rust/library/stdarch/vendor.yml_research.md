# Research: sources/rust/library/stdarch/vendor.yml

## Purpose
Lists vendored verification data used by stdarch: an x86 Intel XML file, a MIPS MSA header, and ARM intrinsic metadata.

## Important APIs/data structures
The YAML document is a simple sequence of relative file paths. There are no runtime APIs.

## Control flow
Vendor or audit tooling consumes the list to identify files whose content is imported rather than authored directly in-tree.

## Dependencies
Depends on the listed paths staying valid inside `library/stdarch` and on downstream vendor tooling understanding this list form.

## Integration points
Connects architecture intrinsic verification data to source provenance workflows.

## Risks
Missing entries can hide externally sourced data from audits. Stale entries can break vendor checks or make updates look inconsistent.

## Test/build signals
No direct build signal. Validation is via vendor/provenance checks and existence of the referenced files.
