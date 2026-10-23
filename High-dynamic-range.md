# High dynamic range

`src/render/shaders.h`, `src/render/video_renderer.cpp`, `src/render/display_win32.cpp`,
`src/render/display_vulkan.cpp`

![The HDR tab](https://raw.githubusercontent.com/NuclearMeltdown/qBlank/main/docs/settings-hdr.png)

HDR has a tab of its own rather than a section under Display, because it is not
a display setting. Its source curve belongs to the card, its tone mapping to the
screen, and three of its switches decide what the recorder, the screenshots and
the virtual camera write.

## Reading the source

A card that can carry HDR sends **P010** or **P016** — ten or sixteen bits of
luma per sample rather than eight — encoded against one of two curves.

### P010 unpacking

P010 puts ten bits in the *top* of a sixteen bit word, so the bottom six are
zero. That means a full-scale sample reads 65472 rather than 65535, and a naive
divide by 65535 is short by 0.1 %. `VideoRenderer::Draw()` compensates:

```cpp
cb.pixelScale = (kind_ == FormatKind::P010 && tenBitContainer_) ? 65535.0f / 65472.0f : 1.0f;
```

Up to 5.2.0 the clean pass had two fetches, one for earlier frames and one for
the current frame, and only the first knew P010. The second read it as planar
4:2:0, U from the first channel of the chroma plane and V from a third plane
P010 does not have, so every picture from a ten or sixteen bit card came out in
the wrong colours. Since then both read the interleaved chroma plane the way
NV12 does and apply `pixelScale`.

### The two curves

**PQ** (SMPTE ST 2084, what HDR10 uses) states outright how many nits a code
means, from nothing up to ten thousand:

```hlsl
float PqToNits(float e) {
  float p = pow(saturate(e), 1.0 / kPqM2);
  return 10000.0 * pow(max(p - kPqC1, 0.0) / max(kPqC2 - kPqC3 * p, 1e-6), 1.0 / kPqM1);
}
```

**HLG** (BT.2100) states it relative to whatever the display can manage:

```hlsl
float HlgToScene(float e) {
  const float a = 0.17883277, b = 0.28466892, c = 0.55991073;
  return e <= 0.5 ? (e * e) / 3.0 : (exp((e - c) / a) + b) / 12.0;
}
```

and needs a system gamma applied on top, which in `kCleanPS` is 1.2 against the
luminance of the pixel plus a scale to that display's reference white:

```hlsl
rgb *= pow(luma, 0.2);      // system gamma 1.2 applied to luminance
rgb *= 1000.0 / 203.0;      // reference white of that display, in paper whites
```

Either way the picture ends up as **linear light with 1.0 meaning diffuse
white**. Anything above 1.0 is a highlight, which is the whole point.

The maths was checked against the standards before it was written: PQ 0.5 comes
out at 92.246 nits where ST.2084 says 92.245, and HLG lands exactly on its three
defined points.

### Gamut

BT.2020 primaries are brought back to BT.709 through XYZ at D65:

```hlsl
float3 Bt2020ToBt709(float3 c) {
  return float3(dot(c, float3( 1.660491, -0.587641, -0.072850)),
                dot(c, float3(-0.124550,  1.132900, -0.008349)),
                dot(c, float3(-0.018151, -0.100579,  1.118730)));
}
```

Components can come out **negative**, and are deliberately not clamped here.
BT.2020 holds colours BT.709 cannot name; clamping at this point would turn a
deep green into a flat one. That is left to the end of the pipeline.

### Which curve is in use

Normally read from the media type — the driver puts it in `DXVA_ExtendedFormat`,
where transfer function 15 is PQ and 16 is HLG. Most cards put nothing there at
all, so it can be set by hand in the HDR tab. `SetHdrInput(Transfer, bool wideGamut)`
is told rather than guessing.

Note that the transfer is kept apart from the pixel format: a card can send eight
bit PQ, and ten bit says nothing about HDR on its own.

### Screen and window

Since 7.1 an HDR desktop comes as linear half floats (`Transfer::Linear`), with
Windows' SDR white and the monitor's peak; the card's curve, paper white and
source peak do not apply. An ordinary screen shows the desktop's white as white
and clips above, rather than tone mapping it. See
[Screen and window](Screen-and-window#hdr).

## The intermediate buffer

`EnsureIntermediate()` allocates `R16G16B16A16_FLOAT` when the source is HDR and
`R8G8B8A8_UNORM` otherwise.

This was a real bug rather than a design note: the intermediate was fixed at
`R8G8B8A8_UNORM`, so the entire HDR pipeline was being quantised to eight bits
and clipped at 1.0 between pass 2 and pass 3, and the highlights the whole
exercise exists for were gone before tone mapping ever saw them.

## Getting it onto a screen

What happens next depends on the **screen**, not the source.

### An ordinary screen: BT.2390 tone mapping

```hlsl
float3 ToneMapToSdr(float3 rgb) {
  float luma = dot(rgb, float3(0.2126, 0.7152, 0.0722));
  float scale  = NitsToPq(gSourcePeak);
  float e      = NitsToPq(luma * gPaperWhite) / scale;
  float maxLum = NitsToPq(gDisplayPeak) / scale;
  float mapped = PqToNits(saturate(Bt2390Knee(saturate(e), saturate(maxLum)) * scale));
  return rgb * (mapped / gDisplayPeak) / luma;
}
```

Two decisions here:

**Done in the PQ domain.** PQ is roughly perceptually even, and that is where a
knee belongs. A knee applied to linear light spends almost all of its travel on
the top stop.

**Brightness is mapped and colour carried along**, rather than running the curve
per channel. Per channel pulls saturated highlights towards white, which is how
a sunset turns into a smear.

The curve itself is BT.2390's:

```hlsl
float Bt2390Knee(float e, float maxLum) {
  float ks = 1.5 * maxLum - 0.5;    // where the straight part gives way
  if (e < ks) return e;
  …Hermite spline…
}
```

Straight below the knee, so ordinary content passes through untouched; a Hermite
spline above it, so highlights compress instead of clipping to a flat white.

### An HDR screen: scRGB

`SetHdrOutput()` switches the swap chain to
`DXGI_FORMAT_R16G16B16A16_FLOAT` with `DXGI_COLOR_SPACE_RGB_FULL_G10_NONE_P709`
— half float, linear, **1.0 fixed at eighty nits by definition**. On Vulkan it is
`R16G16B16A16_SFLOAT` with `EXTENDED_SRGB_LINEAR`, the same scRGB. Highlights
simply carry on past one; the only work in the shader is a scale.

`RefreshDisplayCapability()` asks the output's `DXGI_OUTPUT_DESC1` whether the
monitor the window is on is actually in HDR mode, and what its peak luminance is
(`gDisplayPeak`).

> **Untested.** The scRGB output path has never been run against a real HDR
> monitor. The maths is checked against the standards and the SDR path is
> verified, but this branch is unproven on hardware.

### The interface in linear light

`kUiCompositePS`, pass 4, and only when the swap chain is scRGB.

ImGui writes ordinary sRGB bytes. Handing those to a linear target shows them far
too bright — sRGB 0.5 is linear 0.21, and every grey in the interface would be
wrong by that much. So `BeginUiLayer()` redirects the interface into a buffer of
its own, and `CompositeUiLayer()` converts it once on the way back over the
picture.

What arrives is **premultiplied**: ImGui blends over a transparent buffer, which
leaves colour already multiplied by coverage. It has to be undone before the
curve and redone after, because a curve applied to a premultiplied colour is not
the same thing at all — half-covered black text would come out grey.

Both functions do nothing in SDR.

## The two settings worth understanding

**Paper white** is how bright ordinary white comes out. 203 nits is what BT.2408
recommends and what most material is graded against.

**Source peak** is how bright the source gets at its brightest — and DirectShow
carries no mastering metadata anywhere, so there is nothing to read it from. It
matters more than it sounds: assume 10000 where the content only reaches 1000 and
paper white lands at **63 instead of 88** out of 100 nits on an ordinary screen,
darkening everything. 1000 is the default because that is where consoles sit.

## What each output writes

By default recording, screenshots and the virtual camera get the **tone mapped**
picture — not the linear light the display path works in, and not what an HDR
screen is being sent.

That distinction matters. A recording made while watching on an HDR monitor
should still be a recording anyone can play, so the mapping to an ordinary screen
is done for them separately (`EnsureSdrCopy()` / `RenderSdrCopy()`) rather than
borrowed from whatever the display happens to be doing. Sharpening is left out of
it, being a property of viewing rather than of the picture.

Each of the three can be told to keep the range instead:

| | What it writes | What it needs at the other end |
|---|---|---|
| Recording | ten bit YUV (4:2:0, or 4:4:4 where the encoder can), PQ, BT.2020, with `smpte2084` and `bt2020nc` in the file | an encoder that does ten bits — usual for HEVC and AV1, rare for H.264 — and a player that reads PQ |
| Screenshots | JPEG XR holding scRGB half floats, or AVIF | the Photos app for .jxr; any browser for AVIF |
| Virtual camera | ten bit P010 offered alongside the ordinary eight bit | a program that asks for it, which today is almost nothing |

### One buffer for two askers

The recording and the camera each say which `YuvFormat` they want, and the
renderer keeps one readback ring per format:

```cpp
void SetReadbackWanted(const YuvFormat* record, const YuvFormat* camera);
```

When both want the same one, which is the usual HDR case (PQ, BT.2020, NV12
with ten bits at the top), the camera passes `nullptr` and takes its frames from
the recording's ring. A recording in 4:4:4 or for a CPU encoder wants a
different layout, and then the camera gets a ring of its own. So does it when
a hardware encoder takes the recording [on the GPU](Recording#hardware-encoders-no-readback),
which leaves no ring to share.

`kYuvPS` puts the linear light back on the PQ curve and converts BT.709 back to
BT.2020 before the matrix — the pipeline works in BT.709 because that is what a
screen wants, but a PQ file is expected to be BT.2020 and a player will assume so
whatever the file says. Layouts and bit positions are on
[Recording](Recording#what-the-encoder-is-told).

The AVIF screenshot starts from the same half-float picture as JPEG XR and does
that conversion on the CPU: BT.2020, the PQ curve, then Y'CbCr at ten bits with
each 2×2 block's colour averaged, straight into the encoder's frame. Up to 6.0
it packed the picture as `x2bgr10le` and left the rest to `ffmpeg.exe`.

### Screenshot formats

**JPEG XR** costs nothing: Windows ships the encoder and the Photos app reads
it, so this is the HDR format that can be written on a machine where nobody has
pressed the download button. It holds scRGB half floats, which is exactly what
Windows itself writes for an HDR screenshot — and therefore what the Photos app
opens as one.

**AVIF** is read by every browser and by most things that are not Windows, but it
needs ffmpeg's libraries. Since ffmpeg is already there for recording, that is
not a new dependency, only a newly required one.

A sixteen bit PNG would be neither: nothing would know to read it as HDR.

`GrabStillHalf()` blocks on the GPU to fetch the linear half-float picture, which
a still is allowed to do — it happens when somebody presses a key, not sixty
times a second.

### Why the camera switch is off by default

Something that takes the ten bits without understanding them shows a wrong
picture, so the wide format is offered only when asked for.

That switch has to cross from qBlank into a DLL running inside a Windows
service, **and the media source needs to know before the shared memory exists**,
since it builds its list of formats when it is created. So it is the plainest
thing that works across that boundary: a marker file in `ProgramData` that is
either there or not (`SetWideOffered()` in `src/vcam/virtual_camera.cpp`). See
[Virtual camera](Virtual-camera).
