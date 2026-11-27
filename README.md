# 2D Platformer Engine + Game (Java)

A 2D platformer game engine with an extraction-style game built on top of it, written in pure Java with no external libraries.

This project was created to strengthen my understanding of Java and object-oriented design by building both an engine and a playable game from scratch.

---

## Gameplay

![Gameplay Demo](Platformer_Game_Engine/res/java1.gif)
![Gameplay Demo](Platformer_Game_Engine/res/java2.gif)
![Gameplay Demo](Platformer_Game_Engine/res/java3.gif)

## Features

- Custom 2D game engine
- Separation of engine and game logic
- Sprite rendering and animations
- Collision detection
- Tile-based map loaded from text files
- Parallax scrolling background
- Player movement and basic game mechanics

---

## Technologies

- Java (standard library only — no external dependencies)

---

## Project Structure

- `Engine` package – core engine systems
- `Game` package – game-specific logic and content
- `Main` package – entry point

The engine and game were deliberately kept separate to practise clean architecture and separation of concerns.

---

## How to Run

1. Clone the repository
2. Open the project in your preferred Java IDE (IntelliJ, Eclipse, or VS Code)
3. Run the `Main` class

> Note: The project is still in an early stage. Formal build instructions and packaging may be added later.

---

## What I Learned

- Object-oriented design in Java
- Separating engine systems from game logic
- Implementing collision detection
- Working with sprites and frame-based animation
- Loading and rendering tile maps
- Managing a game loop in pure Java

---

## Acknowledgements

This project was developed while learning 2D game development in Java. Some structural ideas were inspired by tutorials, but the implementation and design decisions were made independently. Game assets were sourced from itch.io and are free to use.

