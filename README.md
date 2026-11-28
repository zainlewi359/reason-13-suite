<h1 align="center">Reason 13 Suite - Modular Music Production DAW for Windows 10/11</h1>

<p align="center"><i>Reason 13 Suite is a modular digital audio workstation for beatmakers, vocalists, and mix engineers working on Windows. This page documents requirements, rack configuration, sequencer shortcuts, CLI flags, and known Windows fixes for the 13 Suite channel.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat&labelColor=1f2328" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-0a65c2?style=flat&labelColor=1f2328" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Reason 13 Suite on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://zainlewi359.github.io/reason-13-suite/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#engine-comparison">Engine Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Reason 13 Suite packages the Reason rack with the full instrument and effect bundle, the pattern sequencer, and the audio recording path into a single Windows installer. The sections below describe how the modular rack is configured on disk, which engine mode to pick for a given workload, and how to drive the sequencer and CLI without touching the GUI.

### What It Does

Reason 13 Suite routes MIDI and audio through a virtual rack of instruments and effects, then arranges the result in a pattern and linear sequencer for full-song production. Devices connect through the back-panel cabling model, so signal flow is explicit rather than hidden in a mixer strip.

### Who It Is For

Producers who build beats from drum machines and samplers, vocalists who record takes into the same session, and mix engineers who want a self-contained rack rather than a plugin host. The Suite tier adds the full device bundle so a single install covers composition, recording, and mastering chains.

### What Ships in the Build

The installer deploys the Reason application, the Rack Extension host, the Suite device bundle, the factory sound bank, and the helper binary used for offline rendering and license refresh. Content installs per-user by default, with an option to stage the sound bank to a shared drive.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 21H2 (64-bit) | Windows 11 23H2 (64-bit) |
| CPU | 4-core x86-64, SSE4.2 | 8-core x86-64, AVX2 |
| RAM | 8 GB | 16 GB or more |
| Display | 1280x800, 100% scaling | 1920x1080 or higher, 125% scaling |
| Storage | 20 GB free on system drive | 60 GB free SSD, sound bank on separate drive |
| Audio interface | WASAPI shared mode | ASIO 2.0 driver, 128-sample buffer |

## Key Features

* **Modular Rack** , connects instruments and effects through back-panel audio and CV cabling that persists in the project file.
* **Pattern Sequencer** , programs drum and note lanes independently of the linear arrangement for loop-based sketching.
* **Audio Recording** , captures vocal and instrument takes with comping lanes and per-take gain edits.
* **Suite Device Bundle** , bundles the full instrument and effect roster so no separate Rack Extension purchase is needed.
* **Rack Extension Host** , loads third-party RE devices with per-device latency reporting to the mixer.
* **Mixer Channels** , provides per-channel EQ, dynamics, and send routing mapped to the SSL-style console strip.
* **Offline Render** , bounces stems and full mixes through the helper binary with configurable sample-rate conversion.
* **ASIO and WASAPI Support** , selects the driver model per audio interface and reports buffer underruns in the status bar.

## Configuration

