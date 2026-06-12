# Research: sources/newlib-cygwin/.github/workflows/cygwin.yml

## Purpose

This GitHub Actions workflow builds and tests Cygwin from the newlib-cygwin source tree on both Fedora-based cross-build infrastructure and native Windows runners. It runs on pushes except the `master` branch, and on all tags. The workflow provides three major verification surfaces: a Fedora cross build with documentation generation and optional documentation deployment, a Windows native build plus testsuite run, and two downstream Windows validation jobs that reuse the produced Cygwin installation artifact for stress and STC regression tests.

## Important APIs and Data Structures

- `on.push.branches-ignore` excludes `master`, with an inline note that `master` is a symbolic reference to `main`; `on.push.tags` includes all tags.
- The `fedora-build` job uses `ubuntu-latest` as the runner but executes in a `fedora:latest` container. Its matrix currently contains one target tuple, `x86_64-pc-cygwin`, with package architecture `64`.
- The `windows-build` job uses `windows-2022`, also with a single matrix entry for target `x86_64-pc-cygwin` and package architecture `x86_64`.
- The `windows-stress-test` and `windows-stc-regression-test` jobs depend on `windows-build` and run a two-entry matrix: x86_64 Cygwin on x86_64 Windows and x86_64 Cygwin on Windows ARM64.
- The workflow depends on reusable GitHub Actions APIs: `actions/checkout`, `cygwin/cygwin-install-action`, `actions/upload-artifact`, and `actions/download-artifact`.
- The artifact contract is `cygwin-install-${{ matrix.pkgarch }}`. The Windows build job uploads the `install` tree, and downstream jobs download it over a newly installed Cygwin root.
- The Fedora documentation deployment uses `secrets.SSH_KEY`, `env.HAS_SSH_KEY`, `SSH_AUTH_SOCK`, `ssh-agent`, and `scp`; deployment destinations are selected from `github.ref`.

## Control Flow

The Fedora job first checks out the repository in a Fedora container, installs native build tools, enables COPR support, installs the cross-Cygwin compiler and libraries from `yselkowitz/cygwin`, installs documentation tools, then runs the source build. The build sequence creates `build` and `install`, regenerates winsup autotools inputs with `winsup/autogen.sh`, configures with `--target=${{ matrix.target }}` and an install prefix inside the workspace, builds all configured components, builds Newlib info and man pages, installs the tree, and installs Newlib documentation.

After the Fedora build, documentation deployment is conditional on `HAS_SSH_KEY == 'true'`. The script maps `refs/heads/main` to `preview`, maps version-like `refs/tags/cygwin-[0-9.]*` tags to `stable`, and exits for all other refs. It then fixes container `HOME` handling, seeds `known_hosts`, loads the restricted SSH key, and copies installed Cygwin documentation to the selected `cygwin.com` web directory.

The Windows native build configures Git line-ending behavior, adjusts inherited permissions in the workspace, checks out the repository, installs a Cygwin environment and all build dependencies through `cygwin-install-action`, then runs the native build under a Bash shell. The build exports a Cygwin-first `PATH`, sets `DESTDIR` to the local install directory, creates `build` and `install`, runs `winsup/autogen.sh`, configures with `--prefix=/usr -v`, builds with parallel `make`, installs serially with `tooldir=/usr gcc_tooldir=/usr`, builds Newlib info and man documentation, and installs that documentation into `DESTDIR`.

The Windows build then rearranges `install/usr/bin` and `install/usr/lib` to `install/bin` and `install/lib` so the artifact matches Cygwin's default mount-point layout when unpacked by setup. It uploads the installation artifact, starts `cygserver` from the test installation, runs `make check` in the winsup directory, uploads `.log` and `.trs` files even on failure or cancellation avoidance conditions, and removes `/usr/bin/git.exe` to prevent the checkout action post-run step from accidentally using Cygwin Git.

