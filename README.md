# build-mirror

Exact copies of third-party files that Tacel's builds download. Each file is pinned by SHA-256 in the
repository that uses it, so a build refuses any file that does not match.

Nothing here is changed. Each file is published as a release asset, unmodified, with its source listed below.

## FFmpeg n8.1.4 (Windows 64-bit, GPL build)

- Release: `ffmpeg-n8.1.4`
- File: `ffmpeg-n8.1.4-4-g49be4137df-win64-gpl-8.1.zip` (197,551,178 bytes)
- SHA-256: `3b8ad3b790ce2672c424683a000f81d2ad61d9880049a620c24b72cc3d4e79e3`
- Copied unmodified from the BtbN FFmpeg-Builds release `autobuild-2026-12-07-13-42`:
  https://github.com/BtbN/FFmpeg-Builds/releases/tag/autobuild-2026-12-07-13-42
- Licence: GPL. FFmpeg source code: https://github.com/FFmpeg/FFmpeg (tag n8.1.4).
  Build scripts used to produce this binary: https://github.com/BtbN/FFmpeg-Builds
