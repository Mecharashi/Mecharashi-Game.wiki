
# Introduction

Developing a game like Mecharashi Game, a mech-based mobile RPG, is no easy feat. Combining real-time combat, multiplayer functionality, and deep customization requires advanced knowledge of game development, networking, and user interface design. In this article, we’ll take a look behind the scenes at how Mecharashi Game was developed, focusing on its architecture, the systems in place, and how contributors can get involved in the project.

## Game Architecture and Core Systems

[Mecharashi Game](https://mecharashi.net/) was built using Unity, which allows for the game to run seamlessly on both Android and iOS platforms. Unity’s flexibility made it an ideal choice for a game that combines 2D animation for characters with 3D rendering for environments and mechs. The game’s real-time combat system, multiplayer features, and progression mechanics are all powered by Unity’s suite of tools and scripting in C#.

### 1. Combat System

The combat system in Mecharashi Game is based on real-time strategy mechanics. The game uses NavMesh for pathfinding, allowing mechs to move across the battlefield with ease. The combat system also includes AI algorithms for enemy units, which react dynamically to the player’s actions. These algorithms are powered by Unity’s AI tools to create a responsive and challenging environment.

Each mech is equipped with a set of abilities and attacks, and the combat relies heavily on managing resources, cooldowns, and abilities during real-time engagements. The Animator system handles the animations for each hero, blending movements and actions smoothly for an immersive combat experience.

### 2. Multiplayer and Networking

To enable multiplayer functionality, Mecharashi Game uses Photon, a real-time networking solution designed for online multiplayer games. Photon manages the synchronization of players’ actions, real-time matchmaking, and server-client communication. Using Photon, players can engage in both cooperative and competitive modes, with real-time interactions between players’ mechs and team-based combat.

Photon also helps in managing the leaderboards and player profiles, ensuring that stats are updated in real-time. By integrating Photon, the development team was able to create a smooth multiplayer experience that works seamlessly on mobile devices.

### 3. Hero and Mech Customization

Customization is one of the most important aspects of Mecharashi Game. The system allows players to modify their mechs, unlock new abilities, and enhance stats. This is achieved through a combination of ScriptableObjects and JSON-based configuration files, which store data such as hero abilities, mech stats, and item upgrades. These systems allow for easy content updates and expansion.

The customization options allow players to tailor their mechs to suit their playstyle, whether they prefer offensive tactics, defensive strategies, or a balanced approach.

## Contributing to Mecharashi Game

Mecharashi Game is an open-source project, and we encourage contributions from the community. Developers can contribute in several ways:

1. **Bug Fixes:** Addressing issues in the game’s core systems, such as combat or networking.

1. **New Features:** Adding new mechs, abilities, and gameplay mechanics.

1. **Multiplayer Enhancements:** Optimizing matchmaking or improving real-time synchronization.

1. **Localization:** Translating the game into other languages to reach a wider audience.

Developers interested in contributing to Mecharashi Game can fork the repository on GitHub, make changes, and submit pull requests. For more details on how to get started, visit the official website.

## Conclusion

Mecharashi Game is a testament to the power of Unity, Photon, and C# in creating an immersive, engaging, and multiplayer-compatible game. With its complex combat system, deep customization, and exciting multiplayer modes, the game is poised to become a favorite among RPG fans. Whether you're a player looking to dive into mech combat or a developer interested in contributing, Mecharashi Game offers a rewarding experience.
