<p align="center">
  <img src="docs/assets/hero-banner.png" alt="Glide — Turn your Mac trackpad edges into native hardware sliders" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/alexpumnea/Glide_public/releases/latest">
    <img src="https://img.shields.io/badge/download-latest%20release-3d9eff?style=flat-square" alt="Download Latest Release" />
  </a>
  <img src="https://img.shields.io/badge/platform-macOS%2013%2B%20(Apple%20Silicon)-1d2535?style=flat-square" alt="macOS 13+ Apple Silicon" />
  <img src="https://img.shields.io/badge/security-Hardened%20Runtime-42d980?style=flat-square" alt="Hardened Runtime" />
</p>

**Glide** is a lightweight, native macOS menu bar utility that transforms the edges and corners of your MacBook trackpad (and Magic Trackpad / Magic Mouse side zones) into invisible, hardware-style sliders and shortcut triggers.

> This repository hosts compiled **Glide** releases only. Download the latest `.dmg` or `.zip` from the [**Releases page**](https://github.com/alexpumnea/Glide_public/releases/latest).

---

## Interactive Demos

### Edge Sliders — Volume, Display Brightness & Keyboard Backlight

Slide along the right, left, or top bezel. Glide freezes and optionally hides your cursor so the pointer never drifts, emits configurable haptic ticks on every step, and shows either a floating Glass HUD or macOS's native HUD.

<p align="center">
  <img src="docs/assets/edge-sliders-demo.gif" alt="Animated demo of right, left, and top edge sliders with cursor lock and Glass HUD" width="840" />
</p>

### Bottom-Edge Media Scrubbing & Corner Double-Tap Actions

Drag horizontally along the bottom edge to scrub/seek through music or video with live timestamps, tap left/middle/right thirds for Previous / Play-Pause / Next, or double-tap any corner for quick actions.

<p align="center">
  <img src="docs/assets/media-scrub-and-corners.gif" alt="Animated demo of bottom edge media scrubbing and top-right corner double-tap mute" width="840" />
</p>

---

## Controls & Interface

<p align="center">
  <img src="docs/assets/edge-zones-map.png" alt="Map of Glide trackpad edge strips, corners, active area options, and Magic Mouse side zones" width="100%" />
</p>

<p align="center">
  <img src="docs/assets/popover-ui-preview.png" alt="Glide menu bar popover and floating Glass HUD variants" width="100%" />
</p>

### Highlights
- **4 customizable edges:** Volume, Display Brightness (built-in + external DDC/CI + BetterDisplay/MonitorControl yield), Keyboard Backlight, Media Scrub / Swipe-to-Skip.
- **4 corner double-tap actions:** Mute Sound, Mute Microphone, Play/Pause, Next/Previous Track, Mission Control, Show Desktop, Spotlight, Screenshot, Lock Screen, Sleep Display.
- **Configurable haptics:** Patterns (`Crisp Tick`, `Mechanical Detent`, `Double Tick`, `Soft Nudge`), engine selection, cadence, cooldown (`0–120 ms`), end-stop double-pulse at `0%` & `100%`, softer `⇧⌥` fine-mode ticks, and a live **Test** button.
- **Energy efficient:** On-demand `CGEventTap` (zero idle IPC), automatic suspension on display sleep/lock/pause, Low Power Mode adaptation, and zero background polling timers.
- **Privacy first:** Offline local app — no accounts, analytics, or network calls. Only pointer/scroll events are intercepted during active slides (never keystrokes).

---

## Requirements

- macOS 13 (Ventura) or later
- Apple Silicon (`arm64`)

---

## Installation

1. Download **`Glide-<version>-arm64.dmg`** (or **`Glide-<version>-arm64.zip`**) from [**Releases**](https://github.com/alexpumnea/Glide_public/releases/latest).
2. Drag **Glide.app** into your **Applications** folder.
3. Because builds are ad-hoc signed, clear the macOS Gatekeeper quarantine attribute on first launch if prompted:
   ```bash
   xattr -dr com.apple.quarantine /Applications/Glide.app
   open /Applications/Glide.app
   ```
4. Click the trackpad icon in your menu bar and click **Grant** on the **Accessibility Needed** banner to enable **System Settings → Privacy & Security → Accessibility**.
   *(Required for cursor locking during edge slides and posting synthetic media/shortcut keys.)*

You can verify downloaded files against the `SHA256SUMS.txt` attached to each release:

```bash
shasum -a 256 -c SHA256SUMS.txt
```
