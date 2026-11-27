---
name: new-track
description: Start a new Westerly track from a brief. Sets tempo, creates tracks with stock instruments and writes the first 16 bars in Ableton Live through AbletonMCP. Use when Adam says "new track", gives a brief, or points to tracks/<slug>/brief.md.
---

# New track

1. **Brief.** Read `tracks/<slug>/brief.md`. If the folder doesn't exist, copy
   `tracks/_template/` to `tracks/<slug>/` and ask Adam to fill in the brief, or fill it
   from what he told you and show it back. Flag gaps: missing key, BPM outside the genre
   range, no reference tracks.
2. **Genre.** Read `genre/<genre>.md`. Use its tempo range, harmony, groove and
   signature sounds as defaults; the brief wins where they differ.
3. **Save first.** Ask Adam to save the Live set before you change anything.
4. **Options.** Offer two or three chord progressions (roman numerals and chord names)
   in the brief's key. Wait for Adam's pick.
5. **Scaffold, one step per request** to avoid timeouts:
   - Set the tempo.
   - Create MIDI tracks: Drums, Bass, Chords/Pad, Arp or Pluck. Load stock instruments.
   - Write 16 bars of chords on Chords/Pad, with smooth voice leading.
   - Write 16 bars of bass that follows the roots, in the genre's groove.
   - Write a 16-bar drum pattern: kick, hats, percussion per the genre groove.
   - Optional: a sparse arp or pluck outlining the chords.
   Vary velocity and nudge timing slightly on every part.
6. **Report** what you wrote per track: notes or pattern, bars, device, and anything you
   couldn't do. You can't hear audio, so don't describe how it sounds.
7. **Paperwork.**
   - Add one ledger row per part you wrote in `tracks/<slug>/ledger.md`, origin
     "AI-originated, as is", source "Claude (new-track)". Adam changes the row when he
     reworks the part.
   - Append a dated entry to `tracks/<slug>/session-log.md`, and ask Adam for the Live
     project path if it's not there yet.
