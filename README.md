# FrameBlack v0.1.0

A functional Python CLI for **read-only technical candidate detection** in video: per-frame decoded grayscale statistics, consecutive black-frame runs, and abrupt brightening/darkening transitions. No edit, render, overwrite, or removal of frames. The source remains untouched.

**Not a photosensitive-epilepsy/medical/flash-safety test, broadcast compliance certificate, or aesthetic QC.** Hard cuts can trigger a brightening/darkening candidate; localized or colour-only flashes can be missed. Review flagged footage manually and use appropriate professional safety/compliance testing when required.

## Install

Prerequisites: Python 3.10+, NumPy 1.24+, FFmpeg and FFprobe available on PATH. The supplied source archive contains the package and tests. Extract it and run:

```sh
python -m pip install .
python -m frameblack --version
```

The installed `frameblack` command is equivalent to `python -m frameblack`.

## Usage

Analyze one local video stream and write a new JSON file:

```sh
python -m frameblack audit input.mov --output audit.json
```

Explicit thresholds and per-direction flash sensitivity:

```sh
python -m frameblack audit input.mkv --output audit.csv --stream 0 --black-level 12 --black-fraction 0.99 --min-black-frames 3 --flash-delta 70 --flash-bright-delta 80 --flash-dark-delta 90 --flash-max-gap-ms 120
```

- `--stream`: zero-based video-stream ordinal, default 0. The report also records the container's absolute stream index.
- `--black-level`: grayscale pixel values at or below this level count as black (0–255; default 16).
- `--black-fraction`: minimum fraction of pixels at or below black level (0 < value ≤ 1; default 0.98). Rational strings such as `49/50` accepted.
- `--min-black-frames`: minimum number of consecutive black decoded frame indices for a reported black run (default 2). All black frames still appear individually.
- `--flash-delta`: minimum absolute adjacent-frame mean grayscale change (0 < value ≤ 255; default 75). A transition exactly matching the threshold qualifies.
- `--flash-bright-delta` / `--flash-dark-delta`: independent optional directional overrides. Positive change means brightening; negative means darkening. Neither means a medical flash event.
- `--flash-max-gap-ms`: only compare adjacent frames with a PTS gap no greater than this value; default 250. Consecutive candidate transitions are grouped, including the preceding frame in each candidate cluster.
- `--max-frames`: frame-count guard; default 250,000. The FFprobe enumeration and report retain O(frame count) memory; the actual grayscale decode is streamed one frame at a time.
- `--output`: required new .json or .csv file under an existing parent directory. It is created only after all decode/time/source checks pass. Publishing uses a temporary file followed by an exclusive hard link; destination filesystems without compatible hard-link support are held. No replacement or partial final report.

Exit 0: candidate report written (does **not** mean footage has no visual issues).
Exit 2: invalid or unverifiable input, unsupported format, decode mismatch, source change, or output collision; no new final report.

## Reports and interpretation

JSON contains provenance/source SHA-256, decoded source geometry and colour metadata, explicit thresholds, aggregate counts, full per-frame rows, qualifying black runs and transition clusters. CSV contains the same per-frame and interval data in a single table with a `record_type` column (`frame`, `black_run`, `flash_cluster`) and common provenance/threshold fields.

- Pixel statistics are measured on FFmpeg-converted 8-bit grayscale frames, 0–255; not an assertion of native YUV code values, calibrated physical luminance, or preservation of display appearance. The source colour tags are reported (including unknowns) and FFmpeg's conversion rules are used. Known HDR transfer functions, high bit depth, alpha/video formats outside the conservative supported set, changing frame dimensions/formats, corrupt media, missing/repeated/backward timestamps, and uncertainty fail closed. Untagged SDR is analysed with FFmpeg defaults, not an inferred or certified colour space.
- Frame numbers are zero-based decoded presentation order, not camera timecode. Frame PTS integer and time base are reported; exact times and durations use rational strings. FFprobe decoded PTS must agree with any decoder best-effort timestamp and every FFmpeg `showinfo` frame after grayscale conversion. Nonzero PTS are retained (relative time is separately reported); no CFR resampling. Variable timing is supported when verified.
- Each frame duration comes from the decoder's declaration when present. If unavailable and a following PTS exists, its difference is explicitly marked `next_pts_delta`. Missing final duration remains null. Candidate interval end is the last candidate frame's PTS + known duration; half-open index boundaries are always recorded. Interval span includes any timestamp gaps and is not a claim of continuous visible black.
- Black runs and flash clusters are candidate descriptions, not instructions to remove frames; no visual changes are performed.
- Source SHA-256 is verified before and after. This is not a filesystem transaction or concurrent snapshot guarantee.
- Only local single media files under supported extensions (MOV, MP4, M4V, MKV, AVI, WEBM, MXF), recognized demuxer, and supported 8-bit SDR decoded pixel formats. No URLs, playlists, image sequences, source symlink paths, NLE integration, motion analysis, GUI, or codec/color certification.

## Tests

```sh
python -m unittest discover -s tests -v
```

26 tests verified locally and again from a freshly extracted source ZIP on Linux/Python 3.12 with FFmpeg 7.1.6. Synthetic FFV1 grayscale fixtures include exact known pixel values, real limited-range YUV and RGB grayscale conversions, nonzero/VFR timestamps, and multiple video streams. Tests cover threshold overrides, exact interval arithmetic, end-duration uncertainty, unsupported higher-bit-depth input, corrupt streams, no overwrite, source identity and output collisions. No personal/source production footage is included. Windows/Linux hosted CI configuration is provided but hosted CI, native Windows/macOS, and actual production material are not yet verified.
