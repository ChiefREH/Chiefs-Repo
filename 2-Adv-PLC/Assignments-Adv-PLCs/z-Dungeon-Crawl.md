# PROJECT: DUNGEON CRAWL v1.0

- **WHAT:** Simulate a dungeon crawl gaming experience using PLC and HMI lab equipment.
- **WHY:** To simulate the complexity of a large scale, data management scenario common to modern manufacturing environments.


## THE OBJECTIVE

To enter, navigate and exit the dungeon before reaching zero Hit Points.
- _There is valuable loot at the far end of the dungeon!_ :gem:



### EXAMPLE DEMONSTRATION

[![Watch on YouTube](https://img.youtube.com/vi/imOdkZDeAlg/0.jpg)](https://www.youtube.com/watch?v=imOdkZDeAlg)



# MILESTONES

The following tasks will be graded on daily basis to ensure you are keeping pace with the projected timeline.


# 1. CHARACTER ACTION RNG

## Initiative and Attacks
Use logic to create **Random Number Generators** for the following dice rolls:
- :game_die: 1d20 for your **Initiative** and **Attack** rolls.
    - You may **not** automate the player Attack rolls.
    
>If you did that, then YOU aren't really playing the game; the PLC is just playing with itself! 

## Advantage and Disadvantage
- :game_die: :game_die: 2d20 take the **highest** single result for Advantage. 
- :game_die: :game_die: 2d20 take the **lowest** single result for Disadvantage.

>These rolls are not added together.

## Damage
- :game_die: 1d6 for your **Melee Attack Damage**.
- :game_die: :game_die: 2d6 for your **Spell Damage**. 
    - "2d6" means you roll two six-sided dice and add up the value for the total spell damage.

>This results in a number between 2 and 12, **not 1 to 12**.

- :game_die: 1d6 for random Enemy combat encounters
    - Enemies have a fixed damage value, no Damage RNG needed. 

>See the **Combat** section for Enemy stat blocks

## Critical Hits/Fails
- :white_check_mark: A "Natural 20" or "Crit 20" means the unmodified dice roll is a 20.
    - This is the best possible roll!
- :x: A "Natural 1" or " Crit Fail" means the unmodified dice roll iss a 1.
    - This is the worst possible roll!

>See **Combat Outcomes** below for more details


## CHARACTER CREATION & INVENTORY

Create an interface for Player Class selection based on the following three choices:


**THE FIGHTER**
- :crossed_swords: Sword stat (+2 bonus to attack, 1d6 dmg)

**THE ROGUE**
- :dagger: Dagger stat (advantage on Initiative, 1d6 dmg) 

**THE WIZARD**
- :fire: Fireball spell (no bonus to attack, 2d6 dmg) 


>Use navigation and popup screens as needed



## CHARACTER STATS

Based on Player input, allocate the following data to each Class:

1. Character Name (needs a **$String** to enter your character name?) 
2. Class type selected
3. Physical stat (for melee attacks) 
4. Mental stat (for lock-picking/trap disarming) 
5. Mystical stat (for spell casting)
6. Armor Class (AC)
7. Hit Points (HP) 

>AC is the target number the **Enemy** is trying to meet or beat<br>
>HP is how long you will last in combat!


### CHARACTER STAT TABLE
| **CHARACTER'S NAME** | **CLASS** | **PHYSICAL** | **MENTAL** | **MYSTICAL** | **AC** | **HP** |
| -------------------- | --------- | :----------: | :--------: | :----------: | :---: | :---: |
| *_Requires user input_* | Fighter | 3 | 1 | 0 | 14 | 6 |
| *_Requires user input_* | Rogue | 2 | 3 | 2 | 13 | 4 |
| *_Requires user input_* | Wizard | 1 | 2 | 3 | 11 | 2 |


### CHARACTER SELECTION SCREEN EXAMPLE 1

![Dungeon Crawl](Assignments-Adv-PLC-Images/Dungeon-Crawl2.jpg)


### CHARACTER SELECTION SCREEN EXAMPLE 2

![Dungeon Crawl](Assignments-Adv-PLC-Images/Dungeon-Crawl4.jpg)




# 2. MAP & MOVEMENT

Navigate the dungeon terrain using an interactive map:
- Characters must be able to travel each square of the map.
- Characters may only move one square/tile at a time.
    - **No teleportation!**
- There will be no straight line dungeon maps!
    - Maps are like mazes, so plan accordingly.


### 2D DUNGEON TILE EXAMPLE

![Dungeon Tiles](Assignments-Adv-PLC-Images/Dungeon-Tiles.jpg)




# 3. ENEMY STAT BLOCKS

Randomly Generated Creature (1-6) for Combat:
- Name/Type
- Armor Class (AC)
- Hit Points (HP) 
- Attack Damage (fixed value, no damage RNG) 

>AC is the target number **YOU** are trying to meet or beat<br>
>HP is how long the Enemy can last in combat<br>
>DMG is how much damage the Enemy will cause **you** on their successful attack


| **ROLL** | **ENEMY TYPE**       | **AC** | **HP** | **DMG** |
| :------: | :------------------- | :----: | :----: | :-----: |
| 1 | :dragon: DRAGON!          | 17 | 16 | 6 |
| 2 | :bear: MUTANT BEAR        | 13 | 10 | 4 |
| 3 | :dog: MUTANT DOG          | 12 | 5  | 3 |
| 4 | :robot: AI ROBOT          | 16 | 9  | 2 |
| 5 | :spider: MUTANT SPIDER    | 14 | 6  | 2 |
| 6 | :zombie: MINDLESS ZOMBIE  | 10 | 4  | 1 |   


# 4. COMBAT ENCOUNTERS

When you **land on a tile** with an ENEMY creature...
 
### Roll for Initiative (DC 12):
- Roll 1d20 vs DC 12:
    - **Equal to or greater** than the DC, the Character goes first. 
    - **Less than** the DC, the Enemy goes first!

>The Rogue has Advantage on Initiative
 
### Everyone gets **ONE Action** on their Turn:
- Roll 1d20 + relevant Stat + **Bonus** (if any) vs DC 
    - If your total is equal to or greater than the DC, you **SUCCEED** with the Action. 
    - If your total is less than the DC, you **FAIL** at the Action. 
- Characters always have the option to leave on their turn.*
- Enemies will always ATTACK v. **your DC**
- A normal Action in combat is typically 6 seconds in length. 

>Enemy attacks are automated, meaning you don't press buttons for the creatures.
>Ensure enough time exists for a player to see what the PLC is doing and how their attack plays out.

## COMBAT LOGIC
**How are you going to defeat the enemy?**
- The :crossed_swords: FIGHTER will attack the enemy: Roll 1d20 + Physical stat + Weapon bonus vs Enemy DC 
- The :dagger: ROGUE will attack the enemy: Roll 1d20 + Physical stat vs Enemy DC 
- The :fire: WIZARD will attack the enemy: Roll 1d20 + Mystical stat vs Enemy DC 

## COMBAT OUTCOMES

**:white_check_mark: ON A NORMAL ATTACK SUCCESS:**
- Roll for damage. Deduct damage from Enemy total HP.
- Continue with the encounter until one side is victorious. 

**:white_check_mark: ON A CRITICAL ATTACK SUCCESS (You roll a Natural 20):**
- Deal double damage. Deduct damage from Enemy total HP.
- Continue with the encounter until one side is victorious. 

**:white_check_mark: ON A CRITICAL DEFEND SUCCESS (Enemy rolls a Natural 1):**
- The Enemy flees and you are safe to proceed.


**:x: ON A CRITICAL ATTACK FAILURE (You roll a Natural 1):**
- You have dropped your weapon, dagger or burned out your spell.
- You have no options remaining except to flee the area and maybe return another day.* 

**:x: ON A NORMAL DEFEND FAILURE:**
- Suffer damage from the Enemy. Deduct damage from your HP.
- Continue with the encounter until one side is victorious. 

**:x: ON A CRITICAL DEFEND FAILURE (Enemy rolls a Natural 20):**
- Suffer double damage from the Enemy. Deduct damage from your HP.
- Continue with the encounter until one side is victorious. 


## :skull: AT 0 HP:

When a Player Character or Enemy Creature is reduced to zero Hit Points, they are vanquished!
- If the Character beats the Enemy in combat, then the Player is free to continue through the dungeon.
- If the Character is beaten by the Enemy during combat, then the Player must roll up a new character and try again.


## *DEV NOTE: 
You cannot proceed until an encounter is successfully completed. Have an option to exit the encounters, moving back the way you came. When you exit without a success, the encounter must be reset to start from the beginning, regardless of your initial progress. For a combat encounter, you must randomly generate a new creature.



## EXAMPLE HMI

![Dungeon Crawl](Assignments-Adv-PLC-Images/Dungeon-Crawl3.jpg)

![Dungeon Crawl](Assignments-Adv-PLC-Images/Dungeon-Crawl1.jpg)

![Dungeon Crawl](Assignments-Adv-PLC-Images/Dungeon-Crawl5.jpg)



# :moneybag: VISUAL DESIGN

This is a visual design project as much as it is a logic project. Take your time and create something visually stunning, because the aesthetics matter a great deal regarding your final grade.

- _I want WotC designers to weep with jealousy!_

## GAME EXAMPLES FOR INSPIRATION


Rogue-lite is a variation of the Rogue video game from the 1980's:

https://en.wikipedia.org/wiki/Rogue_(video_game)
 
Rogue-like games:

https://en.wikipedia.org/wiki/Roguelike
 
EXAMPLES of computerized (grid-based, pseudo-3D) RPG Dungeon Crawler games from the 70s-90:

https://youtu.be/g8FJi2jwsmg?si=XFLPlW3TXH4ZjZJb

https://youtu.be/GQgHSX2tof4?si=WCkMzTZZxa68seTR


## FINAL PROJECT NOTES
A PDF copy of all .ACD files (with YOUR name) will be provided to the instructor for review. Failure to produce a copy for review will result in a negative grade outcome. No exceptions.
 

>Remember, Chief will **almost always** play the game as a Wizard…



:game_die: _"IN GYGAX WE TRUST"_ :game_die:
