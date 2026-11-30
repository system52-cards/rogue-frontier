# Ship Components

The details of how Ship Components work are explained on the [Ship Fitting](ship-fitting.md#ship-components) page. This page provides lists of all the available Ship Components. Your GM may decide to add or remove some as they see fit; these are the default recommendations.

## Understanding This List

Each Ship Component has the following attributes:

* **Capability Suit** - The suit category (♣ Defense, ♦ Engine, ♠ Offense, ♥ Crew)
* **Capability Rating** - The Capability Rating this Component provides in Challenges (Ace to King)
* **Damage Type** - For ♠ Offense Components, the kind of damage the weapon deals (Laser, Kinetic or Ion). Shields soak by damage type; see [Damage Types and Shields](playing-the-game.md#damage-types-and-shields)
* **Fit Rating** - How much of its suit's [Capability Fit Maximum](ship-fitting.md#capability-fit-maximums) this Component consumes when installed
* **Loot Cost** - Suggested amount of Loot required to purchase this Component (up to GM discretion)
* **Special Features** - Unique abilities or restrictions

!!! note "Restricted Components"
    Components with the `+restricted` tag cannot be legally purchased in most Regions. The GM may require the Characters to get access to black markets or shadowy NPCs in order to purchase these.

## ♣ Defense Components

Defense Components help your Ship avoid damage during firefights, collisions and other mishaps. Shields and Armor absorb Conditions, keeping your other Components online and fully functional. The full mechanics are described in [Damage Types and Shields](playing-the-game.md#damage-types-and-shields).

| Name              | Capability Rating | Fit Rating | Loot Cost | Special Features                                                                                                             |
| ----------------- | ----------------- | ---------- | --------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Particle Shield I | 4                 | 1          | 3         | Soaks Kinetic damage only (railguns, torpedoes, collisions and other impacts)                                                |
| Particle Shield II | 6                 | 3          | 6         | Soaks Kinetic damage only (railguns, torpedoes, collisions and other impacts)                                                |
| Particle Shield III | 8                 | 5          | 10        | Soaks Kinetic damage only (railguns, torpedoes, collisions and other impacts)                                                |
| Particle Shield IV | 10                | 7          | 14        | Soaks Kinetic damage only (railguns, torpedoes, collisions and other impacts)                                                |
| Ray Shield I      | 4                 | 1          | 1         | Soaks Laser damage only                                                                                                      |
| Ray Shield II      | 6                 | 3          | 3         | Soaks Laser damage only                                                                                                      |
| Ray Shield III      | 8                 | 5          | 6         | Soaks Laser damage only                                                                                                      |
| Ray Shield IV      | 10                | 7          | 10        | Soaks Laser damage only                                                                                                      |
| Ablative Armor I  | N/A               | 2          | 1         | Expend to absorb one Component Consequence of any Rating; the armor is destroyed and must be bought and installed again |

!!! note "Expending Ablative Armor"
	Ablative Armor is reactive. On a Miss, if the GM inflicts a Condition on a Ship Component or attempts to advance an existing one, the Players may choose to expend the Ship's Ablative Armor to absorb the Consequence completely. This works regardless of the Consequence's Rating, suit, or damage type, even Ion. The Ablative Armor Component is destroyed, not disabled. The Characters would need to buy and install a new Ablative Armor Component to gain the benefit again.

## ♦ Engine Components

Engine Components are all the propulsion and navigation systems on your Ship.

### ♦ Jump Drives

| Name | Capability Rating | Fit Rating | Loot Cost | Special Features |
|------|-----------------|------------|-----------|------------------|
| Jump Drive Mark I | 2 | 1 | 2 |  |
| Jump Drive Mark II | 4 | 1 | 4 |  |
| Jump Drive Mark III | 6 | 2 | 6 |  |
| Jump Drive Mark IV | 8 | 3 | 8 |  |

### ♦ Sublight Drives

| Name | Capability Rating | Fit Rating | Loot Cost | Special Features |
|------|-----------------|------------|-----------|------------------|
| Sublight Drive I | 2 | 1 | 1 |  |
| Sublight Drive II | 4 | 2 | 4 |  |
| Sublight Drive III | 6 | 2 | 6 |  |
| Sublight Drive IV | 8 | 4 | 8 |  |
| Sublight Drive V | 10 | 4 | 10 |  |
| Sublight Drive VI | 13 | 5 | 12 |  |

### ♦ Navigation Systems

| Name              | Capability Rating | Fit Rating | Loot Cost | Special Features                                                        |
| ----------------- | ----------------- | ---------- | --------- | ----------------------------------------------------------------------- |
| Jump Atlas Mark I | 1                 | 0          | 4         | Used by Astrogators to reduce Jump Challenge Rating                     |
| Jump Atlas Mark II | 2                 | 0          | 5         | Used by Astrogators to reduce Jump Challenge Rating                     |
| Jump Atlas Mark III | 3                 | 0          | 6         | Used by Astrogators to reduce Jump Challenge Rating                     |
| Jump Atlas Mark IV | 4                 | 0          | 7         | Used by Astrogators to reduce Jump Challenge Rating                     |
| Nav AI            | N/A               | 0          | 1         | Allows bonus from Jump Atlas when calculating a Jump without an Astrogator |

### ♦ Specialty Engine Components

| Name                  | Capability Rating | Fit Rating | Loot Cost | Special Features                                 |
| --------------------- | ----------------- | ---------- | --------- | ------------------------------------------------ |
| Tractor Beam          | 6                 | 2          | 2         | • Immobilizes another ship<br>• `+restricted`            |
| Hacked Transponder I  | 6                 | 0          | 3         | • Allows a Ship to hide its identity<br>• `+restricted` |
| Hacked Transponder II | 8                 | 0          | 4         | • Allows a Ship to hide its identity<br>• `+restricted` |

## ♠ Offense Components

Offense Components represent the weapons your Ship has installed. Every weapon deals a damage type: Laser, Kinetic or Ion. Shields only block the damage type they are built for, so a well-armed Ship carries more than one kind of gun.

| Name                | Damage Type | Capability Rating | Fit Rating | Loot Cost | Special Features                                          |
| ------------------- | ----------- | ----------------- | ---------- | --------- | --------------------------------------------------------- |
| Laser Cannon I      | Laser       | 4                 | 2          | 1         |                                                           |
| Laser Cannon II     | Laser       | 6                 | 3          | 3         |                                                           |
| Ion Cannon I        | Ion         | 4                 | 2          | 6         | • Ignores Shields<br>• `+restricted` |
| Ion Cannon II       | Ion         | 6                 | 4          | 10        | • Ignores Shields<br>• `+restricted` |
| Hyper Laser I       | Laser       | 8                 | 3          | 6         | `+restricted`                                             |
| Hyper Laser II      | Laser       | 10                | 5          | 10        | `+restricted`                                             |
| Railgun I           | Kinetic     | 4                 | 3          | 3         |                                                           |
| Railgun II          | Kinetic     | 6                 | 4          | 6         |                                                           |
| Photon Torpedoes I  | Kinetic     | 8                 | 5          | 10        | `+restricted`                                             |
| Photon Torpedoes II | Kinetic     | 10                | 7          | 14        | `+restricted`                                             |

!!! note "Damage Types and Shields"
	The three damage types give the GM a lever for scaling ship encounters.

	When the Players are attacking another ship, the GM decides whether the target has Shields that match the damage types the crew's weapons deal. If it does, the fight is harder for the Players. Mechanically, the target ship has `+armor` (see [Tags in Challenges](running-the-game.md#tags-in-challenges)), so its Shields must be dealt with before the ship itself can be taken down. If the target has no matching Shields, or the crew is firing Ion Cannons (which bypass Shields entirely), the target does not have `+armor` and can be attacked directly, making for an easier fight.

	Likewise, when the Players are being attacked, the GM decides whether the attacker deals a damage type the crew's Shields can block. If not, the fight is harder for the Players, because they cannot soak those Conditions on a Shield and the Conditions land on other Components instead. If the crew's Ship carries both Ray and Particle Shields, the GM needs to reach for Ion weapons to increase the difficulty of a Ship fight. However, Ion weapons are Restricted, so law-abiding ships will not be carrying them. A well-shielded Ship only faces that threat where the crew is embattled in lawless space.

## ♥ Crew Components

Crew Components are designed to support the crew and provide comfort and space for passengers and cargo.

Crew Component Capabilities must be used in Ship Challenges that draw on their function. For example, if a Character is using the Medbay to recover from a Condition (perhaps because it had a Recovery Requirement), then the Medbay's ♥ Hearts will be one of the Capabilities in the Challenge. As in every Ship Challenge, the other Capability will come from the Character.

Likewise, Cargo Bay Capabilities will be used in any Ship Challenge involving hiding or securing cargo. Service Drones will be used in any Ship Challenge where the Characters are attempting to remove a Ship Condition that requires a hangar.

The GM may also require that, without a Galley, Characters lack the space and privacy needed to recover from certain emotional (♥ Hearts) or mental (♠ Spades) Conditions.

| Name                    | Capability Rating | Fit Rating | Loot Cost | Special Features                                                                                                                                                                                                  |
| ----------------------- | ----------------- | ---------- | --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Medbay                  | 4                 | 1          | 4         | Allows for treatment of Conditions that require advanced medical care                                                                                                                                             |
| Advanced Medbay         | 8                 | 2          | 8         | • Allows for treatment of Conditions that require advanced medical care<br>• Each Character may remove a 1 point ♣ Clubs Condition each Session                                                                   |
| Galley                  | 4                 | 1          | 2         | • Allows transporting passengers and having social interactions aboard the Ship<br>• Each Character may remove a 1 point ♥ Hearts Condition each Session                                                          |
| Luxe Galley             | 8                 | 2          | 8         | • Allows transporting passengers and having social interactions aboard the Ship<br>• Each Character may remove a 1 point ♥ Hearts Condition and a 1 point ♠ Spades Condition each Session                         |
| Cargo Bay I             | 4                 | 1          | 2         | • Allows transporting large volumes of cargo<br>• Can store up to 4 Loot<br>• Hidden compartments for smuggling contraband                                                                                        |
| Cargo Bay II            | 6                 | 2          | 4         | • Allows transporting large volumes of cargo<br>• Can store up to 6 Loot<br>• Hidden compartments for smuggling contraband                                                                                        |
| Cargo Bay III           | 8                 | 4          | 8         | • Allows transporting large volumes of cargo<br>• Can store up to 8 Loot<br>• Hidden compartments for smuggling contraband<br>• Each Character may remove a 1 point ♦ Diamonds Condition each Session             |
| Cargo Bay IV            | 10                | 8          | 16        | • Allows transporting large volumes of cargo<br>• Can store up to 10 Loot<br>• Hidden compartments for smuggling contraband<br>• Each Character may remove a 1 point ♦ Diamonds Condition each Session            |
| Service Drones          | 4                 | 1          | 6         | • Allow working on the outside of the Ship even in deep space<br>• Count as a hangar for repairing and installing the Ship's own Components                                                                      |
| Advanced Service Drones | 8                 | 2          | 12        | • Allow working on the outside of the Ship even in deep space<br>• Count as a hangar for repairing and installing the Ship's own Components<br>• Remove one 1 point Condition from a Ship Component each Session |

!!! note "Condition Removals Stack"
	The Condition removal benefits in the table above all stack. Each Component grants its own removal each Session, in addition to the free 1 point Condition of any suit that every Character removes at the start of each Session. A removal cannot clear a Condition whose [Recovery Requirement](running-the-game.md#adding-recovery-requirements) has not been met.

!!! note "Cargo Bay Benefits in More Detail"
	Cargo Bays add a Loot Track to the Ship. This is an abstract means of representing how much valuable "stuff" the Ship can carry. It doesn't matter how physically large the items are. A Ship with a Cargo Bay I can carry 4 Loot worth of tiny microchips or 4 Loot worth of Pholuxian Cattle. Characters can also convert their personal Loot into Ship Loot, as described in [Ship Loot Tracks](advancement.md#ship-loot-tracks).
