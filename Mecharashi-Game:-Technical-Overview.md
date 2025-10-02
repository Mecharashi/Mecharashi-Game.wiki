# Introduction

[Mecharashi Game](https://mecharashi.net/) is an action-packed, real-time combat RPG designed for mobile platforms. Developed using Unity, the game combines strategic gameplay, mech customization, and multiplayer functionality to create a rich, dynamic experience. This article will dive into the technical architecture of Mecharashi Game, focusing on the game’s core systems, development tools, and how developers can contribute to the game’s growth.

## Core Systems and Architecture

At its core, Mecharashi Game is built to offer seamless gameplay across both Android and iOS platforms. The game is developed using Unity, a powerful game engine that provides cross-platform support, real-time rendering, and extensive tools for both 2D and 3D game development.

### 1. Combat System and Mechanics

The game’s combat system is built around real-time strategy and dynamic hero control. Players are tasked with piloting mechs, each with unique abilities, weapons, and special skills. The combat system allows for real-time movement and attack, with a combination of scripted AI and player input driving the action. Unity’s NavMesh is used for pathfinding, enabling mechs to navigate through complex environments while engaging in battle.

Unity’s Animator system handles all the character animations during combat. Whether it's the attack animations or the movement of mechs, the animator ensures smooth transitions between different states (idle, attacking, dodging, etc.).

### 2. Hero and Mech Customization

Customization is a key feature in Mecharashi Game, and it is handled via Unity’s Scriptable Objects. Players can modify their mechs' stats, equipment, and abilities, allowing for a personalized gaming experience. Each mech has a set of base stats (health, damage, speed) that can be customized by upgrading or equipping new gear.

The system is designed to be modular, with new mechs, items, and abilities being added regularly. This is managed through JSON-based configuration files, which make adding new content easy for developers and designers.

### 3. Multiplayer and Networking

For multiplayer functionality, Mecharashi Game uses Photon for real-time multiplayer matchmaking and synchronization. Photon is an industry-standard solution for multiplayer games, offering robust matchmaking, voice chat, and synchronization across different devices.

The game’s multiplayer system supports PvP battles and cooperative gameplay. Players can join forces to take on larger missions or compete in ranked battles. Photon handles the server-client communication, ensuring smooth real-time gameplay even with players from different regions.

## Development Tools and Frameworks

* **Unity:** Game engine used for development, scene creation, and real-time rendering.

* **C#:** The primary scripting language for the game’s mechanics, AI, and combat systems.

* **Photon:** Multiplayer framework for handling real-time player interactions, matchmaking, and syncing game data across devices.

* **JSON:** Used to store in-game content (hero abilities, mech stats, and equipment) for easy updating and modification.

## Contributing to Mecharashi Game

As an open-source project, Mecharashi Game is open to contributions from the development community. Developers can contribute in the following ways:

1. Bug Fixes: Help improve the stability of the game by fixing bugs and addressing performance issues.

1. New Features: Add new mechs, abilities, and combat mechanics.

1. Multiplayer Enhancements: Optimize the multiplayer experience, enhance matchmaking algorithms, or improve syncing.

1. Localization: Translate the game into different languages to reach a wider audience.

Developers interested in contributing can fork the project, make changes, and submit pull requests to the repository.
## Conclusion

Mecharashi Game is a mobile RPG that brings together real-time combat, deep mech customization, and multiplayer features. Developed using Unity and Photon, it offers a dynamic gaming experience that can be enjoyed solo or with friends. For developers interested in contributing, Mecharashi Game is an exciting project that allows for creative input and collaboration. Download the game today and join the battle in the world of mechs and strategy.