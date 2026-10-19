# ffmpeg

`src/record/ffmpeg_locator.cpp`, `src/record/ffmpeg_download.cpp`

Two things require `ffmpeg.exe`: **recording**, and **HDR screenshots in AVIF**,
which go through libaom.

Nothing else does. SDR screenshots go through Windows Imaging Component
precisely so they still work on a fresh machine where nobody has pressed the
download button yet, and so does the other HDR format — Windows ships the JPEG
XR encoder — so an HDR still can be saved without ffmpeg by choosing that one
instead. The preview, the composite filters, deinterlacing and the virtual
camera never touch it.

ffmpeg lives at the top of the Encoder tab rather than buried in it, so the
option to install it is the first thing visible when it is missing. That
placement is deliberate and was restored after being accidentally removed once.

## Finding it

`LocateFfmpeg()` looks in this order:

1. The configured path, if one is set
2. `ffmpeg\bin` next to `qBlank.exe`
3. `ffmpeg` next to `qBlank.exe`
4. Next to `qBlank.exe` itself
5. `PATH`

Only the path and version are filled in here. The encoder probe is separate,
because it takes seconds.

## Downloading it

The button in the Encoder tab, or from the command line:

```bash
qBlank.exe --fetch-ffmpeg
```

`FfmpegDownloader::Start()` runs on a worker thread and does four things:

1. **Fetches the checksum first**, from
   `https://www.gyan.dev/ffmpeg/builds/ffmpeg-release-essentials.zip.sha256`.
   First, so that a mismatch is detectable at all — a checksum fetched after the
   archive from the same compromised source proves nothing.
2. **Downloads the archive**, reporting progress where the server supplies a
   content length and a negative progress where it does not.
3. **Verifies SHA-256** with `BCrypt`, streaming the file rather than loading it.
4. **Extracts only `ffmpeg.exe`** into a folder of its own (`ffmpeg\new`),
   deletes the archive, then swaps it in: the old `ffmpeg.exe` is renamed to
   `ffmpeg.exe.old`, the new one takes its name. A running program cannot be
   written over but can be renamed, so this also works during a recording or a
   remux. Whatever could not be removed yet is cleared at the next start or
   download.

After a download ffmpeg is located again, once no recording or encoder test is
running. That shows the new version and, through the signature, drops the
encoder test of the old build.

`StartVersionCheck()` asks the server which version it would deliver without
downloading anything, on the same worker. The version comes from the redirect of
the stable URL, which names the file it points at
(`ffmpeg-9.0.2-essentials_build.zip`).

## Updating it

The check compares that version with the release number of the ffmpeg in use,
read from `ffmpeg -version` (`9.0.1`, or `n7.1.1` from other builds). A git
build writes a date or a commit count there instead and is never offered an
update, because there is no release to compare it with.

- **Settings:** when a newer release is out, the version shows in amber and the
  button reads **Update to X**. For an ffmpeg that qBlank did not download
  itself (PATH, a custom path) the note says to update it where it came from.
- **At startup:** with "Check for updates at startup" on, and only for the
  ffmpeg in qBlank's own `ffmpeg` folder, the check runs next to the one for
  qBlank. A newer release raises a popup once per session: **Update** or
  **Later**. Hidden while the download runs, the result comes as a toast.
- **A new major version** adds a note to make a short test recording. Point
  releases are fixes; major ones are where ffmpeg removes or renames options
  (`-vsync` went in 7.0), and the encoder test only catches a missing encoder,
  not a changed option.

### Why downloading rather than bundling

Three reasons, and the licence is not the first of them.

**It is the user's call whether ffmpeg is on the machine at all.** Recording and
AVIF screenshots are the only things that need it; everything else — the
preview, the composite filters, deinterlacing, the virtual camera, SDR
screenshots — runs without. Somebody who only ever watches should not have a
second executable installed on their behalf. And qBlank stays one file of about
2 MB, which is most of what makes "download it and run it" true.

**A bundled copy would age.** What the download fetches is
`ffmpeg-release-essentials.zip`, which is whatever gyan.dev currently publishes,
so pressing the button on a machine today produces a current build regardless of
how old the qBlank release is. A binary committed to the repository would sit at
the version it was committed at, and keeping it current would mean re-committing
it — or building ffmpeg from source as part of this project, which is a second
project. This one is not tied to the ffmpeg release cycle and should not become
tied to it.

The licence is the third reason and it has since become the weakest one. The
usual Windows builds contain x264 and x265 and are therefore GPL licensed, and
whoever hands them on owes the source with them. qBlank is now GPLv3 itself, so
shipping the two together would no longer be awkward — it still does not happen,
because the first reason did not change. Pressing a button that fetches from
gyan.dev is not distribution, and calling ffmpeg as a child process is not
linking, so the two stay separate programs either way.

## Working out what the hardware can do

`ffmpeg -encoders` is not enough. It lists what the **build** was compiled with,
not what the **hardware** can do: a build with `h264_nvenc` on a machine with an
AMD card lists it happily and then fails at record time.

So each candidate gets a **one frame test encode** to `NUL`, which takes a moment
and tells the truth.

Two entry points:

- **`ProbeEncoders()`** — the full list, several seconds. This is the "Test
  encoders" button, run on demand and never at startup.
- **`EnsureUsableEncoder()`** — tests only as much as is needed to answer "can I
  record right now": the requested encoder, or for automatic the preference order
  until one works. Results are remembered, so a second call costs nothing.

Since 6.1 an encoder that passes is tried once more in **4:4:4**, eight bits and
then ten, if it can do it at all (`FullChromaCandidate()`: H.264 and H.265 on
NVENC and the CPU; Quick Sync, AMF and AV1 take 4:2:0 only and are not asked).
The log says `Encoder <name> 4:4:4: 8 bit ok, 10 bit ok`. See
[Encoder settings](Encoder-settings#pixel-format).

The result is stored in the configuration (`encodersAvailable`,
`encodersFullChroma`, `encodersFullChroma10`) and reused on subsequent starts.
`ApplyCachedProbe()` fills the list back in from the stored values, so the tab
shows what this machine can actually do without re-running anything. A cache
from before 6.1 has no 4:4:4 answers; the tab then says to test again.

"Test encoders" starts from the full list every time. Before 6.1 it reused the
previous answers and so changed nothing on a second press.

It is **discarded when the graphics adapter or the ffmpeg build changes** — both
of those invalidate every answer in it.

## The two automatic modes

There is no scoring. Which order applies is the user's choice, because the two
goals genuinely conflict: AV1 is the better codec and the one an older television
cannot play.

| Mode | Order | Suited to |
|---|---|---|
| Plays anywhere | H.264, H.265, AV1 | Files that open on any phone, television or editor |
| Smaller files | AV1, H.265, H.264 | The same quality at a fraction of the size |

Hardware encoders precede the CPU encoders in both orders. Each mode takes the
first entry of its order that passed the test.

## Running it

`RunFfmpeg()` captures stdout and stderr together and returns false only when the
process could not be started at all — a non-zero exit is a result, not a failure
to run, and the caller decides what it means.
