# Skills++ for survivor mods

Skills++ already gives every skill of a modded survivor a generic bonus. This page is for authors who want their skills to have upgrades of their own.

## 1. Dependency

Add Skills++ to `dependencies` in your `manifest.json`:

```json
"GreenAlen22-SkillPlusPlus-0.4.0"
```

## 2. Where to call it

Only inside `Initialize.add`. Skills++ builds its API in its own initialization, which runs before yours; at the top of your file it does not exist yet, and any use there stops with an error that says so.

```lua
Initialize.add(function()
    -- ... create your survivor and skills ...
    local spp = mods["GreenAlen22-SkillPlusPlus"].api
    -- register here
end)
```

Writing upgrades for another author's survivor? Use `Initialize.add(Callback.Priority.AFTER, function() ... end)`, so their skills exist by then.

## 3. Do nothing

A skill you do not register gets the generic bonus of its slot:

| Slot | Per level |
|:--:|---|
| Z - Primary | +15% (+15% per level) skill damage. |
| X - Secondary | +10% (+10% per level) skill damage, -8% (-8% per level) cooldown. |
| C - Utility | -10% (-10% per level) cooldown, +1 charge every 2 levels. |
| V - Special | +10% (+10% per level) skill damage, -8% (-8% per level) cooldown. |

The damage bonus only lands if the skill takes its damage from the actor: `actor:skill_get_damage(skill)` or `actor:get_active_skill(slot).damage`. If it fires with the damage of the Skill itself (`mySkill.damage`, the value you set when creating it) or a number of its own, register it without `damage` (section 4) or as `false` (section 7).

A skill with `is_primary = true` outside slot Z gets no `cooldown` or `stock_every` from the generic bonus: ReturnsAPI leaves such a skill out of its stat recalculation, so neither would ever apply. Leave them out of your own table for it too.

## 4. Numbers only

```lua
spp.register(mySecondary, { damage = 0.10, cooldown = 0.92 })
spp.register({ mySpecial, mySpecialBoosted }, { cooldown = 0.92, stock_every = 2 })
```

| Field | Per level | Example |
|---|---|---|
| `damage` | added skill damage | `0.10` = +10% per level |
| `cooldown` | cooldown multiplier, compounds | `0.92` = -8% per level |
| `stock_every` | +1 charge every N levels; `1` reads +1 (+1 per level) | `2` |

`cooldown` and `stock_every` do nothing on a primary skill: the game does not let them change there. A skill and its Ancient Scepter version share one table - pass both. Skills++ writes the description line for these three fields itself.

A skill that fires with another skill's damage - `actor:skill_get_damage(otherSkill)` while `otherSkill` is in none of the actor's slots - gets that skill's base value from the game, and the level's damage bonus is lost. Name that skill in `reads`, and Skills++ scales the answer by this skill's level:

```lua
spp.register(myPrimary, { damage = 0.15, reads = otherSkill })
```

`reads` needs `damage`. An Ancient Scepter version that asks for its base skill's damage is found by Skills++ itself - leave `reads` out there, and register such a version on its own if the base skill needs `reads`: `reads` applies to every skill of the call. While the named skill sits in one of the player's slots, the game already answers with its own damage, and Skills++ leaves that answer as it is.

A skill outside the four loadout slots - one picked in a loadout family of your own, or one you slot in for a while - shows its description line too once it is registered. Its level is still the slot's: read it with `spp.rank` on the skill that holds the slot.

## 5. An effect of your own

Put your numbers in the table, list the ones the description shows in `text`, and apply them in your own code with `spp.rank`:

```lua
local DASH = {
    invuln = 0.2, invulnMax = 1.0,
    text = { { "invuln", "sec", "invulnMax" } },
}
spp.register(myUtility, DASH)

Callback.add(myDashState.on_enter, function(actor, data)
    local level = spp.rank(actor, myUtility)
    if level < 1 then return end
    local seconds = math.min(DASH.invuln * level, DASH.invulnMax)
    actor.invincible = math.max(tonumber(actor.invincible) or 0, math.floor(seconds * 60))
end)
```

`spp.rank(actor, skills)` - the level of whichever of `skills` (one Skill or a list) the actor has active; `0` if none is, and for anything that is not a player. While a temporary skill that no survivor has holds the slot - another mod's reload, for one - the slot's own skill counts as active. Every machine gets the same answer. Your effect follows the same network rules as the rest of your code: damage and chance rolls are decided on the host.

A `text` entry is `{ field, format }`, or `{ field, format, extra_field [, extra_format] }` when the line names one more number - a cap or a duration; the extra number uses the entry's format unless given its own.

| Format | Value | Written as | Example string |
|---|---|---|---|
| `pct` | `0.15` | `15` twice: level 1, then per level | `"+%s% (+%s% per level) blast radius"` |
| `count` | `2` | `2` twice | `"+%s (+%s per level) pellets"` |
| `sec` | `0.5` | `0.5` twice (`0,5` in Russian) | `"+%ss (+%ss per level) stun"` |
| `every` | `2` | `2` once | `"+1 bullet every %s levels"` |
| `from` | `3` | `3` once | `"from level %s"` |
| `share` | `0.1` | `10` once: a fixed share, it does not grow | `"heals for %s% of the damage dealt"` |

