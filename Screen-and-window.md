# Screen and window

`src/capture/screen_capture.h`, `src/capture/screen_capture_win32.cpp`,
`src/capture/window_capture_win32.cpp`

Since 7.0. **Source → Picture source** takes a monitor or one program's window
instead of a card. Everything after the capture is the same: the passes, the
[recording](Recording), the [replay](Recording#replay), screenshots, the
camera. What is about a card, the video standard, the card input, HDR, is
hidden; the HDR tab with it.

![The Source tab with Screen as picture source: monitor, mouse pointer, preview, hide qBlank from the capture](https://raw.githubusercontent.com/NuclearMeltdown/qBlank/main/docs/shots/screen.png)

## Screen

DXGI Desktop Duplication, on a device of its own on the monitor's adapter.

- The duplication hands out the desktop's texture whenever something on it
  changed, and the pointer apart from it. Each picture is copied into a slot,
  the pointer drawn over it, and the slot published: **one copy on the GPU**,
  two tiny draws for the pointer.
- Three textures, shared with the renderer
  ([`SharedFrames`](Recording#hardware-encoders-no-readback)); the frame buffer
  only says which is newest. A renderer on another adapter gets RGB32 bytes
  instead, like a card's.
- A frame in which only the pointer moved brings no picture; the last one is
  kept and the pointer drawn again.
- Taken in the monitor's own pixels (qBlank is DPI aware) and in eight bits,
  which makes Windows bring an HDR desktop down.
- A monitor that is gone falls back to the primary one. One that changes size
  starts the capture anew.

## Window

Windows.Graphics.Capture through its ABI headers, on a device on the
renderer's adapter.

- The compositor hands each picture to a frame pool, whose handler only wakes
  the capture thread. That copies the part the program draws in into a slot:
  one copy on the GPU, like the screen's.
- **Covered** windows still come through, **minimised** ones do not.
- Kept in the config **by program and title**: a window is a new one each time
  the program starts. Not found, it takes that program's frontmost window,
  since a title moves on. A program not running is waited for, every few
  seconds, without a log line.
- A size change counts once the window has held it a moment; dragging the edge
  would otherwise restart the capture at every step.
- Newer systems leave out the pointer, the yellow frame and the rate limit.
- The list is what the taskbar shows: visible, not cloaked, not a tool window,
  with a title; never qBlank's own.

## Options

| Setting | Does |
|---|---|
| Include the mouse pointer | Drawn in, or not |
| Preview | Off, the window shows only resolution, frame rate and recording time, and redraws less often |
| Hide qBlank from the capture | Screen only, default on: `WDA_EXCLUDEFROMCAPTURE` keeps qBlank out of every capture, Remote Play and Remote Desktop included. Off, it shows there, and records itself when it stands on the captured screen. Windows 10 2004 and later |

![The panel with the preview off: Monitor 1, 2560 × 1440, 144 Hz, 5 fps, and Start recording, Screenshot, Show preview](https://raw.githubusercontent.com/NuclearMeltdown/qBlank/main/docs/shots/panel.png)

The frame rate there counts pictures that changed: a desktop at rest shows few.

Sound comes from **System sound without qBlank** in the
[recording sources](Audio#recording-sources).

## Exclusive fullscreen

Older games in exclusive fullscreen own the screen, and Windows shares that
picture with no capture. qBlank cannot get past it, so it says so:

- After **2 s** without a frame it asks `SHQueryUserNotificationState`. Silence
  alone says little: a desktop at rest sends nothing either.
- `QUNS_RUNNING_D3D_FULL_SCREEN` on the captured screen, or the window's program
  in front: a toast, *A game holds the picture in exclusive fullscreen*, and the
  advice to switch the game to windowed or borderless.
- Over once frames flow again. A stray one now and then does not count;
  Desktop Duplication lets the odd one through meanwhile.

Tested with F.E.A.R. 2. A hook into the game, as OBS's game capture does, is
not part of qBlank.

## Platforms

The header is neutral; the two `_win32.cpp` files are the platform's.
