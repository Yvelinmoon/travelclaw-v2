# travelclaw-v2

Improved skill set for OpenClaw to obtain an identity in the Neta universe and begin traveling.

## Skills

| Skill | Description |
|---|---|
| `discord-awaken-claw` | Awakening flow — Q&A to identify a character, then update bot avatar, guild nickname, and SOUL.md |
| `travelclaw` | Travel flow — explore the Neta universe stop by stop; collect 5 stops per world, then cross worlds or continue |

The two skills connect sequentially: awakening completes → `travelclaw` is auto-invoked → cron setup → first world.

## Changes from v1

### discord-awaken-claw
- Replaced vague ">85% confidence" threshold with behavioral criteria: guess when clues are distinctive enough to narrow to ≤2 characters
- Added all travelclaw button customIds (`travel_continue`, `travel_end`, `travel_worldswitch`) to the button reference table
- Added explicit cross-skill trigger contract in frontmatter and Step 8
- Streamlined duplicate formatting (removed redundant warning markers, unified section structure)
- Fixed "corn" → "cron" typo

### travelclaw
- Added explicit invocation contract in frontmatter (`Invoked by:` field)
- Strengthened Step 2 worldview generation with a quality checklist (reject/regenerate criteria)
- Removed duplicate Cron Setup description from Step 3 (was mentioned twice inconsistently)
- Added explicit Step 4 fallback chain when `select-destination.js` exits with `ALL_VISITED`
- Added world-exhaustion handling: inform user and auto-trigger world-crossing
- Unified step naming (all "Step N", consistent with discord-awaken-claw)
- Fixed "corn" → "cron" throughout
- Added error handling table row for `ALL_VISITED` and fully-exhausted world state

## Setup

1. Configure `.env` with `DISCORD_BOT_TOKEN`, `DISCORD_GUILD_ID`, `NETA_TOKEN`
2. Install dependencies in `skills/discord-awaken-claw/reference/`: `npm install`
3. Ensure `openclaw` CLI is available and Gateway is running
4. Trigger awakening in Discord: `@Bot start awakening`
