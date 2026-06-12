# Research: sources/valgrind/auxprogs/ltp-apply-patches.sh

## Purpose
`ltp-apply-patches.sh` applies Valgrind-local patch files to an external Linux Test Project source tree before running LTP under Valgrind.

## Important APIs/Data Structures
- `$1` is interpreted as `LTP_SRC_DIR`.
- The script changes to its own directory with `dirname $(readlink -f $0)`.
- `compgen -G "ltp-patches/*.patch"` detects available patch files.
- `patch -d "$LTP_SRC_DIR" -p1` applies each patch.

## Control Flow
With `set -xe`, the script echoes commands and stops on failures. It moves to the auxprogs directory, announces patch application, applies every `ltp-patches/*.patch` in shell glob order if any exist, and otherwise reports that there is nothing to do.

## Dependencies
It depends on Bash, `readlink -f`, `dirname`, `compgen`, `patch`, and an external LTP source directory. It also depends on the local `ltp-patches` directory, which may be empty.

## Integration Points
This script is paired with `ltp-tester.sh`: it prepares the LTP checkout that the tester later runs. It is intentionally outside the normal Valgrind build and mutates only the supplied LTP tree.

## Risks
- There is no explicit validation that `$1` is set or is a valid LTP checkout before `patch` runs.
- Patches are applied in filesystem glob order, so patch dependencies must be named accordingly.
- Reapplying the same patches can fail or create already-applied prompts depending on patch content.

## Test/Build Signals
Strong signals are a zero exit code, logged `patch` success for every patch file, and an unchanged LTP tree when no patches exist. A practical dry run is to execute it against a disposable LTP checkout.
