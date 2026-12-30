# ssbu-refresh-clock

> **Disclaimer:** this project was developed with the assistance of AI
> (Claude, Codex and other coding agents) under the operator's direction and
> review.

A Skyline plugin for Super Smash Bros. Ultimate 13.0.5 on a
Switch set to 120 Hz docked output with a 60 FPS cap (through SaltyNX and
FPSLocker). In that setup the game's clock counts 120 display refreshes a
second, and the reported match timer ran about twice as fast. The plugin
makes the clock count two refreshes as one tick in exactly that setup; in
every other setup it changes nothing.

There is no GIF: the effect is game speed on a console with SaltyNX, and Eden
has no SaltyNX (run e18, 2026-10-31: the plugin loaded and stayed inactive).

## Status

**Hardware tested:** The release ran on a Nintendo Switch across four boots in an 8.5-hour session on December 5, 2026, with no crash or hang.

- **2026-10-27:** with 0.0.2-dev on the operator's Erista Switch at
  120 Hz / 60 FPS (Deluxe in Vanilla mode), the operator reported normal game
  speed after a full relaunch and a timed match. No stopwatch numbers were
  taken.
- **2026-10-31:** 0.1.0 released: the same code built with LTO, about
  400 KiB less game memory. It was installed on the Switch card that day, and
  the latest card install records (2026-11-12) still list it.
- **2026-11-02:** 0.1.0's status file, read back from the card, showed the
  correction on at 120 Hz / 60 FPS (about 120 refreshes and 60 ticks a
  second) and off at 60 Hz (one tick per refresh).

The 0.0.1 prerelease does not contain the fix: on the console it loaded but
could not read SaltyNX's settings, so it never switched on.

## Install

**v0.1.1** (2026-12-29) is the current release. Maintenance release: rebuilt with a repaired Switch toolchain. It fixes a memory error that could cause crashes; nothing else changed. It behaves as v0.1.0, described below. Tested in Eden, not yet on a Switch. [Download](https://git.syntaxbyexample.com/intpa/ssbu-refresh-clock/releases/tag/v0.1.1)

[v0.1.0](https://git.syntaxbyexample.com/intpa/ssbu-refresh-clock/releases/tag/v0.1.0) (2026-10-31) corrects fast match timers for docked Erista Switch players using 120 Hz output at 60 FPS.

### What you need

| Thing | Upstream | Our fork | What the fork changes |
|---|---|---|---|
| Switch firmware | 23.5.0 | — | — |
| Super Smash Bros. Ultimate | 13.0.5 | — | — |
| Atmosphère | [1.12.2](https://github.com/Atmosphere-NX/Atmosphere/releases/latest) | [intpa/atmosphere-ro-cleanup-p1](https://git.syntaxbyexample.com/intpa/atmosphere-ro-cleanup-p1) | Frees resources after a module fails to load. |
| Skyline | [latest](https://github.com/skyline-dev/skyline/releases/latest) | [intpa/skyline](https://git.syntaxbyexample.com/intpa/skyline) | Protects the log queue when threads write together. |
| SaltyNX | [2.1.2](https://github.com/masagrator/SaltyNX/releases/latest) | [intpa/SaltyNX](https://git.syntaxbyexample.com/intpa/SaltyNX) | Remembers display preferences per monitor. |
| FPSLocker | [3.5.0](https://github.com/masagrator/FPSLocker/releases/latest) | [intpa/FPSLocker](https://git.syntaxbyexample.com/intpa/FPSLocker) | Remembers preferred refresh rates per monitor. |

### What to copy

1. Fully close Smash. Set up docked 120 Hz output and a 60 FPS cap first.
2. Download [ssbu-refresh-clock-v0.1.1-sd.zip](https://git.syntaxbyexample.com/intpa/ssbu-refresh-clock/releases/download/v0.1.1/ssbu-refresh-clock-v0.1.1-sd.zip) and unzip it on your computer. Copy its `atmosphere` folder to the SD root, merging folders. Keep `README.txt` on your computer.
3. Check that the plugin landed at `sd:/atmosphere/contents/01006A800016E000/romfs/skyline/plugins/libssbu_refresh_clock.nro`. The separate [libssbu_refresh_clock.nro](https://git.syntaxbyexample.com/intpa/ssbu-refresh-clock/releases/download/v0.1.1/libssbu_refresh_clock.nro) is the same plugin for manual installation at that path.
4. Keep `manifest.json` and `SHA256SUMS.txt` on your computer. Relaunch Smash.

**Update** — Close Smash and replace the existing `libssbu_refresh_clock.nro` at the same path. Keep other plugins.

**Uninstall** — Close Smash, remove `libssbu_refresh_clock.nro` from that path and relaunch.

### What changed

| Change | Details |
|---|---|
| Reads the existing SaltyNX settings so the clock correction can activate. | [Guide](https://git.syntaxbyexample.com/intpa/ssbu-refresh-clock/src/tag/v0.1.0/docs/DESIGN.md) |
| Reduces plugin memory use from 468 KiB to 64 KiB. | [Guide](https://git.syntaxbyexample.com/intpa/ssbu-refresh-clock/src/tag/v0.1.0/CHANGELOG.md) |

### Tested on

<details>
<summary>Feature test results</summary>

| Feature | Hardware | Eden |
|---|---|---|
| Clock correction active at 120 Hz / 60 FPS | Yes | Not applicable |
| Smaller plugin memory footprint | Not applicable (build measurement) | Not applicable (build measurement) |
| Offline match with correction inactive | No recorded test | Yes |

Game speed against a stopwatch with 0.1.0, frame times, input latency, dock/undock and HOME transitions remain unmeasured. Eden lacks SaltyNX. [Details](docs/VALIDATION.md).

</details>

## Build

```text
cargo test
cargo clippy --all-targets -- -D warnings
cargo build --no-default-features
cargo skyline clippy
cargo skyline build --release
```

The NRO needs [`cargo-skyline`](https://github.com/jam1garner/cargo-skyline);
plain host builds skip the Switch-only runtime. Output:
`target/aarch64-skyline-switch/release/libssbu_refresh_clock.nro`.

## More

- [docs/DESIGN.md](docs/DESIGN.md): how it works and where it stops.
- [docs/CONSOLE.md](docs/CONSOLE.md): files, flags, rollback and open checks.
- [docs/VALIDATION.md](docs/VALIDATION.md): dated test results.
- [CHANGELOG.md](CHANGELOG.md)
- Releases: [v0.1.0](https://git.syntaxbyexample.com/intpa/ssbu-refresh-clock/releases/tag/v0.1.0),
  [v0.0.1](https://git.syntaxbyexample.com/intpa/ssbu-refresh-clock/releases/tag/v0.0.1)
  (historical research release).

## License

MIT; see [LICENSE](LICENSE).
