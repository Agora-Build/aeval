# aeval v0.5.6

Built: 2026-12-09 22:40:42 UTC

## Binary Assets

| Asset | SHA256 | Size (bytes) |
| --- | --- | ---: |
| aeval-macos-arm64 | 8984051e198859705f47d3443cc547a4b6ab1cb425052fe0b1742c1ee87e5476 | 259611856 |
| aeval-macos-x86_64 | 3655f2a1e07f8fdb50606ee399d2b2c9b433b8c6adf7238bfd426c229752cfec | 354339744 |
| aeval-linux-x86_64 | 40eb20656618e778d392d440b998cb3fa13dc13c32a6082b61c5b8b21c760a7f | 431773872 |
| aeval-linux-arm64 | 71be9c35f9bbbf5c21af9fe15bfcf5f0ad4fead40ef45f456f7ef5d1f99e379e | 343273776 |


## Public Repository Updates

- Updated root `README.md` with virtual-soundcard setup and audio I/O behavior
- Updated runtime `config/`
- Updated public `examples/` (interrupt, response, multi_turn_dialogue)
- Updated required `corpus/` subset for those examples
- Updated `release/` notes and checksums

## Audio I/O

- Built-in platform configurations default to native virtual-soundcard audio I/O
- Existing scenario actions remain compatible: `audio.play` routes through the resolved audio I/O mode
- macOS requires BlackHole 2ch, BlackHole 16ch and a validated 48 kHz Aggregate Device; Linux requires the `VirtualAudio` `snd-aloop` route
- A scenario can explicitly select the legacy route with `audio_io.mode: web_hook`

## Browser Assistance

- Opt in with `--browser-control-socket`; optional `--session-id` shares execution identity across reports, assistance and automatic private checkpoints
- A private local socket supports on-demand headless browser viewing and explicit input control
- Verification links can open in the same browser context; ordinary continuation is read-only, and credential stages after verification require explicit stage-bound authorization
- Assistance holds are bounded by `--browser-assistance-timeout`; viewers expire after five seconds without heartbeats
- Trial reports include `browser_observation.mode` only when assistance is used

## Smoke Test Status

- macOS arm64: pass
- macOS x86_64: pass
- Linux x86_64: pass
- Linux arm64: pass
- Real providers on host browser: pass
- Real providers in Docker/headless Linux: pass (target: linux-arm64, platforms: livekit)
- Prerecorded response/interruption analysis in Docker: pass (selected Linux targets)

## Packaged Binary Validation Status

- Plugin/stage checks on packaged binaries (macOS + Linux): pass

## Example Packaging Scan (Not Conversation Qualification)

- Linux x86_64 examples/config runtime: pass
- Linux arm64 examples/config runtime: pass

## One-Line Install (Latest Release)

```bash
OS="$(uname -s | tr '[:upper:]' '[:lower:]')"; ARCH="$(uname -m)"; case "${OS}-${ARCH}" in darwin-arm64) TARGET="macos-arm64" ;; darwin-x86_64) TARGET="macos-x86_64" ;; linux-x86_64) TARGET="linux-x86_64" ;; linux-aarch64|linux-arm64) TARGET="linux-arm64" ;; *) echo "Unsupported platform: ${OS}-${ARCH}" >&2; exit 1 ;; esac; curl -fsSL "https://github.com/Agora-Build/aeval/releases/latest/download/aeval-${TARGET}" -o aeval && chmod +x aeval && ./aeval --help
```

## Links

- Releases: https://github.com/Agora-Build/aeval/releases
- Repo: https://github.com/Agora-Build/aeval

## Recording Evidence and Capture Checks

- Export `reply_evidence.json` for web and offline stereo recordings, including
  DialF. It binds the recording and turns to stable IDs and distinguishes
  confirmed silence, unavailable capture, and speech without a transcript.
- Report original-rate clipping and dropout candidates in `metrics.json`, with
  source channels, detector settings, and evidence spans. Replay these checks
  from saved artifacts with `aeval analyze SESSION --signal-integrity-only`
  without changing the original metrics or rerunning transcription.
- Add `web_hook.yaml` and `web_native.yaml`. Native timing still uses the WAV
  timeline; Whisper adds text after the turns are measured. Record the effective
  preset and STT outcome, and keep Phase 1 results when Whisper is unavailable.
- Keep naturalness scoring and the audio judge outside aeval. Vox can hand
  the saved recording and evidence to Sonda after the evaluation completes.

## Release Qualification Exception

The host provider smoke gate covers LiveKit and Agora for this release.
ElevenLabs was excluded from the release rerun: the configured test agent
was unavailable and ended both earlier calls before any prompt could play.
ElevenLabs live-call behavior is not qualified by this release. All other
release gates, including Docker LiveKit and both Linux offline analysis checks,
remain required.
