# Color Reader

Hold any object up to your MacBook camera. The screen flashes black, then white, and turns into the object's real color with its hex code.

The screen is the light source. The app takes camera frames under a black screen and under a white screen and subtracts them, so it measures the light the object reflects from your screen and room light matters less.

Try it: https://f0rgent.github.io/color-reader/ (Chrome, allow the camera)

## Make your own with Claude

1. Copy the prompt from [prompt.md](prompt.md).
2. Paste it into Claude.
3. Save the HTML file it gives you.
4. Open the file in Chrome and allow the camera.

## Keys

- Space: scan now
- C or click the hex: copy it
- V: show the camera preview
- F: full screen

Everything runs in your browser. No server, no uploads.
