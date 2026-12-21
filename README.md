# Border

Add the same colored border to every photo and video in a batch.

**Open it:** https://spratticus00.github.io/border/

## What it does

- Upload a batch of photos (JPEG, PNG, WebP) and videos (MP4, MOV).
- Pick one border color and thickness for the whole batch.
  - Colors: Blue, Purple, Green, White, Gold, Scarlet, Red, Black, or any custom color.
  - Thickness as **% of the photo** (default 3.2%, matching the Bulletin tool) or exact **pixels**.
  - **Add around** keeps the whole picture and makes it bigger; **Inside edge** keeps the original size.
- Save settings as named **presets** (stored in that browser on that device).
- Save one file at a time, or all at once. On iPhone, **Save to Photos** opens the share sheet; elsewhere you get a .zip.

Videos are re-encoded frame by frame at their original resolution and frame rate, with a bitrate matched to the original. The sound is copied over untouched. Devices without WebCodecs (older than iOS 17) fall back to real-time recording.

## Add it to your iPhone home screen

1. Open the link above in **Safari**.
2. Tap the **Share** button.
3. Tap **Add to Home Screen**, then **Add**.

## Hosting

This is a static site: `index.html`, the icons and `manifest.webmanifest`. It is published with GitHub Pages from the `main` branch.
