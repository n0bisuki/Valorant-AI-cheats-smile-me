# Valorant AI Cheats (smile-me)

A research project combining YOLOv5-based real-time object detection with triggerbot, aim assist, and silent aim features. Uses DXCam for fast screen capture and communicates with a microcontroller via serial for input simulation.

## Features

- YOLOv5 TensorRT model for real-time enemy detection
- Triggerbot — auto-fires when crosshair overlaps a detected target
- Aim Assist — smoothly nudges aim toward the nearest target while holding LMB
- Silent Aim — snaps aim to target silently via serial command
- Tkinter overlay HUD showing FPS, FOV, and feature states
- Hotkey toggles: `Alt` (triggerbot), `` ` `` (aim assist), `P` (silent aim), `↑/↓` (FOV adjustment)
- Arduino/serial-based input to avoid software-level detection

## Requirements

- Windows OS
- Python 3.x
- CUDA-capable GPU
- YOLOv5 + TensorRT engine (`best_new.engine`)
- Arduino or compatible serial device on `COM3`
- Libraries: `dxshot`, `torch`, `cv2`, `keyboard`, `pyserial`, `pywin32`, `tkinter`

---

## ⚠️ Disclaimer

> **This project is created strictly for educational purposes.**
>
> It is intended solely to explore how AI-based object detection, real-time screen capture, and serial communication can be combined from a research perspective — to understand how such systems work technically.
>
> **It is NOT intended to harm, exploit, cheat in, or disrupt any game, platform, or service.**
>
> The publisher accepts **no responsibility** for any consequences arising from the use or misuse of this software, including account bans or violations of any terms of service.
>
> **The publisher does not grant permission to anyone to use this software to harm any game or its community.**
>
> Use only for your own private research and learning.
