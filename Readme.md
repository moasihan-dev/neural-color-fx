# Neural Color FX

**Neural Color FX** is a standalone, zero-injection GPU screen enhancer and low-latency overlay for Windows PC gaming—built for real-time color, HDR, AI depth shaders, and responsive input pacing without touching game files or anti-cheat.

> **Beta & Experimental Notice:** Neural Color FX is currently in **Beta**. Many features are still under active development and **may or may not remain in future releases**. Provided as-is for testing and feedback; all rights reserved.

> **Known Issue:** **G-Sync support is currently broken and should be avoided** for now.

## Key Features
- **Zero-Injection External Overlay:** Uses Windows Graphics Capture (WGC), DXGI Desktop Duplication, and DirectComposition/MPO—no proxy `.dll` files dropped into game folders.
- **Kinetic Reflex-2 (Frame Warp):** Low-latency camera reprojection driven by both **Raw Mouse (`WM_INPUT`)** and **XInput Controller** right-stick input, featuring **3D Strafe-Parallax** (`DepthTex` + strafe), **ADS Foveated Precision** (Right Mouse / Left Trigger), and **Kinetic De-Blur**.
- **AI Depth & HUD Masking:** Protects crosshairs, minimaps, and UI text while enhancing world lighting, contrast, and color.
- **HDR & Frame Pacing:** Supports SDR & HDR displays, Allow-Tearing (`VRR`), DirectComposition MPO, and NVIDIA Reflex pacing.

## Download & How to Use
1. Download the latest beta installer / `NeuralColor.exe` from [**Releases**](https://github.com/moasihan-dev/neural-color-fx/releases).
2. Run `NeuralColor.exe` *(Windows SmartScreen may show "More info → Run anyway" on unsigned beta builds)*.
3. Choose a capture mode at the top of the panel:
   - **DXGI (Mon)** / **WGC (Mon)**: Enhances your entire selected display.
   - **WGC (Game)**: Click **Grab** (or press `Ctrl + Alt + W` while in-game) to attach directly to your game window. *(Recommended when using in-game DLSS Frame Generation.)*
4. Adjust sliders or pick a preset; settings are saved automatically to `%APPDATA%\Neural Color.ini`.

## Default Hotkeys
*(All hotkeys can be rebound in the in-app Settings menu.)*

| Hotkey | Action |
| :--- | :--- |
| `Ctrl + Alt + O` | Toggle Enhancement ON / OFF |
| `Ctrl + Alt + W` | Grab / Attach to active game window |
| `Ctrl + Alt + M` | Switch capture mode (WGC / DXGI) |
| `Ctrl + Alt + B` | Before / After split-screen |
| `Ctrl + Alt + P` | Cycle presets |
| `Ctrl + Alt + H` | Toggle FPS HUD |
| `Ctrl + Alt + U` | Toggle Ultra AI |
| `Ctrl + Alt + G` | Toggle G-Sync *(currently broken — avoid using)* |
| `Ctrl + Alt + N` | Cycle monitor |
| `Ctrl + Alt + V` | Toggle status banner |
| `Ctrl + Alt + Q` | Quit Neural Color |

## Requirements
- Windows 10 (version 2004+) or Windows 11 (64-bit)
- DirectX 11 compatible GPU

*Built by [@moasihan-dev](https://github.com/moasihan-dev).*
