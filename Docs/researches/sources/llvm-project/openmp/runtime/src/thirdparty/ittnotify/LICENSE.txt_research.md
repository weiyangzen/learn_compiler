# Research: sources/llvm-project/openmp/runtime/src/thirdparty/ittnotify/LICENSE.txt

## Purpose
This file records the third-party license terms for the vendored Intel ITT Notify component. It documents redistribution, binary distribution, endorsement restrictions, and warranty/liability disclaimers for that subtree.

## Important APIs/data structures
There are no APIs or data structures. The important contents are the copyright statement, three redistribution conditions, and the disclaimer terms.

## Control flow
There is no executable control flow. The file is legal metadata consumed by repository policy, packaging, auditing, and compliance workflows.

## Dependencies
The license applies to the `thirdparty/ittnotify` material. It depends on packaging and source distribution processes preserving the license text when required by the stated conditions.

## Integration points
Build and release systems should include this license when distributing source or binaries containing ITT Notify code. Compliance scanners and NOTICE-generation workflows may use this file to classify third-party obligations.

## Risks
Removing or failing to distribute the license text can violate redistribution terms. The endorsement restriction means project or product materials should not imply Intel or contributor promotion without permission. The disclaimer should remain intact.

## Test/build signals
There are no compile-time signals. Compliance checks should verify the file is present in source distributions and that binary package documentation includes the required notice when ITT Notify code is included.
