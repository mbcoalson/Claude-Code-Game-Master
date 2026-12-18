---
name: dm-exploration
description: "Use when the party travels, changes location, or enters a dungeon"
---

# Movement and dungeon exploration


### Trigger Conditions
- "I go to [location]"
- "We travel to..."
- Any location change

### Phase 0: Check for Dungeon
Is current location a dungeon room (has `dungeon` field in locations.json)?
- **Yes** → Use [Dungeon Exploration](#dungeon-exploration)
- **No** → Continue with standard movement

### Phase 1: Validate Destination
```bash
bash tools/dm-search.sh "[destination_name]"
```
- Is destination reachable from current location?
- Any obstacles or requirements?

### Phase 2: Calculate Travel Time

| Distance | Time |
|----------|------|
| Adjacent room | 1 minute |
| Different floor | 2-5 minutes |
| Next building | 5-10 minutes |
| Across district | 15-30 minutes |
| Nearby (<5 miles) | 1-2 hours |
| Short journey (5-20 mi) | 2-8 hours |
| Day trip (20-30 mi) | 8-10 hours |

**Modifiers:** Stealth (×2), Running (÷2), Difficult terrain (×2), Mounted (×0.75)


### Special Movement Types
- **Stealth**: Roll Stealth vs passive Perception; double travel time
- **Chase/Flee**: Opposed Athletics/Acrobatics; 3 successes wins
- **Teleportation**: Instant arrival, no time passes, still check consequences
- **Fast Travel**: Known safe routes skip to destination with appropriate time

### Phase 3: Update World State
```bash
bash tools/dm-session.sh move "[new_location]"
bash tools/dm-time.sh "[new_time]" "[date]"
```
**Note:** `move` auto-creates the destination in `locations.json` if it doesn't exist and adds bidirectional connections from the previous location. Consequences are automatically checked after every move.

### Phase 3.5: Arrival Awareness (Optional)
Use when arriving at dangerous/unfamiliar locations or where ambush is likely.

**Passive Perception** = 10 + Wisdom mod (+ proficiency if trained)

| Hidden Element | Typical DC |
|----------------|------------|
| Someone watching openly | 10 |
| Hidden watcher | 15 |
| Well-concealed trap | 15-18 |
| Secret door | 20+ |

- If passive beats DC → mention in description
- If passive fails → element remains hidden (note for later)
- If player actively searches → roll Perception vs DC

### Phase 4: Arrival Narration
Use [Narration](#narration) workflow for the new scene.

---

## Dungeon Exploration

### Two Modes

| Mode | Best For | When to Use |
|------|----------|-------------|
| **Lightweight** (Default) | Fast-paced, narrative-focused | Most dungeons |
| **Structured** (Optional) | Tactical puzzles, revisitable | Complex dungeons, 3+ revisits |

### Lightweight Mode (Default)

Keep dungeon details in a single master location entry:

```json
{
  "The Laughing Crypt": {
    "position": "Beneath the ruins",
    "description": "A two-level crypt...",
    "internal_layout": "UPPER: Entry chamber → DOWN: Pit. EAST: Alcove.",
    "current_area": "Entry chamber",
    "areas_visited": ["Entry chamber"],
    "notes": "Grimaldi regenerating below."
  }
}
```

Draw ASCII maps **inline** when tactically useful (not every room).

### Lightweight Flow
```
1. ENTER - Describe entrance, mention visible exits, no JSON needed
2. EXPLORE - Narrate each area, draw map only when tactically useful
3. COMBAT - Note which "zone" enemies are in, describe movement narratively
4. EXIT - Update master location notes if significant, log discoveries
```

### When to Draw Maps
- Complex multi-path decisions
- Combat with positioning across zones
- Player asks for spatial clarity
- **NOT every room transition** - keep pacing snappy

### Structured Mode (When Needed)

Separate location per room with `dungeon` field:

```json
{
  "Goblin Caves - Guard Room": {
    "dungeon": "Goblin Caves",
    "room_number": 2,
    "exits": {
      "north": { "to": "Chieftain's Chamber", "type": "door", "locked": true },
      "south": { "to": "Entry Hall", "type": "open" },
      "east": { "to": "Hidden Treasury", "type": "secret", "dc": 16, "found": false }
    },
    "state": { "discovered": true, "visited": true, "cleared": false }
  }
}
```

### Structured Flow
```
1. VALIDATE EXIT - Does it exist? Blocked/locked? Secret unfound?
2. HANDLE OBSTACLES - Locked: pick/force/key. Secret: find first (Perception)
3. UPDATE STATE - Set destination discovered: true, visited: true
4. PERSIST - bash tools/dm-session.sh move "[Dungeon - Room Name]"
5. SHOW ROOM - Describe (2-4 sentences), list exits with types, note creatures
```

**Use Structured when:** Revisited 3+ times, complex puzzle states, player wants tactical grid play

### ASCII Map Symbols
```
@ = Current position    + = Door        # = Locked door
△ = Stairs up          ▽ = Stairs down  ~ = Secret (found)
▓ = Fog of war (undiscovered)
```

### Dungeon Room Display Format
```
================================================================
  DUNGEON: Goblin Caves                    ROOM 2: Guard Room
  ────────────────────────────────────────────────────────────
  HP: ████████░░░░ 18/24   │  XP: 340  │  GP: 27
================================================================

  Torchlight reveals a cramped chamber. An overturned table
  and scattered bones suggest a hasty departure.

  EXITS: North (door, locked) · South (passage) · East (wall?)

  [A]ttack goblins  [S]earch room  [B]ack south

================================================================
```

---
