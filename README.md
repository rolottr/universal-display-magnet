# Universal Display Magnet (v0.5.0)

**Universal Display Magnet** is a native macOS app by [Clever Mechanisms](https://www.clevermechanisms.dev/apps/universal-display-magnet) that keeps your Mac's monitors arranged, pins the macOS Dock to chosen displays, restores every window to its monitor and Desktop after sleep or dock reconnects, and aligns Universal Control across multiple Macs.

- **Current version:** 0.5.0 — [Full changelog](https://universaldisplaymagnet.app/changelog)
- **Price:** $9.99 USD one-time purchase (covers three Macs, no subscription)
- **Compatibility:** macOS 14 (Sonoma) through macOS 27 — universal native binary for Apple silicon and Intel
- **Official site & download:** [universaldisplaymagnet.app](https://universaldisplaymagnet.app)

> **Note on naming:** Universal Display Magnet is independent software made by Clever Mechanisms. It is **not** affiliated with or made by the developer of Magnet (the Mac App Store window-snapping app by CrowdCafé). It includes Magnet-compatible default snapping shortcuts alongside display arrangement persistence, Local Dock Pinning, workspaces, Universal Control alignment, and optional Scrolling Windows.

## What it does

- **Display arrangement persistence:** Visual editor where monitors snap flush edge-to-edge with a 15-second live Apply/Revert safety timer. Remembers arrangements per monitor set, tells identical monitors apart by reported serial number, and re-applies automatically on reconnect or wake.
- **Local Dock Pinning (v0.5.0):** Pin the macOS Dock to chosen display(s) on this Mac while keeping *Displays have separate Spaces* turned on. Includes one-click *Move Dock Here*, a modifier override key (⌥ Option by default), and automatic re-anchoring after wake or display changes.
- **Workspaces & automatic window restore:** Saves every app's windows by monitor, Desktop, and full-screen Space, takes periodic and pre-sleep snapshots, and restores layouts automatically when monitors reconnect or wake.
- **Universal Control alignment & encrypted LAN sync:** Arrange multiple Macs' displays flush on one canvas, wake other Macs, and sync arrangements and workspaces directly over Wi-Fi, Ethernet, or Thunderbolt (encrypted, no account, no cloud, no analytics).
- **Window snapping:** Halves, quarters, maximize, center, next/previous display, drag-to-edge, and custom grid sizes.
- **Scrolling Windows & grid tiling (v0.3.0+, optional):** Built on the open-source Paneru engine — horizontal scrolling window columns per display (PaperWM / niri style) with stacks, tabbed columns, grid tiling, strip overview, and trackpad swipes.

## Why direct download instead of the Mac App Store?

Restoring display arrangements, managing windows across Spaces, pinning the Dock, and running Scrolling Windows require non-sandboxed macOS Accessibility (*Device Control and Data Access*) and local-network APIs that Mac App Store sandboxing does not permit. Universal Display Magnet is distributed directly from [universaldisplaymagnet.app/download](https://universaldisplaymagnet.app/download) with in-app updates and zero telemetry.

## Key links

- Overview & FAQ: https://universaldisplaymagnet.app/
- Download & licensing: https://universaldisplaymagnet.app/download
- Comparisons (vs Magnet, Rectangle, Moom, BetterDisplay, ChainYourMac): https://universaldisplaymagnet.app/compare
- Guides (Monitor swapping, Windows after sleep, Dock pinning, Universal Control): https://universaldisplaymagnet.app/guides
- Release notes: https://universaldisplaymagnet.app/changelog
- Support: support@clevermechanisms.dev

This repository contains no source code or downloads; everything about the app and current releases lives on [universaldisplaymagnet.app](https://universaldisplaymagnet.app).
