# Health, Damage, and Karma

## Health

Health's maximum is the rank numbers of Fighting, Agility, Strength, and Endurance added together. Current Health drops when an attack gets through protection, and it rises when you heal.

The token bar is current Health out of that maximum.

## Protection

**Body Armor** subtracts from incoming damage. An **energy** attack treats armor as 20 points thinner.

A **Force Field** is a separate pool. When **Use a Force Field when the target has one** is on, automatic damage uses the field instead of armor. A personal field replaces armor. It is 10 points thinner against an attack that is not energy.

You can also set armor and field numbers by hand, and check the boxes on **Apply Damage**.

**Piercing**, if that combat rule is on, treats armor or a field as 20 points thinner.

If protection stops the whole hit, Health does not drop. A Slam, Stun, or Kill still applies when the hit lands exactly on the protection. If protection holds with room to spare, those checks do not start.

## Applying a hit

With **Apply Health on a hit** on, a damaging result reduces Health and the card says what changed. With it off, use **Apply** on the card or **Apply Damage** on the sheet.

**Subdual**, if that combat rule is on, still costs Health. Reaching 0 does not start dying.

## Zero Health and dying

At 0 Health the hero collapses, unless the hit was subdual or the Endurance check is still waiting. The sheet shows the condition.

- **Hold on** spends 50 Karma to keep the dying clock from dropping Endurance this round.
- **Endurance FEAT** spends 200 Karma to roll to stay up.
- **Aid received** records that someone is helping.
- **Count one round** and the combat round advance the clock when **Count stun, unconsciousness, and dying** is on.

A dying hero loses one Endurance rank when the clock ticks, unless they are holding on.

## Healing

- **Recovery** restores the Endurance rank number once per world day.
- **Hour Heal** restores that number once per world hour. Shift-click doubles it.
- **Heal** restores an amount you type.

**Poison** stops Health from returning until it is treated. Treatment takes a First Aid or Medicine talent, or the Judge.

## Slam, Stun, and Kill

After the battle column names Slam, Stun, or Kill, the target rolls the matching Endurance check when **Roll Slam, Stun, and Kill checks** is on.

- **Slam check:** white is a great slam, green moves the target 1 area, yellow staggers, red is no slam. Direction is rolled when that workflow is on: back, back-left, back-right, left, right, up, or down.
- **Stun check:** white or green is unconscious for 1d10 turns, yellow is stunned for 1 turn, red is no effect.
- **Kill check:** white or green is Endurance loss. Yellow matters for edged and shooting results. Red is no effect.

If **Lethal methods** is on and the character does not have the flag, a Kill result on the attack is treated as Stun before the check. There is no Karma award for maiming.

When a kill drops Endurance to Shift 0, **A kill clears the attacker's current Karma** (on by default) sets the attacker's current Karma to 0. Karma already banked for advancement stays. If the attacker is in the group pool, that pool drops to 0 as well.

## Karma

Current Karma is what you spend on rolls and on holding on. The usual maximum is Reason + Intuition + Psyche.

The Judge awards Karma from the award dialog. Mark private-life Karma when the award is about the hero's other life. Mission Karma is separate.

**Karma ceiling** is off by default. While it is off, current Karma can rise above Reason + Intuition + Psyche. While it is on, any gain above that total is lost. Spending still reduces Karma, including below zero if a loss takes it there. Negative Karma still lowers the total. The sheet bar stops at full so the layout holds. The numbers show the real amount.

## Group Karma

The Table tab has a shared **group Karma** number. A hero flagged as a group member draws on that pool with the team. A kill that wipes the attacker's Karma also wipes the pool when they are a member.

## Advancement

Open the Karma Bank tab and choose what to raise. Payment comes from that category's fund, then the shared bank pool, then current Karma.

### While the Advancement house rule is off

This is the default.

| Raise | Cost |
| --- | --- |
| One point of an ability | 10 times the current number, plus 400 if that point changes the rank |
| One point of a power | 20 times the new number, plus 500 if that point changes the rank |
| Resources, one rank | 10 times the current rank number, plus 200 |
| Popularity, one point | 10 times the current Popularity, at least 10 |
| A new power | 3000 plus 40 times the power's rank number |
| A talent with a teacher | 1000 |
| A talent worked out alone | 2000 |
| A contact | 500 plus 10 times the contact's Resources rank number |

### While the Advancement house rule is on

Turn it on under **FASERIP Settings → House rules → Advancement**. The player writes what the hero did to earn the raise.

| Raise | Cost |
| --- | --- |
| Ability, 5 points | 1000 Karma. A number that is not a multiple of 5 costs 200 per point until it is |
| Power, 5 points | 2000 Karma, with a note. Past Unearthly, the Judge approves it and the power needs a limitation |
| Resources, 5 points | 500 Karma. The Judge and the player agree where the money came from, and the Judge approves it |
| Popularity | Karma cannot buy it. Deeds raise it, and it can be lost |
| A contact's regard, 5 points | 500 Karma after a scene with the Judge, or a note that the tie improved |
| A talent from an NPC | 1000 Karma. Say you are learning it, and play the practice |
| A talent from another player character | 2000 Karma |
| A new power | 4000 Karma, plus 1000 for each 5 points of the starting rank. A limitation can waive part of that, and the Judge sets the waiver |
| A contact earned in play | Free. 500 Karma names one sooner |
