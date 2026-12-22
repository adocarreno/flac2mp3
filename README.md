# flac2mp3

A cross-platform desktop GUI application that converts FLAC audio to **MP3**,
with CUE sheet splitting, cover-art embedding, a live conversion queue,
drag-and-drop input, a mirrored output tree, and parallel encoding.

```bash
python3 flac2mp3.py
```

Output is fixed at **16-bit / 44.1 kHz** for every source.

---

## Relationship to flac2aac

This app shares its engine with
[adocarreno/flac2aac](https://github.com/adocarreno/flac2aac), which converts
the same sources to M4A/AAC.

| File | Role |
|------|------|
| `flacconvert.py` | The engine — queue, CUE handling, cover art, encoding, GUI. Not run directly. |
| `flac2mp3.py` | Entry point selecting the MP3 output profile. |

`flacconvert.py` is kept **byte-identical** with the copy in `flac2aac` so the
two can be synced with a plain file copy:

```bash
cmp flacconvert.py ../flac2aac/flacconvert.py     # should be silent
```

It therefore still contains the AAC output profile, which this app does not use.
That is deliberate. The alternative — trimming each copy to its own codec — makes
the files diverge structurally, and a fix applied to one would have to be
re-derived rather than copied. Several bugs in this codebase were subtle enough
(a CUE sheet decoding as UTF-16 into CJK nonsense; cover art surviving only by
inherited disposition) that a divergent copy would quietly rot.

**If you fix a bug in the engine, copy the file to the other repo.**

---

## Requirements

Python **3.10+** with Tkinter, and **ffmpeg built with `libmp3lame`**.

```bash
# macOS
brew install ffmpeg

# Debian / Ubuntu
sudo apt install ffmpeg python3-tk

# Fedora / RHEL
sudo dnf install ffmpeg python3-tkinter
```

Most distribution builds include `libmp3lame`. If yours does not, the app says so
at startup and refuses to convert rather than failing file by file. Check with:

```bash
ffmpeg -encoders | grep libmp3lame
```

Drag-and-drop is optional and comes from `tkinterdnd2`:

```bash
pip install tkinterdnd2
```

---

## Usage

1. **Add Files / Add Folders** — folders are walked on a background thread, so a
   large or networked library does not freeze the window, and the scan can be
   cancelled.
2. **Drag and drop** files or folders onto the window *(needs `tkinterdnd2`)*.
3. **Options** — where cover art comes from, how many encoders run in parallel,
   whether to skip files already converted, and the output **bitrate** (see
   below).
4. **Choose Output Folder** — the source directory structure is mirrored beneath it.
5. **Convert** — a progress bar, per-row status and a live log track the batch.
6. **Cancel** — stops every running ffmpeg process; partially written files are
   deleted. Files already finished are kept.
7. **Save Log…** — writes the full run log. The on-screen log is capped at 4 000
   lines for responsiveness; the saved file contains everything.

---

## Output

**Encoder.** `libmp3lame`.

**Bitrate.** Set with the **Bitrate** slider. The **Variable bitrate (VBR)**
checkbox switches between two scales. In both, moving right means higher quality
and larger files.

| Fixed (CBR) | ffmpeg flag |
|---|---|
| 96, 128, 160, 192, 256, 320 kbps | `-b:a <n>k` |

| Variable (VBR) | Average | Typical range | ffmpeg flag |
|---|---|---|---|
| V0 | ~245 kbps | 220–260 | `-q:a 0` |
| V1 | ~225 kbps | 190–250 | `-q:a 1` |
| V2 | ~190 kbps | 170–210 | `-q:a 2` |
| V3 | ~175 kbps | 150–195 | `-q:a 3` |
| V4 | ~165 kbps | 140–185 | `-q:a 4` |
| V5 | ~130 kbps | 120–150 | `-q:a 5` |
| V6 | ~115 kbps | 100–130 | `-q:a 6` |
| V7 | ~100 kbps | 80–120 | `-q:a 7` |

The VBR averages are the ones LAME documents for its `-V` presets; actual
bitrates depend on the music. (A pure test tone compresses far below them, so
don't be alarmed by a low bitrate on synthetic input.) Ticking or unticking the
checkbox moves the slider to the nearest bitrate on the other scale, so 320 kbps
becomes V0 and 128 kbps becomes V5.

The default is **VBR V0**, LAME's highest VBR preset and the usual choice for a
lossless source. The chosen bitrate is shown in the log when a batch starts and in
the batch summary.

Because the sample rate is fixed at 44.1 kHz (below), LAME cannot drop to a lower
rate at 96–128 kbps as it otherwise would. It applies a lower lowpass instead,
which is fine for most listening.

**Skip files already converted** checks only whether the output file exists. It
does not check the bitrate, so changing the bitrate and re-running into the same
folder does not re-encode anything. Choose a new output folder, or untick the
option, to re-encode at the new bitrate.

**Sample rate.** Always 44 100 Hz, whatever the source contains. A 24/96 FLAC and
a 16/44.1 FLAC both produce a 44.1 kHz MP3.

**Bit depth.** The encoder input is pinned to 16-bit with `-sample_fmt s16p`.

A word on what that means, because it is easy to over-read. MP3 is a perceptual
codec: its frames hold quantized frequency coefficients, not PCM samples, so
there is no such thing as a 16-bit or 24-bit MP3 file and nothing in the
container records one. What *is* controllable is the PCM handed to the encoder —
and the default is not 16-bit. Measured on a 24-bit source, reading the format
ffmpeg reports feeding the encoder:

| | Fed to LAME |
|---|---|
| without `-sample_fmt` | `s32p` — 24-bit |
| with `-sample_fmt s16p` | **`s16p`** |

So the flag does real work. The app logs its encoder input at startup:

```
[10:26:20] Encoder input: 16-bit input (enforced with -sample_fmt s16p)
```

24→16 conversion truncates rather than dithers. Before a lossy encoder whose own
quantization noise dominates, that is inaudible and dither is arguably the wrong
call; add `-dither_method triangular` if you want the textbook conversion.

**Tags** are written as ID3v2.3 (widest player support) plus an ID3v1 tag for old
software. Track numbers are written as `n/total`.

**Verification.** A non-zero ffmpeg exit, a header-only output, or an output
substantially shorter than requested is reported as a failure and the file is
deleted. ffmpeg exits 0 in several of those cases, so exit status alone is not
trusted.

---

## Cover art

Every output gets an embedded cover where one can be found, written as an ID3v2
`APIC` frame labelled `Album cover` / `Cover (front)` so players recognise it as
front cover art. Art comes from either the picture already inside the source
FLAC, or a separate image file beside it.

Folder images are looked for in the file's own directory and then one level up
(so `Album/cover.jpg` is found for `Album/CD1/track.flac`), in this order:

1. an image named after the source file — `album.flac` → `album.jpg`
2. a conventional name — `cover`, `folder`, `front`, `albumart`, `album`, `art`,
   `artwork`, `thumb`, and names beginning or ending with one of those
3. the only image in the folder, if there is exactly one

Recognised extensions are `.jpg`, `.jpeg`, `.png`, `.webp`, `.bmp`, `.tif`,
`.tiff`. JPEG and PNG are copied unchanged; anything else is re-encoded to JPEG.
If a folder holds several images and none matches a known name, none is guessed.

The **Cover art** dropdown chooses precedence: embedded first (default), folder
image first, embedded only, folder image only, or none.

For CUE-split discs the image is attached to **every** track, added as a second
ffmpeg input so the per-track `-ss` offset never seeks it.

---

## CUE sheet splitting

When a `.flac` has a matching `.cue` beside it — `album.cue` or `album.flac.cue`,
matched case-insensitively — the disc image is split into one file per track,
written **directly into the mirrored album folder**.

Sheets are decoded by honouring an explicit BOM, detecting BOM-less UTF-16 by NUL
density, and otherwise scoring candidate encodings on whether the result actually
contains CUE keywords. Picking the first encoding that does not raise is not
enough: an even-length Windows-1252 sheet decodes "successfully" as UTF-16 into
CJK nonsense, and UTF-16LE without a BOM is mostly NUL bytes, which are valid
UTF-8.

Both `INDEX 01` and unpadded `INDEX 1` are accepted; `INDEX 00` is treated as a
pregap. Track number, title, performer, album artist, `REM DATE` and `REM GENRE`
are carried into the tags, with track numbers as `n/total`.

A sheet is rejected — and the disc converted as a single file — when it cannot be
decoded, has no usable `INDEX` timestamps, lists more than one `FILE` (a per-track
cue, not a disc image), or has offsets that do not strictly increase. The log says
which of those it was rather than just calling the sheet unusable. Offsets running
past the end of the audio are caught before ffmpeg runs.

---

## Large queues

Conversion runs a pool of ffmpeg processes. **Parallel encoders** sets the pool
size; the default is one less than the number of CPU cores, capped at 8.

Everything that scales with queue size is linear: the output tree is planned in
one pass before any encoding starts, GUI updates are batched and rate-limited,
and the worker-to-window channel is bounded so a fast pool applies backpressure
instead of growing an unbounded backlog.

If two queued files would produce the same output path — `Song?.flac` and
`Song*.flac` both sanitize to `Song_.mp3` — the second becomes `Song_ (2).mp3`
rather than silently overwriting the first.

---

## Tests

```bash
python3 -m unittest discover -s tests -v
```

`tests/test_core.py` covers the pure logic with no external tools.
`tests/test_mp3_profile.py` covers the MP3 profile end to end.
`tests/test_bit_depth.py` runs ffmpeg and parses what the encoder was *actually*
fed, rather than asserting a flag is present in the command — asserting the flag
would pass even while LAME received 24-bit samples, which is the exact failure
that made these tests necessary. `tests/test_conversion.py` exercises the shared
engine. End-to-end tests skip themselves when ffmpeg is unavailable.

The engine's full audit — every finding, its reproduction, and what changed —
lives in [flac2aac/AUDIT.md](https://github.com/adocarreno/flac2aac/blob/main/AUDIT.md).
