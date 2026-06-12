# Research: sources/llvm-project/third-party/unittest/googlemock/LICENSE.txt

## Purpose
This file records the license terms for the vendored GoogleMock code: a 3-clause BSD-style license from Google Inc.

## Important APIs/data structures
There are no code APIs or data structures. The operative license components are copyright notice retention, binary redistribution notice requirements, a no-endorsement clause, and warranty/liability disclaimers.

## Control flow
There is no runtime control flow. The file is legal metadata consumed by repository policy, package generation, audits, and downstream redistributors.

## Dependencies
The license text stands alone. It applies to the GoogleMock subtree and must be considered alongside LLVM's top-level licensing and any generated package metadata.

## Integration points
Build and distribution systems should preserve this file or its terms when packaging GoogleMock sources or binaries. Compliance tooling may scan it to identify the vendored dependency license.

## Risks
Removing, truncating, or failing to include the license in source or binary redistributions can create compliance issues. The no-endorsement clause also matters for downstream documentation and marketing.

## Test/build signals
There are no compiler or unit-test signals. Relevant signals are license-audit success, package manifests including the GoogleMock BSD terms, and source/binary distributions retaining the required notices.
