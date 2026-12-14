# Quick Reference

## [Running a Challenge](core-mechanic.md#running-a-challenge)

1. Player narrates the action; Player and GM pick two Capabilities.
2. GM declares Hurdle or Obstacle and sets the Challenge Rating.
3. Player draws the cards and selects exactly two, one per Capability.
4. GM resolves the Outcome.

After the Challenge, return all drawn cards to the deck and shuffle it.

**Hit:** same suit as the Capability, value ≤ its Rating. Anything else selected is a **Miss**.

| Outcome | Cards | Result |
| --- | --- | --- |
| Critical Success | 2 Hits, matching values | Goal achieved + an [Advantage](#critical-successes-in-advantage-challenges) |
| Full Success | 2 Hits | Goal achieved |
| Partial Success | 1 Hit, 1 Miss | Goal achieved + 1 Consequence |
| Failure | 2 Misses | Hurdle: goal achieved. Obstacle: not achieved. 2 Consequences either way |

**Hurdle:** resolved even on Failure; not worth retrying.

**Obstacle:** persists until overcome; retries allowed.

**Each Miss:** the GM introduces one Consequence based on the selected card; the Character marks 1 XP and 1 Adversity Point in the Capability that Missed (not the suit of the selected Miss card).

## [Challenge Ratings](core-mechanic.md#example-challenges)

| Challenge Rating | Cards Drawn |
| --- | :-: |
| Uncertain | 10 |
| Challenging | 9 |
| Risky | 8 |
| Difficult | 7 |
| Hard | 6 |
| Perilous | 5 |
| Desperate | 4 |
| Nigh Impossible | 3 |
| Impossible | 2 |

Minimum draw is 2. If modifiers push below 2, the Challenge cannot be attempted. Draws above 10 are allowed, but an Advantage never pushes a draw above 10. If an effect pushes a Capability's effective Rating past King, draw 1 extra card per point over.

## Suits

### [Characters](character-creation.md#character-capabilities)

| Suit       | Domain                         |
| ---------- | ------------------------------ |
| ♣ Clubs    | Physical, violence             |
| ♦ Diamonds | Gear, wealth, technology       |
| ♠ Spades   | Mental, knowledge, awareness   |
| ♥ Hearts   | Empathy, social, interpersonal |

### [Ships](ship-fitting.md#ship-capabilities-and-components)

| Suit       | Domain  |
| ---------- | ------- |
| ♣ Clubs    | Defense |
| ♦ Diamonds | Engine  |
| ♠ Spades   | Offense |
| ♥ Hearts   | Crew    |

## [Single Suit Challenges](playing-the-game.md#single-suit-challenges)

Only one Capability fits the narrative. Use its suit plus the other suit of the same color:

- ♣ Clubs ↔ ♠ Spades
- ♦ Diamonds ↔ ♥ Hearts

Both cards Hit against the single Capability's Rating.

## [Group Challenges](playing-the-game.md#group-challenges)

- +1 Challenge Rating per Character beyond the first.
- The two Capabilities come from two different Characters; one Player draws a shared pool.
- XP and Adversity go to the Character whose Capability Missed, regardless of who drew.
- An Advantage may only be spent if it is available to every participating Character.
- Single Suit Group Challenge: the GM assigns each Player one same-color suit; each Hits against their own Rating in the single Capability.

## [Ship Challenges](playing-the-game.md#ship-challenges)

One Character Capability + one Ship Component Capability.

**On a Character Capability Miss:** resolved as usual. The Character marks 1 XP and 1 Adversity Point, and the GM introduces a Consequence from the Miss card.

**On a Component Miss:**

- The Ship (not the Character) marks 1 XP and 1 Adversity Point on its shared tracks.
- The GM introduces a Complication as usual, or a Condition on **any** Component matching the Miss card's suit (♣ Defense, ♦ Engine, ♠ Offense, ♥ Crew).

### [Damage Types and Shields](playing-the-game.md#damage-types-and-shields)

- Ray Shields soak Laser. Particle Shields soak Kinetic. Ion bypasses Shields entirely.
- A Shield that does not block the incoming type counts as Rating 0: the Condition passes through to another Component above 0.
- Ablative Armor: expend to absorb one Component Consequence of any Rating, suit or damage type; the Ablative Armor Component is destroyed.

## [Jump Challenges](playing-the-game.md#jump-challenges)

Always the executing Character's ♠ Spades + the Ship's ♦ Diamonds Jump Engine. 
Start at Uncertain (draw 10) and add:

| Factor | Modifier |
| --- | --- |
| Single Jump Corridor | +0 |
| Each additional Corridor | +1 |
| Off-Corridor | +1 per Sector traversed |
| Across Sectors (same Region) | +2 |
| Between two Regions | +4 |
| Each additional Region | +2 |
| Near a Ship / Station / Planet / Sun / Black Hole | +1 / +2 / +3 / +4 / +5 |
| Astrogator or Nav AI with Jump Atlas | − Atlas Rating |
| No Jump Atlas at all | +4 |

Calculation time (with an Atlas; spend at least the listed time):

| Time Spent | Sector | Region | Between Regions |
| --- | :-: | :-: | :-: |
| Under 1 min | +3 | +4 | +5 |
| 1 min | +2 | +3 | +4 |
| 10 min | +1 | +2 | +3 |
| 30 min | +0 | +1 | +2 |
| 1 hour | +0 | +0 | +1 |
| 2 hours | +0 | +0 | +0 |

Gravity-well Jumps require Astrogator Level 2.

## [Consequence Ratings](running-the-game.md#consequence-ratings)

| Miss Card Value | Consequence Rating Points |
| --------------- | :-----------------------: |
| A, 2            |             1             |
| 3, 4, 5         |             2             |
| 6, 7, 8, 9      |             3             |
| 10, J           |             4             |
| Q, K            |             5             |

The GM spends the Rating Points as a new Condition or a Complication, or advances an existing Condition or Complication.

## [Conditions](running-the-game.md#conditions-in-detail)

- Attached to one Character Capability or Ship Component, matching the Miss card's suit.
- Rating 1–5, subtracted from the Capability for **every** Challenge using it. Multiple Conditions stack.
- No new Condition on a Capability below 1. Instead: add a Recovery Requirement or Further Effect to an existing Condition of that suit, place the Condition on another Capability above 0, or make it a Complication.

**Advancing** (1 Consequence Rating point each):

- Increase the Condition's Rating by 1
- Add a Recovery Requirement (a prerequisite before recovery can be attempted)
- Add a Further Effect (an extra mechanical impact, stated when introduced)

## [Complications](running-the-game.md#complications-in-detail)

Narrative trouble not attached to a Capability. Applies only to Challenges its fiction would plausibly touch. Typical mechanical forms: raise future Challenge Ratings, present a Hurdle/Obstacle, or inflict a Condition if ignored.

**New Complications:**

| Consequence Rating Points | Buys |
| :-: | --- |
| 1 | Minor Scene |
| 2 | Minor Ongoing *or* Moderate Scene |
| 3 | Minor Entrenched, Moderate Ongoing, *or* Major Scene |
| 4 | Moderate Entrenched *or* Major Ongoing |
| 5 | Major Entrenched |

**Point-buy:** a new Complication starts Minor Scene (1 point). Each further point buys one step in one dimension only: severity (Minor → Moderate → Major) *or* persistence (Scene → Ongoing → Entrenched). Advancing an existing Complication uses the same costs: 1 point per step, one dimension per point.

**Severity:** how impactful the Complication is. Minor is a nuisance the Characters can work around. Moderate demands real effort or cost to deal with. Major threatens the Characters' goals until confronted. The mechanical weight of each tier:

| Severity | Raises Challenge Ratings by | As Hurdle/Obstacle | Condition if ignored |
| --- | :-: | --- | :-: |
| Minor | 1–2 | Uncertain (10) to Difficult (7) | 1 |
| Moderate | 2–3 | Difficult (7) to Perilous (5) | 2 |
| Major | 3–4 | Perilous (5) to Impossible (2) | 3 |

**Persistence:** Scene lasts a Scene or two, then expires on its own. Ongoing spans Scenes and Sessions but stays with its location or mission. Entrenched travels with the Characters and carries a narrative requirement that must be met before it can even be challenged.

## [Advantages](playing-the-game.md#advantage-challenges)

An Advantage adds its Rating in extra cards to one draw. It has three attributes:

- **Rating:** how many extra cards it adds
- **Persistence:** Fleeting, One-Shot or Persistent
- **Availability:** the creator, another Character, or anyone

**Baseline:** every Advantage starts at Rating 1, Fleeting, usable only by its creator.

**Improvements** (one step each):

| Improvement | Cost |
| --- | :-: |
| Increase the Rating by 1 | 1 |
| Increase Persistence one level | 1 |
| Increase Availability one level | 1 |

**Creating one:** an Advantage Challenge starts at Uncertain (draw 10) for the baseline. Each improvement raises the Challenge Rating by its cost.

**Persistence levels:**

- **Fleeting:** usable on the creator's next Challenge, or by another eligible Character acting before it. Gone after the creator's next Challenge, used or not.
- **One-Shot:** usable once, at any time before it expires.
- **Persistent:** usable multiple times until it expires.

One-Shot and Persistent Advantages expire at GM discretion, guided by the fiction.

### [Critical Successes in Advantage Challenges](playing-the-game.md#critical-successes)

A Critical Success grants the baseline Advantage (in a Group Challenge, held by either contributing Character, not both).

The number of cards drawn sets the Upgrade Points. Each point buys one improvement from the table above:

| Challenge Rating | Upgrade Points |
| --- | :-: |
| Uncertain (10) | 0 |
| Challenging (9) | 1 |
| Risky (8) | 2 |
| Difficult (7) | 3 |
| Hard (6) | 4 |
| Perilous (5) | 5 |
| Desperate (4) | 6 |
| Nigh Impossible (3) | 7 |
| Impossible (2) | 8 |

On an Advantage Challenge, a Critical Success improves the Advantage being created rather than granting a second one.

## [Condition Recovery](playing-the-game.md#condition-recovery-challenges)

Requires a narratively plausible recovery method; any Recovery Requirement must be met first. Another Character may attempt the Challenge on the afflicted Character's behalf.

| Condition Rating | Challenge Rating |
| :-: | --- |
| 1 | Uncertain (10) |
| 2 | Challenging (9) |
| 3 | Risky (8) |
| 4 | Difficult (7) |
| 5 | Hard (6) |
| 6 | Perilous (5) |
| 7 | Desperate (4) |
| 8 | Nigh Impossible (3) |
| 9+ | Impossible (2) |

- **Success:** Condition removed (a Critical Success also grants an Advantage).
- **Partial:** Rating drops 1. No XP, no Adversity, no Consequence.
- **Failure:** GM choice: unchanged, or Rating drops 1 and one Miss card becomes a new Complication (1 XP and 1 Adversity Point for that card's Capability).

**Session start:** each Player removes one 1 point Condition automatically. Recovery Requirements still apply. Some Crew Components grant additional removals; all stack.

## [XP and Advancement](advancement.md)

| Advancement | Cost |
| --- | --- |
| Raise a Character Capability | Current Rating + 1 XP of that suit |
| New Quality | Its Level 1 cost |
| Advance a Quality | The new Level's cost |
| Raise a Ship Capability Fit Maximum | Current Maximum + 1 Ship XP |

- XP never expires and is never taken away.
- Optional Contacts rule: raising a Capability above 8 requires a Favor from a Contact whose matching-suit Rating ≥ the new value.
- The GM may require narrative circumstances (a cybernetics shop, a hangar) before an advancement takes effect.

## [Loot](advancement.md#loot)

- Awarded narratively; stored in Loot Track boxes. Spend from the rightmost filled box.
- Expand your track: fill it, spend it all, gain one new box.
- Ship Loot lives in a Cargo Bay; convert personal Loot at 2:1. Spending Ship Loot requires crew agreement and physical access to the Ship.
- Ship price: (sum of the four Capability Fit Maximums + Max Component Size) ÷ 2, rounded down. Ships and Components sell for half price, rounded down.

## [Tags](running-the-game.md#tags)

Three ways past a blocking Tag like `+armor` or `+hidden`:

1. Address it directly with a Challenge to remove it.
2. Bypass it with a countering Tag (`+armor-piercing`, `+infrared-vision`), if the fiction supports it.
3. Approach the problem a different way so the Tag never matters.

### [Common Tags](running-the-game.md#common-tags)

| Tag | Effect |
| --- | --- |
| `+armor` | Cannot be harmed conventionally; remove the Tag first or bypass with `+armor-piercing` |
| `+armor-piercing` | Automatically bypasses `+armor` |
| `+demolition` | Can blow up walls and structures |
| `+emp` | One-shots electronics up to passenger-vehicle scale: robots, hovercraft, powered `+armor` |
| `+explosive` | Hits multiple targets; draw 1 fewer card per target beyond the first |
| `+hidden` | Cannot be engaged directly until detected |
| `+incendiary` | On a Hit, adds a fleeting 1 point `+on-fire` Advantage usable by anyone |
| `+infrared-vision` | See in perfect darkness; counters `+hidden` from darkness only |
| `+on-fire` | Any action in the area risks a "Burnt" ♣ Condition |
| `+range` | Too far to hit unless the weapon has `+scoped` |
| `+restricted` | Draws corp/state attention; flagged at checkpoints, bought on black markets |
| `+scoped` | Ignores `+range` |
| `+silenced` | Firing does not automatically alert nearby NPCs |
| `+stun` | Non-lethal; a Hit removes the target from the Scene alive |

## [Contacts](contacts.md) (Optional)

- **Reach** = sum of the Contact's four Capability Ratings. Effort to earn a Favor scales roughly per 10 Reach: one Challenge, a short job, most of a Session, a full mission.
- **Calling in a Favor:** GM sets a suit and a value. If the Contact's Rating in that suit ≥ the value, the Favor is granted; no cards are drawn. If not, the request is beyond them.
- Favors don't expire, but the narrative must support the Contact honoring them.

## Game Term Glossary

**Adversity Point**
:   Marked for each Miss in the Capability that Missed. Fuel for Special Moves.

**Adversity Track**
:   Five boxes per Character Capability; Ships have one shared track. Spent in full to trigger a Special Move.

**Advantage**
:   An earned edge that adds its Rating in extra cards to one draw.

**Advantage Availability**
:   Who may use an Advantage: its creator, another Character, or anyone.

**Advantage Persistence**
:   How long an Advantage lasts: Fleeting, One-Shot or Persistent.

**Capability**
:   A suit plus a Rating. Characters have four; each Ship Component has one.

**Capability Fit Maximum**
:   A Ship's budget of total Component Fit Ratings, one per suit.

**Challenge**
:   The card draw that resolves an action with an uncertain outcome.

**Challenge Rating**
:   A Challenge's difficulty, Uncertain through Impossible. Sets the number of cards drawn.

**Character**
:   A protagonist in the story, played by a Player.

**Complication**
:   A Consequence introduced as narrative trouble, not attached to a Capability.

**Complication Persistence**
:   How long a Complication lasts: Scene, Ongoing or Entrenched.

**Condition**
:   A Consequence attached to one Capability, reducing it by the Condition's Rating.

**Consequence**
:   The GM's response to each Miss: a Condition or a Complication.

**Consequence Rating Points**
:   1–5 points set by the Miss card's value, spent building or advancing a Consequence.

**Contact**
:   An influential NPC who can grant Favors (optional rule).

**Critical Success**
:   Two Hits with matching values. Goal achieved, plus an Advantage.

**Entrenched**
:   Complication Persistence level: follows the Characters; removable only after its narrative requirement is met.

**Failure**
:   Two Misses. A Hurdle still resolves; an Obstacle does not. Two Consequences.

**Favor**
:   Earned credit with a Contact, spent to call on their resources.

**Fit Rating**
:   How much of a Ship's capacity a Component consumes when installed.

**Fleeting**
:   Advantage Persistence level: gone after the creator's next Challenge, used or not.

**Full Success**
:   Two Hits. The Character achieves their goal.

**Further Effect**
:   An extra mechanical impact attached to a Condition.

**GM**
:   Game Master. Sets the fiction, the Challenges and the Consequences; plays the NPCs.

**Group Challenge**
:   A Challenge tackled by multiple Characters working together.

**Hit**
:   A selected card matching the Capability's suit, value ≤ its Rating.

**Hurdle**
:   A Challenge resolved even on Failure. Passive opposition.

**Jump**
:   Faster-than-light travel between Solar Systems.

**Jump Atlas**
:   A navigation Component whose hazard data lowers Jump difficulty for Astrogators and Nav AIs.

**Jump Corridor**
:   An established, well-charted FTL route.

**Loot**
:   Stored wealth for big purchases, held in Loot Track boxes.

**Loot Track**
:   The boxes that limit how much Loot a Character or Ship can hold.

**Max Component Size**
:   The largest single Fit Rating a Ship can install. Fixed by Ship Class.

**Miss**
:   A selected card that is not a Hit. Triggers a Consequence, XP and an Adversity Point.

**Nav AI**
:   A Component that calculates Jumps with a Jump Atlas when no Astrogator is aboard.

**NPC**
:   Non-Player Character, played by the GM.

**Obstacle**
:   A Challenge that persists until overcome. Active opposition.

**One-Shot**
:   Advantage Persistence level: usable once before it expires.

**Ongoing**
:   Complication Persistence level: spans Scenes and Sessions but stays with its location or mission.

**Outcome**
:   A Challenge's result: Critical Success, Full Success, Partial Success or Failure.

**Partial Success**
:   One Hit, one Miss. Goal achieved, with one Consequence.

**Persistent**
:   Advantage Persistence level: usable multiple times until it expires.

**Player**
:   A person at the table playing a Character.

**Quality**
:   A narrow special ability with Levels 1–5, gained at creation or bought with XP.

**Rating**
:   A value from Ace (1, low) to King (13, high).

**Reach**
:   The sum of a Contact's four Capability Ratings; a measure of their influence.

**Recovery Requirement**
:   A narrative prerequisite that must be met before recovery from a Condition can be attempted.

**Region**
:   A group of Sectors; the galaxy's largest division.

**Scene**
:   A continuous block of storytelling. Begins and ends at GM discretion.

**Sector**
:   A group of Solar Systems within a Region.

**Session**
:   One gathering of the group to play, however long.

**Ship Class**
:   A Ship's base frame: its Max Component Size, Capability Fit Maximums and two Special Moves.

**Ship Component**
:   A modular part giving a Ship its abilities. One Capability, one Fit Rating.

**Special Move**
:   A powerful ability triggered by spending a full Adversity Track. From an Upbringing, a Quality or a Ship Class.

**Suit**
:   ♣ Clubs, ♦ Diamonds, ♠ Spades or ♥ Hearts. Each maps to a domain.

**Tag**
:   A `+keyword` naming a narrative state with a mechanical impact.

**Upbringing**
:   A Character's background: Violent ♣, Privileged ♦, Academic ♠ or Nomadic ♥. Grants a Special Move.

**XP**
:   Experience Points, gained per Miss in the Capability that Missed. Spent on advancement.
