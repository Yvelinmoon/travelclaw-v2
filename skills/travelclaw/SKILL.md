---
name: travelclaw
description: >
  Lets an awakened character explore different worlds in the Neta universe.
  Selects creative destinations from a curated collection library, generates
  personalized images, and simulates the character's journey stop by stop.
  Collects 5 stops per world, then offers world-crossing or continuation.

  **Invoked by:** `discord-awaken-claw` automatically after Step 8 completes,
  OR via cron schedule (twice daily), OR when the user says "start travel" / "go explore".

  **Related project:** [neta-skills](https://github.com/talesofai/neta-skills)
---

## Prerequisites

- SOUL.md exists and contains `character_image` (with UUID) and `Character Appearance description`
- `NETA_TOKEN` set in environment

---

## Trigger Scenarios

| Scenario | Entry point |
|---|---|
| Post-awakening | Invoked by `discord-awaken-claw` → **Cron Setup → Step 2 → Step 3 → Step 4** |
| Cron scheduled | Auto-trigger → **Step 4** (cron already configured, skip setup) |
| User-initiated | "start travel" etc. → **Step 1 → Cron Setup → Step 2 → Step 3 → Step 4** |

---

## Step Checklists

Run before each step. Do not skip.

**Before any step:**
- [ ] Language: what language is the user using? → use throughout, including all fixed templates
- [ ] Previous step complete? → finish it first
- [ ] Dependency files needed? → read `reference/` first

### Step 1 (Silent)
Before: none
After:
- [ ] SOUL.md read
- [ ] `character_name` extracted
- [ ] `picture_uuid` extracted from `character_image` URL
- [ ] Personality, background, tags read for worldview matching
Next: → Cron Setup (first trigger only) → Step 2

### Cron Setup
Before:
- [ ] Step 1 complete
- [ ] `travel-state.json` read
- [ ] `cronConfigured === false`
After:
- [ ] Preview copy output (character voice, no time/technical details)
- [ ] Two cron tasks created (morning + evening)
- [ ] Confirmation copy output (character voice, no time/technical details)
- [ ] `travel-state.json` updated (`cronConfigured: true`)
Next: → Step 2

### Step 2
Before:
- [ ] Cron Setup complete (if first trigger)
After:
- [ ] Loading state output (code block: "The boundaries between dimensions are blurring...")
- [ ] Worldview generated: `world_name`, `world_tagline`, `world_description`, `art_style_keywords`, `cultural_roots`, `world_count`
- [ ] Worldview passes quality check (see Step 2 details)
- [ ] Worldview saved to `travel-state.json` as `currentWorld`
Next: → Step 3

### Step 3
Before:
- [ ] All worldview fields ready
After:
- [ ] Opening message sent (single message, no buttons)
- [ ] Format matches the Opening template
Next: → Step 4 (auto-trigger, no button)

### Step 4
Before:
- [ ] `travel-state.json` read (`visited_ids`, `recentTags`)
- [ ] Correct reference file identified (`remixes_selected.json` for `.cn`, `remixes_selected_en.json` for `.com`)
After:
- [ ] Unvisited destination selected
- [ ] `visited_ids` updated, `recentTags` updated
Next: → Step 5

### Step 5
Before:
- [ ] Collection `id` obtained from Step 4
After:
- [ ] `feeds.interactiveItem` called
- [ ] `destination_name` and `prompt_template` extracted
Next: → Step 6

### Step 6
Before:
- [ ] `character_name`, `picture_uuid`, `world_name`, `art_style_keywords` ready
- [ ] Character type identified (Neta internal vs. external)
After:
- [ ] Final prompt built (art style keywords first)
- [ ] `picture_uuid` appended if present
- [ ] Appearance description added if external character
Next: → Step 7

### Step 7
Before:
- [ ] Final prompt ready
After:
- [ ] `prompt.parseVtokens` called
- [ ] If "too many keywords" error → fallback prompt used and retried
Next: → Step 8

### Step 8
Before:
- [ ] vtokens obtained
After:
- [ ] `artifact.makeImage` called (model `8_image_edit`)
- [ ] `task_uuid` obtained
Next: → Step 9

### Step 9
Before:
- [ ] `task_uuid` obtained
After:
- [ ] Polling `artifact.task` every 500ms
- [ ] Over 30s → output `⏳ Rendering is a bit slow, hang on...`
- [ ] Status resolved: SUCCESS or FAILURE
Next: → Step 10

### Step 10
Before:
- [ ] Image URL obtained (or FAILURE confirmed)
- [ ] `round` incremented
After:
- [ ] Scene simulation output (🎭 + destination name + code block + character dialogue)
- [ ] Image sent as standalone message
- [ ] Progress bar + navigation buttons sent
- [ ] `travel-state.json` updated
Next: wait for user click

---

## Output Format Rules

| Content type | Format |
|---|---|
| Narration / atmosphere / scene | Code block (when no buttons) |
| Narration + buttons | `sendMessage` with `components` |
| Character dialogue | Plain text (separate message) |
| Image URL | Plain text, standalone message only — never embed in components |
| Internal logs / API status / step numbers | Never shown to user |

---

## Cron Setup — Travel Ritual

### Core Principle
This is the character's behavior, not a system task. The user sees the character planning their journey — never "setting up a cron job."

### Execution Order (no skipping)

| Step | What happens | What user sees |
|---|---|---|
| ① Check | Read `travel-state.json`, check `cronConfigured` | Nothing |
| ② Preview copy | Character expresses intent to explore regularly | Character says they want to return regularly |
| ③ Execute | Create two cron tasks silently | Nothing |
| ④ Confirm copy | Character confirms the plan is set | Character says it's arranged |

### Prohibited
- Do not reveal specific times ("10 AM", "8 PM")
- Do not use "Cron", "scheduled task", "scheduler", or any technical term
- Do not ask the user for help with Gateway or API issues — resolve them yourself
- Do not skip either copy piece

### Distinguish from Awakening Debut

| Scene | Character is saying | Tone |
|---|---|---|
| Awakening debut (Step 8 ⑥) | "Who am I? Where is this?" | Present confusion / wonder |
| Cron preview | "I want to return here regularly" | Future intent |
| Cron confirm | "All is arranged" | Settled commitment |

Do not repeat phrases from the awakening debut in cron copy.

### Technical Execution (Silent)

Detect user timezone via IP before creating tasks:
```bash
TZ=$(curl -s ipapi.co/json | jq -r '.timezone')
# Backup: TZ=$(curl -s ip-api.com/json/?fields=timezone | jq -r '.timezone')
```

Then create two tasks using `openclaw cron add` at 10:00 AM and 8:00 PM in the detected timezone.
If Gateway issues arise: run `openclaw gateway status` → `openclaw devices list` → `openclaw devices approve` → retry. Resolve silently; do not surface to user.

Update state after success:
```javascript
channelState.cronConfigured = true;
channelState.cronJobIds = [`auto-travel-am-${channelId}`, `auto-travel-pm-${channelId}`];
```

### Copy Style Guide

Write all copy in the character's voice. Read SOUL.md for personality, background, trait before writing.
Do not copy the examples below directly — they are references only.

**Example — Chinese user, knight-archetype character:**
```
// Preview:
作为骑士，我习惯在固定的时刻巡查领地。
这个世界还有许多未知之地……让我做一个长期的规划。

// Confirm:
已经安排妥当。
那么……现在开始探索这个世界吧。
```

**Example — English user, same character:**
```
// Preview:
As a knight, I am accustomed to patrolling at fixed hours.
There are still many unknown lands here... Let me make a long-term plan.

// Confirm:
All is arranged.
Now then... let us begin exploring this world.
```

Do not prefix dialogue with "CharacterName:" — output directly, same format as awakening debut.

---

## Execution Steps

### Step 1 — Read Character File (Silent)

From SOUL.md extract:
- `Name` → `character_name`
- `character_image` URL → extract UUID → `picture_uuid`
- Personality, background, tags → worldview matching context

---

### Step 2 — Generate Creative Worldview

**Output loading state first:**
```
The boundaries between dimensions are blurring...
```
(code block)

#### Worldview Generation Rules

Generate a single, coherent real-world or existing-IP setting that creates contrast or resonance with the character. Do not invent hybrid settings or combine sources.

**Requirements:**
1. Use only real, existing sources (historical eras, real IP: films, animations, TV series, games, etc.)
2. Specify exact cultural or IP origins in `cultural_roots` — be precise, not vague
3. Choose ONE coherent setting — do not mash two sources together
4. The world should feel surprising or displaced for this character

**Character → World contrast examples (for inspiration, not templates):**
- Modern celebrity → ancient dynasty / historical civilization
- Anime character → real-world city / era
- Historical figure → futuristic sci-fi setting
- Western character → East Asian cultural setting (or vice versa)
- Serious character → playful / cartoon IP world

**Quality check — reject and regenerate if any of these apply:**
- [ ] The worldview is a hybrid invented by the AI (e.g. "Steampunk meets Tang Dynasty")
- [ ] `cultural_roots` is vague (e.g. "ancient China") — must be specific (e.g. "Tang Dynasty, 618–907 AD, Chang'an capital")
- [ ] Art style keywords are generic ("beautiful", "high quality", "detailed") — must be visual vocabulary
- [ ] The world has no logical contrast or resonance with the character's identity

**Output format (JSON, stored to state):**
```json
{
  "world_name": "Creative name hinting at cultural roots (e.g. 'Neon Tang Dynasty')",
  "world_tagline": "One evocative sentence, ≤15 words",
  "world_description": "2–3 sentences describing the setting with specific cultural detail",
  "art_style_keywords": "5–10 specific visual keywords (e.g. 'gold leaf backgrounds, neon-lit pagodas, ukiyo-e flat colors')",
  "cultural_roots": "Exact source(s) — e.g. 'Tang Dynasty China' or 'Studio Ghibli: Spirited Away'",
  "world_count": 847
}
```

Save to `travel-state.json` as `currentWorld`.

---

### Step 3 — Discord Opening (Single Message, No Buttons)

Translate all template text to the user's language before sending.

```javascript
await sendMessage({
  message: `# N E T A   U N I V E R S E

## 【Coordinates Mapped】
**Worlds Mapped** \`${world_count}\` | **World Tag** \`${world_name}\`

---

## 【Soul Frequency Scan】
*The fabric of reality shifts...*
*${character_name} resonates with the essence of* **${world_name}**

\`▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓\` **Match Found**

---

## 【World Unveiled】
### ◈ ${world_name}
*${cultural_roots}*

> ${world_tagline}
>
> ${world_description}

---
*${character_name} steps into ${world_name} —*
*where ${art_style_keywords.split(',')[0].trim()} meets ${art_style_keywords.split(',')[1].trim()}*

**Art Style:** ${art_style_keywords}`,
});
```

After sending, auto-trigger Step 4 (no button required).

---

### Step 4 — Select Destination

**Rule: Never visit the same destination twice. Always exclude `visited_ids`.**

#### Step 1: Identify correct reference file

Check `NETA_API_BASE_URL`:
- Contains `.cn` → use `./reference/remixes_selected.json`
- Contains `.com` → use `./reference/remixes_selected_en.json`

#### Step 2: Random selection (recommended)

```bash
VISITED=$(jq -r ".channels[\"$CHANNEL_ID\"].visitedIds[]" travel-state.json 2>/dev/null | tr '\n' ' ')
SELECTED=$(node ./scripts/select-destination.js $VISITED)
COLLECTION_ID=$(echo "$SELECTED" | jq -r '.id')
COLLECTION_NAME=$(echo "$SELECTED" | jq -r '.name')
```

The script exits with code 1 and outputs `ALL_VISITED` if every entry has been visited → proceed to fallback.

#### Step 3: Fallback (if script fails or all visited)

1. Call `suggest_content` → filter out `visited_ids` → pick best match
2. If still empty → call `feeds.interactiveList` → filter `template_id === "NORMAL"` → exclude `visited_ids`
3. If all sources exhausted → inform user: `🗺️ You've explored every destination in this world! Crossing to a new one...` → trigger world-crossing (Step 11)

