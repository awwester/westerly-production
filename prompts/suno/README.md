# Suno prompt library

One file per prompt family, versioned, each tagged with the Suno model it was tested on.
Suno will retire its current models when its next generation launches, so re-test every
entry after a model change and bump the version.

Rules for prompts:
- Describe the sound (instruments, mood, tempo, texture); don't name artists or labels.
- Keep only one element from a pick (a lead, a chord pad or a bassline), as MIDI where possible.
- Never build a release on a free-tier download.

## File format

```markdown
# <family name>, v<n>
Model tested: <Suno model name>  ·  Last tested: YYYY-MM-DD
Genre: organic-house | melodic-progressive

## Prompt
<the prompt text>

## Notes
<what it tends to produce, what to keep>
```
