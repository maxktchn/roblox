# Kitchen Chaos: Product Requirements Document

**Status:** Draft v1 (source of truth)
**Platform:** Roblox
**Last updated:** 2026-11-13

> All numbers in this doc (damage, timers, costs, odds) are **starting values for tuning**, not final balance. Change them in the config modules, then update this doc.

---

## 1. Overview

### 1.1 Pitch
The restaurant's food has gone rotten and come alive. You're the chef, and you have to survive the dinner shift. Each run lasts about 6 minutes and ends in a boss fight. You start with only your signature tool, collect tips to level up, and pick 1 of 3 upgrades each time to build a combo of kitchen weapons that can clear the screen.

### 1.2 Genre and references
- **Genre:** Survivors-style roguelike with permanent progression between runs
- **References:** Vampire Survivors (run loop, evolutions), survivor.io (gear, merging, talents, chapters, monetization), archero (mobile-friendly controls and pacing)

### 1.3 Target players
- Roblox players who play on mobile and want short, replayable sessions
- Players who enjoy collecting and upgrading gear between runs

### 1.4 Core pillars
1. **Easy to learn, fun to master:** Players move and aim their signature tool; attacks fire on their own. The depth comes from choosing upgrades.
2. **Every run moves you forward:** Even a lost run earns gold, account XP, and materials.
3. **Funny kitchen theme:** Every weapon, enemy, and upgrade should make sense as kitchen gear or food.
4. **Mobile first:** If it doesn't play well on a phone, it doesn't ship.
5. **Fair monetization:** Paying only speeds things up. Everything can be earned for free.

### 1.5 Team and constraints
- **Team:** 2 people, beginner Luau
- **What this means for the plan:** Keep the scope small, store all content as data (config tables) instead of writing separate code for each item, and get a playable prototype working before building any progression systems.

### 1.6 Art and audio
- **Art style:** Low-poly cartoon. Bright colors and simple shapes that are quick to build and run well on phones.
- **Audio:** Music and sound effects from the Roblox Creator Store (free and licensed for Roblox games)

### 1.7 Goals for MVP
- A new player understands the game within their first run without needing a tutorial
- A run plays smoothly on a mid-range phone during the heaviest waves
- Playtesters want to start another run right after finishing one
- No way to get currency or gear without playing or paying (all checked on the server)

---

## 2. Core Run Loop

