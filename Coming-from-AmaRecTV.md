# Coming from AmaRecTV

For about a decade, if you wanted to *play* on a capture card rather than only
watch it, the answer on Windows was AmaRecTV. Its last release bundling a
recording codec was 3.10, in 2014. CapView covers the same ground, and this page
is for people arriving with AmaRecTV habits: where each thing went, what is
deliberately absent, and what to check in the first five minutes.

Nothing here is a criticism of AmaRecTV. It solved this problem first and solved
it well, and several of the decisions on this page are the same ones it made.

## The short version

The purpose is identical: take a DirectShow capture device, put it on screen
with as little delay as the hardware allows, and let you record it and hand it
to other programs. CapView measures **around 1 ms** from a frame arriving to the
present that hands it to the compositor on a StarTech PEXHDCAP60L at 1080p60 —
see [Latency](Latency) for what that number does and does not include.

Three things are genuinely different:

- **Recording goes through ffmpeg**, not through a codec of CapView's own.
- **The analogue video standard is found by measurement**, not chosen by you.
- **The composite picture is cleaned up in a shader**, which AmaRecTV left to
  the card.

Everything else is a rearrangement of things you already know.

## Where each thing went

| In AmaRecTV | In CapView |
|---|---|
| Choosing the capture device and its format | **Settings → Source**. See [Source and signal](Source-and-signal) |
| Setting the analogue standard (PAL / NTSC / SECAM) | Found and confirmed automatically; **Settings → Source** to override. See [Automatic video standard](Automatic-video-standard) |
| Deinterlacing options | **Settings → Picture**. Interlace is detected rather than declared. See [Deinterlacing](Deinterlacing) |
| Aspect ratio and cropping | **Settings → Picture**, plus automatic border detection on **F8**. See [Cropping and geometry](Cropping-and-geometry) |
| Scaling filter | **Settings → Picture**, five scalers plus sharpening. See [Scaling and sharpening](Scaling-and-sharpening) |
| Brightness / contrast / hue / saturation | **Settings → Picture**. In a shader, not on the card, and by default they touch the window only — see below |
| The audio buffer / delay slider | **Settings → Audio**. See [Audio](Audio) |
| Recording settings and the codec | **Settings → Recording** and **Settings → Encoder**. See [Recording](Recording) |
| Screenshots | **Settings → Recording** for format and folder. See [Screenshots](Screenshots) |
| The live output other programs could read | **CapView Virtual Camera**, switched on in **Settings → Recording**. See [Virtual camera](Virtual-camera) |
| The on-screen information display | The statistics overlay on **F1**. See [Latency](Latency) |
| Per-device profiles | **Settings → Profiles**. See [Configuration and profiles](Configuration-and-profiles) |
| Key bindings | **Settings → Keys**, all rebindable. See [Shortcuts](Shortcuts) |

## Recording is the real difference

AmaRecTV's recording was built around AMV4, its own codec: fast to encode,
light on the CPU of the day, and meant to be transcoded later in an editor. That
is a coherent design, and the reason it needed a codec of its own is that in
2014 there was not a good alternative that a small program could ship.

CapView does not ship a codec. It starts **ffmpeg as a separate child process**
and writes raw frames and raw audio into it over pipes. Practical consequences,
in the order you will notice them:

- **ffmpeg is not bundled.** CapView locates it, or fetches it from upstream
  on your say-so. It is never redistributed with CapView — the usual Windows
  builds contain x264 and x265 and are GPL licensed. See [ffmpeg](ffmpeg).
- **Hardware encoders are used where they exist** — NVENC, Quick Sync, AMF.
  Where AMV4 traded file size for CPU time, a modern GPU encoder gives you both.
  See [Encoder settings](Encoder-settings).
- **The audio clock is the master.** The writer thread holds the video rate
  against the audio clock, so a long recording does not drift. See
  [Recording](Recording).
