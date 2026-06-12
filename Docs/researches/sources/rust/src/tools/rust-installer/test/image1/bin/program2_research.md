# Research: sources/rust/src/tools/rust-installer/test/image1/bin/program2

## Purpose

Second tiny executable fixture in `image1/bin`, used to ensure installer tests cover multiple binary files in one component.

## Important APIs and Data Structures

The file is a minimal shell-script fixture with no runtime logic beyond its shebang. Its meaningful attributes are name, location, and executable mode.

## Control Flow

It follows the same manifest and install path as other `bin/*` entries: copied into the generated component, listed as a file directive, installed into bindir, and removed through the component manifest.

## Dependencies

Depends on the generator, installer template, and test harness interpreting `bin/` paths correctly.

## Integration Points

Integrated with image1-based tests that check `$PREFIX_DIR/bin/program2`, including basic, combined, and multi-component install/uninstall flows.

## Risks

Risks are mostly fixture erosion: deleting it, changing its mode, or excluding it from manifests would reduce coverage for multiple installed binaries.

## Test and Build Signals

Signals are `test.sh` assertions for `program2` after install and after uninstall.
