# Take Two — Screen Studio

A screen recorder that captures your screen, your webcam (as a draggable
bubble), and your voice — all at once, all on your own computer. Nothing is
uploaded anywhere; there's no server, account, or internet connection
required to record.

## Fastest way to use it (no install)

1. Double-click **index.html**. It opens in your default browser.
2. Turn face/mic/system-audio on or off, then click **Start recording**.
3. Choose the screen or window to share when your browser asks.
4. Record, then click the stop button. Preview and click **Download video**
   to save the `.webm` file.

That's it — you can disconnect from the internet before step 2 and it still
works, because the whole app is this one file.

## Installing it as a desktop app

Browsers only offer a "real" Install button for pages served over `http(s)`,
not for files opened directly (`file://`). To get the installable, own-window
version:

1. Keep all five files (`index.html`, `manifest.json`, `sw.js`, `icon.svg`,
   this README) together in one folder.
2. Open a terminal in that folder and run a tiny local server — for example,
   if you have Python: `python3 -m http.server 8000`
3. Visit `http://localhost:8000` in Chrome/Edge.
4. Click the **install icon** in the address bar (or menu → *Install Take
   Two…*). It now opens like a normal desktop app, in its own window, with
   no browser chrome — and still works offline once installed, since the
   service worker caches everything.

You only need the local server for that one-time install step. After it's
installed, you can turn the server off — the installed app keeps working.

## Notes

- Works best in a Chromium-based browser (Chrome, Edge, Brave) on Windows,
  Mac, or Linux — these have the most reliable screen + system-audio capture.
- "System/tab audio" capture depends on your OS and what you choose to
  share; if your browser can't provide it, the recording still includes
  your microphone and screen.
- Recordings save as `.webm` (plays in any modern browser and in VLC). If
  you need `.mp4` for another editor, convert it with a tool like
  HandBrake or `ffmpeg -i recording.webm recording.mp4`.
- Each recording lives only in that browser tab until you download it —
  closing the tab before downloading loses it.
