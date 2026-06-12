# Research: sources/pkgconf/.github/FUNDING.yml

## Purpose
`FUNDING.yml` configures GitHub Sponsors/Funding metadata for the pkgconf repository.

## Important APIs/Data Structures
The file contains one key, `open_collective: pkgconf`, which tells GitHub to show the pkgconf Open Collective funding link.

## Control Flow
There is no executable control flow. GitHub reads this metadata when rendering repository funding UI.

## Dependencies
It depends only on GitHub’s `.github/FUNDING.yml` convention and a valid Open Collective slug.

## Integration Points
This integrates with GitHub repository UI and is unrelated to the pkgconf build/test runtime.

## Risks
If the Open Collective slug changes, GitHub will point users at the wrong funding target. Because the file has a single line, syntax errors are unlikely.

## Test/Build Signals
No local build or test signal applies. The observable signal is GitHub displaying the configured funding link.
