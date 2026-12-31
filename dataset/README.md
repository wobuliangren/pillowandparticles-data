# Pillow and Particles — Episode Catalog Dataset

Long, calm science narrations made to fall asleep to — one question about the natural world per episode, told slowly.

- Channel: [Pillow and Particles](https://www.youtube.com/channel/UCvt_0vXxX4zV94lyEbBGZ1A)
- Contents: every public video on the channel — 101 rows
  (38 long episodes, 63 Shorts), latest published 2026-12-31.
- Files: `pillow-and-particles-episodes.csv` and `pillow-and-particles-episodes.json` (same rows).
- Fields: episode number (long-form sequence in publish order; Shorts
  and compilations unnumbered), title, topic,
  duration (seconds/minutes), publish date, watch URL, type
  (`long` > 180s, otherwise `short`), video ID.
- Source: YouTube Data API, public information only.
- Updates: refreshed daily as new episodes publish; unchanged catalogs
  do not produce new versions.
- License: CC BY 4.0. Please credit Pillow and Particles and link the channel.