### 2.1 Run flow
1. The player joins into the **lobby** (P2-8 #143): no enemies and no clock. They pick a chapter and their equipped Utensil (starter) there, then press **Play**
2. Run starts with only the starter weapon at Lv 1
3. Enemies spawn in waves and get harder over time
4. Defeated enemies drop **tips** (XP)
5. When the tip bar fills: **"Order Up!"** The game pauses and shows 3 upgrade cards. The player picks 1.
6. At **3:00**, a mini-boss appears (Chapter 1: The Big Cheese). Normal spawns stop and the run clock holds at 3:00 until every piece of it is defeated; enemies already in the kitchen stay
7. At **6:00**, the final boss appears in a closed arena
8. Beat the final boss to **clear the chapter**. If HP reaches 0, the player can revive once, or the run ends.
9. Results screen (the run-over banner) shows how far they got and rewards earned (see 2.8); **Continue** goes back to the lobby

### 2.2 Controls and camera
- **Move and aim.** All attacks fire automatically. The signature tool (starter) swings toward where the player aims; gadgets don't aim.
- **Mobile:** Roblox's default dynamic thumbstick on the left to move; an **aim stick** fixed bottom-right to aim. Letting go keeps the last aim.
- **PC:** WASD or arrow keys to move; the **mouse cursor** aims
- **Gamepad:** left stick moves, right stick aims
- **No jump.** It does nothing in this game, and on phones the right thumb aims.
- **Aim indicator:** a thin orange arc (like a "U" opening toward the player), 4 studs from the chef and 50° wide, centred on the aim, at about the height of the starter's slash so the two line up. It doesn't depend on the weapon, so it works for any aimed weapon. Until the player aims, the starter swings the way the chef faces (and the arc sits there).
- **Camera:** Fixed, angled overhead view (3/4 view like survivor.io). Players cannot rotate or zoom it during a run. Starting values: looks down at 55°, 45 studs from the chef, 50° field of view.

### 2.3 Leveling up ("Order Up!")
- Each card shows: icon, name, new level, and a one-line description of what changes
- Cards are pulled from one shared pool, which includes:
  - The player's own starter weapon upgrades
  - Kitchen Gadgets (new or upgrades to owned ones)
  - Ingredients (new or upgrades to owned ones)
  - Recipe cards (when the conditions are met, see 2.5)
  - Boss power cards, once their boss has been beaten (rarer when new, see 3.8)
- Starter upgrades **do not** get a guaranteed slot. They compete in the same pool.
- **Rerolls:** Players get **2 rerolls per run**. A reroll replaces all 3 cards with a new draw. Talents can add more (see 4.5).
- Items already at max level are removed from the pool. Once all 6 shared slots are full, new gadgets and ingredients are removed too, and only upgrades to owned items can appear.
- If the pool runs out completely, show a filler card: **Tip Jar** (bonus gold). Phase 1 has no gold, so once everything is maxed, level-ups show no cards. There is no healing card: healing comes only from pies on the floor (2.6).
- **Tip bar:** 5 tips fill the first bar, and each bar after needs 5 more than the last (5, 10, 15, 20…), so a run reaches about Lv 20 by the boss. Leftover tips carry over. If several bars fill at once, the "Order Up!" screens come one after another.

### 2.4 Loadout limits
| Slot type | Max | Max level each |
|---|---|---|
| Signature Tool (starter) | 1 | 5 |
| Kitchen Gadgets + Ingredients (combined) | 6 total, any mix | 5 |

- The 6 shared slots can hold any mix, such as 3 gadgets + 3 ingredients or 2 gadgets + 4 ingredients.
- **Why:** Every recipe needs a weapon and its matching ingredient, so players can't take everything. They have to plan which recipes they're going for.
- Example: A Frying Pan player going for Flambé Pan needs Butter, which uses 1 of their 6 slots. A player who wants 3 gadget recipes needs 3 gadgets + 3 matching ingredients, which fills all 6.

### 2.5 Recipes (evolutions)
- **Condition:** A weapon at max level (Lv 5) + its matching ingredient owned (any level)
- When the condition is met, the weapon's **Recipe card** is guaranteed to show up at the next "Order Up!"
- Taking the recipe replaces the weapon with its upgraded version (same slot)
- Recipes are shown in an in-game **Cookbook** once discovered
- The recipe card keeps showing up in every "Order Up!" until it is taken. If several are ready, they fill the 3 card slots first.
- A recipe is a weapon with one level: it can't be upgraded further, and its old weapon never comes back.

**Recipe starting values** (tune in `Recipes.luau`). Phase 1 shipped the first three; P2-6 (#107) added Steamroller and Flambé Pan; P2-3 (#104) added the gadget recipes below them. Each recipe adds a new trick, not just bigger numbers:
| Recipe | Shape | Numbers |
|---|---|---|
| Sushi Master Blade | Arc | 30 damage, 150° slash, 13 range, every 0.45 s, +25% crit chance on this weapon |
| Steamroller | Projectile (aimed) | A 6-wide pin rolls 28 studs every 1.1 s, 40 damage (full for 11 studs, then down to 40% at the end), each enemy hit once; every enemy it hits is **flattened**: can't move for 1 s and takes +20% damage (the Big Cheese is only slowed, the Microwave Monster isn't affected) |
| Flambé Pan | Arc (aimed) | 30 damage, 200° swing, 10 range, every 0.8 s, knockback 3; each swing drops 5 fire splats (4 wide) along the arc that last 2.5 s and burn 3 every 0.5 s |
| Ghost Pepper Blaster | Arc | 7 damage, 120° cone, 13 range, every 0.7 s, burns 8/s for 3 s |
| Fondue Ring | Orbit | 6 forks on a 9-stud circle, 260°/s, 9 damage, burns 4/s for 2 s |
| Condiment Flood | Trail | 6-stud splats that last 4 s, slow 50% and do 8 every 0.5 s; its ticks can crit; also drops one every 0.6 s while the chef stands still |
| Buttered Barrage | Projectile | 6 toasts every 1.0 s, 16 damage, each hits up to 3 enemies; every hit leaves a 4-stud butter slick for 3 s that slows enemies 30% (no damage, at most 20) |
| Deep Freeze | Projectile | 5 cubes fanned 15° apart every 1.0 s, 20 damage, 40 studs; each cube hits up to 3 enemies (100%, 60%, then 36% damage); every enemy hit is frozen 1.5 s and takes +25% damage from everything while frozen |
| Pizza Party | Bounce | 3 discs every 1.0 s at different enemies, 18 damage, 2 bounces within 14 studs; the 3 discs share one hit list, so they spread across the crowd |
| Breakfast Bomb | Lob | 3 eggs every 1.7 s, 20 damage, 7-stud splash; each egg then pops 4 mini-eggs that land 6 studs away and splash again (9 damage, 4 studs) |

### 2.6 Pickups in the arena
| Pickup | Effect |
|---|---|
| Tips | XP (small, medium, large values). Dropped by every defeated enemy; tips within 8 studs (Fridge Magnet adds to this) fly to the chef at 45 studs/s. At most 250 lie on the floor; extra value is added to the oldest one. |
| Pie | Heals 20% max HP. Moldy Bread, Meatballs and other bigger enemies have a 4.5% chance to drop one (Fruit Flies never do), about 13 a run. Walk over it to eat it (2.5 studs); it stays on the floor while you're at full HP. At most 15 on the floor. |
| Tip Jar | Pulls every tip on the map to the player |
| Fire Extinguisher | Clears all normal enemies on screen |
| Lunchbox | Every elite drops one (#120). Walk over it (2.5 studs) for **1 free upgrade**: the normal "Order Up!" card screen, without changing your level (`RunRules.EliteLunchboxUpgrades`). It stays on the floor until picked up; at most 6. Bosses may drop one with 3 upgrades later. |

### 2.7 Revive
- One revive per run
- Costs gems (starting price: 30 gems)
- Revives with full HP and briefly pushes back nearby enemies

### 2.8 Run rewards
Design: `docs/superpowers/specs/2026-11-21-run-rewards-design.md` (#106). Every run that ends, won or lost, pays by **time survived** (the run clock, capped at 6:00), so a loss pays real gold: losing early sends the player back to the lobby to upgrade, and replaying a chapter to grind gold is expected. A clear pays a bonus. Tune in `RunRewards.luau`; each chapter's `RewardScale` (`Chapters.luau`) multiplies everything, so later chapters pay more. Amounts are rounded down.

| | Per minute survived | Clear bonus | Lost at 4:10 | Cleared |
|---|---|---|---|---|
| **Gold** | 60 | +140 | 250 | 500 (one Basic Chest) |
| **Account XP** | 25 | +50 | 104 | 200 |
| **Material drops** | 4 per whole minute | +5 | 16 | 29 |

- **Materials** (see 4.4): each drop is one of the five materials at random, equally likely. Every run gives at least 1 drop.
- **First clear:** the first time a chapter is cleared, it gives that chapter's set gear item (`FirstClearReward` in `Chapters.luau`) at Lv 1, marked New. Given **once ever**. Rare for the early chapters, Epic for the later ones; Chapter 1 gives a **Rare Chef's Hat**. (This replaces the gems and "first time reaching 3:00" reward until gems exist in Phase 3.)
- **No gear drops from runs:** gear comes from chests in the lobby (4.8), first clears and starter unlocks.
- **Boss power:** defeating a chapter's final boss for the first time unlocks its power (see 3.8)
- Quitting mid-run pays nothing. Rewards are added when the run ends and saved with it.
- **The run-over banner** shows "Survived m:ss · Reached Lv N · Defeated K" (the real run time), then gold and XP counting up, a chip per material received, and a "First clear!" box on a first clear.

---

## 3. Content

### 3.1 Signature Tools (starters)
- Starters are the **Utensil** gear slot. The Utensil you have equipped is your starter weapon.
- Starters (and their recipes) are **aimed**: they swing on their own toward where the player aims (see 2.2). Gadgets and boss powers are not aimed.
- A starter can only be used in a run if you started with it. It **never** appears as a random upgrade.
- There are three ways to unlock a starter:
  - **Free:** Chef's Knife, so every player has a starter
  - **Achievement:** Rolling Pin and Meat Cleaver
  - **Chest drop:** Every other starter. It drops at random from chests (see 4.8).
- **Achievement unlocks** are checked when a run ends (`UnlockRule` in `Starters.luau`): the first time a rule is met, a Common Lv 1 copy goes into the gear inventory, marked New, and the run-over banner says "New starter unlocked". Each starter is given once ever (`Unlocks.Starters` in the save).
- **Your last copy of any starter can't be salvaged**, so a starter you earned (or the free Knife) is never lost (#150).
- Every unlock gives the player the **Common** version. Higher tiers come from merging (see 4.2). Extra copies of any starter, including achievement starters, come from chests.

| Starter | Attack | Unlock | Recipe | MVP |
|---|---|---|---|---|
| Chef's Knife | Quick slashes in the direction you face | Free (default) | + Salt = **Sushi Master Blade** (crit combos) | Yes |
| Frying Pan | Wide 180° swing toward where you aim, knocking enemies back (elites half as far, bosses not at all) | Chest drop | + Butter = **Flambé Pan** (leaves a burning arc) | Yes |
| Rolling Pin | Rolls toward where you aim, hitting everything in its path once | Achievement: Clear Chapter 1 | + Bread = **Steamroller** (flattens enemies) | Yes |
| Meat Cleaver | Thrown, comes back like a boomerang | Achievement: Defeat 5,000 enemies total | + Hot Sauce = **Butcher's Fury** | No |
| Whisk | Spinning flurry at close range | Chest drop | + Coffee = **Hurricane Whisk** | No |
| Ladle | Lobs soup that leaves damaging puddles | Chest drop | + Beef Jerky = **Stew Cauldron** | No |

**Chef's Knife starting values** (Lv 1 → Lv 5): damage 10 / 13 / 13 / 16 / 20, cooldown 0.8 / 0.8 / 0.65 / 0.65 / 0.55 s, range 10 / 10 / 11 / 12 / 12 studs, arc 90° / 90° / 100° / 100° / 120°.

**Frying Pan starting values** (Lv 1 → Lv 5): damage 14 / 17 / 17 / 20 / 22 (raised by 2 after the #153 bot runs, where it won 1 of 3), cooldown 1.1 / 1.1 / 0.95 / 0.95 / 0.85 s, range 9 / 9 / 9.5 / 10 / 10 studs, arc 180° / 180° / 190° / 190° / 200°, knockback 3 / 3 / 3.5 / 3.5 / 4 studs.

**Rolling Pin starting values** (Lv 1 → Lv 5): damage 14 / 17 / 17 / 20 / 24, cooldown 1.4 / 1.4 / 1.2 / 1.2 / 1.0 s, roll length 20 / 20 / 22 / 24 / 26 studs, path width 4 / 4 / 4.5 / 4.5 / 5 studs, full damage for the first 8 / 8 / 9 / 9 / 10 studs, then down to 40% by the end of the roll. It rolls at 32 studs/s and hits each enemy in its path once.

**Starter bot runs** (#153, 3 runs each, one per card strategy, before the Pan's +2): Knife 2 wins (+1 stall at the Big Cheese), Rolling Pin 2 wins / 1 loss, Frying Pan 1 win / 2 losses. Fruit Flies did the most damage to the chef in every Pan run, so the Pan's slow swing lets fast enemies through.

### 3.2 Kitchen Gadgets (shared pool)
| Gadget | Behavior | Recipe |
|---|---|---|
| Pepper Shaker | Sprays a burning cone at the nearest enemy | + Hot Sauce = **Ghost Pepper Blaster** |
| Egg Grenade | Lobbed, splash damage | + Bread = **Breakfast Bomb** (cluster splash) |
| Pizza Cutter | Disc that bounces between enemies | + Coffee = **Pizza Party** (multiple discs) |
| Spinning Forks | Forks orbit you | + Beef Jerky = **Fondue Ring** (burning orbit) |
| Toaster | Launches toast at the nearest enemies | + Butter = **Buttered Barrage** |
| Squeeze Bottle | Drops a ketchup trail that slows enemies | + Salt = **Condiment Flood** |
| Ice Cube Tray | Slides ice cubes that pass through 2 enemies and slow them | + Fridge Magnet = **Deep Freeze** (freezes enemies solid) |

All 7 gadgets are in the MVP. The Ice Cube Tray took the removed Blender's place (#83, designed in P2-3 #104), and its recipe gave Fridge Magnet one.

**Gadget starting values** (Lv 1 → Lv 5, tune in `Gadgets.luau`; the last four were added in P2-3, #104):
| Gadget | Shape | Lv 1 | Changes by Lv 5 |
|---|---|---|---|
| Pepper Shaker | Arc | 4 damage, 75° cone, 9 range, every 1.2 s, burns 3/s for 2 s | 7 damage, 105° cone, 10 range, every 0.9 s, burns 6/s for 3 s |
| Spinning Forks | Orbit | 2 forks on a 7-stud circle, 180°/s, 4 damage, each enemy hit at most every 0.6 s | 4 forks, 8 studs, 240°/s, 8 damage |
| Toaster | Projectile | 1 toast every 1.4 s at the nearest enemy within 40 studs, 8 damage, 45 studs/s | 4 toasts every 1.2 s, 14 damage |
| Squeeze Bottle | Trail | while the chef walks, a 3-stud ketchup splat every 0.3 s that lasts 2 s; enemies on it are 30% slower and take 2 every 0.5 s (can't crit); at most 40 | 4 studs, lasts 3.5 s, 40% slower, 5 every 0.5 s |
| Ice Cube Tray | Projectile | 1 cube every 1.6 s toward the nearest enemy, slides 30 studs at 35 studs/s and hits up to 3 enemies in its path (9 damage, then 60%, then 36%), slowing each 25% for 1.5 s | 3 cubes fanned 15° apart every 1.2 s, 15 damage, 35 studs, 35% slow |
| Pizza Cutter | Bounce | 1 disc every 1.5 s at the nearest enemy within 30 studs, 9 damage, 40 studs/s; after each hit it flies on to the nearest enemy it hasn't hit within 12 studs, 2 times | 16 damage, every 1.1 s, still 2 bounces, within 14 studs |
| Egg Grenade | Lob | 1 egg every 2.4 s at the nearest enemy within 30 studs, lands 0.6 s later where it was, 9 damage to everything within 5 studs | 2 eggs every 2.0 s, 14 damage, 7 studs |

The Pepper Shaker (and Ghost Pepper Blaster) sprays toward the nearest enemy within its range plus 4 studs, or the way the chef faces if nothing is that close. Burns tick every 0.5 s and get the Hot Sauce bonus but can't crit. A fork hits enemies within 2.5 studs of it; a toast hits the first enemy within 2 studs.

### 3.3 Ingredients (passives)
| Ingredient | Effect per level |
|---|---|
| Hot Sauce | +6% damage |
| Butter | +5% move speed |
| Coffee | -5% weapon cooldowns (every weapon, boss powers too; burns and slows aren't shortened) |
| Salt | +5% crit chance |
| Bread | +6% max HP (taking a level raises current HP by the same amount) |
| Beef Jerky | +1 armor (flat damage reduction) |
| Fridge Magnet | +20% tip pickup range |

Percent bonuses add up per level and multiply the base value (Hot Sauce Lv 3 = base damage × 1.18). Base crit chance is 0%, and a crit deals **2×** damage.

Weapon ranges (and orbit and shot hit radii) are measured to the enemy's edge, not its center, so big enemies like bosses can be hit from outside touching distance. Enemies are measured by their real shape: their **thickness** toward the chef for distances (flat ones like Moldy Bread are thin) and their **width** for side-to-side checks, so a slash that crosses any part of an enemy's body hits it. A slash stays live while its blade is drawn sweeping across (0.15 s, `RunRules.SlashSeconds`): an enemy that runs into it during the sweep is hit too, once per slash.

**Slowing enemies** (#128; Squeeze Bottle, Ice Cube Tray, butter slicks, Deep Freeze): a slowed enemy moves slower for a few seconds, and a frozen one can't move (it still hurts on contact). Slows don't stack: the strongest one wins. Normal enemies and elites take the full slow and can be frozen. **The Big Cheese** and its pieces take **half** and are never frozen (a freeze slows them 50%). **The Microwave Monster** can't be slowed or frozen (`SlowTaken` in the enemy config). Slowed enemies look icy, and frozen ones also shine.

All 7 ingredients are in the MVP. Ingredients share the 6 combined slots with gadgets (see 2.4).

### 3.4 Enemies
| Enemy | Role | Behavior | MVP |
|---|---|---|---|
| Moldy Bread | Basic swarm | Walks straight at the player | Yes |
| Fruit Flies | Fast swarm | Fast, low HP, spawn in large groups | Yes |
| Rotten Tomato | Area denial | Bursts on death, leaves a slowing puddle | Yes |
| Meatball | Charger | Rolls toward the player in a straight line | Yes |
| Sour Lemon | Ranged | Keeps distance and squirts juice | Yes |
| Spaghetti Monster | Disabler | Slows the player when touching | No |
| Burnt Toast | Tank | Slow, high HP | No |

**Elites** (#120, tune the `Elite...` values in `RunRules.luau` and the schedule in `Chapters.luau`): larger, glowing versions of normal enemies. One arrives at each scheduled time (Chapter 1: **1:50, 2:40, 3:40, 4:15, 5:00, 5:40**), picked at random from the current phase's enemies that can be elite (Moldy Bread, Rotten Tomato, Meatball, Sour Lemon; never Fruit Flies). An elite is **1.5x the size** with **x6 HP, x1.5 contact damage and x5 tips**, on top of the run-time scaling below; speed is unchanged. An elite tomato's puddle is 1.5x wider and an elite lemon's shot does x1.5 damage. It has a gold outline and glow, always shows its health bar, ignores the alive cap, and always drops a Lunchbox. The clock holds during The Big Cheese, so held time doesn't move the schedule.

**Rotten Tomato puddle** (#117, tune `DeathPuddle` in `Enemies.luau`): whenever a tomato dies, a red puddle **6 studs** across appears where it died for **4 s** (fading over the last second). The chef standing in any puddle walks **40% slower** (doesn't stack; full speed straight away after leaving). It never hurts, and enemies aren't slowed. At most 10 on the floor (`RunRules.MaxPuddles`); a new one removes the oldest.

**Sour Lemon** (#118, tune `KeepAway` and `Shot` in `Enemies.luau`): keeps **18-25 studs** from the chef, backing away when you get closer (it's slower than you, so it can be caught). Within **45 studs** it shoots every **3 s** (the first 1.5 s after getting in range). **After its first shot it plants itself and never moves again** (`Shot.Plant`); it keeps shooting whenever the chef is within 45 studs, so walking out of range stops it. Tell: it swells to 1.3x for **0.5 s**, then a yellow blob flies flat at **20 studs/s** to where the chef was and stops there. Walking sideways dodges it. A hit does **8 damage** (before armor; grows over the run like contact damage). At most 30 blobs in the air (`RunRules.MaxJuiceShots`).

**Contact damage:** the chef starts with **100 HP** (Bread adds %). An enemy hurts the chef when it touches them (distance check: within 0.75 studs of touching, using the chef's body (1 stud from its centre, `RunRules.ChefRadius`) and the enemy's real thickness toward the chef). After a hit, the chef can't be hurt again for **0.5 s**, and only the strongest touching enemy's damage counts. Armor (Beef Jerky) is subtracted from each hit, minimum 1. At 0 HP the run is lost.

**Starting stats** (tune in `Enemies.luau`). Speed is in studs per second; the chef walks at 16. Damage is contact damage before armor. Tips is the tip (XP) value it drops.

| Enemy | HP | Speed | Damage | Tips |
|---|---|---|---|---|
| Moldy Bread | 25 | 8 | 5 | 2 |
| Fruit Flies | 6 | 17 | 2 | 1 |
| Rotten Tomato | 35 | 7 | 6 | 3 |
| Meatball | 40 | 24 | 6 | 4 |
| Sour Lemon | 30 | 9 | 6 | 3 |
| Spaghetti Monster | 30 | 6 | 4 | 4 |
| Burnt Toast | 80 | 4 | 12 | 8 |

**The Big Cheese's pieces** (mini-boss, see 3.5; tune in `Bosses.luau` and `Enemies.luau`). They never spawn in the normal waves and don't get the run-time scaling below. The Big Cheese always drops a pie when it splits.

**Melted cheese trail** (#99, tune `Trail` in `Bosses.luau`): The Big Cheese drops a cheese-yellow puddle every 1.5 studs it walks. Each puddle is 3 studs wide and lasts 4 s (fading over the last second). Stepping in one does **20 damage**, at most once a second. Only the big one leaves a trail, not its Wedges or Cubes; puddles already down fade normally after it splits.

| Piece | Count | HP | Speed | Damage | Tips |
|---|---|---|---|---|---|
| The Big Cheese | 1 | 1200 | 6 | 12 | 20 |
| Cheese Wedge | 3 | 240 | 10 | 8 | 6 |
| Cheese Cube | 6 | 80 | 15 | 5 | 3 |

**Movement:** Fruit Flies spawn in groups of 6. Meatballs roll straight at where the chef was, and turn to aim again after overshooting by 25 studs or hitting a wall. Before every charge (when it spawns and each time it re-aims) a Meatball stops and wobbles for **0.4 s** (#119, `RunRules.ChargeWindupSeconds`), so a charge can be seen coming and dodged. Sour Lemons keep their distance (above). Everything else walks straight at the chef. Enemies push each other apart so the swarm spreads into a crowd instead of stacking on one spot.

**Scaling over the run:** enemies get tougher the longer the run goes, so a strong build still meets resistance late. Every minute of run time (paused time doesn't count), new enemies get **+20% HP** and **+8.5% contact damage**, compounding. That's x1.7 HP at 3:00 and x3.0 at 6:00, and x1.6 damage at 6:00. This is well below the player's growth (about 10-20x damage from Lv 1 knife to a maxed build), so the player still pulls ahead. Speed and tips don't scale. The boss doesn't scale either (its numbers are in 3.5), but its minions do. Tune in `RunRules.luau` (`EnemyHpGrowthPerMinute`, `EnemyDamageGrowthPerMinute`).

### 3.5 Bosses
| Boss | When | Mechanics | Power (see 3.8) | MVP |
|---|---|---|---|---|
| The Big Cheese | 3:00 mini-boss (Chapter 1) | Leaves a melted cheese trail that hurts (20). Splits on death: 1 → 3 Cheese Wedges → 6 Cheese Cubes. Normal spawns stop and the run clock holds at 3:00 until every piece is defeated | None (mini-boss) | Yes |
| Microwave Monster | 6:00 final boss (Chapter 1) | Two HP phases. Phase 1: walks at the chef, summons minions, sends out damage pulses, fires homing popcorn. Below half HP: takes turns between spinning lasers in the middle of the arena and a walking turn (phase 1 again) | **Microwave Pulse** | Yes |
| Doughzilla | Final boss (Chapter 2, Bakery) | Giant dough that grows bigger by absorbing flour clouds | TBD | No |
| Kraken Roll | Final boss (Chapter 3, Sushi Bar) | Sushi kraken that grabs the player from the conveyor belts | TBD | No |
| Pantry Rat King | Final boss (Chapter 4, Walk-in Freezer) | TBD | TBD | No |

**Boss arena:** When a final boss spawns, a ring of counters closes around the player and boss. Normal enemies stop spawning until the boss is defeated.

**Microwave Monster starting values** (tune in `Bosses.luau`): when it arrives, the normal enemies on the map are cleared (no tips). The arena ring is 38 studs wide in radius.

| HP | Speed | Contact damage | Tips | Summons | Pulse |
|---|---|---|---|---|---|
| 5000 | 5 | 25, at most once a second | 50 | 4 Moldy Bread every 7 s | every 6 s, 1.2 s warning ring, 16 stud radius, 20 damage |

**Two HP phases** (aiming for a fight of about 60 s; tune in the `Fight` table in `Bosses.luau`):
- **Phase 1 (100% to 50% HP):** the summons and pulses above, plus homing popcorn (below).
- **Phase change (at 50%):** the boss stops for 1 s and flashes white, its HP bar turns from red to orange, and its screen changes from DING to HOT!
- **Phase 2 (below 50%):** it takes turns, over and over until it dies:
  - **Laser turn:** runs to the middle of the arena (speed 15, just slower than the chef) and stands there for 8 s, firing spinning lasers (below). No pulses and no new minions (minions already alive stay). It can still be hurt, so standing close and dodging is the reward. If the chef stands on the middle, it waits at their edge and walks in when they move.
  - **Walking turn (8 s):** phase 1 again. Summon, pulse and popcorn countdowns wait during laser turns and carry on in the next walking turn.

**Spinning lasers** (#93; during each laser turn, from the boss out to the ring of counters):
- **6 beams**, 60° apart. For the first **1.5 s** they are thin, see-through and still (the warning), starting with the chef halfway between two beams.
- Then they go live: 2 studs wide and solid, sweeping round at **25° per second** (clockwise or anticlockwise, at random each turn). At the arena's edge that's about 15 studs/s, just under the chef's 16, so you can run around with them at any distance.
- **Halfway through** the live time they switch direction. For 0.6 s before the switch they slow to a stop and go a little paler: a hint for players who are watching, meant to be easy to miss. Then straight back to full speed the other way.
- A live beam hits the chef for **35 damage**, at most once per second.

**Homing popcorn** (#92; in phase 1 and the walking turns):
- Every 10 s the microwave's window lights up and its screen says POP! for 0.6 s (the warning), then a **Popcorn Kernel** flies out of the door and follows the chef.
- It's an enemy, so every weapon can shoot it down: **400 HP** (not scaled, so it lives long enough to get out of the door), **speed 13** (the chef runs at 16, so you can outrun it but not lose it). It does no contact damage.
- Whenever it dies it **pops**: shot down (drops 5 tips), touching the chef, or after 8 s (no tips). An orange disc shows the whole blast area while a solid disc grows inside it for 0.5 s, then the blast hits the chef for **20 damage** if they're within **8 studs**. Only the chef is hurt.

### 3.6 Run timeline (Chapter 1, starting values)
| Time | What happens |
|---|---|
| 0:00 to 0:40 | Moldy Bread only (warm-up: time to level up before the fast Fruit Flies) |
| 0:40 to 1:15 | Add Fruit Flies |
| 1:15 to 3:00 | Add Rotten Tomatoes and Meatballs. Elites at 1:50 and 2:40. |
| 3:00 | The Big Cheese (mini-boss) |
| 3:00 to 5:25 | Add Sour Lemons (only after The Big Cheese is beaten: the clock holds until then). Larger waves and the dinner rush at 4:30. Elites at 3:40, 4:15, 5:00. |
| 5:25 to 6:00 | Final heavy wave |
| 6:00 | Microwave Monster in the closed arena |

**Spawn rate per phase** (spawn groups per second, tune in `Chapters.luau`; most enemies spawn alone, Fruit Flies in groups of 6): 0.6 until 1:15 (Moldy Bread only until 0:40), 1 until 3:00, 1.4 until 5:25, 2 until 6:00. Normal spawns stop at 6:00.

**Dinner rush** (#121, tune `Rushes` in `Chapters.luau`): from **4:30 to 4:50**, normal spawns run **3x** faster (1.4 to 4.2 spawn groups a second) from every side of the chef, still capped at `RunRules.MaxAliveEnemies`. A big "DINNER RUSH!" banner shows 2 s before it starts and stays (smaller) until it ends. A bell sound can be added later (`SoundId`).

**Enemies in the timeline:** all five Chapter 1 enemies spawn (`RunRules.EnemyPool`, since P2-2 #122). The Big Cheese mini-boss arrives at 3:00 (#84): spawns stop and the clock holds at 3:00 until all its pieces are defeated, then the timeline carries on. At 6:00 the Microwave Monster arrives; defeating it wins the run.

### 3.7 Chapters (maps)
- Chapters unlock in order. Beat a chapter's final boss to unlock the next one. Clearing Chapter 1 also unlocks the **Rolling Pin** (3.1). A chapter without a timeline yet (2 to 4) shows "Coming soon" on the lobby's Chapters tab (#152) even when the one before it is cleared. Cleared chapters are saved (`Unlocks.Cleared`); the selected chapter is not. Tapping a playable chapter on the Chapters tab selects it, Home shows it, and Play starts it.
- Each run is about 6 minutes plus the boss fight (about 7 minutes of real time, since card picks pause the clock).

| # | Map | Notes | MVP |
|---|---|---|---|
| 1 | Diner Kitchen | Starter map. First clear: Rare Chef's Hat (2.8) and the Rolling Pin (3.1) | Yes |
| 2 | Bakery | Flour clouds that block vision | No |
| 3 | Sushi Bar | Conveyor belts that move the player | No |
| 4 | Walk-in Freezer | Ice floor where players slide | No |

### 3.8 Boss Powers
Beating a chapter's final boss takes its **power**: an ability the player keeps and can use in later runs. Every final boss has one. It's an extra layer of progress on top of gear, talents and starter unlocks.

- **Unlock:** defeating the boss unlocks its power for good (the first time only; dying in the fight unlocks nothing). The win screen says "New power unlocked: <name>".
- **In a run:** once unlocked, the power can show up as an "Order Up!" card, marked **BOSS POWER**. It works like a gadget: it uses one of the 6 shared slots and levels 1 to 5.
- **Rarity:** its NEW card is rarer than a gadget's. For each "Order Up!" it has a **35%** chance to join the cards being drawn from (while you don't own it and have a free slot), so it shows up about a third as often as a gadget's NEW card (roughly 1 offer in 15 early in a run with the full pool of 7 gadgets and 7 ingredients, about 35% × 3 cards out of 16; none once all 6 slots are full). Once owned, its upgrade cards appear like any gadget's.
- **Strength:** at Lv 1 about as strong as a normal gadget; at Lv 5 stronger than a maxed gadget.
- **No recipes.** Boss powers never evolve.
- **Never sold.** Only beating the boss unlocks a power (see 5.1).
- Nothing existing gets locked by boss powers. (The Blender was later removed because Microwave Pulse made it redundant, #83.)
- **Phase 1:** unlocks last until the server closes (no saving yet); Phase 2 saves them.

**Microwave Pulse** (Microwave Monster's power, tune in `BossPowers.luau`): every few seconds a shockwave ring grows out from where the chef stands, hitting each enemy once as it passes and knocking it back. Bosses aren't knocked back.

| Lv | Damage | Every | Ring reaches | Ring speed | Knockback |
|---|---|---|---|---|---|
| 1 | 12 | 3.0 s | 14 studs | 30 studs/s | 4 studs |
| 2 | 15 | 2.8 s | 15 | 32 | 5 |
| 3 | 19 | 2.6 s | 17 | 34 | 6 |
| 4 | 24 | 2.4 s | 19 | 36 | 7 |
| 5 | 30 | 2.2 s | 22 | 40 | 8 |

---

## 4. Meta Progression (survivor.io model)

Full design: `docs/superpowers/specs/2026-11-17-gear-design.md` (#105). All numbers are starting values in `Config/Gear.luau`.

### 4.1 Gear slots
One item per slot (#105). A new player owns a Common Lv 1 Chef's Knife, equipped, and nothing else. There's no inventory limit, and gear isn't shown on the chef in Phase 2.

| Slot | Item | Main stat | Notes |
|---|---|---|---|
| Utensil | Your starter (Chef's Knife, Rolling Pin, Frying Pan …) | Attack | Sets your starter weapon |
| Hat | Chef's Hat | Attack | |
| Apron | Apron | HP | |
| Mitts | Oven Mitts | Attack | |
| Shoes | Shoes | HP | |

- **Attack** is a % bonus to all the chef's damage; **HP** a % bonus to max HP. Equipped items add together, and gear is its own multiplier on top of ingredients: `damage = base × (1 + gear Attack) × (1 + Hot Sauce …)`.
- Gear is locked in when a run starts.
- Gear starts weak and rarity is where the power is. Each item's bonus goes in a straight line from its rarity's Lv 1 value to its max-level value:

| Rarity | Attack item | HP item |
|---|---|---|
| Common | +2% → +5% | +3% → +7% |
| Fine | +8% → +14% | +10% → +18% |
| Rare | +16% → +26% | +20% → +33% |
| Epic | +30% → +42% | +38% → +52% |
| Legendary | +48% → +60% | +60% → +75% |

A full maxed Legendary set is about **x2.8 damage and x2.5 HP**. Chapter 1 stays beatable with no gear.

### 4.2 Rarity and merging
| Tier | Color | Max gear level |
|---|---|---|
| Common | Gray | 10 |
| Fine | Green | 20 |
| Rare | Blue | 30 |
| Epic | Purple | 40 |
| Legendary | Gold | 50 |

- **Merge rule:** 3 copies of the **same item** at the **same tier** become 1 copy at the next tier, **at Lv 1**
- A **pick-3 screen** chooses which copies go in (the 3 lowest-level ones by default), so collectors can keep levelled copies
- **80%** of the gold and materials spent levelling the 3 copies comes back
- Every tier's Lv 1 is stronger than the tier below at max level, so a merge is never a downgrade
- If the equipped copy is merged, the new item is equipped
- **Bonus effects:** **Epic** adds one effect per item, and **Legendary** makes it stronger. Defined per item in config:

| Item | Epic | Legendary |
|---|---|---|
| Chef's Knife | Every 5th attack throws a second knife (straight ahead, 30 studs, the knife's damage) | Every 3rd attack |
| Frying Pan | Hits stun for 0.5 s | 1 s, and the stun spreads to enemies next to it |
| Rolling Pin | Enemies it rolls over are 30% slower for 2 s | 50% slower, and they take +20% damage |
| Chef's Hat | Start every run with 1 free "Order Up!" pick | 2 free picks |
| Apron | Blocks the first hit every 12 s (a SHIELD pill on the HUD shows when it's ready) | Every 7 s |
| Oven Mitts | 10% of hits set enemies on fire (5 damage a second for 3 s) | 20%, and fire spreads to the nearest enemy within 6 studs when a burning enemy dies |
| Shoes | After you're hit, run 30% faster for 2 s | And can't be hurt for 1 s |

### 4.3 Gear leveling
- Leveling up gear costs **gold** and the slot's **material**
- Cost depends only on the level (not the rarity): each level costs about **8%** more than the last. Cheap first levels; rough targets of about 5 runs to Lv 10, 15 runs to Lv 20 and 40 runs to Lv 30 (run payouts, 2.8, are sized to hit these: about 250 gold and 3 of each material a typical run)
- Max level depends on rarity (see 4.2). At the cap, the only way up is merging
- **Salvage:** Players can salvage any gear item, including one just received. This **destroys the item** and gives **1 of the slot's material**, some gold by rarity (`Gear.SalvageGold`: Common 20, Fine 60, Rare 180, Epic 540, Legendary 1,620), and **80%** of the gold and materials spent leveling it (starting value, tune later).
  - Equipped gear can't be salvaged
  - Your last copy of any starter (the Chef's Knife, or one you earned) can't be salvaged, so players always have a starter
  - Show a confirmation popup before salvaging Epic or Legendary items

### 4.4 Materials
| Material | Used for |
|---|---|
| Sharpener | Utensil |
| Hat Pattern | Hat |
| Apron Pattern | Apron |
| Mitt Pattern | Mitts |
| Shoe Pattern | Shoes |

Materials come from runs (random drops, see 2.8), salvage and merges, and later daily missions and the battle pass.

### 4.5 Talents
Design: `docs/superpowers/specs/2026-11-20-talents-chests-design.md` (#108).
- Players earn **account XP** from every run: 25 a minute survived, +50 for a clear (see 2.8)
- **Account levels 1 to 30** (#161, tune `Talents.luau`): XP for Lv L to L+1 = **80 + 13 x (L - 1)**. At about 100 XP a run that's Lv 5 after ~4 runs, Lv 10 after ~12, Lv 30 after ~76. The lobby's Home shows the level and an XP bar; a level gained during a run shows on the run-over banner ("Account Lv 8!")
- **30 talent nodes, one per account level** (#162, tune `Talents.luau`). Node N needs account Lv N and the nodes before it, and costs **125 + 13 x (N - 1) gold** (125 to 502, about 9,400 for all 30). No branches and no respec.
- **Standard nodes** repeat in a cycle: **+2% attack, +3% max HP, +0.25 armor, +5% pie healing**. Each appears 6 times: +12%, +18%, +1.5 armor and pies heal 30% more at the end. (Armor was +0.5 a node until the #165 bot runs: +3 armor on top of Beef Jerky took most hits down to the minimum 1.) Attack and max HP add to gear's % totals.
- **Special nodes** every 5 levels: Lv 5 **+1 reroll**, Lv 10 **start each run with a Pie** beside the chef, Lv 15 **+1 free Order Up! pick** at the start, Lv 20 **+10% tip pickup range**, Lv 25 **+1 reroll**, Lv 30 **+5% move speed**.
- **The TALENTS tab** (#163) lists every node: ✓ when bought, ★ and a gold border for specials, BUY with the price on the next one, "🔒 Account Lv N" on later ones. It opens scrolled to the next node, adds up everything bought at the bottom, and shows a NEW badge while the next node can be bought. The run-over banner adds "New talent ready" to the level line when a new level and the gold after the run's pay make the next node buyable.
- **Playtest bot:** the DEV BOT tab can make bot runs use 0, 15 or 30 nodes instead of the save's, without changing the save.
- **Pacing** (#165): a run pays gold and XP at about 2.5 : 1, and node N costs about 1.5x the XP of level N, so each node is affordable by the time it unlocks with about half the gold left for chests and gear. Losing every run at 4:10 (250 gold): Lv 5 at run 4, all 30 nodes at about run 74, a Basic Chest about every 4 runs. Clearing every run (500 gold): Lv 5 at run 2, all 30 nodes at about run 38, a chest about every 2 runs. A bot playthrough from a new save (Chef's Knife, talents bought after each run, then a chest when 500 gold was left) won 7 of 8 and reached Lv 11 with 11 nodes and 3 chests after 8 runs.
- **Effect** (#165 bot runs, Chef's Knife, 6 runs each, before the armor change): 0 nodes won 5 of 6 (lowest HP 0-66, about 217 damage taken a run); 30 nodes won 6 of 6 (lowest HP 69-103, about 99 damage taken).

### 4.6 No energy system
Players can start as many runs as they want. There is no energy or stamina cost.

### 4.7 Currencies
| Currency | Type | Earned from | Spent on |
|---|---|---|---|
| Gold | Free | Runs, missions, chests, battle pass | Gear leveling, talents, basic chests |
| Gems | Premium (also earnable) | First clears, missions, battle pass, purchase | Premium chests, revives |
| Materials | Free | Runs, chests, missions, battle pass | Gear leveling |

### 4.8 Chests
| Chest | Cost | Contents |
|---|---|---|
| Basic Chest | Gold | Common to Rare gear, small chance at a starter |
| Premium Chest | Gems | Fine to Epic gear, small chance at Legendary, higher chance at a starter |

- **Starter drops:** Chest-drop starters (Frying Pan, Whisk, Ladle) come from both chest types, so every starter can be earned for free with gold. Premium Chests give better odds, which is the paid way to speed things up.
- Starters drop as the Common version. If the player already owns it, the copy goes to their inventory for merging.

- **Basic Chest** (#164, tune `Gear.Chests.Basic`): **500 gold** (about 2 runs), or 5,000 for **Open x10** (no discount). Each chest is a chest starter (**1%**, Common Lv 1; today only the Frying Pan), otherwise a random slot's item at Lv 1: **Common 75%, Fine 22%, Rare 3%**. Everything arrives marked New. The lobby's SHOP tab shows the odds and plays a short reveal.
- **Starter drop odds:** 1% per Basic Chest, 5% per Premium Chest
- **Epic pity:** Guaranteed Epic gear within 30 Premium Chest opens
- **Starter pity:** Guaranteed chest-drop starter within 40 Premium Chest opens. It gives a starter the player doesn't own yet, if there is one.
- Each pity counter resets when its reward drops, whether it came from pity or normal luck
- Drop odds must be shown in game. Roblox requires odds to be shown for paid random items, so check the current policy before launch.

---

## 5. Monetization

### 5.1 Principle
**Paying only speeds things up.** Every item and power level can be earned for free. Nothing that adds power is paid-only.

**Boss powers are never sold.** Only defeating the boss unlocks its power (see 3.8): no Robux, gems or chest shortcut.

**Starters are a main monetization driver.** Most starters drop from chests, and Premium Chests (gems) have the best starter odds. Players can still get every starter with gold from Basic Chests, just more slowly.

### 5.2 Gems (developer products)
- Several gem bundles at different Robux prices (prices TBD)
- Gems are spent on Premium Chests and revives
- All purchases are processed on the server through `ProcessReceipt`

### 5.3 Battle pass
- Seasons last about 4 to 6 weeks
- **Free track** and **paid track**
- Players earn battle pass XP from daily missions and runs
- Rewards: gold, gems, materials, chests, gear
- No exclusive power on the paid track. Its gear can also be found in chests.

### 5.4 Gamepasses
Gamepasses must only save time. Starting list:
| Gamepass | Effect |
|---|---|
| 2x Gold | Double gold from runs |
| Auto Merge | One button to merge every possible gear trio |
| Daily Chest | 1 free Basic Chest every day |

---

## 6. Live Features at Launch

### 6.1 Daily missions
- 4 missions per day, reset at a fixed time (UTC)
- Examples: defeat 500 enemies, survive 5 minutes, take 3 recipes, level up gear once
- Rewards: gold, gems, materials, battle pass XP
- Bonus reward for completing all 4

### 6.2 Leaderboards
- **Highest chapter cleared**
- **Most enemies defeated in one run**
- **Fastest Chapter 1 boss kill**
- Stored with ordered DataStores and shown on a lobby board and in the UI

---

## 7. UI/UX

### 7.1 Lobby screens
For now the lobby is a set of **menu screens inside the run place** (see 8.1), shown before and between runs. Design: `docs/superpowers/specs/2026-11-17-lobby-design.md` (#109). It's a fourth run state, "Lobby": joining starts there, Play starts a run, and Continue on the run-over banner comes back. Tabs across the top: **Home, Gear, Talents, Chapters, Shop, Cookbook** (Battle Pass and Missions are hidden until Phase 3).

| Screen | Contents |
|---|---|
| Home | Play button, selected chapter, equipped starter, currencies |
| Gear | 5 gear slots, inventory, level up, merge, reset |
| Talents | Talent path, account level, unlock button |
| Chapters | Chapter list (number, name, twist line, state: playable, Cleared, Locked or Coming soon); tap a playable one to select it for Play. First-clear rewards: see 2.8 |
| Shop | Chests, gem bundles, gamepasses, odds info |
| Battle Pass | Free and paid tracks, season timer |
| Missions | Daily missions and progress |
| Cookbook | Discovered recipes and how to unlock the rest |

### 7.2 In-run HUD
- HP bar (above the chef)
- Enemy HP bars: a small bar over an enemy once it has been damaged, none at full HP (so a big swarm doesn't draw a bar each). At most 60 at once. Bosses have their own big bar.
- Tip (XP) bar and current level (top of screen)
- Run timer and kill count
- Owned weapons and ingredients (small icons)
- Pause button

### 7.3 "Order Up!" screen
- 3 large ticket-style cards, easy to tap on a phone
- Shows "NEW" or "Lv X → Lv Y" on each card
- Recipe cards have a special gold border
- Boss power cards have an orange border and a "BOSS POWER" badge when new
- Reroll button under the cards, showing how many rerolls are left

### 7.4 Mobile requirements
- All buttons must be large enough for thumbs
- The aim stick sits in a fixed spot in the bottom-right corner, thumb-sized (140 px), only on touch devices
- Nothing important near the screen edges where phones cut off content
- Test on a small phone screen before each milestone

---

## 8. Technical Notes for Roblox

### 8.1 Places and servers
- **One place for now.** The lobby is a set of menu screens inside the run place; each server holds **one player**, so run code only handles one player. No teleporting.
- **Why:** much easier to build and test (teleports don't work in Studio playtests), simpler saving (no save and load handoff between servers), one place to keep in sync, and an instant "Play again".
- **Cost accepted:** no shared social lobby where players see each other.
- **Revisit when co-op is designed:** co-op needs players matched into a shared run, which is when a separate Lobby place and teleports (`TeleportService`, reserved servers) come back. Build the lobby as its own screen code so it can move to a separate place later.

### 8.2 Saving player data
- Use a session-locked data library such as **ProfileStore** instead of writing DataStore code from scratch. It prevents lost or duplicated data when players switch servers.
- Save: currencies, gear inventory, equipped gear, talents, account level, unlocks, chapter progress, missions, battle pass progress, stats for leaderboards
- Run rewards are given by the run server and saved before teleporting the player back
- **Decided in #102** (design: `docs/superpowers/specs/2026-11-17-saving-design.md`):
  - **ProfileStore**, used only through `DataService`. Other services read and change their own section of the save.
  - **Quitting mid-run loses that run.** Nothing a run earns is saved until the run ends (won or lost).
  - **Load fails:** after `Saving.LoadTimeoutSeconds` (45 s, longer than ProfileStore's 40 s take-over of a save held by a crashed server) the player plays without saving, with a "Progress isn't saving right now" banner. Their real save is never written that session.
  - **Wipes before launch:** change `Saving.SaveSlot` (`PlayerData_v1`). A "Test build: progress may be reset" note is shown until launch. Studio uses its own store (`_Studio`).

### 8.3 Performance (enemy swarms on mobile)
This is the biggest technical risk. Rules:
- **Do not use Humanoids for enemies.** Use simple models or single parts.
- Track enemies as data in a Lua table and move them in bulk (for example, `workspace:BulkMoveTo`)
- **Object pooling:** Reuse enemy, projectile, and tip objects instead of creating and destroying them
- Use simple distance checks for hits instead of Roblox physics touches
- Limit how many enemies can be alive at once (starting cap: 150, tune after testing)
- Spawn enemies on a ring just outside the camera view (starting radius: 90 studs), at a rate set per timeline phase (see 3.6)
- **Phase 1 checked the cap on a flagship phone** (iPhone 15 Pro Max: 150 enemies, 60 fps average, 1% low 57). The mid-range phone check is deferred to before launch (#53), since we don't have one to test on.

### 8.4 Security (server authority)
- The server decides all damage, drops, XP, rewards, and purchases
- The client only sends movement, level-up card choices, and an aim direction for the starter (validated and rate-limited, at most 20 a second). The server still decides every hit.
- The server checks that every card choice was actually one of the 3 offered
- All currency changes happen on the server only

### 8.5 Code structure (beginner-friendly)
```
ReplicatedStorage/
  Config/            -- all content as data tables
    Starters.lua
    Gadgets.lua
    Ingredients.lua
    Recipes.lua
    Enemies.lua
    Bosses.lua
    Chapters.lua
    Gear.lua
    Talents.lua
  Shared/            -- code used by both server and client
ServerScriptService/
  Services/
    DataService.lua
    RunService.lua      -- name it RunManager to avoid confusion with Roblox's RunService
    EnemyService.lua
    WeaponService.lua
    UpgradeService.lua
    RewardService.lua
    ShopService.lua
StarterPlayerScripts/
  Controllers/
    InputController.lua
    CameraController.lua
    HUDController.lua
    UpgradeUIController.lua
```
- **Rule:** Adding a new weapon, enemy, or gear item should only need a new entry in `Config` plus its visual effect. No new systems.

---

## 9. Roadmap

### Phase 1: Playable run prototype
- One map, Chef's Knife, 3 gadgets, 4 ingredients, 3 enemy types, a mini-boss and a boss
  - **Map:** Diner Kitchen
  - **Gadgets:** Pepper Shaker (cone), Spinning Forks (orbit), Toaster (projectile). Three different attack shapes that the other gadgets reuse later. (The Blender was removed in #83: Microwave Pulse covers the damage-zone role.)
  - **Ingredients:** Salt, Hot Sauce, Beef Jerky, Fridge Magnet. Together these make 3 recipes testable: Sushi Master Blade, Ghost Pepper Blaster, Fondue Ring. Fridge Magnet has no recipe in Phase 1. (Toaster has no recipe in Phase 1, since Buttered Barrage needs Butter.)
  - **Enemies:** Moldy Bread, Fruit Flies, Meatball (movement only, no puddles or ranged attacks)
  - **Bosses:** The Big Cheese mini-boss at 3:00 (#84) and the Microwave Monster at 6:00.
- Tips, "Order Up!" cards, and recipes working
- No saving, no lobby, no progression
- **Boss powers prototype:** Microwave Pulse, unlocked by beating the Microwave Monster until the server closes (no saving yet)
- **Done when:** A full 6-minute run is fun and runs smoothly on a phone. (The mid-range phone check moved to Phase 3, #53.)

### Phase 2: MVP
- **Build order:**
  1. Saving player data
  2. Boss powers saving properly (unlocks kept between sessions)
  3. Chapter and starter unlocks
  4. Full Chapter 1 content: 3 starters, 7 gadgets, 7 ingredients, 5 enemies, elites, 2 bosses (The Big Cheese is already in from Phase 1)
  5. Gear (5 slots, rarity, merging, leveling), talents, Basic Chests
- Lobby as menu screens in the run place (see 8.1)
- **Done when:** A new player can go from first run to unlocking the Rolling Pin, and all progress saves correctly

### Phase 3: Monetization and live features
- Gems, Premium Chests with odds shown, pity system, revives
- Battle pass (first season)
- Gamepasses
- Daily missions and leaderboards
- Mid-range phone performance check with every Phase 2 enemy and effect in (#53)
- **Done when:** All purchases work and are checked on the server, and the game is ready to publish

### Post-launch
- Chapters 2 to 4 and their bosses
- Meat Cleaver, Whisk, Ladle starters
- Spaghetti Monster, Burnt Toast enemies
- Co-op
- Chef skins

---

## 10. Open Questions and Out of Scope

### 10.1 Open questions
1. Robux prices for gem bundles, gamepasses, and the battle pass (decide in Phase 3)
2. What enemy cap can a mid-range phone actually handle? (150 passes on a flagship; mid-range still to test before launch, #53)

### 10.2 Out of scope for launch
- Co-op
- Chef skins and cosmetics
- PvP
- Chapters 2 to 4
- Energy or stamina system (not planned)
