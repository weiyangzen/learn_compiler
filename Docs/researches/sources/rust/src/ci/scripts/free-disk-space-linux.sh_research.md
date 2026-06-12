# Research: sources/rust/src/ci/scripts/free-disk-space-linux.sh

## Purpose
This script ensures Linux CI runners have roughly 50 GB of available space, either by remounting an alternative disk under `./obj` or deleting unused packages, Docker images, swap, and large preinstalled directories.

## Important APIs/Data Structures
Important functions include `isX86`, `isGitHubRunner`, `getAvailableSpace`, `removeUnusedFilesAndDirs`, `cleanPackages`, `cleanDocker`, `cleanSwap`, `sufficientSpaceEarlyExit`, `checkAlternative`, and `execAndMeasureSpaceChange`. `space_target_kb` is 50 GiB in KB.

## Control Flow
It prints initial disk usage, exits early if current space is enough, tries to mount `/mnt` or an unused NVMe drive as `./obj`, otherwise removes packages, Docker images, swap, and known large directories while measuring saved space after each phase.

## Dependencies
It depends on Linux, sudo, apt, Docker CLI, df, numfmt, mount tools, optional GitHub runner variables, and AWS/GitHub runner filesystem layouts.

## Integration Points
`jobs.yml` uses `free_disk: true` on jobs expected to need cleanup. Docker builds write most output under `obj`, so alternative disk mounting directly affects build storage.

## Risks
The removal lists are runner-image-specific and can go stale. Mounting with performance-focused options trades durability for speed and assumes CI throwaway storage.

## Test/Build Signals
Signals are before/after `df -h` output, saved-space summaries, successful `./obj` remount when available, and subsequent builds not running out of disk.