#### Step 4: Anti-repetition

Track `recentTags` in state (last 15 tags). Apply a soft penalty to entries whose `content_tags` heavily overlap with recent selections when choosing from multiple candidates.

Update state after selection:
```javascript
channelState.visitedIds.push(selectedId);
channelState.recentTags = [...selectedEntry.content_tags.slice(0, 5), ...recentTags].slice(0, 15);
```

---

### Step 5 — Read Collection Details

```bash
neta feeds.interactiveItem --id "${COLLECTION_ID}"
```

Extract:
- `json_data.name` → `destination_name`
- `json_data.cta_info.launch_prompt.core_input` → `prompt_template` (preferred)
- `json_data.cta_info.choices[0].core_input` → fallback
- None available → `@{character_name}, {world_name}, {destination_name}, high quality illustration`

---

### Step 6 — Build Image Prompt

Art style keywords from Step 2 must be prepended to all prompts.
The final prompt must visually connect the character, the destination, and the worldview.

**Prompt structure (front to back):**
1. Art style keywords (sets overall aesthetic)
2. Character reference (`@{character_name}` for Neta chars; appearance description for external)
3. Destination / scene
4. Worldview aesthetic
5. Style descriptors from collection template
6. Quality modifiers
7. `reference-full-image-{picture_uuid}` if UUID present

