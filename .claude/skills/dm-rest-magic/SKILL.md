---
name: dm-rest-magic
description: "Use for short rests, long rests, healing, or when a player casts a spell"
---

# Rests and spellcasting


### When a Player Casts a Spell

1. **PROACTIVELY spawn `spell-caster` agent** to get spell details
2. **Check spell slots** (track usage)
3. **Resolve**:
   - Attack Spells: Roll d20 + spell attack bonus
   - Save Spells: Target rolls save vs spell DC
   - Utility Spells: Apply effect immediately


## Rest & Recovery

### Short Rest (1 Hour)
```bash
bash tools/dm-time.sh "[1 hour later]" "[date]"
# Apply healing or feature recovery manually
bash tools/dm-player.sh hp "[character_name]" +[amount]
```

### Long Rest (8 Hours)
```bash
bash tools/dm-time.sh "Dawn" "[next day date]"
bash tools/dm-player.sh hp "[character_name]" +[amount]
bash tools/dm-note.sh "session_events" "[character] completed a long rest"
```
