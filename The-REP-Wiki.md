# The REP Wiki

![REP](https://files.oaiusercontent.com/file-D5ZYKeeDzrFqi11quNwjohQV?se=2024-08-28T10%3A24%3A54Z&sp=r&sv=2024-08-04&sr=b&rscc=max-age%3D299%2C%20immutable%2C%20private&rscd=attachment%3B%20filename%3Drep_pfp.png&sig=1mHmO0o5YDZbIjP7qJ/yHyr0nbuBfWUAMxW%2BIEf/WBM%3D)

## Introduction
REP is a Minecraft Forge mod that introduces a dynamic reputation system to the game. This system tracks player actions and influences various aspects of the game world, creating a more immersive and consequence-driven gameplay experience.

## Installation
* Ensure you have Minecraft version 1.20.1 and Forge installed.
* Download the latest version of REP here.
* Place the downloaded .jar file in your Minecraft mods folder.
* Launch Minecraft with the Forge profile.

## Important Note on Multiplayer Compatibility
REP is primarily designed for single-player experiences. The current implementation uses global variables to track reputation, which means in a multiplayer setting, all players share the same reputation score. Any reputation-altering event triggered by one player will affect all players equally. This design choice may lead to unexpected gameplay experiences in multiplayer environments.

## Features

### Reputation System
The core of this mod is the reputation system. Players start with a very good reputation (100) and their actions can increase or decrease this value.
* Reputation ranges from 0 (worst) to 100 (best).
* Actions that decrease reputation: Killing villagers, iron golems, and other reputation-affecting entities.
* Actions that increase reputation: Completing advancements, defeating boss mobs, trading with villagers.

![100 Rep](https://files.oaiusercontent.com/file-BvG6dYBe3dJweLesQWf4drFf?se=2024-08-28T10%3A24%3A54Z&sp=r&sv=2024-08-04&sr=b&rscc=max-age%3D299%2C%20immutable%2C%20private&rscd=attachment%3B%20filename%3D2024-08-26_03.29.17.png&sig=CTHfP4ZG1IF4lzc/Ngk3HvscpXAThv8Jsv0%2Bb5%2BUK/U%3D)

![80 Rep](https://files.oaiusercontent.com/file-aa7pNNCTwubFXnhZtK8UHuZ1?se=2024-08-28T10%3A24%3A54Z&sp=r&sv=2024-08-04&sr=b&rscc=max-age%3D299%2C%20immutable%2C%20private&rscd=attachment%3B%20filename%3D2024-08-26_03.29.36.png&sig=Q265wJkrVZmWR3o2JA06oRSu9lZti/zn7%2BsYp4GEX6g%3D)

![60 Rep](https://files.oaiusercontent.com/file-ZnjlUINkuG1N3iLBjS9nT2ZP?se=2024-08-28T10%3A24%3A54Z&sp=r&sv=2024-08-04&sr=b&rscc=max-age%3D299%2C%20immutable%2C%20private&rscd=attachment%3B%20filename%3D2024-08-26_03.29.54.png&sig=8UyKK5Y8VfIR0VhcWoD%2BKQixekfnCKySOJC5xwrYpmo%3D)

![40 Rep](https://files.oaiusercontent.com/file-7lWvIhSmMvFkdKSGmbGu6q6W?se=2024-08-28T10%3A24%3A54Z&sp=r&sv=2024-08-04&sr=b&rscc=max-age%3D299%2C%20immutable%2C%20private&rscd=attachment%3B%20filename%3D2024-08-26_03.30.15.png&sig=dUUkIiGt2HUpT4/GAeWnfig3raGt%2Bb2dCmEi3rrqP%2Bk%3D)

![20 Rep](https://files.oaiusercontent.com/file-9LgUiOXNpZC6u5KnMeOpNmL4?se=2024-08-28T10%3A24%3A54Z&sp=r&sv=2024-08-04&sr=b&rscc=max-age%3D299%2C%20immutable%2C%20private&rscd=attachment%3B%20filename%3D2024-08-26_03.30.31.png&sig=RSWSIxjWhPYx0vCZo2t4%2BNEUhXVhZ0%2Bg2RGNC41J9vI%3D)

### Mob Behavior
Low reputation affects hostile mob spawning and behavior:
* Increased spawn rates for hostile mobs when reputation is below 20.
* Additional hostile mobs now consistently spawn around players with low reputation during nighttime.
* Iron Golems become aggressive towards players with reputation below 20.

### Villager and Wandering Trader Interactions
Reputation influences interactions with villagers and wandering traders:
* Higher reputation leads to better trade deals.
* Lower reputation results in inflated prices and potentially fewer trade options.
* Villagers and wandering traders now reject trades with players who have reputation below 20.

### Crop Yields
A new system affects crop yields for players with low reputation:
* Chance for crops to yield less when harvested.
* Possibility of complete crop failure (no drops) based on reputation level.

### Weather Effects
The player's reputation influences local weather patterns:
* Lower reputation increases the frequency and duration of rain.
* Very low reputation may lead to more frequent thunderstorms.

### Achievement Rewards
Completing achievements grants reputation bonuses:
* +10 reputation for each non-recipe advancement completed.
* +100 reputation (maximum) for defeating the Ender Dragon or the Wither.

### Explosive Mining Consequences
Players with low reputation have the risk of ores exploding:

* Ores have a chance to explode when mined if the player's reputation is low.
* Explosions can damage the player and surrounding blocks, adding risk to resource gathering.

## Commands
**/setreputation** : Sets the reputation for the specified player (requires op privileges).

## Compatibility
REP is compatible with Minecraft version 1.20.1 and Forge. It should be compatible with most other mods, but specific interactions may vary.
As noted earlier, the mod is primarily designed for single-player use due to its current implementation of reputation tracking.

## Known Issues
* In multiplayer environments, all players share the same reputation score, which may lead to unexpected gameplay experiences.

## Contributing
Contributions to REP are welcome! Please refer to my [contribution guidelines](https://github.com/Kubik-Modder/ReputationMod-1.0/blob/master/CONTRIBUTING.md) for more information on how to submit issues, feature requests, or code contributions. Donating on my [Patreon](https://www.patreon.com/KubikModder) is also welcomed!

## License
REP is released under the GNU General Public License version 3 (GPLv3) license. See the [LICENSE](https://github.com/Kubik-Modder/ReputationMod-1.0/blob/master/LICENSE) file for more details.