With CE, melee weapons have also been rebalanced to be more deadly than in vanilla.

# Determining Melee Stats
## Tools
Combat Extended melee still retains the same 'tools' system that vanilla uses, so the following stats are going to need to be determined per tool.

**power:** Determines the base amount of damage that the tool will do. In most cases, this should be kept pretty close to the vanilla value. If you're targeting a certain DPS advantage over another weapon (say 10% advantage over a gladius), then adjust this value as necessary after modifying the cooldown.

**cooldownTime:** How long it'll take for a colonist to recover from an attack with this weapon. For 'proper' melee weapons (e.g. clubs, gladii, spears), this value should be 75% of its vanilla value, rounded to the nearest 0.05s. For 'makeshift' melee weapons (e.g. wood logs, thrumbo horns), this should be 83% of its vanilla value, following the same rounding.

**commonality:** Additional weighting on how likely that tool is to be used. For the most part, leave this value baseline (i.e. 1). However, for the weapon's 'primary' tool (e.g. the point of a knife), set this value to 1.33.

**armorPenetration**: How well that tool can penetrate armor. Use [this spreadsheet](https://docs.google.com/spreadsheets/d/1ERsVVGYNgIOhIKUr-6B-iYdbvQ21LYMJu8iflfKkVRo/edit?usp=sharing) to help you determine armor penetration for each tool on the melee weapon you're patching. Values output by the spreadsheet depends on the type of attack the tool does (e.g. stabs have higher AP than cuts), and the 'power' of that tool.
## statBases
**Bulk:** How much space the weapon takes up in the pawn's inventory.

**MeleeCounterParryBonus:** How well that weapon will crush through the enemy's parry attempts. Weapons with a concentrated center of mass such as maces or two-handed weapons such as longswords will have this stat present, but it'll be absent on other weapons like knives and gladii. Unlike increasing MeleeParryChance, increasing MeleeCounterParryBonus won't increase the attacker's likelihood of parrying their enemy's blows.
## equippedStatOffsets
**MeleeCritChance:** This stat is compared to the enemy's melee critical hit chance to determine how likely the attacker is to land a critical hit. Blunt critical hits stun the enemy and sharp critical hits ignore armor. If both fighters' critical hit chances are the same, they'll both have a 10% chance to land a critical hit on one-another.

**MeleeParryChance:** This stat is compared to the enemy's melee partty chance to determine how likely the enemy is to parry the attacker's blow. If both stats are identical, then the enemy's got a 20% chance of parrying the attacker's blow and vice-versa.