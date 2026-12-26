# Kamera Ayarlari

A small Windows tool that exposes the picture controls of a USB webcam — the ones the built-in Camera app hides — with
a live preview while you adjust them. It talks to the camera through DirectShow, so it works with any driver that
exposes those interfaces.

![Kamera Ayarlari](screenshot.png)

## Features

- Picture controls: brightness, contrast, saturation, hue, gamma, sharpness, white balance, backlight compensation, gain
- Camera controls: zoom, focus (auto / manual), exposure (auto / manual)
- Live preview with a resolution and frame-rate picker (e.g. 1280×720 MJPG at 30 fps)
- Per-device settings saved in `KameraAyarlari.ini`, keyed by the camera's device path
- `KameraAyarlari.exe /uygula` applies the saved settings without opening the window
- Dark UI following the Windows 10 / Windows 11 look

## Download

Grab **`KameraAyarlari.exe`** from the [Releases](https://github.com/mudoss/Kamera-Ayarlari/releases) page and run it.

## Notes

- The interface text of this app is Turkish.
- Windows privacy settings can block the camera for desktop apps: *Settings > Privacy > Camera*.
- If another program is using the camera, close it and try again.
- Only the compiled program is available — no source code is included.

## License

[MIT](LICENSE)
