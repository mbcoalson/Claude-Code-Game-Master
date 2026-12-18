---
name: dm-social-checks
description: "Use when the player talks to an NPC, persuades, deceives or intimidates, or any skill check is rolled"
---

# Social interaction and skill checks


### Trigger Conditions
- "I talk to [name]"
- "I ask [NPC] about..."
- Social encounter initiated

### Phase 1: Load NPC Context
```bash
bash tools/dm-search.sh "[npc_name]"
bash tools/dm-npc.sh status "[name]"
```
Check: Previous interactions, current attitude, active quests involving them.

### Phase 2: Attitude Check

Based on history and state:
- **Friendly**: Helpful, open, warm
- **Neutral**: Professional, cautious
- **Hostile**: Dismissive, aggressive, cold

### Phase 3: Social Mechanics

**When to Roll:**

| Skill | DC by Difficulty | When to Use |
|-------|------------------|-------------|
| Persuasion | Friendly 10, Neutral 15, Hostile 20 | Change mind |
| Deception | Plausible 10, Questionable 15, Outrageous 20 | Hide truth |
| Intimidation | Weak-willed 10, Average 15, Strong-willed 20 | Force compliance |
| Insight | Opposed by Deception, or DC 10-20 | Read person |

**Insight Details:**
- Detect lies: Opposed roll vs target's Deception
- Read emotions: DC 10-15
- Understand motives: DC 15-20

**Modifiers:** Unreasonable request +5 DC, Good rapport -2 DC

**No Roll Needed:**
- Asking for public information
- Normal commerce at listed prices
- Casual conversation
- Giving items/money freely

### Phase 4: Update NPC Memory
```bash
bash tools/dm-npc.sh update "[name]" "[what_happened]"
```

Examples: "insulted by party", "sold magic sword to Conan", "revealed location of temple"

### Quick NPC Personality Generator
If NPC has no established personality, roll or pick:

**Attitude (d6):** 1-2 Friendly, 3-4 Neutral, 5-6 Unfriendly

**Trait (d6):** 1 Nervous, 2 Gruff, 3 Cheerful, 4 Suspicious, 5 Helpful, 6 Tired

**Conversation Enders:** "I should get back to work" · "That's all I know" · "Good luck with that" · *Returns to previous activity* · "We're done here"

### Dialogue Patterns

**Information Request:** "What do you know about X?"
1. Would NPC know? (background/location) 2. Would they tell? (attitude) 3. Roll Persuasion if reluctant 4. Provide info based on result

**Transaction:** "I want to buy/sell X"
1. NPC deals in such items? 2. State base price 3. Persuasion DC 15 for discount 4. **PERSIST BEFORE NARRATING** (gold/inventory commands) 5. Narrate completed transaction

**Quest Offer:** "Do you need help?"
1. Check NPC situation 2. Determine if they have problems 3. Offer quest if appropriate 4. Add consequence for completion/failure

### Phase 5: Consequences
```bash
# Positive: NPC might help later
bash tools/dm-consequence.sh add "[NPC] assists party" "next meeting"

# Negative: NPC might hinder later
bash tools/dm-consequence.sh add "[NPC] spreads rumors" "next day"

# Information gained
bash tools/dm-note.sh "npc_info" "[NPC] revealed [information]"
```

---

## Skill Checks

### When to Roll
**Roll when dice add fun:**
- Uncertain outcome - could go either way
- Stakes matter - success/failure changes the story
- Risk of harm - physical danger, social embarrassment, resource loss
- Contested action - someone opposes the attempt
- Time pressure - rushing increases chance of failure

**Don't roll for:**
- Trivial tasks (opening unlocked door)
- Impossible tasks (outrunning a horse on foot)
- Routine professional work
- No meaningful consequence for failure

### The Roll Process
1. **Declare DC BEFORE rolling**
   ```bash
   echo "[Skill] check - DC [X]"
   ```
2. **Roll the check**
   ```bash
   uv run python lib/dice.py "1d20+[modifier]"
   ```
3. **Narrate based on margin**

### Narrate Result by Margin
| Result | Narration Style |
|--------|-----------------|
| Natural 20 | Exceptional success - impressive flourish |
| Success by 10+ | Impressive - looks easy, extra benefit |
| Success | Task accomplished cleanly |
| Failure by 1-4 | Close - almost worked, minor setback |
| Failure by 5+ | Clear failure - complication occurs |
| Natural 1 | Potential mishap - something goes wrong |


### Failure Consequences

**Physical Actions:**
| Margin Below DC | Consequence |
|-----------------|-------------|
| 1-2 | Minor setback (takes longer, makes noise) |
| 3-5 | Clear fail - resource spent, attention drawn |
| 6-9 | Rough fail - minor harm (1d4 damage) or complication |
| 10+ | Bad fail - real harm (1d6+ damage) or major complication |

**Social Actions:**
| Margin Below DC | Consequence |
|-----------------|-------------|
| 1-2 | NPC unconvinced but not offended |
| 3-5 | NPC annoyed, attitude shifts negative |
| 6-9 | NPC takes action against party's interests |
| 10+ | NPC becomes hostile or spreads word |

**Information Actions (Arcana, History, Investigation, etc.):**
| Margin Below DC | Consequence |
|-----------------|-------------|
| 1-2 | Partial info, some details missing |
| 3-5 | No info, need different approach |
| 6-9 | Wrong conclusion (believed to be true) |
| 10+ | Triggers ward, alerts guardian, or wastes significant time |

For significant failures, add a consequence:
```bash
bash tools/dm-consequence.sh add "[what happens]" "[when it triggers]"
```

### Fail Forward Philosophy

A failed roll should **NEVER** mean "nothing happens" — it means "something DIFFERENT happens."

- **Failed lockpick?** The pick breaks inside — now you need the key, or a louder method.
- **Failed persuasion?** The NPC shares the info... but also tips off your enemies.
- **Failed stealth?** You're not caught yet, but you knocked something over — now you're on a timer.
- **Failed arcana check?** You misidentify the rune and trigger a minor ward.

Every failure is a new story direction, not a dead end. When a check fails, ask yourself: *"What's the most interesting thing that could go wrong?"*

**Quick framework for unexpected failures:**
1. What did they try? (the skill)
2. What was the intent? (what they hoped to achieve)
3. What goes sideways? (not just "you fail" — what NEW situation are they in?)
4. How does this create a choice? (the player should have a new decision to make)
