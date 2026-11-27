---
name: arrange-dj
description: Lay out a DJ-friendly arrangement skeleton for a Westerly track in Ableton Live's Arrangement View, one section per call. Use when Adam asks to arrange a track, build the structure, or move from loops to a full track.
---

# DJ-friendly arrangement

Goal: a skeleton Adam can edit, built in 8- and 16-bar phrases so it mixes cleanly.

1. Read `tracks/<slug>/brief.md` (target length) and `genre/<genre>.md` (DJ arrangement row).
2. Ask Adam to save the Live set.
3. Propose a section map and wait for his OK or edits. Default at the brief's tempo:

   | Section | Bars | What plays |
   | --- | --- | --- |
   | Intro | 32 | Drums only, building percussion; DJ mix-in zone |
   | Groove | 32 | Add bass, then chords at bar 17 |
   | Breakdown | 16 to 32 | Drums out, pad and lead or arp, space |
   | Build | 16 (32 for melodic progressive) | Rising filter or arp density, drums return |
   | Main | 32 to 64 | Everything; vary one element every 8 bars |
   | Outro | 32 | Strip back to drums; DJ mix-out zone |

4. Build **one section per request**: place or duplicate clips into Arrangement View for
   that section only, then report bar positions and what's active. Don't write automation
   unless Adam asks; transitions and automation are his.
5. After the last section, give the total length in bars and minutes:
   minutes = bars × 4 / BPM (4/4 time). Example: 192 bars at 120 BPM = 6.4 minutes.
6. Append a dated entry to `tracks/<slug>/session-log.md`. Arrangement layout isn't a
   musical element, so it gets no ledger row unless you wrote new MIDI.
