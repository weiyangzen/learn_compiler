# Research: sources/pkgconf/.github/workflows/release-tarballs.yml

## Purpose
`release-tarballs.yml` is a GitHub Actions workflow that builds pkgconf release artifacts when tags matching `pkgconf-*` are pushed. It produces source tarballs, a Windows MSI, publishes a GitHub release, and uploads artifacts to an external distfiles host.

## Important APIs/Data Structures
The workflow defines jobs `tarball`, `msi`, `release`, and `publish`. Artifacts are named `tarball` and `msi`. Secrets `DISTFILES_PRIVATE_KEY` and `DISTFILES_HOST_KEYS` are used for external upload. The MSI matrix currently contains one MSYS2 target, `MINGW64`/`x86_64`.

## Control Flow
On matching tag push, the Alpine `tarball` job checks out `pkgconf/pkgconf`, installs autotools/test dependencies, runs `sh autogen.sh`, `./configure`, and `make distcheck`. The Windows `msi` job builds an MSI using Meson/Ninja under MSYS2. The `release` job downloads both artifacts and attaches them to a GitHub release. The `publish` job downloads artifacts, reconstructs SSH key material from secrets, scp uploads `dist/*`, and deletes `$HOME/.ssh`.

## Dependencies
It depends on GitHub Actions, Alpine packages, MSYS2 packages, Meson/Ninja/GCC/msitools, autotools, `softprops/action-gh-release`, artifact upload/download actions, SSH, and configured repository secrets.

## Integration Points
The workflow exercises `autogen.sh`, autotools distribution rules from `Makefile.am`, Meson MSI packaging, and release artifact naming. It is the release counterpart to the broader test workflow in this work item.

## Risks
The tarball job checks out `pkgconf/pkgconf` explicitly, which is correct upstream but can surprise forks. External publishing depends on long-lived SSH secrets and host-key correctness. The `publish` job requests `contents: write` even though its main effect is scp upload.

## Test/Build Signals
Success produces `pkgconf-*.tar.*` and `_build/pkgconf-*.msi`, creates a GitHub release for tag refs, and uploads the same artifacts to `distfiles.ariadne.space`.
