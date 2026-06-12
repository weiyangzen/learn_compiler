# Research: sources/nasm/tools/release

## Purpose
Bash release automation that updates version metadata, tags the repository, builds generated files, and creates source and documentation archives in tar and zip formats.

## Important APIs/Data Structures
CLI is release version [destination]. Important variables are version, WHERE, HERE, makej, xbin, ibin, and work.

## Control Flow
Validates version, commits version if needed, tags nasm-version, clones a local copy, runs autogen/configure/make dist, builds compressed source archives, builds docs, strips non-doc files, packages doc archives, and removes the temporary workdir.

## Dependencies
Depends on bash, git, autogen.sh, configure, make, tar, xz, bzip2, gzip, zip, find, xargs, and a clean enough repository for release commits/tags.

## Integration Points
Used by maintainers to produce official NASM release artifacts and documentation bundles.

## Risks
Runs with -x -e and contains destructive rm -rf/rm -f operations under the destination. It creates commits/tags and assumes version file semantics.

## Test/Build Signals
Release success is the presence of nasm-version source and xdoc archives in the destination plus successful git tag creation.
