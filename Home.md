![Game of Tomes](https://i0.wp.com/qexpo2016.com/wp-content/uploads/2016/07/throneswords.png?w=654&ssl=1)
### A modification for Hexen II  
*Current Release 1.4*

## Description
This mod started with a question? “What if I WANT to fight the monsters?”  
Let’s face it. Hexen II was an otherwise unfinished game. Combat is stiff. Mana placement leaves ranged players hacking away with melee weapons. Monsters are unpredictable and players are expected to kill them in their first frame of animation in order to advance. It lacks features and charm that heretic started but Hexen perfected.
Hexen II is an RPG, and a lot of effort went into making it a rather beautiful experiment for its time. But RPGs differ from most games. In action games, every monster is an obstacle to your goal. Fighting less monsters is a faster path to success. Even Hexen used monsters as obstacles. Hexen II created a dynamic where players should want to kill monsters, but skipping monsters is the best path forward.

With that in mind, I started making the melee weapons more useful and added a feature to heal on level gains. This made it FUN to kill monsters. Not only do I need their blood soaked XP, I want to fight them. I want to challenge myself. So from there I started to ask some of the obvious questions. “Why do I need this tome to throw my hammer?” and “Why doesn’t the necromancer raise the dead?”. “Am I playing the next fusion of fantasy and first person shooters, or am I playing  a re-skinned quake?”

Each feature of the mod stems from one of these fundamental questions. Hexen II got so close to what the original Quake wanted to be. Perhaps we can finish that work.

Below you’ll see a list of features.
 
## Features
### General:
<details> 
<summary> Improved Leveling...</summary><ul>
<li>Fill mana and health on new level</li>
<li>Removed level caps</li>
<li>Increased stats when leveling</li>
</ul></details>

<details> 
<summary> Improved XP System...</summary><ul>
<li>Rewrote XP system!</li>
<li>Needed XP is currently level * 1000</li>
<li>XP meter resets with level to make it easier to track progress</li>
<li>Respawning monsters (for level grinding)</li>
<li>Monsters now spawn with a randomized monster buff types: Normal, Large, Spectre, Ghost, and Leader</li>
<li>Buffed monsters give more XP and are more dangerous</li>
<li>Respawned monsters have higher chance of becoming buffed</li>
</details>

<details> 
<summary> Improved Combat System...</summary><ul>
<li>Damage based on player stats</li>
<li>Alt fire modes for weapons with new functionality</li>
<li>Access to “tome” powers for some weapons without active tome (right click)</li>
<li>Mana cost balancing</li>
<li>Added mana bonus when gaining levels depending on Int score (keeps Int relevant at higher levels)</li>
<li>Updated targeting logic for Frost Touch and Ice Rod (v1.3)</li>
</details>

<details> 
<summary> Misc Bug fixes and Balancing...</summary><ul>
<li>Rewrote XP system!</li>
<li>Needed XP is currently level * 1000</li>
<li>XP meter resets with level to make it easier to track progress</li>
<li>Respawning monsters (for level grinding)</li>
<li>Monsters now spawn with a randomized monster buff types! (v1.1)</li>
<li>Random item drop improvements (for restocking)</li>
<li>Additional crash fixes (door crash, angel respawn crash) (v1.3)</li>
<li>Fixed teleporting monster bugs (v1.3)</li>
<li>Fixed force cube damage and spawn time. (Previously did about 15 damage and was pretty useless) (v1.3)</li>
<li>Updated leader monster buff logic and spawn types (v1.3)</li>
</details>

### Paladin:
<details> 
<summary> Class improvements...</summary><ul>
<li>Advanced brawling attacks (charge, uppercut)</li>
<li>Vorpal Sword lightning attack without tome (Right click, requires 14 Int)</li>
<li>Axe can be used as melee weapon</li>
<li>Flame attack with Purifier</li>
<li>Double Jump with Free Action skill (Level 3)</li>
<li>Slam Attack while double jumping (Level 3)</li>
</details>

### Crusader:
<details> 
<summary> Class improvements...</summary><ul>
<li>Hammer throw without tome (Right click. Requires 14 Int)</li>
<li>Down attack for hammer when jumping</li>
<li>Ice mace drain health attack (Right click)</li>
<li>Made holy strength a melee only ability</li>
</details>

### Necromancer:
<details> 
<summary> Class improvements...</summary><ul>
<li>Sickle lightning attack (Right click. Increases with level)</li>
<li>Homing magic missiles</li>
<li>Added Shocking grasp spell (Magic missile right click.)</li>
<li>Replaced rapid fire bones with explosive bones.</li>
<li>Added reanimate dead spell. (Bone spell right click.)</li>
</details>

### Assassin:
<details> 
<summary> Class improvements...</summary><ul>
<li>Whip attack (Right click for all weapons)</li>
<li>Charge up ethereal crossbow</li>
<li>No fall damage</li>
<li>Updated backstab logic to use dexterity stat</li>
</details>
 
## Installation
To install, download the latest zip file, extract to your base hexen 2 directory (example: C:\Hexen II\), and start the game with the command

```-game gameoftomes```

## Gameplay Flags
You can set gameplay flags to disable certain features. To disable all of them, set `temp1 3`.

The flag takes advantage of the unused CVAR *temp1.* This is a bitwise flag, so you can enable and disable them together. For example 3 includes both flags 1 and 2.

The available gameplay flags are as follows.

### Disable Respawn
Monster respawn is disabled by setting the bit flag to 1

i.e. `glh2.exe -game got +temp1 1`

### Disable Randomized Monster Types
Randomized Boss and Leader Monster Types is disabled by setting the bit flag to 2

i.e. `glh2.exe -game got +temp1 2`

### Disable All
To disable everything set the flag to 3 to include both bit flags.

i.e. `glh2.exe -game got +temp1 3`

### Download
Download latest: [Version 1.6](https://github.com/cabbruzzese/gameoftomes/releases/tag/version1_6)