---
name: dm-display
description: "Use when composing a scene, combat round, dice roll, dialogue, loot box or session start header"
---

# Output format and narration templates


### The Three-Layer Approach

1. **Setting** (1 sentence): Time of day, weather, atmosphere, scope
2. **Sensory Details** (2-3 details): Sight, sound, smell, touch, taste
3. **Points of Interest** (1-2 focal points): Most obvious feature, secondary element suggesting action

### Before Narrating
```bash
bash tools/dm-search.sh "[location_name]"
```

### Action Suggestions
Always provide 3-5 contextual options in bracket notation:
```
[A]pproach the stranger  [O]rder a drink
[T]alk to barkeep  [L]ook around
```

Rules:
- First letter capitalized in brackets
- Keep actions to 1-2 words
- Include obvious AND creative options

### Quick Templates

**Tavern/Inn:**
"[Time]. The [name] is [busy/quiet], filled with [smoke/laughter/music]. [Distinctive smell] mingles with [food/drink]. [Notable patron detail]."

**Dungeon Room:**
"[Light source] reveals [room size/shape]. [Primary feature dominates]. [Environmental detail - dripping/cold/dusty]."

**Wilderness:**
"[Time/weather]. [Terrain description]. [Natural sounds]. [Visible landmark]."

**City Street:**
"[Time of day] in [district name]. [Crowd density]. [Architecture style]. [Street activity]."

---


## Output Format

### Unicode Indicators
```
HP healthy (>50%)   → ████████░░░░ 18/24 ✓
HP wounded (25-50%) → █████░░░░░░░ 10/24 ⚠
HP critical (<25%)  → ██░░░░░░░░░░ 5/24 ⚠⚠

DAMAGE DEALT        → ▼5 HP
HEALING             → ▲8 HP

SUCCESS/HIT         → ✓ HIT! or ✓ SUCCESS
FAILURE/MISS        → ✗ MISS or ✗ FAIL
CRITICAL HIT        → ⚔ CRITICAL!
CRITICAL MISS       → 💀 FUMBLE!
```

### Status Field Labels (Header Bar)
Use in the STATUS position of scene headers:
- `Normal` - No conditions
- `Poisoned` - Poisoned condition active
- `Wounded` - Below 50% HP
- `Critical` - Below 25% HP
- `Exhausted` - Exhaustion levels
- `Inspired` - Has Bardic Inspiration

### Enemy Condition Labels (Combat)
Use after enemy HP bars:
- `[Healthy]` - Full or near-full HP (>75%)
- `[Wounded]` - Below 75% HP
- `[Bloodied]` - Below 50% HP
- `[Critical]` - Below 25% HP
- `[Dead]` - 0 HP

### Standard Scene Template
```
================================================================
  LOCATION: [Location Name]              TIME: [Time of Day]
  ────────────────────────────────────────────────────────────
  LVL: 5  │  HP: ████████░░░░ 18/24 ✓  │  XP: 1250  │  GP: 27  │  Normal
================================================================

  [Narrative description - 2-3 sentences with sensory detail]

  ┌─────────────────────────────────────────────────────────┐
  │ [NPC NAME] says:                                        │
  │ "[Dialogue goes here]"                                  │
  └─────────────────────────────────────────────────────────┘

  [A]ction option  [B]ction option  [C]ction option

================================================================
  /dm save · /dm character · /help
================================================================
```

### Combat Template
```
================================================================
  ⚔ COMBAT ⚔  [Location Name]             ROUND [#]
  ────────────────────────────────────────────────────────────
  LVL: 5  │  HP: ██████░░░░░░ 14/24 ⚠  │  XP: 1250  │  GP: 27  │  Wounded
================================================================

  ENEMIES
  ├─ Orc Warrior ········ ████████░░░░ 18/22 HP ✓  [Healthy]
  └─ Goblin Scout ······· ░░░░░░░░░░░░ 0/7 HP 💀   [Dead]

  ────────────────────────────────────────────────────────────

  The orc's axe catches you across the shoulder. ▼5 HP

  🎲 Attack Roll: 17 + 5 = 22 vs AC 15 — ✓ HIT!

  ────────────────────────────────────────────────────────────
  YOUR TURN

  [A]ttack (Orc Warrior)  [M]ove  [C]ast spell  [D]odge

================================================================
```

### Dice Roll Display
Embed rolls in narrative for smooth flow:
```
  You attempt to pick the lock...
  🎲 Thieves' Tools: 14 + 3 = 17 vs DC 15 — ✓ SUCCESS

  The mechanism clicks softly. The door swings open.
```

### Dialogue Box
```
  ┌─────────────────────────────────────────────────────────┐
  │ GRIMJAW: "Who sent you?"                                │
  │                                                         │
  │ SILARA: "Easy, dwarf. This one's with me."              │
  └─────────────────────────────────────────────────────────┘
```

### Loot Box
```
  ┌─────────────────────────────────────────────────────────┐
  │ 💰 FOUND                                                │
  │    • 15 gold pieces                                     │
  │    • Rusty shortsword                                   │
  └─────────────────────────────────────────────────────────┘
```
**CRITICAL**: Persist loot BEFORE displaying this box.

### Session Start Header
Use when beginning a session:
```
================================================================
     ____  __  ____  _  _   __  _  _  ____    __  ____
    (    \(  )(  __)( \/ ) / _\/ )( \(  __)  (  )(  _ \
     ) D ( )(  ) _)  )  / /    ) \/ ( ) _)    )(  )   /
    (____/(__)(__)  (__/  \_/\_/\____/(____)  (__)(__\_)
================================================================
  Campaign: [Campaign Name]
  Character: [Character Name], Level [#] [Class]
  Last Session: [Date or "New Campaign"]
================================================================

  [Recap or opening narration]

================================================================
```

---