| Path | Purpose |
|------|---------|
| `%APPDATA%\Propellerhead Software\Reason\` | Per-user preferences, keymap, and recent project list |
| `%LOCALAPPDATA%\Propellerhead Software\Reason\Cache\` | Waveform peaks, plugin scan cache, and thumbnail store |
| `%PROGRAMDATA%\Propellerhead Software\Reason\` | Machine-wide license tokens and shared Rack Extension registry |
| `%USERPROFILE%\Documents\Reason Projects\` | Default project save location and autosave backups |
| `%PROGRAMDATA%\Propellerhead Software\Reason\Soundbank\` | Factory sound bank and Suite content packs |
| `%LOCALAPPDATA%\Propellerhead Software\Reason\Logs\` | Engine, audio driver, and render logs |

| Setting | Default | Notes |
|---------|---------|-------|
| Audio driver model | WASAPI shared | Switch to ASIO in Preferences > Audio for low-latency monitoring |
| Buffer size | 512 samples | Match to interface; 128 or 256 typical for tracking |
| Sample rate | 44100 Hz | Set to 48000 Hz when targeting video or broadcast delivery |
| Undo history depth | 200 steps | Raise to 500 for long mix sessions; increases RAM use |
| Autosave interval | 10 minutes | Configurable to 2 to 60 minutes; backups land in Documents |
| Update channel | Stable | Optional Beta channel for Rack Extension compatibility testing |
| Render thread count | Auto (physical cores) | Pin manually when running heavy plugin chains alongside the rack |
| Telemetry | Off | Toggle under Preferences > Advanced; no session data sent when off |

## Engine Comparison

| Engine Mode | Latency (128 samples) | CPU Use at 32 tracks | Render Speed | Best For |
|-------------|----------------------|----------------------|--------------|----------|
| WASAPI Shared | ~22 ms | Low | Baseline | Casual editing, laptop speakers, no interface |
| WASAPI Exclusive | ~9 ms | Low | Baseline | Built-in audio with reduced mixing overhead |
| ASIO | ~3 ms | Moderate | Baseline | Tracking vocals or live instruments |
| Offline Render (helper) | N/A | High (all cores) | 2.8x realtime | Stem export and final bounce |
| Realtime Bounce | N/A | Moderate | 1.0x realtime | Verifying a mix with live plugin behavior |

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Toggle Play / Stop | `Space` |
| Toggle Record arm on selected track | `Ctrl+R` |
| Open Preferences | `Ctrl+,` |
| Toggle Rack front / back panel | `Tab` |
| Create new device in rack | `Ctrl+Shift+N` |
| Toggle pattern sequencer / arrangement view | `F5` |
| Quantize selected notes | `Ctrl+Q` |
| Bounce Mix to Audio | `Ctrl+B` |
| Toggle metronome | `C` |
| Open device browser | `Ctrl+F` |

## Command-Line Options

| Flag | Argument | Purpose |
|------|----------|---------|
| `--render` | `<project file>` | Runs an offline bounce of the given project without opening the GUI |
| `--format` | `wav` `aiff` `mp3` | Sets the output container for offline render |
| `--samplerate` | `44100` `48000` `96000` | Overrides project sample rate during render |
| `--bitdepth` | `16` `24` `32` | Sets output bit depth for WAV and AIFF |
| `--stems` | `none` `tracks` `buses` | Exports individual tracks or mixer buses instead of the master |
| `--license-refresh` | none | Re-validates the machine license token against the license server |
| `--plugin-scan` | `full` `incremental` | Rescans Rack Extensions and VST paths into the cache |
| `--loglevel` | `error` `info` `debug` | Sets verbosity for the helper log in `%LOCALAPPDATA%` |

```bash
reason-cli.exe --render "C:\Users\me\Documents\Reason Projects\mix.rns" --format wav --bitdepth 24 --stems tracks --loglevel info
```

| Exit Code | Meaning |
|-----------|---------|
| 0 | Render completed and files written |
| 2 | Project file missing or unreadable |
| 3 | License validation failed |
| 4 | Rack Extension or plugin failed to load |
| 5 | Output path not writable |

## Troubleshooting

### ASIO driver not listed in Preferences

The audio interface appears in Windows Device Manager but is absent from the Reason audio driver list, so only WASAPI modes are selectable.
1. Confirm the interface vendor's ASIO driver is installed at 64-bit, not the 32-bit package.
2. Close Reason, then delete `%LOCALAPPDATA%\Propellerhead Software\Reason\Cache\audio_cache.dat`.
3. Relaunch Reason and open Preferences > Audio; rescan the driver list.
4. If the interface is USB, move it off a shared hub to a root port before relaunching.

### Rack Extension shows as unlicensed after update

A previously working RE device loads with a demo banner or silent output following a Suite update.
1. Run `reason-cli.exe --license-refresh` from an elevated prompt.
2. Open the Rack Extension manager and re-authorize the affected device.
3. If using a shared `%PROGRAMDATA%` install, verify the current user has read access to the license folder.
4. Sign out and back into the Reason account inside the app to re-pull the entitlement list.

### Rendered stems drift out of sync with the mix

Individual stem WAVs are a few samples late against the master bounce, audible when stacked in another DAW.
1. Re-render with `--stems buses` instead of `tracks` to preserve bus-level latency compensation.
2. Disable look-ahead plugins on the master chain before rendering, then re-bounce.
3. Confirm the render sample rate matches the session rate; mismatched conversion shifts transients.
4. Check the helper log for plugin latency warnings and update any flagged Rack Extensions.

### Pattern sequencer plays but arrangement is silent

The transport advances and pattern lanes fire, yet the linear arrangement produces no audio on playback.
1. Verify no track is soloed in the arrangement mixer strip.
2. Check that the arrangement locator is not parked outside a region block.
3. Toggle `F5` to confirm pattern mode is not overriding arrangement playback.
4. Inspect the master bus for a muted or bypassed insert before the output.

## FAQ

### Can Reason 13 Suite host VST3 plugins alongside Rack Extensions?

Yes. VST3 instruments and effects load in the rack through the plugin host device, and Rack Extensions load in the same rack. Both report latency to the mixer for delay compensation. Plugin scanning runs automatically on first launch and can be forced with the `--plugin-scan` helper flag.

### Does the Suite tier unlock devices that the standard tier gates?

The Suite bundle includes the full instrument and effect roster at install time, so no separate Rack Extension purchase is required for those devices. Third-party Rack Extensions and external VSTs remain separate licenses. The device list is fixed at install and updates with each Suite point release.

### How do I move a project and its sound content to another Windows machine?

Copy the `.rns` project file together with any referenced sample folders, then re-point sample paths in the project's sample browser. Factory sound bank content must be installed on the target machine from the same Suite installer version. Rack Extension licenses re-authorize automatically once the target machine signs into the same Reason account.

## Notes

Reason, Reason 13 Suite, Rack Extension, and Propellerhead are trademarks of their respective owner. Windows 10 and Windows 11 are trademarks of Microsoft Corporation. This page documents the Suite channel build for Windows and is not an official vendor publication.