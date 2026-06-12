# Research: sources/rust/src/tools/rust-installer/test/image3/bin/cargo

## Purpose

Executable fixture used as the cargo component payload in multi-component and combined-installer tests.

## Important APIs and Data Structures

The file is a minimal shebang script. Its key data is the path `image3/bin/cargo`, which becomes the installed `$PREFIX_DIR/bin/cargo` marker.

## Control Flow

Generator manifests it as a binary file; combiner copies the cargo component into combined packages; the install script copies it to bindir and uninstalls it through the cargo component manifest.

## Dependencies

Depends on the fixture directory layout, generator manifesting, combiner component copying, and installer template bindir mapping.

## Integration Points

Integrated heavily with `multiple_components`, combined installer tests, component selection, `--without`, and list-components scenarios in `test.sh`.

## Risks

Risks include accidentally making cargo overlap with other component files or changing its path, which would break component isolation assertions.

## Test and Build Signals

Signals are tests that assert `$PREFIX_DIR/bin/cargo` appears only when the cargo component is installed and disappears when that component is uninstalled.
