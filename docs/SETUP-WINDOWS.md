# Phase 0 setup on Windows

Everything here runs on the **Windows** install of the PC, in PowerShell, with Live and
Claude Code on the same machine. About 15 minutes. Gate at the end: Claude writes a
playable 4-bar clip in Live.

## 1. Install uv
Install uv from its installation page: https://docs.astral.sh/uv/getting-started/installation/
(winget works: `winget install --id=astral-sh.uv -e`). Then **open a new terminal** so
`uvx` is on PATH, and check:

```powershell
uvx --version
```

## 2. Install the AbletonMCP Remote Script
Preview the target folder first, then install:

```powershell
uvx --from ableton-mcp ableton-mcp-install-script --list-targets
uvx --from ableton-mcp ableton-mcp-install-script
```

It should land in `Documents\Ableton\User Library\Remote Scripts\AbletonMCP\`.

## 3. Turn it on in Live
1. Restart Live.
2. Settings → Link, Tempo & MIDI.
3. In a free Control Surface slot pick **AbletonMCP**, with Input **None** and Output **None**.

## 4. Get this repo onto Windows
Clone `https://github.com/awwester/westerly-production` somewhere outside your Ableton project folders,
for example `C:\Users\<you>\code\westerly-production`. `.mcp.json` is already in the repo root
with telemetry and dataset recording off.

## 5. Start Claude Code in the repo
Claude Code must run natively on Windows, not in WSL (WSL may not reach Live's localhost socket).

```powershell
cd C:\Users\<you>\code\westerly-production
claude
```

Approve the project MCP server **AbletonMCP** when Claude Code asks, then check it shows as
connected with `/mcp`. Close Claude Desktop if it also has AbletonMCP configured: only one
MCP client at a time.

## 6. Verify (the Phase 0 gate)
- [ ] In a blank Live set, ask: "Get information about the current Ableton session."
- [ ] Ask: "Set tempo to 122, create a MIDI track with a stock pad, and write a 4-bar clip of Am, F, C, G." Play it.
- [ ] Restart Live and confirm the Control Surface selection survived.
- [ ] Save the set before every longer agent session.

## 7. Once it works
- Note your Live edition (Intro, Standard or Suite) in `genre/*.md` under "Adam's notes",
  so Claude only reaches for devices you have.
- Pin the working version in `.mcp.json`, e.g. `"args": ["ableton-mcp==<version>"]`.
  The latest on PyPI was 1.4.5 on Nov 27, 2026 (pypi.org/project/ableton-mcp).
  After a Live upgrade, re-run step 2.

## If something fails
- `uvx` not found: open a new terminal, or sign out and back in.
- AbletonMCP missing from the Control Surface list: run `--list-targets` again and check
  the folder exists; restart Live after installing.
- Claude Code can't connect: Live must be open with AbletonMCP selected before you start
  Claude Code; make sure nothing else (Claude Desktop) is connected.
