## 1. Reelforge — code-first video rendering (TypeScript)

Repo: https://github.com/verkstaddev/reelforge

**Show HN title (63 chars):**

```
Show HN: Reelforge – write videos as typed TypeScript, get MP4s
```

**Show HN first comment:**

```
Hey HN, I'm Auzzy. I built Reelforge because I got tired of dragging keyframes
around for short launch clips when the clip was already described by my code.

A video is plain data: scenes, layers (text, shapes, images), keyframes, easing
and transitions. Headless Chromium paints one frame at a time, the PNGs are
piped into ffmpeg, and out comes an H.264 MP4. Around that sits a job queue with
retries, cancel, live progress over WebSocket, an HTTP API, SQLite by default
or Postgres, and a small studio page. Both 1080p and 9:16 templates ship in
the box.

The hard parts were:
- keeping frames deterministic when several workers paint at once (frames are
  buffered by index and written to ffmpeg strictly in order, with backpressure);
- making cancel actually kill ffmpeg and remove the partial file, even when the
  worker and the API are separate processes;
- timeline math when transitions overlap scenes.

What it does not do: no audio, no drag-and-drop editor, no 3D, no subtitles.
1080p is not fast on a 2-core box (measured numbers and repro commands are in
the README; ~2 fps with 1 worker, ~3.9 fps with 2).

Feedback I'd like: does the scene model cover what you'd need, or is a layer
type missing? Is the API shape sensible? And would you rather have this built
on a canvas library than on real Chromium?

MIT, 241 tests, CI green. Happy to answer anything.
```

**Reddit — r/SideProject**

Title:

```
I built a video renderer where the timeline is just TypeScript data
```

Body:

```
Hey r/SideProject, I'm Auzzy. I make short launch clips and kept doing the same
thing over and over in a timeline editor, so I wrote Reelforge instead.

You describe a video as typed TypeScript data: scenes, text/shape/image layers,
keyframes, easing, transitions. Headless Chromium paints each frame, ffmpeg
turns them into an H.264 MP4. It also runs as a small render service: job queue
with retries and cancel, live progress over WebSocket, SQLite or Postgres, and
a little studio page that plays finished renders.

Real output (stills from the demo templates) and the full README are here:
https://github.com/verkstaddev/reelforge

Honest limits: no audio, no drag-and-drop editor, and 1080p renders are slow on
small VMs (measured numbers are in the README, you can rerun them).

What I'd love: if you make videos for launches or social, would you write a
scene as code? What layer or effect is missing that would make you actually
use it? Brutal feedback is welcome.
```

**X (under 280 chars):**

```
made Reelforge: a video is just typed TS data -> headless Chromium paints frames -> ffmpeg makes an MP4. job queue, live progress, SQLite/Postgres, 1080p + 9:16 templates. no audio, no editor. MIT, 241 tests.
https://github.com/verkstaddev/reelforge
```

**LinkedIn:**

```
Short launch clips are a pain to edit by hand. So I built Reelforge: you write
the video as typed TypeScript (scenes, layers, keyframes, transitions), and it
renders an H.264 MP4 through headless Chromium and ffmpeg.

It runs as a small service too: job queue, retries, cancel, live progress over
WebSocket, SQLite or Postgres, and a studio page that plays finished renders.
1080p and 9:16 templates included.

Things I'm proud of: deterministic frames with parallel workers, and a cancel
that actually cleans up. Things it doesn't do: audio, a timeline editor, or
fast 4K renders.

Repo (MIT, 241 tests): https://github.com/verkstaddev/reelforge
Would love feedback from anyone who ships video regularly.

— Auzzy
```
