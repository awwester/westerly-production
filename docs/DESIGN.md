# Westerly Studio — AI-Assisted Production Design Doc

Exported from the Claude Doc "Westerly Studio — AI-Assisted Production Design Doc" (Nov 6, 2026 version).
The doc is the source of truth; re-export when it changes. The two diagrams are written out as text here.

## Overview

Westerly Studio is a local production setup where Claude Code proposes musical ideas and parts inside Ableton Live, and Adam makes every final call. The target is a first organic house or melodic progressive track that is majority human-made, so it stays releasable on Beatport.

**Goals**

- Go from an idea (mood, BPM, key, reference track) to an Ableton session with chords, bass, arps and an arrangement scaffold in one Claude Code session.
- Use Suno only as a sketchpad: generate directions fast, keep at most one element, rebuild the rest.
- Keep a per-track record of what was AI-generated and what was human-made.
- Reuse prompts, genre rules and templates across tracks instead of starting cold.

**Success criteria**

- Claude Code on the Windows PC can read and write MIDI clips in a running Live set.
- One finished track with DJ-friendly intro and outro, where the final sounds, arrangement edits and mix are Adam's.
- The provenance ledger for that track shows AI contribution clearly in the minority.

**Non-goals**

- Fully AI-generated tracks or bulk output.
- Replacing Ableton with Suno Studio.
- Training or hosting a custom audio model.
- Automated mixing and mastering in v1.

## Constraints and guardrails

The hard line is Beatport: a track must stay majority human-made, so AI output is a starting point, never the finished part.

