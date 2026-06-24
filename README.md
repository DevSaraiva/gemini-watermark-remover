# gemini-watermark-remover

A small CLI that **automatically detects and removes the visible Veo / Gemini
sparkle watermark** (or any fixed-position logo overlay) from a video.

It auto-detects the watermark, then removes it with one of three strategies —
defaulting to AI video inpainting that reconstructs the real content behind the
logo instead of smearing it.

```bash
python3 dewatermark.py video.mp4        # -> video_clean.mp4
```

> **Note:** this removes the *visible* overlay only. AI-generated videos may also
> carry an invisible provenance watermark (e.g. Google **SynthID**) embedded in
> the pixels — that is **not** touched, and the output is not "untraceably
> non-AI". Use only on videos you have the right to edit.

## How it works

**Detection** — a logo overlay is the region that is *temporally stable* (its
edges sit in the same pixels in almost every frame) yet *structured* (it has
edges, unlike a plain static background), tucked into a corner. Edges are
thresholded per frame so a low-contrast, light-on-light watermark is still
found. No template or training needed.

**Removal** — three methods:

| method            | quality | speed        | notes |
|-------------------|---------|--------------|-------|
| `inpaint` (default) | best  | minutes (CPU) | ProPainter flow-based video inpainting. Borrows real pixels from neighbouring frames, so content moving *behind* the logo is reconstructed, not blurred. |
| `delogo`          | ok      | instant      | ffmpeg interpolation from the box edges. Great over a static background, blurs over motion. |
| `crop`            | clean   | instant      | crops the band away and rescales. Loses a sliver of the frame. |

## Install

Requires `ffmpeg` + `ffprobe` on your PATH and Python 3.9+.

```bash
pip install -r requirements.txt   # numpy (+ torch etc. for inpaint)
./setup.sh                          # clone & patch ProPainter (only for inpaint)
```

`setup.sh` clones [ProPainter](https://github.com/sczhou/ProPainter) into
`./ProPainter` and applies `propainter.patch` (a newer-torchvision video-reader
fix and a CPU-device override). Model weights (~500MB) download automatically on
the first `inpaint` run.

If you only want the instant `delogo` / `crop` methods, you can skip `setup.sh`
and the torch install — just `pip install numpy`.

## Usage

```bash
python3 dewatermark.py video.mp4                 # auto-detect + AI inpaint
python3 dewatermark.py video.mp4 --preview       # draw the detected box on one frame, then stop
python3 dewatermark.py video.mp4 --method delogo # instant, blurs over motion
python3 dewatermark.py video.mp4 --method crop   # instant, crops the band
python3 dewatermark.py video.mp4 --corner br     # skip detection, use a corner preset
python3 dewatermark.py video.mp4 --box X,Y,W,H   # skip detection, exact box (pixels)
```

Useful flags: `--ctx` (inpaint context window size, bigger = more context + RAM),
`--device {cpu,mps}`, `--dilation`, `--crf`, `-o OUTPUT`.

## Notes on Apple Silicon / low RAM

ProPainter's RAFT optical-flow step **deadlocks on Apple MPS**, so `inpaint`
runs on **CPU** by default. To stay within RAM (no swap) it inpaints only a
small window around the watermark and processes frames in chunks. On an M3/16GB,
a 10-second clip takes a few minutes.

## License

MIT (this tool). ProPainter is licensed separately by its authors and is *not*
included here — `setup.sh` fetches it.
