# westerly-production

Westerly's AI-assisted production setup: Claude Code proposes parts inside Ableton Live
through AbletonMCP, and Adam makes every final call. Target: organic house and melodic
progressive tracks that stay majority human-made, so they're releasable on Beatport.

- **Design:** [docs/DESIGN.md](docs/DESIGN.md)
- **First-time setup on Windows:** [docs/SETUP-WINDOWS.md](docs/SETUP-WINDOWS.md)

## What's here
| Path | What it is |
| --- | --- |
| `CLAUDE.md` | Rules Claude Code follows in every session |
| `.mcp.json` | AbletonMCP server config, telemetry off |
| `.claude/skills/` | `new-track`, `arrange-dj`, `suno-prompt` |
| `genre/` | Organic house and melodic progressive defaults |
| `prompts/suno/` | Versioned Suno prompts (Phase 2) |
| `tracks/_template/` | Copy to `tracks/<slug>/` for each new track: brief, ledger, session log, harvest |

Live projects stay in Ableton's own folders; `.als` files and audio are git-ignored.

## Starting a track
1. Open Live with AbletonMCP selected as a Control Surface, and save a blank set.
2. In this folder, run `claude` and say: "New track: <slug>", or fill in
   `tracks/<slug>/brief.md` from the template first.
3. Make it yours, arrange, mix. Keep the ledger honest.