- **The display path is never blocked.** If the encoder falls behind, frames
  are dropped from the recording, never from the screen. The screen is what you
  play on.
- **The file is cut when the source changes.** Switching a console from 50 Hz
  to 60 Hz mid-recording closes the file and opens a new one, because size and
  frame rate are fixed in the ffmpeg command line and cannot be renegotiated.

One habit worth unlearning: the picture sliders do **not** affect the recording
unless you tick the box that says so. Recording clean and grading afterwards
costs nothing; baked-in contrast clamps highlights to full scale and shadows to
zero, and no editor gets that back.

## The live output is the virtual camera

If you used AmaRecTV Live to get the picture into another program, the
equivalent is **CapView Virtual Camera**, and it is a DirectShow source filter
just as AmaRecTV's was. Switch it on in **Settings → Recording**; it then
appears in OBS, Discord and browsers.

Since 3.0 it hands the source over **1:1** — the source's own resolution at the
source's own frame rate — with the usual sizes offered behind that for consumers
that cannot take it. Two things to know, both covered at length on the
[Virtual camera](Virtual-camera) page:

- A program fixes its format when it opens the camera and keeps it as long as
  it holds it open. That is DirectShow's rule. After changing console standards,
  in OBS you disable and re-enable the device; in Discord you turn the camera off
  and on again. **Leave the resolution on automatic** — in OBS that is
  *Device Default*, not *Custom*.
- Packaged apps from the Microsoft Store cannot see it. That is the price of a
  camera that installs without administrator rights.

## What CapView does that AmaRecTV did not

These are the parts with no AmaRecTV counterpart, and they are the reason the
program exists rather than being a port:

- **The standard is measured, not chosen.** On lock a card reports only the line
  frequency, and PAL 60 and NTSC M are both 525/60 — the lock bit cannot tell
  them apart. CapView compares candidates on the live picture by how colourful
  it is and how neutral its shadows stay, and settles in about 6.3 seconds from
  a wrong standard to a confirmed right one. Press **F7** to run it by hand.
  [Automatic video standard](Automatic-video-standard).
- **Composite artefacts are filtered in a shader** — dot crawl, rainbow
  shimmer, noise, and the rolled-off top end — before deinterlacing, in source
  geometry. The [composite filter](The-composite-filter) page carries the
  measurements each threshold came from, including a filter that was measured
  and then *not* shipped.
- **The colour range is measured from the pixels** rather than read from the
  format, because decoders lie about it.
  [Colour range and matrix](Colour-range-and-matrix).
- **HDR sources are handled end to end** — PQ and HLG, tone mapping, and
  screenshots that keep the range as JPEG XR.
  [High dynamic range](High-dynamic-range).
- **One executable, about 2 MB, no installer**, and it updates itself.

## What CapView does not have

- **Scenes, overlays, compositing, streaming.** Not planned. Turn on the virtual
  camera and let OBS do it — that division of labour is the whole reason the
  camera exists.
- **A bundled recording codec.** You supply ffmpeg once, and CapView will fetch
  it for you.
- **A Japanese interface.** German and English; see [Translations](Translations)
  for why the strings sit inline and what a third language would cost.
- **Any capture backend but DirectShow.** Deliberate: older and
  semi-professional cards are frequently DirectShow only. On the development
  machine DirectShow enumerates five video devices where Media Foundation
  enumerates three.

## The first five minutes

1. **Do not set the video standard.** Let it find one. Watch the line in the
   picture that says what it is doing; it takes a few seconds. Override in
   **Settings → Source** only if it settles somewhere wrong, and press **F7**
   if the colours are wrong in a way no measurement would catch — grass in the
   wrong colour is still colour.
2. **Press F8** once there is a picture with content in it, to detect the
   borders.
3. **Check Settings → Picture.** The deinterlacer is detected; the sliders
   default to affecting the window only.
4. **Point Settings → Recording at ffmpeg**, or let it fetch one.
5. **Press F1** and look at the frame age. That number is the thing this program
   is for.
