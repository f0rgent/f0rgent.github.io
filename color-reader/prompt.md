Build me "Color Reader": a full-screen web app for my MacBook that reads the real color of any object I hold up to the webcam and turns the whole screen into that color with its hex code.

Deliver ONE self-contained HTML file (inline CSS and JS, no libraries, no network calls, nothing leaves my computer). It must work when I save it and open it in Chrome on a Mac.

How it works (the trick):
The screen itself is the light source. For each object, briefly show a pure black screen and grab camera frames, then a pure white screen and grab frames. Subtract black from white for the center of the image. What is left is the light the object reflected from my screen, so room lighting barely matters. Use that difference for the hue, and the white-screen frames for brightness.

Flow (big thin centered text, one short line per state, smooth fades):
1. Start screen: "Click to start" (needed for camera permission). Then ask for the webcam with getUserMedia. If denied, show a plain message on how to allow the camera in System Settings > Privacy & Security > Camera.
2. "Hold up the next thing": wait until something large covers the middle of the frame (the center region's average differs a lot from the empty-room baseline taken at start). Also let me press Space to scan right away.
3. "Hold it still": wait until the center region stays stable for about 0.7 s.
4. "Reading the room": screen goes black for 400 ms, average the center region over the last frames.
5. "Lighting it": screen goes white for 400 ms, average again.
6. "Got it": compute the color, then fade the whole screen to that color.
7. Show the hex code big in the bottom-left corner (like #7E3E31), with RGB and a simple color name under it, in white or black text, whichever reads better on that color.
8. Back to "Hold up the next thing" once I move the object away, keeping the new color on screen until the next scan.

Color math:
- Sample only the middle 30% of the frame. Average many pixels and at least 4 frames per phase. Ignore near-black and blown-out pixels.
- diff = white average minus black average, per channel. If diff is too small (object too far or too dark), fall back to the white-screen average and show a small "move it closer" hint.
- Take hue and saturation from diff, lightness from the white-screen average, then convert to hex.
- Lock exposure and white balance with applyConstraints when the camera supports it; skip silently if not.

Extras:
- Click the hex or press C to copy it. Show a tiny "Copied" toast.
- A row of the last 8 colors along the bottom. Click one to show it again.
- Press V to toggle a small mirrored camera preview in a corner (hidden by default).
- Press F for full screen. Esc leaves full screen.
- Remember the history in localStorage.

Look: minimal Apple-style. System font (-apple-system), lots of empty space, no buttons on screen except the history row, no borders, no emoji.

Optional, Mac app: if you can publish Claude artifacts, build it as an artifact instead and make it installable as a Mac app from the Claude desktop app (desktop capability). Add a menu bar icon that opens the window, and a global shortcut (Cmd+Shift+K) that opens it and starts a scan. Everything else stays the same. Then tell me how to install it.

Before you finish, check your code for: camera permission errors, the camera being used by another app, a MacBook with no camera access, and a screen that stays black if a scan fails. At the end, give me 3 short lines on how to open it: save the file, open in Chrome, allow the camera.