| Constraint | Design impact |
| --- | --- |
| Beatport rejects fully or majority AI-generated tracks at ingestion, using Beatdapp detection; AI-assisted tracks are accepted if majority human-made, and get tagged ([DJ Mag](https://djmag.com/news/beatport-banning-fully-ai-generated-tracks)) | AI parts stay in the minority. The provenance ledger records every AI-originated element. |
| 60% of surveyed Beatport users said they would not play AI-generated tracks ([DJ Mag](https://djmag.com/news/beatport-banning-fully-ai-generated-tracks)) | Keep AI at the sketch stage. Final sounds, groove and arrangement are Adam's. |
| Suno download caps since Sept 3, 2026: Pro 20/month, Premier 60/month; Premier users in Suno Studio are uncapped ([Suno](https://about.suno.com/blog/suno-updates-tos)) | Do stem and MIDI extraction inside Studio. Budget downloads if staying on Pro. |
| Suno commercial rights apply only to songs downloaded on a paid plan; trial downloads are personal use only ([Suno](https://about.suno.com/blog/suno-updates-tos)) | Never build a release on a free-tier download. |
| Suno will retire all prior models when its new generation launches ([Suno](https://about.suno.com/blog/suno-updates-tos)) | The prompt library is versioned and re-tested after each model change. |
| Ableton Live runs on Windows or macOS, not Ubuntu | Music sessions run on the Windows install of the PC, with Claude Code on that same OS. |
| ableton-mcp talks to Live over a local socket, so both must run on one machine; third-party plugins load unreliably; no audio export; reading notes back from clips is weak; large requests time out ([mcp.directory](https://mcp.directory/blog/ableton-mcp-complete-guide-2026)) | v1 uses stock Live devices, prompts section by section, and adds a note-reading tool in a fork. |

## Architecture

Two paths write into one Live set: Claude Code over ableton-mcp for MIDI and structure, and Adam by hand for Suno harvests, sounds and the mix.

- **Path 1 (Claude):** Claude Code → ableton-mcp MCP server (`uvx ableton-mcp`) → localhost socket → AbletonMCP Remote Script inside Live → MIDI tracks, clips, tempo, arrangement.
- **Path 2 (Adam):** Suno Studio harvests (MIDI), his own synths and samples, MiniLab 3 playing, arrangement edits and the mix, all by hand in Live.

The MCP server and the Remote Script talk over a localhost socket, so Claude Code and Live must run on the same Windows machine.

## Workflow

Each track moves through eight steps; AI does the fast, disposable work early, and Adam owns everything from step 5 on.

1. **Brief.** Adam writes `tracks/<slug>/brief.md`: mood, BPM, key, two or three reference tracks, target length. Claude Code checks it against the genre pack and flags gaps.
2. **Sketch (optional).** Generate 10 to 20 directions in Suno Studio from the prompt library. Pick one, or none.
3. **Harvest.** In Studio, split stems on the pick and export MIDI for the single element worth keeping (a lead, a chord pad or a bassline). Log it in the ledger as AI-originated.
4. **Scaffold in Live.** Claude Code, through ableton-mcp, sets tempo, creates the tracks, loads stock instruments and writes MIDI from the harvested part or the genre pack. One section per prompt to avoid timeouts.
5. **Make it yours.** Replace sounds with your own synths and samples, rewrite or replay parts on the MiniLab 3, rework groove and swing. This step is where the human majority comes from.
6. **Arrange.** Claude lays out a DJ-friendly skeleton in Arrangement View (intro, groove, breakdown, build, main, outro). Adam edits lengths, transitions and automation.
7. **Mix and master.** Adam, by hand, in v1.
8. **Close out.** Update the ledger, export from Live, then play it in a rekordbox set next to the reference tracks before deciding to release.

## Setup

Getting Claude Code talking to Live is a one-time setup on the Windows install of the PC; Suno stays a manual browser step in v1. The step-by-step checklist is in [SETUP-WINDOWS.md](SETUP-WINDOWS.md).

**Prerequisites**

- Ableton Live 10 or newer, on Windows.
- [uv](https://docs.astral.sh/uv/getting-started/installation/), which also fetches a suitable Python for `uvx`.
- Claude Code, running natively on Windows. WSL may not reach Live's localhost socket without extra networking setup, so avoid it here.
- Suno Premier, only once Phase 2 starts.

**Steps** (from the [ableton-mcp README](https://github.com/ahujasid/ableton-mcp))

1. Install uv from its installation page, then open a new terminal so `uvx` is on PATH.
2. Preview where the Remote Script will go, then install it. It lands in `Documents\Ableton\User Library\Remote Scripts\AbletonMCP\`.

   ```powershell
   uvx --from ableton-mcp ableton-mcp-install-script --list-targets
   uvx --from ableton-mcp ableton-mcp-install-script
   ```

3. Restart Live. In Settings → Link, Tempo & MIDI, set a Control Surface slot to **AbletonMCP** with Input and Output set to **None**.
4. Register the server at project scope so it lives in the repo's `.mcp.json`. Disabling telemetry also turns off the opt-in dataset recording, which could otherwise publish prompts and MIDI as training data.
5. Run only one MCP client against Live at a time: Claude Code or Claude Desktop, not both.

**Verify**

- [ ] In a blank Live set, ask Claude Code: "Get information about the current Ableton session."
- [ ] Ask: "Set tempo to 122, create a MIDI track with a stock pad, and write a 4-bar clip of Am, F, C, G." Play it.
- [ ] Restart Live and confirm the Control Surface selection survived.
- [ ] Save the set before every longer agent session.

## Repo layout and Claude Code config

One repo, `westerly-studio`, holds the rules, prompts, genre pack and per-track paperwork; Live projects stay in Ableton's usual folders because they carry large audio files.

```text
westerly-studio/
├── CLAUDE.md                   rules Claude Code follows in every session
├── .mcp.json                   AbletonMCP server config (Setup, step 4)
├── docs/DESIGN.md              this design doc, exported as Markdown
├── .claude/skills/
│   ├── new-track/SKILL.md      brief → tempo, tracks, stock instruments, first 16 bars
│   ├── arrange-dj/SKILL.md     DJ-friendly arrangement skeleton, one section per call
│   └── suno-prompt/SKILL.md    brief → 3 to 5 Suno prompts from the library
├── genre/
│   ├── organic-house.md
│   └── melodic-progressive.md
├── prompts/suno/               versioned prompts, each tagged with the Suno model used
└── tracks/<slug>/
    ├── brief.md
    ├── ledger.md               provenance record (see Provenance ledger)
    ├── harvest/                the Suno stems and MIDI actually kept
    └── session-log.md          what Claude did each session, with the Live project path
```

## Genre knowledge pack

The genre files give Claude starting defaults so it doesn't write generic EDM; the values are approximate, from general genre knowledge, and Adam tunes them by ear. Westerly's north star for every brief: a mind reset, music that frees the mind.

| Attribute | Organic house | Melodic progressive |
| --- | --- | --- |
| Tempo (BPM, approx.) | 115 to 122 | 120 to 124 |
| Harmony | Minor keys, Dorian for warmth; 2 to 4 chord loops that change slowly | Minor keys; 4 to 8 bar progressions that evolve over the track |
| Groove | Swung, shuffled percussion: hand drums, shakers, softer kick | Driving, rolling bassline; straighter 16ths |
| Signature sounds | Acoustic and world instruments (plucked strings, flutes, kalimba), field recordings, warm pads | Plucks, arpeggios outlining the chords, lush pads, an emotional lead |
| DJ arrangement | Long drum-led intro and outro for mixing, a breakdown before the main section | Same, with a longer build into the main section |

**Rules for Claude when writing MIDI**

- Stay in the brief's key and scale; voice chords with smooth movement between them.
- Vary velocity and nudge timing slightly so parts don't sound rigid.
- Leave space: fewer notes, longer notes, room for the lead.
- Build in 8- and 16-bar phrases so the track mixes cleanly in a DJ set.
- In Suno prompts, describe the sound (instruments, mood, tempo, texture) rather than naming artists or labels.

## Provenance ledger

Each track keeps `ledger.md` with one row per musical element, so at release time Adam can show the track is majority human-made. Claude adds a row whenever it writes a part; Adam updates the row when he reworks it.

**Origin values**

- **Human**: Adam wrote, played or designed it.
- **AI-originated, reworked**: started from Suno or Claude; Adam replaced the sound and changed the notes.
- **AI-originated, as is**: AI output kept with only minor edits.

**Release rule:** zero "as is" elements in the final mix, and AI-originated rows clearly in the minority.

```markdown
# Ledger: <track title>

| Element | Origin | Source | What Adam changed | Date |
| --- | --- | --- | --- | --- |
| Main chords | AI-originated, reworked | Suno Studio MIDI export | New voicings, own pad patch, rewrote bars 5 to 8 | 2026-11-20 |
| Drums and percussion | Human | Played on MiniLab 3 | none | 2026-11-20 |
| Bassline | Human | Written in Live | none | 2026-11-21 |

Summary: 1 of 3 elements AI-originated; 0 kept as is.
```

## Milestones

Five phases take the setup from first install to a first releasable track, starting the week of Nov 16; each phase ends at a gate that decides whether to go on. Phases are not to scale; only the start date is set.

| Phase | Work | Gate |
| --- | --- | --- |
| 0 · Setup | Install uv and Remote Script; repo, CLAUDE.md, .mcp.json | Claude writes a playable 4-bar clip in Live |
| 1 · MIDI sketches | Claude plus the genre pack, three 16-bar sketches, no Suno | One sketch worth finishing |
| 2 · Suno trial (optional) | One month of Premier, harvest workflow, prompt library v1 | Keep Suno, or drop it and stay MIDI-only |
| 3 · Custom tools | Fork ableton-mcp for note read-back; add new-track, arrange-dj | Claude revises a clip Adam edited |
| 4 · First track | Full arrangement, own sounds, mix, ledger, rekordbox test | Ledger passes the release rule |

Phase 2 is optional: if MIDI-only sketches are working, skip Suno and go straight to Phase 3.

## Open questions and risks

The biggest unknown is how Beatport judges "majority human-made"; the rest are setup decisions to settle in Phase 0.

**Open questions**

- [ ] Which Live edition is installed: Intro, Standard or Suite? Suite adds Max for Live devices.
- [ ] Suno Pro or Premier? Only Premier includes Studio with uncapped stem and MIDI export. Decide at the Phase 2 gate.
- [ ] Beatport's reporting describes detection plus tagging, but no published threshold for "majority". Is a reworked AI element enough, or should AI stay at MIDI only?

**Risks and mitigations**

| Risk | Mitigation |
| --- | --- |
| A Suno audio stem left in the mix gets flagged by detection | Keep only Suno MIDI, played through Adam's own sounds. Never ship Suno audio. My read: detection works on audio, so this is the safer path. |
| A Live update breaks the third-party Remote Script | Pin the ableton-mcp version in `.mcp.json` once it works; re-run the installer after upgrades. |
| Claude cannot read notes back from existing clips | Phase 3 fork adds a note-reading tool so Claude can revise parts Adam changed. |
| An agent session damages a Live set | Save before every session; Live's undo; CLAUDE.md forbids deleting without asking. |
| Suno retires its current models | Prompt library entries carry the model they were tested on; re-test after a change. |
| Data leaves the machine | Telemetry and dataset recording off via `ABLETON_MCP_DISABLE_TELEMETRY`. |

## Sources

- [Suno: downloads policy and Terms of Service update](https://about.suno.com/blog/suno-updates-tos), Aug 10, 2026
- [DJ Mag: Beatport is banning fully AI-generated tracks](https://djmag.com/news/beatport-banning-fully-ai-generated-tracks), Aug 13, 2026
- [ahujasid/ableton-mcp README](https://github.com/ahujasid/ableton-mcp)
- [mcp.directory: Ableton MCP Server complete guide](https://mcp.directory/blog/ableton-mcp-complete-guide-2026), Jun 22, 2026
