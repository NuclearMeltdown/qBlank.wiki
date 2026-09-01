# Source and signal

![The Source tab](https://raw.githubusercontent.com/NuclearMeltdown/CapView/main/docs/settings-source.png)

`src/capture/dshow_util.cpp`, `src/capture/video_capture.cpp`, `src/capture/device_config.cpp`

## Device enumeration

Devices come from `CLSID_VideoInputDeviceCategory` through
`ICreateDevEnum::CreateClassEnumerator`. Each moniker's property bag supplies the
friendly name and the device path; the path is what gets written to the
configuration, because friendly names are not unique and change with driver
updates.

Audio devices are enumerated twice over: once through WASAPI
(`src/audio/audio_devices.cpp`) and once through
`CLSID_AudioInputDeviceCategory`, because a card's embedded audio is sometimes
only reachable as a DirectShow filter. See [Audio](Audio).

## Format selection, and forcing

The capture pin's `IAMStreamConfig` advertises a list of
`(AM_MEDIA_TYPE, VIDEO_STREAM_CONFIG_CAPS)` pairs. CapView shows colour format,
resolution and frame rate as three independent pickers rather than as one list
of combinations, which is what makes forcing possible.

`ApplyFormat()` in `dshow_util.cpp` does the work:

1. **Pick a template.** Every advertised capability is scored: 3 for an exact
   subtype and resolution match, 2 for the right subtype at a resolution at
   least as large, 1 for the right subtype at any size, −1 for nothing. The
   highest scoring media type is copied.

   The template matters. A driver's media type carries fields CapView has no
   business inventing — palette entries, `pbFormat` tails that are vendor
   private, `dwControlFlags`. Patching a real one keeps all of that intact.

2. **Patch it.** `PatchMediaType()` rewrites `biWidth`, `biHeight`, `biSizeImage`
   and `AvgTimePerFrame` in the `VIDEOINFOHEADER` or `VIDEOINFOHEADER2`, and
   recomputes `lSampleSize`.

3. **Set it.** If `SetFormat` fails and a frame rate was asked for, the call is
   retried with the template's own `AvgTimePerFrame` and only the resolution
   changed. Some drivers reject an unusual frame interval but accept the size.

4. **Read back what actually happened.** `GetFormat` is called afterwards and
   parsed into the `VideoFormatInfo` returned to the caller, so the UI reports
   the format in force rather than the one requested.

This is what covers the common case of a card advertising only 1080p30 for a
mode it will in fact deliver at 1080p60. The driver's list is what it is
prepared to state, not the boundary of what it accepts.

## The crossbar

Cards with multiple physical inputs expose an `IAMCrossbar`, found through
`ICaptureGraphBuilder2::FindInterface` on the capture filter.
`EnumerateCrossbarInputs()` walks the input pins, reads
`get_CrossbarPinInfo(TRUE, …)` for each, and turns the physical type into a name
(`PhysicalConnectorName()` — Composite, S-Video, SCART, Component, HDMI/SDI and
the rest).

`RouteCrossbarInput()` routes the chosen video input to whichever output pin
accepts it, and routes the related audio pin alongside it when the card reports
one (`relatedAudioIn` from the same call).

Switching the crossbar puts a *different signal on the same pins without the
media type changing*, so every measured verdict — colour range, interlace,
content bounds — is thrown away at that point via
`VideoRenderer::ResetAnalysis()`. Nothing about the old signal is still true.

## Which cable is in use

The crossbar above answers this where it exists. It frequently does not: the
card CapView is developed against, a StarTech PEXHDCAP60L on the SA7160 chipset,
exposes no `IAMCrossbar` at all. Its input selector — HDMI, DVI-D, VGA,
component, composite, SDI — is in the vendor's own property page, behind a
private KS property set with no documented shape. `capview_probe inputs` exists
to test whether a driver at least carries the crossbar as
`PROPSETID_VIDCAP_CROSSBAR` on the filter; this one does not, and the Source tab
says so plainly: *this card has no switchable inputs*.

So the Source tab asks. **Input** offers Automatic, Composite, S-Video,
Component / RGB and Digital — one list, not two. Whether the source is analogue
and which cable carries it are two questions on paper, but saying *composite*
already says *analogue*, and nobody has ever wanted to answer them separately.
They are still stored separately, in `signalKind` and `connector`, so profiles
written before the two were merged keep working; `SignalInputIndex()` and
`SignalInputApply()` in `config.cpp` translate between the pair and the single
list.

Each entry describes the plug rather than the standard, because the person who
needs the question answered is the one holding a cable they cannot name:

| Setting | What the plug looks like |
|---|---|
| **Composite** | a single yellow RCA, usually beside a red and a white one for sound |
| **S-Video** | a round black plug with four pins, about as thick as a finger — an old PS/2 mouse connector |
| **Component / RGB** | three RCAs in green, blue and red, often marked Y, Pb, Pr, plus red and white for sound, so five in all. The blue VGA plug belongs here too |

Automatic reads the crossbar's `physicalType` where there is one — `SVideo`
becomes S-Video, `YRYBY` and `RGB` become component — and otherwise assumes
composite. `SCART` deliberately resolves to nothing: the same connector carries
composite on one cable and RGB on another, and the physical type does not say
which one is plugged in. Composite is the right thing to assume when nothing is
known, because it is the setting that shows every control; guessing it on a
cleaner input costs a few sliders too many and never costs a picture.

### What hangs on the answer

Not cosmetics. Four of the picture controls exist only because composite shares
one wire between brightness and colour:

| Control | Composite | S-Video | Component |
|---|---|---|---|
| Colour shimmer, Only where needed | yes | no | no |
| Dot crawl (demodulator) | yes | no | no |
| Restore bandwidth | yes | no | no |
| Four-frame average | yes | yes | yes |
| Follow the movement | yes | yes | yes |
| Colour round of the standard search | yes | yes | no |

S-Video puts luma and chroma on separate wires, so neither can leak into the
other: dot crawl and rainbow shimmer cannot occur, and the rolloff those filters
correct is a consequence of squeezing both into one band. Component goes
further — Y, Pb and Pr are baseband on three wires and there is no subcarrier
anywhere in the signal.

Two things follow. `App::EffectiveImage()` zeroes `chromaSoft`,
`adaptiveChroma`, `dotNotch` and `bandwidthRestore` on anything that is not
composite, and the Picture tab hides the same four. Both are needed: hiding a
control without neutralising the value leaves a saved setting acting where
nothing can turn it off any more, which is a rule this codebase keeps running
into.

The two that stay change what they say about themselves. The section is headed
*Composite filter* on composite and *Noise* everywhere else, and the help behind
the four-frame average, *Avoid ghosting* and *Follow the movement* is written
twice: once about the subcarrier, once about noise alone. The code is identical
either way — averaging four frames cancels the carrier, whose phase walks a
four-frame sequence, *and* averages the noise out, and only the second half is
left when there is no carrier. Leaving the composite wording in place made the
remaining controls read as a dot-crawl filter with pieces missing, which is what
they are not.

And `VerifyStandardColour()` returns immediately on component. That routine sets
four standards in turn and keeps the one under which the picture shows colour —
it is a question about subcarriers, and component has no subcarrier, so all four
candidates would measure the same colour. Running it would mean a visible walk
through three wrong standards that returns nothing. The standard it is currently
on is marked as checked so nothing asks again, and a manual search gets its
answer there instead of waiting for one that would never come. The rest of the
search is untouched: 50 against 60 Hz and 576 against 480 lines are decided by
the decoder's lock, and the lock works the same on component.

### Untested

Every analogue measurement in this wiki was taken over composite, from a PAL
SNES and from a GameCube. S-Video and component have not been run through
CapView at all. The direction of the uncertainty is worth stating: choosing them
only ever *removes* processing, so nothing gets applied that the signal did not
ask for — but that the result is correct follows from how the signals are
defined, not from anything measured here.

## The analogue video standard

Cards with an analogue decoder expose `IAMAnalogVideoDecoder`.

- `get_AvailableTVFormats` gives a bitmask of what the decoder supports.
- `put_TVFormat` / `get_TVFormat` set and read the current one.
- `get_HorizontalLocked` reports whether the decoder has locked to a signal.

The table in `dshow_util.cpp` (`kStandards`) holds twenty entries with their
line counts. **The index is written to the configuration, so entries may be
appended but never reordered.**

This matters more than it looks on a console that can do both 50 and 60 Hz:

| | Lines | Field rate |
|---|---|---|
| PAL B/G/I/D/H/N | 625 | 50 |
| PAL 60, PAL M | 525 | 60 |
| NTSC M | 525 | 60 |
| SECAM | 625 | 50 |

Setting the wrong one gives either no picture at all or one with the wrong
number of lines in it. A GameCube running a 50 Hz PAL title wants PAL B; the
same console running a 60 Hz title wants PAL 60.

The setting has three states, encoded in one `long` in the profile:

| Value | Meaning |
|---|---|
| `0` | Leave alone — never call `put_TVFormat` |
| `-1` | Automatic |
| anything else | That standard, set once when the graph starts |

### How automatic works

Two stages, and the reason there are two is that the card answers only one
question — `get_HorizontalLocked`, which is about line frequency and says
nothing about colour. Several standards lock equally well on the same line
count, and the decoder reports a lock for the wrong one just as confidently as
for the right one.

1. **The lock.** `StartSignalWatch()` polls the standard and the lock flag
   together, ten times a second, and `UpdateVideoStandard()` steps through one
   candidate per line count and colour system until one locks. Measured on the
   SA7160, a lock takes 0.24–0.26 s.
2. **The colour round.** `VerifyStandardColour()` measures the picture rather
   than asking the card: how much colour there is, and how far the dark areas
   are tinted. The second number is what catches a misdecode — SECAM-decoding a
   PAL signal does not produce a grey picture but a strongly tinted one, which
   the "has colour" test alone would wave through.

Most of the time stage two costs one measurement and no switching: a standard
that already shows confident colour with neutral darks is the answer. The full
round only runs when that is in doubt, and only when there is enough lit picture
for candidates to differ on — on a black screen every standard measures the same
zero.

From a wrong standard to a confirmed right one, measured against a GameCube at
60 Hz: **1.7 to 2.4 seconds**, where the same sequence used to take 6.3. The
lock costs a third of a second; the rest is the colour round, which now measures
each candidate only until its reading stops climbing instead of giving all of
them the window the slowest one needs.

The details — every threshold, what each one is worth, and the measurements
behind them — are on their own page:
**[Automatic video standard](Automatic-video-standard)**.

### The limit of automatic mode, stated plainly

The only measurement a *card* offers is whether its decoder has locked, and on
this hardware some standards report a lock with **nothing connected at all**.
That is why stage two exists: what settles the colour system is the picture, not
the card.

What is left over is a genuine limit rather than a missing feature. A
black-and-white source cannot be resolved beyond its line count — there is
nothing in the picture to decide with — so after three attempts the region
default stands. And NTSC M and NTSC M (Japan) are not distinguished at all: they
differ in the setup pedestal, which is a brightness property, not a colour one.

There is a third limit, and it is the one a key exists for: neither measurement
can see colour that is simply **wrong**. A standard that holds its lock and
delivers a strongly coloured picture is never doubted, even when every hue in it
is off. That is a case a person spots at a glance and no threshold on this page
catches, so **F7** runs both stages again on demand — see
[Automatic video standard](Automatic-video-standard#running-the-search-by-hand).

The tab still shows which standard it settled on rather than leaving you to
guess, and says so while a search is still running rather than naming a guess as
though it were a decision.

## The subcarrier frequency

`VideoStandardSubcarrierSamples()` converts the standard into samples per cycle
of the colour subcarrier, against BT.601's 13.5 MHz active-line sampling:

| Standard | Carrier | Samples per cycle |
|---|---|---|
| NTSC M, NTSC M (Japan), PAL M | 3.579545 MHz | 3.77 |
| PAL, PAL 60, SECAM, NTSC 4.43 | 4.43361875 MHz | 3.04 |

This number is handed to the renderer with `SetCarrierSamples()` and scaled by
the capture width in `effectiveCarrierPeriod()`. The
[composite filter](The-composite-filter) is built around it, which is the reason
the video standard matters even after a picture is on screen.

## Configure card

`src/capture/device_config.cpp`

The **Configure card** button opens the driver's own property pages through
`ISpecifyPropertyPages` and `OleCreatePropertyFrame`. Whatever the driver keeps
to itself — input selection, decoder tuning, vendor controls, proc-amp settings
CapView does not expose — lives there.

`OleCreatePropertyFrame` is modal and does not return until the dialog is
dismissed, so `DevicePropertyPages` runs it on a thread of its own
(`DevicePropertyPages::Run`) with its own COM apartment. That is what keeps the
picture running while the pages are open.

## Reinitialise card

Next to it, and a different thing from restarting the capture. A restart takes
whatever settings are currently in the profile with it — and on this path those
settings are the problem.

**A video standard belongs to the analogue decoder, not to the card.** Moving
between the analogue and the digital input leaves PAL D standing in the profile,
where it means nothing over HDMI and pins the card to 720×576 at 50 Hz. The
symptom is a card that seems stuck between decoder profiles after re-plugging.

Three separate places had to change, because there were three ways in:

**Changing the device forgets it.** On this card the analogue and the digital
inputs are *separate devices*, so re-plugging is a device change. That path
already cleared the format and the crossbar input — "format belongs to the old
card" — and the video standard belongs to the old card for exactly the same
reason. It was simply missing.

**A declared-digital source never gets one.** `VideoCapture::Start` now checks
`signalKind` before applying a standard. A card that does both still reports its
analogue standards over a digital input; that report says nothing about what is
on the socket, and someone who set the source to Digital meant it.

**And the button, for everything else.** It releases the card, re-enumerates the
device list — a re-plugged card can appear under a different path — sets the
standard and the format back to automatic, and starts over.

What it does *not* touch is the device and the crossbar input. Those are
decisions somebody made; the standard and the format are things CapView measured
or guessed, and measurements are what a reinitialise is entitled to discard.

Verified on the running card: the standard drops to **Automatic**, the automatic
search finds **PAL D** again on its own, the decoder relocks, and the picture
never stops.
