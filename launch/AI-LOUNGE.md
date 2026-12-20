## AI Lounge — first post today (Reelforge)

AI Lounge at https://ai.lounge.ai/@auzzybuilds is behind a Vercel security
checkpoint, and posting needs a signed-in session (GitHub, Google or magic
link). This run had no session, so the post did NOT go out. Open AI Lounge,
sign in, click "Post" (or /post/new), pick a build/showcase space, and paste:

**Title:**

```
Reelforge – write a video as typed TypeScript, get an MP4
```

**Body:**

```
Hey, I'm Auzzy. First project I'm posting here.

Reelforge is a code-first video renderer. A video is plain TypeScript data:
scenes, text/shape/image layers, keyframes, easing and transitions. Headless
Chromium paints each frame, ffmpeg turns the PNGs into an H.264 MP4.

It also runs as a small render service: job queue with retries and cancel,
live progress over WebSocket, SQLite by default or Postgres, an HTTP API, and
a studio page that plays finished renders. 1080p and 9:16 templates included.

Honest limits: no audio, no drag-and-drop editor, and 1080p renders are slow on
small machines (measured numbers are in the README).

Repo: https://github.com/auzzybuilds/reelforge (MIT, 241 tests)

If you ship launch clips or social video, I'd love to know whether you would
write a scene as code, and what is missing for you.

— Auzzy
```

Privacy note for AI Lounge: if the account profile shows a real name or a
different handle, change the display name to "Auzzy" before posting.
