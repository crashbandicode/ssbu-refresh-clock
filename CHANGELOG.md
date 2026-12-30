# Changelog

## v0.1.1

v0.1.1 (2026-12-29). Maintenance release: rebuilt with a repaired Switch toolchain. It fixes a memory error that could cause crashes; nothing else changed. Everything listed for v0.1.0 still applies. Tested in Eden, not yet on a Switch.

[Downloads](https://git.syntaxbyexample.com/intpa/ssbu-refresh-clock/releases/tag/v0.1.1)

## v0.1.0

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

| Feature | Hardware | Eden |
|---|---|---|
| Clock correction active at 120 Hz / 60 FPS | Yes | Not applicable |
| Smaller plugin memory footprint | Not applicable (build measurement) | Not applicable (build measurement) |
| Offline match with correction inactive | No recorded test | Yes |

### Known limits

Game speed on this release has no stopwatch measurement. Frame times and input latency remain unmeasured. Eden lacks SaltyNX. [Details](https://git.syntaxbyexample.com/intpa/ssbu-refresh-clock/src/tag/v0.1.0/docs/VALIDATION.md)

## v0.0.1

[v0.0.1](https://git.syntaxbyexample.com/intpa/ssbu-refresh-clock/releases/tag/v0.0.1) (2026-10-27) is a research preview for Erista Switch users investigating fast match timers.

### What you need

| Thing | Upstream | Our fork | What the fork changes |
|---|---|---|---|
| Switch firmware | [latest](https://en-americas-support.nintendo.com/app/answers/detail/a_id/22525) | — | — |
| Super Smash Bros. Ultimate | 13.0.5 | — | — |
| Atmosphère | [latest](https://github.com/Atmosphere-NX/Atmosphere/releases/latest) | [intpa/atmosphere-ro-cleanup-p1](https://git.syntaxbyexample.com/intpa/atmosphere-ro-cleanup-p1) | Frees resources after a module fails to load. |
| Skyline | [latest](https://github.com/skyline-dev/skyline/releases/latest) | [intpa/skyline](https://git.syntaxbyexample.com/intpa/skyline) | Protects the log queue when threads write together. |
| SaltyNX | [2.1.2](https://github.com/masagrator/SaltyNX/releases/latest) | [intpa/SaltyNX](https://git.syntaxbyexample.com/intpa/SaltyNX) | Remembers display preferences per monitor. |
| FPSLocker | [3.5.0](https://github.com/masagrator/FPSLocker/releases/latest) | [intpa/FPSLocker](https://git.syntaxbyexample.com/intpa/FPSLocker) | Remembers preferred refresh rates per monitor. |

### What to copy

1. Fully close Smash. Set up docked 120 Hz output and a 60 FPS cap first.
2. Download [ssbu-refresh-clock-v0.0.1-sd.zip](https://git.syntaxbyexample.com/intpa/ssbu-refresh-clock/releases/download/v0.0.1/ssbu-refresh-clock-v0.0.1-sd.zip) and unzip it on your computer. Copy its `atmosphere` folder to the SD root, merging folders. Keep `README.txt` on your computer.
3. Check that the plugin landed at `sd:/atmosphere/contents/01006A800016E000/romfs/skyline/plugins/libssbu_refresh_clock.nro`. The separate [libssbu_refresh_clock.nro](https://git.syntaxbyexample.com/intpa/ssbu-refresh-clock/releases/download/v0.0.1/libssbu_refresh_clock.nro) is the same plugin for manual installation at that path.
4. Keep `manifest.json` and `SHA256SUMS.txt` on your computer. Relaunch Smash.

**Update** — Close Smash and replace the existing `libssbu_refresh_clock.nro` at the same path. Keep other plugins.

**Uninstall** — Close Smash, remove `libssbu_refresh_clock.nro` from that path and relaunch.

### What changed

| Change | Details |
|---|---|
| Tries to count two display refreshes as one game tick. | [Guide](https://git.syntaxbyexample.com/intpa/ssbu-refresh-clock/src/tag/v0.0.1/docs/DESIGN.md) |
| Adds observe-only mode and optional continuous logging. | [Guide](https://git.syntaxbyexample.com/intpa/ssbu-refresh-clock/src/tag/v0.0.1/README.md) |

### Tested on

| Feature | Hardware | Eden |
|---|---|---|
| Clock correction at 120 Hz / 60 FPS | Yes (failed to activate) | Not applicable |
| Observe-only mode and continuous logging | No recorded test | No recorded test |

### Known limits

The console trial could not read the display settings. Use v0.1.0 for the correction. Eden lacks SaltyNX. [Details](https://git.syntaxbyexample.com/intpa/ssbu-refresh-clock/src/tag/v0.0.1/docs/VALIDATION.md)

### Development build · 0.0.2-dev (2026-10-27)

On an Erista Switch, the operator reported normal game speed at 120 Hz / 60 FPS with Deluxe in Vanilla mode. The next published version, v0.1.0, includes this correction.
