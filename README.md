

https://github.com/user-attachments/assets/6d2d3681-78be-4c56-9031-7727a19ea6bc



# GRIDLOCK '02 (Windows)

New York City, fall 2002. Skate through Hell’s Kitchen, take a cab through Midtown, or cross the bridge into New Jersey. There are twelve jobs to play through and a whole city to explore between them.

<p align="center">
  <a href="hells-kitchen.jpg"><img src="hells-kitchen.jpg" width="49%" alt="Skating toward a block party in Hell’s Kitchen"></a>
  <a href="midtown.jpg"><img src="midtown.jpg" width="49%" alt="Driving a yellow cab through Midtown at dusk"></a>
</p>

This is a **Windows port** of [`OminousIndustries/gridlock-02`](https://github.com/OminousIndustries/gridlock-02) from Bijan Bowen’s Claude Opus 5.6 test. It generates the streets, vehicles, people, sound effects, and music at startup—no extra assets, DLLs, or third-party libraries required.

## Requirements

- **Windows 10 or 11 (64-bit)**
- A GPU and driver supporting **OpenGL 4.1 Core Profile** (standard NVIDIA, AMD, or Intel GPUs; not basic Remote Desktop)

## How to play

1. Download **`gridlock.exe`** from the [**Releases**](../../releases) page (or directly from this repo).
2. Double-click `gridlock.exe` to launch.

> **Note:** Because the executable is unsigned, Windows SmartScreen may show *"Windows protected your PC"* on first launch. Click **More info → Run anyway**.

Give it a moment on startup while it procedurally generates the city textures, fonts, and sound banks.

## First ride

Click inside the game window to lock mouse look, press **G** to grab your skateboard, **W** to push, and **Space** to ollie. Land a trick or wreck a car, then hit **Z** to watch the replay.

| Key | Action |
| --- | --- |
| WASD or arrow keys | Move or steer |
| Mouse | Look around *(click inside the window to lock the cursor)* |
| F | Get in or out of a vehicle |
| G | Get on or off the skateboard |
| Space | Jump, ollie, hop or use the handbrake |
| Shift | Sprint, manual or wheelie |
| E | Talk, buy something or answer the phone |
| M | Open the city map |
| Z | Replay the last trick, stunt or crash |
| B | Toggle music |
| Tab | Show all controls |
| Esc or P | Pause *(releases the cursor)* |
| F11 or Alt+Enter | Toggle borderless fullscreen |
| - / = (or Numpad - / +) | Turn master volume down / up |
| F8 | Mute / unmute audio |

## Saves and settings

- **Progress:** `%APPDATA%\GRIDLOCK 02\save.txt`
- **Master volume:** `%APPDATA%\GRIDLOCK 02\volume.txt`
