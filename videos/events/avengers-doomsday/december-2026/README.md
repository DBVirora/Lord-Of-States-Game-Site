# Avengers: Doomsday event intro (December 2026)

Plays when a player opens the Avengers: Doomsday event page. Castle Doom throne room, ends on the Lord of Courts logo.

| File | What it is |
|---|---|
| `event_intro_subtitled.mp4` | Main intro with burned-in subtitles. 1920x1080, 30 fps, 27.0 s (810 frames) |
| `event_intro.mp4` | Same intro, no subtitles |
| `event_intro_short.mp4` | Midnight to logo only (frames 650-809), 5.33 s, for repeat visits |
| `event_intro_mobile.mp4` | 1080x1920 portrait version (center crop; the logo section is reframed so the full logo fits) |
| `event_intro_end.png` | Last frame (logo), for the poster / hold after playback |

All videos: H.264 High, yuv420p, faststart, no audio track, under 15 MB.

Browser autoplay needs `muted`:

```html
<video src="videos/events/avengers-doomsday/december-2026/event_intro_subtitled.mp4"
       poster="videos/events/avengers-doomsday/december-2026/event_intro_end.png"
       autoplay muted playsinline preload="auto"></video>
```

## Sound sync (30 fps)

| Frame | Time | Cue |
|---|---|---|
| 0 | 0.00 s | fade in from black, throne room ambience |
| 30 | 1.00 s | clock tick |
| 38-80 | 1.27-2.67 s | braziers ignite |
| 90 | 3.00 s | tick |
| 105-120 | 3.50-4.00 s | mask eyes ignite |
| 162 | 5.40 s | tick |
| 208 | 6.93 s | tick |
| 231 | 7.70 s | cut to Doom on the throne |
| 270-352 | 9.00-11.73 s | Doom rises from the throne |
| 380-394 | 12.67-13.13 s | Doom's eyes ignite |
| 424 | 14.13 s | VO: "The Courts belong to me..." (subtitle 14.10-16.45 s) |
| 488 | 16.27 s | tick |
| 506 | 16.87 s | VO: "Doom answers to no one..." (subtitle 16.85-19.30 s) |
| 582 | 19.40 s | rune starts; pulse at frame 627 (20.90 s) |
| 645-660 | 21.50-22.00 s | clock hands sweep to XII |
| 660 | 22.00 s | BELL + clock face shatters |
| 672-678 | 22.40-22.60 s | flash; full white until frame 690 |
| 690-698 | 23.00-23.27 s | clears to black |
| 698-716 | 23.27-23.87 s | lightning arcs |
| 700-735 | 23.33-24.50 s | logo burns in, crisp by 24.5 s |
| 770-800 | 25.67-26.67 s | glow sweep across the logo |
| 809 | 27.00 s | end, no fade |