The stress-test job installs a small Cygwin root with `procps-ng` and `stress-ng`, downloads the just-built installation artifact over that root, then runs `winsup/testsuite/stress/cygstress CI`. ARM64 stress runs are marked `continue-on-error`. The STC regression job installs packages needed to clone and build STC tests, removes `libg.a` before artifact download to work around symlink unpacking failures, overlays the built Cygwin artifact, clones `cygwin-apps/stc`, builds it with Meson/Ninja, runs `meson test`, and uploads Meson logs.

## Dependencies

- Fedora package dependencies include Autoconf, Automake, Gawk, Make, Patch, Perl, MinGW compilers and static libraries, `dnf-plugins-core`, Cygwin cross GCC and libraries from COPR, `cocom`, documentation generators, Python modules, and OpenSSH clients.
- Windows package dependencies include Cygwin build tools, DejaGnu, documentation toolchains, GCC, gettext, iconv, zstd and zlib development packages, MinGW cross compilers, Python modules, TeX Live collections, and XML tooling.
- Downstream stress tests depend on the uploaded install artifact, a usable Cygwin installation root, and the in-tree `winsup/testsuite/stress/cygstress` script.
- STC regression testing depends on network access to `https://cygwin.com/git/cygwin-apps/stc.git`, Meson, Ninja, Git, and a working overlaid Cygwin runtime.
- Deployment depends on `secrets.SSH_KEY` and direct SSH/SCP access to `cygwin.com`.

## Integration Points

- The workflow directly exercises top-level configure and make targets produced by the build system, including target subdirectories such as `${{ matrix.target }}/winsup` and `*/newlib`.
- It calls `winsup/autogen.sh`, so changes to autotools generation for winsup are integrated into CI before configure.
- The uploaded `cygwin-install-${{ matrix.pkgarch }}` artifact is the contract between `windows-build` and the two post-build validation jobs.
- Test logs and stress/STC logs are published as artifacts to support failure triage outside the runner.
- Documentation deployment integrates CI output with the public Cygwin documentation site. The branch/tag mapping means ordinary `main` pushes update preview docs, while release-like Cygwin tags update stable docs.

## Risks

- Several actions are pinned to moving names rather than immutable SHAs, including `actions/checkout@v5`, `actions/checkout@v3`, `actions/upload-artifact@v4`, `actions/download-artifact@v4`, and `cygwin/cygwin-install-action@master`; behavior can change without a workflow edit.
- `fedora:latest`, `ubuntu-latest`, `windows-latest`, and `windows-11-arm` are moving environments, so package availability, default tools, and shell behavior can drift.
- The Fedora job depends on an external COPR repository. If packages are renamed, removed, or temporarily unavailable, the cross build fails before source build logic is reached.
- Artifact overlay in downstream jobs is explicitly incomplete: it overwrites files but does not remove files no longer provided by the just-built runtime. This can mask packaging or deletion-related regressions.
- The STC job fetches the latest `stc` repository state with `--depth 1`, so failures may come from external regression-test changes rather than this source tree.
- Documentation deployment embeds a fixed host key line and assumes the deployment key has correct restrictions. A host-key rotation or destination layout change would break deployment.
- The Windows build uses permission and path workarounds that are sensitive to runner behavior. In particular, inherited ACL handling, symlink unpacking, Cygwin Git removal, and `CYGWIN=winsymlinks:sys` are all environment-dependent.

## Test and Build Signals

- Primary build signals are successful completion of the Fedora cross build and the Windows native build.
- Documentation signals include successful `make -C build/*/newlib info man`, `install-info`, `install-man`, and optional SCP deployment.
- Native testsuite coverage comes from `make check AM_COLOR_TESTS=always` in `${{ matrix.target }}/winsup`, with `cygserver` started from the just-built test installation.
- Post-build runtime coverage comes from `winsup/testsuite/stress/cygstress CI` on x86_64 and ARM64 Windows runners, with ARM64 treated as advisory because it can continue on error.
- STC regression coverage comes from building and running the external STC Meson test suite against the overlaid just-built Cygwin installation.
- Failure triage artifacts include winsup `.log` and `.trs` files, stress logs, and Meson logs.
