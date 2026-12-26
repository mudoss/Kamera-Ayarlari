# Kamera Ayarları (Camera Settings)

**Kamera Ayarları** is a small Windows tool that exposes the picture controls of a USB webcam — the ones Windows'
built-in Camera app hides — with a live preview so you can see the result while you adjust it.

It talks to the camera through DirectShow (`IAMVideoProcAmp`, `IAMCameraControl`, `IAMStreamConfig`), so it works
with any driver that exposes those interfaces.

![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-0078D4)
![.NET](https://img.shields.io/badge/.NET%20Framework-4.x-512BD4)
![License](https://img.shields.io/badge/license-MIT-green)

## Screenshot

![Kamera Ayarlari](screenshot.png)

## Features

- **Picture controls** — brightness, contrast, saturation, hue, gamma, sharpness, white balance (automatic or
  manual), backlight compensation, gain.
- **Camera controls** — zoom, focus (automatic or manual), exposure (automatic or manual).
- **Live preview** from the selected camera, with a resolution / frame-rate picker (e.g. 1280×720 MJPG at 30 fps).
- **Per-device settings** — values are saved in `KameraAyarlari.ini` next to the program, keyed by the camera's
  device path, so each camera keeps its own profile.
- **One-shot apply from the command line** — `KameraAyarlari.exe /uygula` applies the saved settings without
  opening the window (handy for a scheduled task or a shortcut).
- **Dark UI** with sliders and switches that follow the Windows 10 / Windows 11 look.

## Requirements

- Windows 10 or Windows 11
- A USB / integrated camera whose driver exposes the DirectShow camera interfaces
- .NET Framework 4.x (preinstalled)

## Download

Grab **`Kamera Ayarları.zip`** (contains `Kamera Ayarları.exe`) from the
[Releases](https://github.com/mudoss/Kamera-Ayarlari/releases) page, extract it and run the EXE.

## Notes

- The interface text of this app is Turkish.
- Windows 10/11 privacy settings can block the camera for desktop apps: *Settings > Privacy > Camera*.
- If the camera is already in use by another program (Teams, Camera app, a browser), Windows may not allow the
  settings to be changed; close the other app and try again.
- Only the compiled program is available for this app — no source code is included in this repository.
- Independent project; not affiliated with Microsoft.

## License

[MIT](LICENSE) — free to use, modify and redistribute.
