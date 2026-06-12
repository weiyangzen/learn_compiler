# Research: sources/newlib-cygwin/winsup/cygwin/fhandler/dsp.cc

## Purpose
`dsp.cc` emulates the OSS `/dev/dsp` audio device on top of the Windows multimedia wave input and output APIs. It provides read, write, select readiness, and OSS audio ioctls for PCM playback and recording, while preserving Cygwin descriptor lifecycle behavior across open, close, dup, fork, and exec.

## Important APIs/Data Structures
- `fhandler_dev_dsp` exposes `open`, `read`, `write`, `ioctl`, `fcntl`, `close`, `fixup_after_fork`, `fixup_after_exec`, `read_ready`, `write_ready`, and `open_setup`.
- `fhandler_dev_dsp::Audio` contains shared audio format conversion, `WAVEFORMATEX` setup, block-size calculation, buffer state, and a callback-to-application queue.
- `Audio::queue` is a critical-section-protected fixed-size queue of `WAVEHDR *` values used by WinMM callbacks and foreground I/O.
- `Audio_out` manages `HWAVEOUT`, output block preparation, partial block accumulation, WAV header parsing, buffer-space waits, and drain/reset behavior.
- `Audio_in` manages `HWAVEIN`, input block preparation, recording start/stop, data waits, and block recycling.
- OSS state fields include `audioformat_`, `audiofreq_`, `audiobits_`, `audiochannels_`, `fragstotal_`, `fragsize_`, and `fragment_has_been_set`.

## Control Flow
`open` validates the access mode against `waveInGetNumDevs` and `waveOutGetNumDevs`, initializes OSS defaults to unsigned 8-bit mono at 8000 Hz, creates a select semaphore, and opens a null backing handle. The handler keeps audio structures lazy: the first read creates `Audio_in`, and the first write creates `Audio_out`.

Writes flow through `_write`. The method rejects writes during close or on read-only descriptors, computes the fragment size, allocates `Audio_out`, optionally parses an initial WAV header to override output parameters, starts the wave output device, and copies data into queued `WAVEHDR` buffers. Full buffers are converted if needed, prepared, and submitted with `waveOutWrite`; completed buffers return through `waveOut_callback`, which releases the select semaphore.

Reads flow through `_read`. The method rejects writes-only descriptors, allocates `Audio_in` if needed, sets the requested sample conversion, starts wave input, and waits for callback-filled blocks. Completed input blocks are copied out to the caller, converted to the requested OSS format, and then requeued to WinMM.

`ioctl` implements common OSS controls. Reset closes both devices, `GETBLKSIZE` and buffer-info calls report fragment geometry, format/speed/channel setters close active devices and query WinMM support before committing new settings, `SETFRAGMENT` records caller-requested buffering before audio starts, `GETFMTS` advertises native formats, `GETCAPS` reports batch and duplex support, and `POST`/`SYNC` flush output buffers.

Lifecycle hooks deliberately avoid sharing live WinMM devices across process boundaries. Fork fixups null the underlying device handles and reset callback state so children reopen on demand. Exec fixup drops audio object pointers when descriptors survive exec.

## Dependencies
- WinMM wave APIs: `waveOutOpen`, `waveOutWrite`, `waveOutPrepareHeader`, `waveOutUnprepareHeader`, `waveOutReset`, `waveOutClose`, `waveOutGetNumDevs`, and corresponding wave input APIs.
- OSS constants and structs from `<sys/soundcard.h>`, including `SNDCTL_DSP_*`, `AFMT_*`, `audio_buf_info`, and `DSP_CAP_*`.
- Cygwin wait, signal, cancellation, semaphore, base fhandler, dtable, cygheap, and security helpers.
- Windows `CRITICAL_SECTION`, `WAVEHDR`, `WAVEFORMATEX`, `HWAVEOUT`, and `HWAVEIN` types.

## Integration Points
- `/dev/dsp` is registered by setting the device to `FH_OSS_DSP`.
- Select/poll readiness depends on `select_sem`, buffer queue depth, and callback semaphore releases.
- `open_null` supplies a normal descriptor handle while audio data is handled entirely through WinMM.
- Signal and cancellation integration uses `cygwait`, `_my_tls.call_signal_handler`, and `pthread::static_cancel_self` while waiting for audio buffers.

## Risks
- Audio objects are shared between duped handles but not safely inherited as live WinMM devices; fork/exec fixups are essential.
- Buffer queue operations run from callbacks and foreground threads, so critical-section lifecycle must align with start/stop and fork reset behavior.
- OSS format conversion supports only selected conversions; advertised formats and accepted ioctl formats must remain consistent.
- `SNDCTL_DSP_SETFMT`, speed, and channel changes close active devices, which can discard queued data if callers reconfigure mid-stream.
- Nonblocking behavior depends on queue state and short timed waits; edge cases can return partial writes or `EAGAIN`.

## Test/Build Signals
- Builds need WinMM and OSS soundcard headers and must link the wave input/output entry points.
- Playback tests should cover first-write initialization, WAV-header parsing, partial block flush, `POST`, `SYNC`, reset, nonblocking writes, and close while buffers are active.
- Recording tests should cover first-read initialization, blocking and nonblocking reads, format conversion, buffer info, and callback recycling.
- Ioctl tests should cover format, rate, channel, stereo, fragment, buffer-space, capabilities, and unsupported command paths.
- Fork/exec/dup tests should verify that child descriptors do not use stale WinMM handles and that surviving descriptors can reopen audio lazily.
