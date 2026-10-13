# Combat

Start Foundry's combat tracker when you want rounds. Initiative is `1d10` plus a modifier from the Intuition rank number.

| Intuition number | Modifier |
| --- | --- |
| 0–10 | +0 |
| 11–20 | +1 |
| 21–30 | +2 |
| 31–40 | +3 |
| 41–50 | +4 |
| 51–75 | +5 |
| 76 and up | +6 |

**A natural 1 on initiative stays 1** is on by default, so a roll of 1 is not given the modifier. Turn it off on the Combat tab to always add the modifier.

## A turn

1. Select or target the token you are attacking. If **Attacking requires a target** is on, a damaging attack will not roll until you do.
2. Click the weapon, power, or an Actions-tab FEAT. Shift-click to set Karma and shifts first.
3. If **Offer Dodge, Block, or Evade** is on, a defender with that talent can use it before the attack is rolled. This starts off.
4. The card shows the color and the battle result.
5. Health drops if the hit deals damage and automatic Health is on.
6. Slam, Stun, or Kill rolls the target's Endurance check when those workflows are on.

Movement and one automatic action are separate from the dice roll. See **One dice action** under [Optional Combat Rules](Optional-Combat-Rules) if you want a second FEAT in the round called out.

## Targeting and misses

The card's target pill pans the scene to that token.

**Clear targets after an attack** starts off. Turn it on if you want the selection cleared after every attack roll.

**A ranged miss checks people beside the target** is on by default. A white miss with a ranged attack rolls again at −2 CS against each other token beside the original target.

## Fighting comparison and agile targets

These are optional and start off.

- **Fighting comparison** adds the difference in Fighting rank numbers to the attacker's d100 on a melee attack, and subtracts it from the lower Fighting.
- **Agile targets** makes Amazing Agility −1 to be hit, Monstrous −2, and Unearthly or higher −3, unless the target is surprised.

## Defenses

- **Dodging** (Agility) applies a column penalty to be hit: green −2, yellow −4, red −6.
- **Evading** (Fighting) avoids the blow and can grant the evader a shift.
- **Blocking** (Strength) changes how armor applies.
- **Catching** (Agility) can turn a thrown or incoming attack into a catch.

A successful dodge can be saved and applied as a column shift on the incoming attack when automatic shifts are on. If **Dodge cuts damage** is on, that same shift also lowers damage.

## Grappling

The standard column is on the [Ranks and FEATs](Ranks-and-FEATs) table: green misses, yellow is a partial hold, red is a hold.

If **Grapple results** is on, green is a partial hold, yellow is a full hold, and red is a full hold that may damage or throw now.

If **Grapple with Fighting** is on, the first grab is a Fighting FEAT. Strength still describes the hold afterward.

## Cover

If **Cover and concealment** is on, a partly hidden target is harder to hit. A miss by 15 or more can strike the cover.

## Blindside, lure, and shield

These can be set in the FEAT dialog when the situation calls for them.

- A **blindside** is an attack the target is not ready for.
- A **lure** draws the attack. If the lure misses, the attack continues into whatever is behind the decoy, and the lure itself is a column penalty.
- A **shield** is −2 CS to be hit and can add its rank to protection.

## Line of the fight

**Pressing the attack** and **Laying back** are optional. The character who has the turn is +1 to hit and easier to hit, or −1 to hit and harder to hit.

## Comic hits and animations

**Comic hit bursts** are on by default. A hit pops a burst on the target. The word follows the attack. Green, yellow, red, Slam, Stun, and Kill change the size. Health lost floats beside it.

**JB2A attack animations** play when the Sequencer module and the JB2A art pack are installed. Melee, shots, beams, and a cast for powers that are not attacks all have a cue. A miss still shows the action, faded. The comic burst stays. Turn the setting off on the Appearance tab if you do not want them.

## Automation switches

All of these are on the **Combat** tab of FASERIP Settings. The master switch is **Enable combat automation**. Chat cards still work when it is off.

| Setting | Starts | Effect |
| --- | --- | --- |
| Roll attacks and FEATs on click | On | A click rolls. Shift-click opens the dialog |
| Players also roll on click | On | Players get the same click-to-roll. Off, players always see the dialog |
| Attacking requires a target | Off | A damaging attack waits for a target |
| Apply talent and defense shifts | On | Talents and a saved defense fill the column shift |
| Offer Dodge, Block, or Evade | Off | The defender is asked before the attack roll |
| Apply Health on a hit | On | Health drops after armor |
| Use a Force Field when the target has one | Off | Automatic damage uses the field instead of armor |
| Roll Slam, Stun, and Kill checks | On | The target rolls Endurance after those results |
| Apply Slam, Stun, and Kill results | On | Movement, stun rounds, or Endurance loss |
| Count stun, unconsciousness, and dying | On | The clock ticks when the round advances |
| Roll slam direction | On | Picks where a slam moves the target |
| A ranged miss checks people beside the target | On | A second roll at −2 CS |
| A kill clears the attacker's current Karma | On | Current Karma becomes 0 at Shift 0 Endurance. Banked Karma stays |
| Keep Apply and Check on the chat card | On | Manual buttons stay visible |
| A natural 1 on initiative stays 1 | On | Initiative 1 is not modified |
