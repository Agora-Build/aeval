# aeval v0.5.7

Built: 2026-12-15 22:32:59 UTC

## Binary Assets

| Asset | SHA256 | Size (bytes) |
| --- | --- | ---: |
| aeval-macos-arm64 | 9ea556082616d951f13742528b6632b3803d60f43cd49727af6d18f9c3eb0610 | 259612816 |
| aeval-macos-x86_64 | 2d0564e4e22ac97d7157bc5a53831027daefff42c8b8a9f81ec4be5642fd95f1 | 354340768 |
| aeval-linux-x86_64 | 34510f6fff7db3ebe92c3d58b020e71b0895b2e9fef5b19e1a506a3de6e49c91 | 431774624 |
| aeval-linux-arm64 | 0a07ad9e8211181847f2438668bb0deed87750df98791a17f938e1fae9889f43 | 343273768 |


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

## Fixes

- Keep the timing results when the recording evidence cannot be built.
  `metrics.json` is still written; its `reply_evidence` and
  `signal_integrity` report `status: failed` with the error type, and no
  `reply_evidence.json` is written. An earlier run's `reply_evidence.json` in
  the same folder is removed so it cannot stand in for this recording. When the
  evidence is built, `reply_evidence.status` is `available`. A corrupt
  `events.json` no longer stops the metrics.
- Account storage: a storage file that another run replaces while it is being
  checked or read is no longer rejected as `AUTH_STATE_PATH_UNSAFE`. Two runs
  sharing one `storage_file` could fail a login or a checkpoint publication at
  random. Only hard-linked files (link count above 1) are refused; the owner,
  permission and file-type checks are unchanged.

## Testing

- Add the first tests for the recording evidence: how each expected reply is
  labelled `present`, `absent` or `unknown`, clipping and dropout detection,
  and replay with `aeval analyze SESSION --signal-integrity-only`.
- Fix an intermittent failure in the web-native preset test, which compared
  checksums of two separately written WAV files.
