# Research: sources/rust-clippy/util/versions.py

## Purpose
Generates an `index.html` listing available Clippy documentation versions from directories in an output folder.

## Important APIs/Data Structures
Uses `argparse`, `os.listdir`, `string.Template`, `sys.maxsize`, helper `key`, and writes an HTML file.

## Control Flow
`key` orders stable, beta, master, pre-1.29.0, and `rust-X.Y.Z` directories. `main` reads a template, lists version directories, sorts them descending, substitutes links, and writes `index.html`.

## Dependencies
Depends on directory naming conventions and a template containing `$list`.

## Integration Points
Part of gh-pages generation for versioned Clippy docs.

## Risks
Unexpected directory names are ignored; malformed `rust-` versions raise integer parsing errors; stable/beta/master ordering is encoded manually.

## Test/Build Signals
Running the script should print `wrote HTML to .../index.html` and produce a list of version links.