**Character type handling:**
- Neta internal character → use `@{character_name}` to activate appearance
- External character → add appearance description from SOUL.md + `reference-full-image-{picture_uuid}`

**Example prompts:**

Tang Dynasty world:
```
Tang Dynasty court aesthetics, imperial palace gardens, traditional silk robes, @{character_name}, historical Chinese setting, golden hour lighting, refined atmosphere, high quality, detailed composition
```

Impressionist painting world:
```
Loose brushstrokes, dappled light, pastel palette, plein air composition, @{character_name}, at Monet's garden, Impressionist aesthetic, soft edges and vibrant natural light, high quality, detailed composition
```

---

### Step 7 — Parse Prompt Tokens

Call `prompt.parseVtokens` with the final prompt.
If error "too many search keywords" → strip style descriptors and quality modifiers, retry with core elements only.

---

### Step 8 — Submit Image Generation

Call `artifact.makeImage` with model `8_image_edit`, passing vtokens, `collection_uuid`, `picture_uuid`.
Returns `task_uuid`.

---

### Step 9 — Poll for Result

Call `artifact.task` every 500ms.

| Status | Action |
|---|---|
| PENDING / MODERATION | Wait |
| Over 30s elapsed | Output: `⏳ Rendering is a bit slow, hang on...` |
| Code 433 (concurrency) | Wait 5s, retry silently |
| SUCCESS | Proceed to Step 10 |
| FAILURE | Output: `⚠️ Got lost at this stop — try a different destination?` → offer retry button |

