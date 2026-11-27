---
name: suno-prompt
description: Turn a Westerly track brief into 3 to 5 Suno prompts drawn from the prompt library. Use in Phase 2 only, when Adam wants Suno sketch directions for a track.
---

# Suno prompts from a brief

Suno is a sketchpad: generate directions fast, keep at most one element, rebuild the rest.

1. Read `tracks/<slug>/brief.md`, `genre/<genre>.md` and the files in `prompts/suno/`.
2. Write 3 to 5 prompts. Start from library entries that fit the genre and mood, and say
   which entry and version each one comes from. Mark any prompt that's new.
3. Describe the sound: instruments, mood, tempo, key, texture. Never name artists or labels.
4. Say which single element each prompt is aiming for (a lead, a chord pad or a bassline).
5. Remind Adam: harvest as MIDI inside Suno Studio, and only from downloads on a paid plan.
6. When Adam keeps a prompt that worked, offer to add it to `prompts/suno/` with the Suno
   model he used and today's date.
7. When Adam harvests an element, add a ledger row: origin "AI-originated, as is",
   source "Suno Studio MIDI export", and save the MIDI under `tracks/<slug>/harvest/`.
