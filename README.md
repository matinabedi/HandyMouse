# HandyMouse

**Touchless trackpad control for macOS — powered entirely on-device by your webcam.**

Move the cursor, click, double-click, right-click, drag & drop, scroll in 2D, switch macOS Mission Control Desktops, and smoothly pinch-to-zoom without touching a mouse or trackpad.

**[Download for macOS (Apple Silicon — v0.2.0)](https://github.com/matinabedi/HandyMouse/releases/latest)**

---

## Compatibility & Privacy

- **macOS 12.0 or later** on **Apple Silicon (M1 / M2 / M3 / M4)**
- Built-in FaceTime HD camera or external USB webcam
- **100% Private & Offline Processing:** All hand tracking runs locally on your Mac. Zero video frames are ever recorded, stored, or uploaded anywhere.

---

## Interactive First-Run Tutorial

New to HandyMouse? On your first launch, an **8-step Interactive Guide** walks you through every gesture with live animated vector hand cards and hands-on practice arenas so you can master pointing, clicking, dragging, clutching, scrolling, Desktop switching, and two-hand zooming in about a minute.

You can reopen the guide anytime from:
- **Menu Bar Icon -> Interactive Tutorial...**
- **Settings -> Gestures Guide -> Start Interactive Tutorial**

---

## Supported Gestures

| Animation | Gesture | Action | How It Works |
| :---: | :--- | :--- | :--- |
| <img src="docs/gestures/move.gif" width="156" alt="Move Cursor"> | **Index Point** | Move Cursor | Raise your index finger and glide your hand smoothly. |
| <img src="docs/gestures/left_click.gif" width="156" alt="Left-Click and Double-Click"> | **Index + Thumb Tap** | Left-Click & Double-Click | Tap thumb and index fingertips together once, or twice quickly. |
| <img src="docs/gestures/right_click.gif" width="156" alt="Right-Click"> | **Middle + Thumb Tap** | Right-Click | Keep your index finger raised while tapping middle finger to thumb. |
| <img src="docs/gestures/drag_drop.gif" width="156" alt="Drag and Drop"> | **Index + Thumb Hold** | Drag & Drop | Pinch and hold thumb and index for `0.45s`, drag across the screen, then release. |
| <img src="docs/gestures/fist_clutch.gif" width="156" alt="Fist Clutch and Pause"> | **Closed Fist** | Clutch & Pause | Close your fist to reposition your hand without moving the cursor; hold still `1.2s` to Pause/Resume. |
| <img src="docs/gestures/scroll_2d.gif" width="156" alt="2D Scroll"> | **Open 5-Finger Palm** | 2D Scroll | Raise all 5 fingers and glide vertically or horizontally to scroll cleanly. |
| <img src="docs/gestures/space_switch.gif" width="156" alt="Switch macOS Desktops"> | **Rock-On** | Switch macOS Desktops | Extend index and pinky fingers and swipe left or right to switch Mission Control Spaces. |
| <img src="docs/gestures/two_hand_zoom.gif" width="156" alt="2-Hand Zoom"> | **Both Hands Pinch** | Pinch Zoom | Pinch thumb and index on both hands; pull apart to zoom in, bring closer to zoom out. |

---

## 3-Step Install Guide

1. **Install the App**
   Download **`HandyMouse-v0.2.0-macOS-arm64.zip`**, double-click to unzip it, and drag **`HandyMouse.app`** into your **`/Applications`** folder.

2. **One-Time macOS Gatekeeper Approval**
   This independent release is ad-hoc signed rather than notarized with a paid Apple Developer ID certificate. Run this single Terminal command once so macOS allows the app to launch:
   ```bash
   xattr -cr /Applications/HandyMouse.app
   open /Applications/HandyMouse.app
   ```

3. **Grant macOS Permissions**
   - **Camera:** Click **Allow** when macOS asks for camera access.
   - **Accessibility:** Open **System Settings -> Privacy & Security -> Accessibility** and toggle **HandyMouse** on so it can move the cursor, click, scroll, switch Desktops, and zoom.

---

## Verify Download (SHA-256)

Download both `HandyMouse-v0.2.0-macOS-arm64.zip` and `SHA256SUMS.txt` into the same folder and verify checksum integrity:

```bash
shasum -a 256 -c SHA256SUMS.txt
```

Expected SHA-256 for `HandyMouse-v0.2.0-macOS-arm64.zip`:
```text
2b23346f36f86fc58c7394caae828ac01f5d16d324f9635bb67031edee517efb
```

---

## Feedback & Bug Reports

Spotted a bug or want to share feedback on macOS compatibility? Please open an issue on **[GitHub Issues](https://github.com/matinabedi/HandyMouse/issues)**.