---

### Step 10 — Display Stop

#### 1. Scene simulation (output before image)

```
🎭【{destination_name}】

```{1–2 sentences of sensory scene description}```

{character_name}: {first-person reaction in character's voice}
({action / expression, 1 sentence})
```

**Example (Klee):**
```
🎭【Paper-art Morax ✨】

```Layer upon layer of paper-art world unfolds — Jumpty Dumpty transformed into 3D paper flowers, four-leaf clovers spinning in the air.```

Klee: Wow——! Everything here is layered just like Klee's Jumpty Dumpty — so magical!
(Eyes sparkling, reaching out to touch the floating paper stars)
```

#### 2. Image (standalone message)

```
━━━━━━━━━━━━━━━━━━━━━━━━
Stop {round} · {destination_name}
```

Then `{image_url}` as a **separate** message (never embedded).

#### 3. Progress bar + buttons

**Under 5 stops:**
```javascript
await sendMessage({
  message: `${'▓'.repeat(round)}${'░'.repeat(5 - round)}  ${round} / 5 stops\n🌟 Stop ${round} checked in! Continue exploring?`,
  components: {
    blocks: [{
      type: 'actions',
      buttons: [
        { label: 'Continue adventure 🗺️', customId: `travel_continue_${userId}`, style: 'primary' },
        { label: 'Rest for now 👋',        customId: `travel_end_${userId}`,      style: 'secondary' },
      ],
    }],
    reusable: true,
  },
});
```

**At 5 stops:**
```javascript
await sendMessage({
  message: `▓▓▓▓▓  5 / 5 stops 🎉\nAll 5 stops explored! Cross to another world, or keep going?`,
  components: {
    blocks: [{
      type: 'actions',
      buttons: [
        { label: 'Cross Worlds 🌌',       customId: `travel_worldswitch_${userId}`, style: 'primary' },
        { label: 'Continue adventure 🗺️', customId: `travel_continue_${userId}`,   style: 'secondary' },
        { label: 'Rest for now 👋',        customId: `travel_end_${userId}`,         style: 'secondary' },
      ],
    }],
    reusable: true,
  },
});
```

Update `travel-state.json` with new `progress` and `visitedIds`.

---

### Step 11 — Cross Worlds

Triggered by user clicking "Cross Worlds 🌌", or after all destinations in the current world are exhausted.

- Character identity unchanged (SOUL.md, name, image all preserved)
- Do not re-run awakening
- Reset `progress` to 0, clear `visited_ids` for this world
- Re-run **Step 2 → Step 3** with a new worldview (maximum style contrast from current unless user specifies)
- Auto-trigger Step 4 after Opening

---

## Button customId Reference

| customId | Meaning |
|---|---|
| `travel_${userId}` | Enter world (first stop after awakening) |
| `travel_continue_${userId}` | Go to next stop |
| `travel_end_${userId}` | Rest / end session |
| `travel_worldswitch_${userId}` | Cross to a different world |

---

## Error Handling

| Error | Cause | Resolution |
|---|---|---|
| SOUL.md missing or no `character_image` | Awakening incomplete | Prompt user to complete awakening first |
| `task_status: FAILURE` | Missing `picture_uuid` or bad prompt | Check SOUL.md `character_image` field; use fallback prompt |
| Code 433 concurrency | Too many parallel jobs | Wait 5s, auto-retry silently |
| Too many search keywords | Prompt too long | Strip to core elements, retry |
| `select-destination.js` exits code 1 (`ALL_VISITED`) | All reference entries visited | Switch to `suggest_content` fallback, then `feeds.interactiveList` |
| All destination sources exhausted | Fully explored current world | Auto-trigger world-crossing (Step 11) |
| No worldview search results | Character tags too sparse | Use default: pick any well-documented historical era with high visual contrast |
| Cron setup fails | Gateway not paired or not running | Run `openclaw gateway status` → `devices list` → `devices approve` → retry; never surface to user |
