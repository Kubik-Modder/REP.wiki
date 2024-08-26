_**The REP Wiki**_

![REP Image](https://files.oaiusercontent.com/file-D5ZYKeeDzrFqi11quNwjohQV?se=2024-08-26T03%3A17%3A29Z&sp=r&sv=2024-08-04&sr=b&rscc=max-age%3D299%2C%20immutable%2C%20private&rscd=attachment%3B%20filename%3Drep_pfp.png&sig=ErfI4X6V/%2BeaL9iioTQ5ommXhC6kZwzsr1Avef9w%2BPE%3D)

# 

**Introduction**

REP is a Minecraft Forge mod that introduces a dynamic reputation system to the game. This system tracks player actions and influences various aspects of the game world, creating a more immersive and consequence-driven gameplay experience.

# 

**Installation**

* Ensure you have Minecraft version 1.20.X and Forge installed.
* Download the latest version of REP [here](https://modrinth.com/project/rep).
* Place the downloaded .jar file in your Minecraft mods folder.
* Launch Minecraft with the Forge profile.

# 

**Important Note on Multiplayer Compatibility**

REP is primarily designed for single-player experiences. The current implementation uses global variables to track reputation, which means in a multiplayer setting, all players share the same reputation score. Any reputation-altering event triggered by one player will affect all players equally. This design choice may lead to unexpected gameplay experiences in multiplayer environments.

I am aware of this limitation and am considering options for future updates that could introduce individual player reputation tracking. For now, I recommend using this mod in single-player worlds for the best experience.

# 

**Features**

**Reputation System**

The core of this mod is the reputation system. Players start with a very good reputation (100) and their actions can increase or decrease this value.

* Reputation ranges from 0 (worst) to 100 (best).
* Actions that decrease reputation: Killing villagers, iron golems, and other reputation-affecting entities.
* Actions that increase reputation: Completing advancements, defeating boss mobs, trading with villagers.

![100 Reputation](https://files.oaiusercontent.com/file-BvG6dYBe3dJweLesQWf4drFf?se=2024-08-26T03%3A18%3A57Z&sp=r&sv=2024-08-04&sr=b&rscc=max-age%3D299%2C%20immutable%2C%20private&rscd=attachment%3B%20filename%3D2024-08-26_03.29.17.png&sig=tGPjg7FIXH4flI7C3ThlF5hbHdCMR3o%2BnOvj5uA9CWM%3D)

![80 Reputation](https://files.oaiusercontent.com/file-aa7pNNCTwubFXnhZtK8UHuZ1?se=2024-08-26T03%3A18%3A57Z&sp=r&sv=2024-08-04&sr=b&rscc=max-age%3D299%2C%20immutable%2C%20private&rscd=attachment%3B%20filename%3D2024-08-26_03.29.36.png&sig=G%2BQd98VsutqPRTVV%2BpiWkmTtFkXZg0UCmVabpmzv5AM%3D)

![60 Reputation](https://files.oaiusercontent.com/file-ZnjlUINkuG1N3iLBjS9nT2ZP?se=2024-08-26T03%3A18%3A57Z&sp=r&sv=2024-08-04&sr=b&rscc=max-age%3D299%2C%20immutable%2C%20private&rscd=attachment%3B%20filename%3D2024-08-26_03.29.54.png&sig=DJxXCDp4GpIRGmy2RK6EIgnsYo0hRWjfJ9M6NdPcMuU%3D)

![40 Reputation](https://files.oaiusercontent.com/file-7lWvIhSmMvFkdKSGmbGu6q6W?se=2024-08-26T03%3A18%3A57Z&sp=r&sv=2024-08-04&sr=b&rscc=max-age%3D299%2C%20immutable%2C%20private&rscd=attachment%3B%20filename%3D2024-08-26_03.30.15.png&sig=Iy%2BWFLLBXUhM6rMvDLzJKC/FQYEtbsSGKajiaS2HqYE%3D)

![20 Reputation](https://files.oaiusercontent.com/file-9LgUiOXNpZC6u5KnMeOpNmL4?se=2024-08-26T03%3A18%3A57Z&sp=r&sv=2024-08-04&sr=b&rscc=max-age%3D299%2C%20immutable%2C%20private&rscd=attachment%3B%20filename%3D2024-08-26_03.30.31.png&sig=OzVN12RVTLLxg5VM37tne1NI5kSWTOf1dJOebNIq2Qo%3D)

# 

**Mob Behavior**

Low reputation affects hostile mob spawning and behavior:

* Increased spawn rates for hostile mobs when reputation is below 30.
* Additional hostile mobs may spawn alongside regular spawns.
* Iron Golems become aggressive towards players with reputation below 30.

# 

**Villager Interactions**

Reputation influences trades with villagers:

* Higher reputation leads to better trade deals.
* Lower reputation results in inflated prices and potentially fewer trade options.

# 

**Weather Effects**

The player's reputation influences local weather patterns:

* Lower reputation increases the frequency and duration of rain.
* Very low reputation may lead to more frequent thunderstorms.

# 

**Achievement Rewards**

Completing achievements grants reputation bonuses:

* +10 reputation for each non-recipe advancement completed.
* +100 reputation (maximum) for defeating the Ender Dragon or the Wither.

# 

**Commands**

**/setreputation** <player> <value>: Sets the reputation for the specified player (requires op privileges).

# 

**Compatibility**

REP is compatible with Minecraft version 1.20.X and Forge. It should be compatible with most other mods, but specific interactions may vary.

As noted earlier, the mod is primarily designed for single-player use due to its current implementation of reputation tracking.

# 

**Known Issues**

* In multiplayer environments, all players share the same reputation score, which may lead to unexpected gameplay experiences.

# 

**Future Plans**

Im considering implementing individual player reputation tracking for better multiplayer support.

# 

**Contributing**

Contributions to REP are welcome! Please refer to my [contribution guidelines](https://github.com/Kubik-Modder/ReputationMod-1.0/blob/master/CONTRIBUTING.md) for more information on how to submit issues, feature requests, or code contributions. Donating on my [Patreon](https://www.patreon.com/KubikModder) page is also welcomed!

# 

**License**

REP is released under the GNU General Public License version 3 (GPLv3) license. See the [LICENSE](https://github.com/Kubik-Modder/ReputationMod-1.0/blob/master/LICENSE) file for more details.
