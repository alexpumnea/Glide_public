<p align="center">
  <img src="docs/assets/hero-banner.png" alt="Glide v0.1 — Turn your Mac trackpad edges into native hardware sliders" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-0.1-3d9eff?style=flat-square" alt="Version 0.1" />
  <img src="https://img.shields.io/badge/platform-macOS%2013%2B%20(Apple%20Silicon)-1d2535?style=flat-square" alt="macOS 13+ Apple Silicon" />
  <img src="https://img.shields.io/badge/built%20with-Swift%20%26%20SwiftUI-f05138?style=flat-square" alt="Swift & SwiftUI" />
  <img src="https://img.shields.io/badge/security-Hardened%20Runtime-42d980?style=flat-square" alt="Hardened Runtime" />
  <a href="https://github.com/alexpumnea/Glide_public/releases/latest">
    <img src="https://img.shields.io/badge/Download-Latest%20Release-2ea043?style=flat-square&logo=apple&logoColor=white" alt="Download Latest Release" />
  </a>
</p>

**Glide** is a lightweight, native macOS menu bar utility written in Swift and SwiftUI (with zero external dependencies) that transforms the outer edges and corners of Apple pointing surfaces into invisible, hardware-style sliders and shortcut triggers.

---

## Contents

- [Interactive Demos](#interactive-demos)
- [Gesture & Control Reference](#gesture--control-reference)
- [Menu Bar Interface & HUD](#menu-bar-interface--hud)
- [Architecture & macOS Internals](#architecture--macos-internals)
- [Security & Privacy](#security--privacy)
- [Download & Installation](#download--installation)
- [Diagnostics & Verification](#diagnostics--verification)
- [Release Notes](#release-notes)

---

## Interactive Demos

### Edge Sliders — Volume, Display Brightness & Keyboard Backlight

Slide a single finger along the right, left, or top bezel. Glide freezes and optionally hides your cursor so the pointer never drifts, emits a subtle haptic tick under your finger for each step, and displays either the floating Glass HUD or macOS's native HUD.

<p align="center">
  <img src="docs/assets/edge-sliders-demo.gif" alt="Animated demo of right, left, and top edge sliders with cursor lock and Glass HUD" width="840" />
</p>

### Bottom-Edge Media Scrubbing & Corner Double-Tap Actions

Drag horizontally along the bottom edge to scrub/seek through the active track or video with live timestamps, tap the left/middle/right thirds for Previous / Play-Pause / Next, or double-tap any corner for quick system shortcuts.

<p align="center">
  <img src="docs/assets/media-scrub-and-corners.gif" alt="Animated demo of bottom edge media scrubbing and top-right corner double-tap mute" width="840" />
</p>

---

## Gesture & Control Reference

<p align="center">
  <img src="docs/assets/edge-zones-map.png" alt="Annotated map of Glide trackpad edge strips, corners, active area options, and Magic Mouse side zones" width="100%" />
</p>

### Default Edge Controls

| Zone | Default Action | Customization |
|---|---|---|
| **Right Edge** | System Volume (slide up/down) | Reassignable (Volume, Brightness, Keyboard Backlight, Media Control, Disabled); one-click **Swap Left / Right** |
| **Left Edge** | Display Brightness (slide up/down) | Built-in via `DisplayServices`, external via EDID-matched DDC/CI or BetterDisplay / MonitorControl |
| **Top Edge** | Keyboard Backlight (slide left/right) | Uses `CoreBrightness` (`KeyboardBrightnessClient`) or `NX_KEYTYPE` media keys |
| **Bottom Edge** | Media Scrub & 3-Zone Tap | Choose **Scrub & 3-Zone Tap** (drag to seek; tap left/mid/right for Prev / Play-Pause / Next) or **Swipe to Skip**; 3-zone taps can be disabled independently |

### Corner Double-Tap Actions

Double-tap within `0.35s` (and `0.08` normalized distance) in any corner to fire one of 11 configurable actions (default: **Top Right → Mute Sound**):

| Action | Behavior |
|---|---|
| `Mute Sound` | Toggles default CoreAudio output mute (or posts `NX_KEYTYPE_MUTE` in Native HUD mode) |
| `Mute Microphone` | Toggles default CoreAudio input mute (with input volume scalar fallback) |
| `Play / Pause`, `Next Track`, `Previous Track` | Dispatches via `MediaRemote`, opt-in AppleScript, or media key |
| `Mission Control` / `Show Desktop` | Uses `CoreDockSendNotification` (with `open -a "Mission Control"` fallback) |
| `Spotlight` / `Screenshot` | Posts `⌘Space` / `⌘⇧4` (blocked automatically when Secure Input is active) |
| `Lock Screen` | Calls `SACLockScreenImmediate` (with `⌃⌘Q` Secure Input-gated fallback) |
| `Sleep Display` | Runs `/usr/bin/pmset displaysleepnow` |

### Precision, Ergonomics & Supported Devices

- **Fine control:** Hold `Shift + Option (⇧⌥)` while sliding for quarter-step increments (or enable **Always use fine quarter-steps** in the **Feel** tab).
- **Active Area:** Restrict vertical side strips to `Whole edge`, `Bottom 3/4`, `Bottom half`, or `Bottom quarter`.
- **Edge Width & Sensitivity:** Adjustable from `4%–14%` width and `0.5×–2.0×` sensitivity.
- **Modifier Gate:** Optionally require holding `Fn`, `Option (⌥)`, `Control (⌃)`, or `Command (⌘)` before edge gestures engage.
- **Magic Mouse:** Supports left and right side zones (automatically widened to ≥14% for comfortable sliding); top, bottom, and corner zones are disabled on Magic Mouse. Toggleable in the **Feel** tab.

---

## Menu Bar Interface & HUD

<p align="center">
  <img src="docs/assets/popover-ui-preview.png" alt="Glide v0.1 menu bar popover showing General tab, Live Trackpad Visualizer, and three floating Glass HUD variants" width="100%" />
</p>

- **Default `General` Tab:** Opens directly to display DDC controls, BetterDisplay/MonitorControl yield toggle, **Rescan Devices & Displays**, **Energy Efficiency** controls (**On-demand cursor tap (0 idle IPC)**, **Suspend sensors on sleep / lock / pause**, **Adapt automatically in Low Power Mode**, and a live **Low Power Mode** status badge), **Launch at Login** (`SMAppService.mainApp`), **Diagnostics…**, **Reset Defaults**, and **Quit Glide** — with the version badge (`v0.1`) in the header and build details in the footer.
- **Live Trackpad Visualizer:** Renders your active edge strips, corner dots, and real-time finger contact points only while the popover is open (zero idle overhead when closed).
- **Other Tabs:**
  - **Edges:** Configure all 4 edges, swap left/right, bottom-edge mode & 3-zone tap toggle, active area, width, and sensitivity.
  - **Corners:** Assign double-tap actions to Top Left, Top Right, Bottom Left, and Bottom Right.
  - **Feel:** Configurable haptics — strength (`Off`, `Light`, `Medium`, `Strong`) with a live **Test** button, pattern (`Crisp Tick`, `Mechanical Detent`, `Double Tick`, `Soft Nudge`), engine backend (`Auto`, `Taptic Actuator Only`, `AppKit Haptics Only`), tick cadence (`Every step`, `Every 2 steps`, `Every 4 steps`), cooldown (`0–120 ms`), end-stop double-pulse bump at `0%` & `100%`, softer `⇧⌥` fine-mode ticks, and per-trigger toggles for edge sliders, media scrubbing/playback, and corner double-taps — plus HUD style (`Glass Pill` or `Native macOS`), modifier gate, fine-step lock, cursor lock/hide, Magic Mouse toggle, and opt-in AppleScript media fallback.
  - **Apps:** One-hour pause, frontmost app exclusion button, excluded bundle ID list, and running app picker.
- **Right-Click Menu Bar Icon:** Quick access to *Pause in "\<App\>"*, *Pause for 1 Hour*, *Resume Now*, *Open Settings…*, and *Quit Glide*. The menu bar icon dims automatically while paused, excluded, or disabled.
- **HUD Styles:** Choose **Glass Pill** (`NSVisualEffectView` non-activating `NSPanel` for Level, Media Scrubber, and Toggle Badges) or **Native macOS** (`NX_KEYTYPE` media key overlays).

---

## Architecture & macOS Internals

<p align="center">
  <img src="docs/assets/architecture-state-machine.png" alt="Glide 5-state gesture engine and threading architecture diagram" width="100%" />
</p>

- **5-State Disambiguation Engine (`GlideCore`):** `Idle → Candidate → Sliding ↔ Lost → Spent`.
  - Rejects multi-finger touches (2+ fingers) so scrolling, pinching, and macOS gestures are never hijacked.
  - Rejects resting palms (`majorAxis > 22` or `zTotal > 180` when populated by the sensor) and inward drags away from the edge strip.
  - `0.09s` bezel drop-out grace period (`Lost`) keeps slides smooth across brief edge disconnects.
  - `0.35s` watchdog timer guarantees cursor freeze/hide state can never get stuck.
- **Zero Blocking on the HID Thread:** Only `EventTapManager.setFrozen(...)` executes synchronously on the `MultitouchSupport` callback thread; DDC I2C I/O, haptics, media calls, AppleScript, and HUD updates run asynchronously on a dedicated serial queue (`com.local.glide.actions`).
- **C ABI Struct Accuracy (`CMultitouch`):** Defines the exact 96-byte `MTTouch` layout verified at compile time with `_Static_assert` and covered by unit tests.
- **Defensive Dynamic Loading (`dlopen`/`dlsym`):** Never hard-links private Apple frameworks (`MultitouchSupport`, `MTActuator*`, `DisplayServices`, `CoreBrightness`, `IOAVService`, `MediaRemote`, `CoreDockSendNotification`, `SACLockScreenImmediate`), so missing symbols degrade gracefully instead of crashing.
- **Multi-Monitor EDID DDC/CI:** Reads `DisplayAttributes` / `ProductAttributes` from `DCPAVServiceProxy` parents in IORegistry and matches external displays by `(vendorID, productID, serialNumber)` → `(vendorID, productID)` → fallback index, with 25ms write throttling (50ms in Low Power Mode) and automatic reconfiguration refresh (`CGDisplayRegisterReconfigurationCallback`).
- **Energy Efficiency:** Keeps the `CGEventTap` disarmed on demand when not actively sliding (zero idle Mach IPC during normal mousing), runs zero idle polling timers, automatically suspends `MultitouchSupport` streaming and closes `MTActuator` handles on display sleep, screen lock, pause, or disable, and adapts automatically in Low Power Mode (relaxing DDC writes to 50ms, skipping HUD fade animations, capping haptic cadence and interval, and lowering Live Trackpad Visualizer refresh rate to ≤15 FPS).
- **Hot-Plug & BetterDisplay Sync:** Listens to IOKit `AppleMultitouchDevice` attach/terminate notifications (debounced `0.8s`), wake-from-sleep events, and BetterDisplay distributed OSD notifications when yielding.
- **Media Control Layers:** Uses `MediaRemote` first, optional opt-in AppleScript for Music, Spotify, Safari, Chrome, Brave, and Arc HTML5 video/audio, and Secure Input-gated `←`/`→` browser seek fallback when metadata isn't exposed.

---

## Security & Privacy

- **Hardened Runtime:** Signed with `--options runtime` and minimal `Glide.entitlements` (`com.apple.security.automation.apple-events = true` only; no `allow-dyld-environment-variables`, no `disable-library-validation`).
- **No Keylogging:** `EventTapManager` taps only pointer/scroll event masks (`mouseMoved`, `*MouseDragged`, `scrollWheel`) — never keyboard events.
- **Secure Input Respect:** Checks `IsSecureEventInputEnabled()` (`Carbon.HIToolbox`) before injecting synthetic key combos (`⌘Space`, `⌘⇧4`, `⌃⌘Q`, or browser arrow-key seek).
- **Least-Privilege Automation:** AppleScript media fallback defaults to **off** so macOS never prompts for Automation permissions unless you opt in.
- **Runtime ObjC Signature Checks:** Verifies `KeyboardBrightnessClient` selector arity, return type, and argument encodings via Objective-C runtime metadata before calling function pointers.
- **Zero Telemetry / Network:** Completely offline local macOS app — no analytics, accounts, or background network connections.

---

## Download & Installation

### Requirements
- macOS 13 (Ventura) or later on Apple Silicon (`arm64`)

### Install from Releases

Download the latest compiled release from **[GitHub Releases](https://github.com/alexpumnea/Glide_public/releases/latest)**:

- **DMG:** Open the downloaded `.dmg` and drag **Glide.app** into `/Applications`.
- **ZIP:** Unzip the downloaded archive and move **Glide.app** into `/Applications`.

### First-Launch Gatekeeper Note

Because public release builds are ad-hoc signed rather than notarized with a paid Apple Developer ID, macOS may block the first launch with an unidentified developer warning. After copying `Glide.app` to `/Applications`, clear the quarantine attribute in Terminal (or right-click **Glide.app → Open**):

```bash
xattr -dr com.apple.quarantine /Applications/Glide.app
```

### First-Run Setup

1. Launch **Glide**: `open /Applications/Glide.app`.
2. Click the trackpad icon in the menu bar and select **Grant** on the **Accessibility Needed** banner to enable **System Settings → Privacy & Security → Accessibility**.

---

## Diagnostics & Verification

### Verify Download Checksums

Download `SHA256SUMS.txt` alongside your `.dmg` or `.zip` from the release page, then run:

```bash
shasum -a 256 -c SHA256SUMS.txt
```

### CLI Self-Test

Inspect runtime diagnostics (version, Hardened Runtime flag, `MTTouch` ABI size, Secure Input, energy state, loaded frameworks, and detected devices) directly from Terminal:

```bash
/Applications/Glide.app/Contents/MacOS/Glide --self-test
```

You can also view the live diagnostics report inside the app via **General → Diagnostics…** (with a one-click **Copy JSON** button).

---

## Release Notes

### v0.1 (`build 1`) — Initial Beta
- Complete native Swift/SwiftUI implementation of Glide with single-source-of-truth `AppVersion` (`0.1`).
- 4-edge gesture sliders (Volume, Display Brightness, Keyboard Backlight, Media Scrub / Swipe-to-Skip), 3-zone bottom taps (with independent toggle), and 4 corner double-tap triggers (11 actions).
- Magic Mouse side-zone support, `⇧⌥` quarter-step precision, modifier gating, and configurable active strip height/width/sensitivity.
- Hardened Runtime code signing, Secure Input gating, opt-in AppleScript fallback, runtime ObjC signature checks, off-HID-thread serial action queue, EDID multi-monitor DDC/CI matching, BetterDisplay OSD sync, and HID/display hot-plug monitoring.
- Configurable haptic feedback suite (`HapticsConfig` & `HapticPlanner`): 4 actuation patterns, backend selection, cadence (`1 / 2 / 4` steps), `0–120 ms` cooldown, `0%` / `100%` double-pulse end-stop bumps, softer `⇧⌥` fine-mode ticks, media scrub/playback & corner toggles, and live **Test** preview.
- Energy efficiency suite (`EnergyConfig` & `EnergyPolicy`): on-demand `CGEventTap` (zero idle IPC), zero idle polling timers, automatic sensor suspension on display sleep/screen lock/pause, and automatic Low Power Mode adaptation.
- Menu bar popover with **General** as default tab, Live Trackpad Visualizer, **Apps** exclusion manager, right-click quick pause menu, floating Glass HUD, programmatic multi-resolution `AppIcon.icns`, and in-app **Diagnostics…** sheet.
