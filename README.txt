استوديو بوست 24 — built output, no build step
==============================================

Files
- index.html             entry file. Loads main.js and main.css, mounts into #root.
- main.js                the whole app bundle (React + the studio), 510 KB.
- main.css               the built stylesheet; its two font URLs are plain relative
                         paths (assets/…woff2).
- assets/Thmanyah-Regular.woff2, assets/Thmanyah-Black.woff2
                         the card typeface the studio draws with.
- assets/logo-color.png  the outlet logo, transparent, used in the header and by
                         the logo picker. The card renderer carries both logo
                         variants inline (see below), so no card depends on this file.

What changed in this build
- The «فيديو» template now lays the clip across the top of the card and puts a solid
  bar under it carrying the badge, the headline, the source line and the identity
  row (logo, name, site and handle). No Arabic text is drawn over the clip, and the
  bar grows with the headline instead of clipping it. The live preview and the
  recorded clip share one layout function, so they cannot drift.
- The exported MP4 now carries the clip's own sound. One Web Audio graph feeds both
  the speakers (preview) and the recorder's stream (export); the export modal ends
  with «بالصوت» or «بلا صوت — المقطع المصدر لا يحتوي مسار صوتي». Chrome has no AAC
  encoder, so the audio inside the MP4 is Opus.
- The logo has no plate behind it anywhere. Both engines carry the mark as a
  transparent PNG in a colour version and a white version, and pick one from the
  ground under the logo box, so it stays legible on dark and light templates alike.
  The «خلفية بيضاء للشعار» checkbox is gone.

Serving
Drop the folder anywhere and serve it over HTTP, including under a subpath such as
/studio/. Every path is relative, so no base tag or rewrite is needed. Opening
index.html from the file system (file://) will not work: the bundle is fetched as a
script and the app expects an HTTP origin.

No network calls
main.js contains no fetch and no XMLHttpRequest. Fonts and the logo are local files
or inline data URLs.
