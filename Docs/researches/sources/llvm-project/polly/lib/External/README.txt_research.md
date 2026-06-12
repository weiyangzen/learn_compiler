# Research: sources/llvm-project/polly/lib/External/README.txt

## Purpose
This README documents that `lib/External` contains mirrored upstream libraries and sets contribution/update expectations for those copies.

## Important APIs/data structures
The file names the embedded libraries `isl` and `imath`, both with MIT-style licenses, and points to `isl/LICENSE` and `isl/imath/LICENSE` for details. It also references the `update-isl.sh` workflow.

## Control flow
There is no executable control flow. The text describes the maintenance flow: contribute patches upstream first, then reimport updated external library sources into Polly, either from an isl distribution archive or through the update script.

## Dependencies
The README depends on the directory structure of the external library mirror and on upstream isl's build/distribution process (`autoreconf`, `configure`, `make dist`).

## Integration points
It informs developers working on bundled isl/imath files that local patches should not be treated like ordinary Polly code changes unless they are synchronized with upstream.

## Risks
Ignoring this guidance risks carrying unreviewed downstream patches that are overwritten by the next import. The README can become stale if update scripts or upstream distribution mechanics change.

## Test/build signals
No direct tests apply. Build signal is indirect: after following the update process, Polly's bundled isl build and `polly-isl-test` should still pass.
