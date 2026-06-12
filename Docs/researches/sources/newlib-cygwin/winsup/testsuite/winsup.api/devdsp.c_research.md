# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/devdsp.c

## Purpose
This LTP-style Cygwin API test exercises `/dev/dsp` audio playback, recording, full-duplex behavior, ioctl parameter handling, fork interactions, abort/reset, WAV-header playback, and duped descriptor state.

## Important APIs and Data Structures
- Test globals: `TCID = "devdsp"` and `TST_TOTAL = 37`.
- Embedded `wavfile_okay[]` includes `devdsp_okay.h`, a small WAV sample.
- `rates[]` covers 44100, 22050, and 8000 Hz.
- `struct sb` and `sblut[]` enumerate mono/stereo and 8/16-bit combinations.
- Major helpers: `devcheck`, `ioctltest`, `playbacktest`, `recordingtest`, `monitortest`, `forkplaytest`, `forkrectest`, `playtest`, `rectest`, `rwtest`, `setpars`, `syncwithchild`, `sinegen`, `abortplaytest`, `playwavtest`, `dup_test`, and `cleanup`.

## Control Flow
`main` first skips if Windows reports no input or output audio devices, then runs ioctl, playback, recording, monitor, fork, abort, WAV, and dup tests before `tst_exit`. Playback and recording open `/dev/dsp` and iterate through rate/format combinations. Fork tests share an already-open fd between parent and child, first before activity and then after activity where child failure may be expected according to `CHILD_EXPECT`. `rwtest` forks a child writer while the parent reads on an `O_RDWR` descriptor. `setpars` applies sample size, stereo, speed, and sync ioctls. `dup_test` verifies writes and sample-size state through duplicated descriptors.

## Dependencies
- C/POSIX APIs for open, read, write, close, fork, waitpid, dup2, malloc, and math.
- `<sys/soundcard.h>` OSS-style ioctls such as `SNDCTL_DSP_SAMPLESIZE`, `SNDCTL_DSP_STEREO`, `SNDCTL_DSP_SPEED`, `SNDCTL_DSP_SYNC`, `SNDCTL_DSP_RESET`, `SNDCTL_DSP_GETBLKSIZE`, `SNDCTL_DSP_GETFMTS`, and `SNDCTL_DSP_GETCAPS`.
- Windows multimedia APIs `waveInGetNumDevs` and `waveOutGetNumDevs`.
- LTP `test.h` result reporting.

## Integration Points
The test bridges Cygwin `/dev/dsp` emulation, Windows audio device availability, and the libltp harness. `devdsp_okay.h` supplies the WAV data used by reset, WAV-header, and dup tests.

## Risks
- Results depend on real audio hardware, drivers, permissions, and device availability.
- Forked audio behavior is intentionally platform-specific and controlled by `CHILD_EXPECT`.
- The test can produce audible output and block on recording paths.
- It assumes complete reads/writes for quarter-second buffers and treats partial I/O as failure.

## Test/Build Signals
- If no audio devices exist, it reports `TINFO` and exits success without running the full test.
- Pass/fail output is emitted via `tst_resm`/`tst_brkm`; final status is from `tst_exit`.
- Link/build must resolve math functions, Windows multimedia functions, OSS soundcard constants, and LTP harness symbols.