The strings go to your own language files, under the namespace of the skill (the one ReturnsAPI's `.auto{ namespace = ... }` gave it; for another author's survivor that is their namespace, not yours), then `skillPlusPlus`, then the field:

```lua
-- language/english.lua
return {
    mysurvivor = { skillPlusPlus = {
        invuln = "+%ss (+%ss per level, up to %ss) invulnerability after the dash",
    } },
}
```

Write it the way vanilla writes item stacking: the gain at level 1, then the gain per level in brackets. A missing string shows up in the description as a raw key.

## 6. Shot rules

When a level changes how a shot goes - its range, its size, how many projectiles - change the call that fires it. Skills++ hooks the game's three attack functions once, and your rules run inside those hooks; ReturnsAPI's `actor:fire_bullet`, `actor:fire_explosion` and `actor:fire_direct` go through the same functions.

| Function | Before the call | After the call |
|---|---|---|
| `fire_bullet` | `spp.on_bullet(fn)` | `spp.after_bullet(fn)` |
| `fire_explosion` | `spp.on_explosion(fn)` | `spp.after_explosion(fn)` |
| `fire_direct` | `spp.on_direct(fn)` | `spp.after_direct(fn)` |

A rule before the call is `fn(actor, args)`: `args[i].value` is the call's i-th argument, and writing it changes the shot. A rule after the call is `fn(actor, attack, args, vanilla)`: `attack` is the attack info the call returned, `vanilla` holds the argument values as the caller passed them, before any rule changed them, and `vanilla.n` is how many there are. Fields the caller writes on its attack after the call overwrite what an after-rule wrote there.

| Function | `args` |
|---|---|
| `fire_bullet` | 1 mode, 2 x, 3 y, 4 pierce, 5 damage coefficient, 6 range, 7 hit sprite, 8 direction |
| `fire_explosion` | 1 mode, 2 x, 3 y, 4 damage coefficient, 5 hit sprite, 6 lifetime, 7 sprite, 8 x scale, 9 y scale |
| `fire_direct` | 1 mode, 2 x, 3 y, 4 direction, 5 damage coefficient, 6 hit sprite, 7 target, 8 target list, if given |

```lua
local BLAST = { blastSize = 0.20, text = { { "blastSize", "pct" } } }
spp.register(mySpecial, BLAST)

spp.on_explosion(function(actor, args)
    if tonumber(actor.actor_state_current_id) ~= mySpecialState.value then return end
    local level = spp.rank(actor, mySpecial)
    if level < 1 then return end
    local scale = 1 + BLAST.blastSize * level
    args[8].value = args[8].value * scale
    args[9].value = args[9].value * scale
end)
```

- A rule sees every shot of every player, from every mod. Its first line drops what is not yours: your state, your survivor, your damage coefficient.
- Only shots a player fires: turrets, drones and the `_noparent` versions of the three functions are not seen.
- When your rule runs, Skills++'s own rules and the rules other mods added before yours have already run on the same call.
- A copy of a shot fired from an after-rule - `GM.SO.fire_bullet(actor, actor, table.unpack(vanilla, 1, vanilla.n))` - goes through every rule again, yours too. Guard it with a flag, or the copy fires a copy of itself. The caller still gets its own attack back, not the copy's.
- A rule runs on the machine that fired the shot. Damage and chance rolls are decided on the host, as in section 5.
- Add rules in `Initialize.add`: from `Initialize.add_hotloadable` a hotload adds the rule a second time.
- An error in a rule goes to the log with the file and line where the rule was written; the other rules of that shot still run.

## 7. A skill that cannot be leveled

```lua
spp.register(myPassive, false)
```

## 8. Errors

`register` raises an error, and ReturnsAPI logs it as "Initialize ... failed to execute fully": the rest of that `Initialize` function does not run, so register after creating everything else. The message names the skill, unless the argument itself is not a Skill. It happens when:

- the first argument is not a Skill or a list of Skills (`nil` usually means the skill does not exist yet - see section 2);
- the skill is a vanilla one - its upgrades belong to Skills++;
- the table is neither a table nor `false`;
- `damage`, `cooldown` or `stock_every` is not a number; `cooldown` is outside (0, 1]; `stock_every` is not a whole number of 1 or more;
- `text` names a field the table lacks or one that is not a number, or a format that does not exist;
- `reads` is not a Skill, comes without `damage`, or names one of the skills being registered.

A shot rule function given something that is not a function raises "on_bullet: expected a function" (with its own name).

Warnings in the log, not errors: a skill registered again (the new table replaces the old one - normal after a hotload); a `cooldown` below 0.5 (it is a multiplier: `0.92` means -8%); an error inside a shot rule.

`spp_status` in the console shows how many skills other mods registered and how many shot rules they added.
