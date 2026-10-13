# Ranks and FEATs

A **FEAT** is a percentile roll on the Universal Table. The rank you roll on sets the lines for white, green, yellow, and red.

## Ranks

| Rank | Number range | Standard number |
| --- | --- | --- |
| Shift 0 | 0 | 0 |
| Feeble | 1–2 | 2 |
| Poor | 3–4 | 4 |
| Typical | 5–7 | 6 |
| Good | 8–15 | 10 |
| Excellent | 16–25 | 20 |
| Remarkable | 26–35 | 30 |
| Incredible | 36–45 | 40 |
| Amazing | 46–62 | 50 |
| Monstrous | 63–87 | 75 |
| Unearthly | 88–125 | 100 |
| Shift X | 126–175 | 150 |
| Shift Y | 176–350 | 200 |
| Shift Z | 351+ | 500 |
| Class 1000, 3000, 5000 | fixed | the same number |
| Beyond | fixed | 99999 |

The standard number is what Health, Karma, damage, and movement use when you have not typed a different number inside the range.

## Colors

Roll 1d100 on the column for the rank, after Karma and flat modifiers.

- **White** is a miss or a failure.
- **Green** is a success.
- **Yellow** is a strong success.
- **Red** is the best success on that column.

A higher rank reaches green, yellow, and red on lower percentiles. The chat card names the color. If **Open the Universal Table on a roll** is on, the table opens and highlights the cell.

## Column shifts

A column shift moves you to a better or worse rank column before the color is read. +1 CS rolls one rank higher. −1 CS rolls one rank lower. The shift stops at the ends of the ladder.

Type the shift in the FEAT dialog, or let talents and a saved Dodge, Block, or Evade fill it when **Apply talent and defense shifts** is on.

If **Color shifts** is on under Combat rules, a penalty that would fall below Shift 0 lowers the color instead, by at most two steps. Red can fall to green. It does not become a fumble. That rule is off by default.

## Karma on a roll

Spending Karma adds to the d100. The smallest spend that changes a roll is **10**. The points come off current Karma. Karma does not change the rank column. It changes the percentile.

## Intensity

Set an Intensity rank when the FEAT is "can I do this against that difficulty?"

Compare the ability's rank to the Intensity rank:

| Difference | What you need |
| --- | --- |
| Ability is 3 or more ranks above Intensity | Automatic success |
| Ability is higher, but not by 3 | Any result except white |
| Ranks are equal | Yellow or red |
| Intensity is one rank higher | Red |
| Intensity is more than one rank higher | The dialog marks it impossible. A red result is what passes |

Leave Intensity blank for an ordinary FEAT with no difficulty rank.

## Battle Effects

Choose a column when the FEAT is an attack, a defense, or a check. The color picks the result:

| Column | Ability | White | Green | Yellow | Red |
| --- | --- | --- | --- | --- | --- |
| Blunt attack | Fighting | Miss | Hit | Slam | Stun |
| Edged attack | Fighting | Miss | Hit | Stun | Kill |
| Shooting | Agility | Miss | Hit | Bullseye | Kill |
| Edged throwing | Agility | Miss | Hit | Stun | Kill |
| Blunt throwing | Agility | Miss | Hit | Bullseye | Stun |
| Energy | Agility | Miss | Hit | Bullseye | Kill |
| Force | Agility | Miss | Hit | Bullseye | Stun |
| Grappling | Strength | Miss | Miss | Partial hold | Hold |
| Grabbing | Strength | Miss | Take | Grab | Break |
| Escaping | Strength | Miss | Miss | Escape | Reverse |
| Charging | Endurance | Miss | Hit | Slam | Stun |
| Dodging | Agility | No shift | −2 CS | −4 CS | −6 CS |
| Evading | Fighting | Auto-hit | Evasion | Evasion +1 CS | Evasion +2 CS |
| Blocking | Strength | −6 CS armor | −4 CS armor | −2 CS armor | +1 CS armor |
| Catching | Agility | Auto-hit | Miss | Damage | Catch |
| Slam check | Endurance | Great slam | 1 area | Stagger | No slam |
| Stun check | Endurance | Unconscious 1d10 turns | Unconscious 1d10 turns | Stunned 1 turn | No effect |
| Kill check | Endurance | Endurance loss | Endurance loss | Special for edged or shooting | No effect |

Damage for a physical attack uses the attacker's Strength rank number, or the weapon or power's damage when that item has its own. See [Combat](Combat) and [Health, Damage, and Karma](Health-Damage-and-Karma).

## The FEAT dialog

From an ability, a power, a weapon, or **Roll FEAT** on the sheet:

- **Column shift** moves the rank column.
- **Spend Karma** adds to the d100 and subtracts from current Karma.
- **Intensity** sets the color you need.
- **Battle Effects column** prints the result on the card.
- **Target** aims the roll at a token. Targeted tokens are offered first.

The card can pan to the target, describe a fantastic panel, reroll with Focus, roll with a blow, soak, or check for a broken bone. Those buttons appear only when the matching rule is on and the roll qualifies.
