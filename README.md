# UE5 Gameplay Puzzle Demo

> Academic project developed in **Unreal Engine 5.6** focused on gameplay sequencing, puzzle design, camera systems, and **Blueprint-only development**.

---

## Overview

This project was developed as part of a university assignment focused on gameplay programming in Unreal Engine.

The objective was to build a complete level composed of multiple rooms featuring puzzle-based progression, sequenced gameplay events, and cinematic elements. The entire project was implemented using **Unreal Engine Blueprints**, focusing on gameplay flow, camera control, and interactive systems.

---

## Features

- Multi-room level structure with sequential progression
- 4x4 tile-based puzzle system with pattern matching
- Interactive sign posts with inspection system
- Cinematic sequences with multiple cameras
- Camera transitions using spline-based movement
- Door unlocking system based on puzzle completion
- Key-based progression mechanic
- Final interaction sequence with end-level statue
- Blueprint Interfaces for interaction systems
- Fully Blueprint-based architecture

---

## Technical Highlights

### Gameplay Sequence System

The level is structured around a linear progression of puzzle-solving and cinematic gameplay events.

Each room contains a puzzle that must be solved to unlock the next area, ensuring controlled player flow and structured gameplay pacing.

---

### Puzzle System

The core gameplay mechanic is a **4x4 tile grid puzzle**:

- Each tile toggles between two states when stepped on
- The player must reproduce a target pattern shown in the environment
- Each room contains a different puzzle solution
- Completing the puzzle triggers door opening sequences

---

### SignPost Interaction System

Interactive sign posts allow the player to:

- Approach and interact using the interaction key (E)
- Trigger a close-up camera inspection
- Temporarily disable player movement
- Hide the player mesh during inspection
- Restore control and camera after inspection

The interaction can be repeated when the player is near the sign.

---

### Cinematic System

The project includes multiple gameplay-driven cinematic sequences:

- Intro sequence with fade-in/fade-out transitions
- Camera blending across multiple viewpoints
- Spline-based camera movement
- Door opening sequences revealing new rooms
- Final sequence involving key retrieval and environmental changes

---

### Gameplay Architecture

The project uses a modular **Blueprint-only architecture** combining:

- Actor-based gameplay systems
- Blueprint Interfaces for communication between actors
- Event-driven gameplay logic
- Reusable interactive components

---

## Gameplay Flow

1. Player starts in Room 1
2. Solve puzzle → door opens
3. Enter Room 2 → solve second puzzle
4. Enter Room 3 → obtain key from puzzle completion
5. Return to Room 1 and unlock locked door
6. Access final room
7. Interact with final statue to complete level
8. Final cinematic sequence plays

---

## Technologies

- Unreal Engine 5.6
- Unreal Blueprints
- Level Sequencing
- Spline Components
- Blueprint Interfaces
- Visual Studio 2022 (project generation only)

---

## How to Run

To ensure proper functionality of gameplay sequences and puzzle logic, it is recommended to run the project through the Unreal Engine project or Visual Studio solution.

### Steps:

1. Generate Visual Studio project files (if needed)
2. Open the `.sln` file or `.uproject`
3. Launch the project in Unreal Engine 5.6
4. Play from the main level (E03)

> Note: Some gameplay systems rely on Blueprint initialization and level sequencing. Running directly from the correct entry map (E03) is required for proper behaviour.

---

## Learning Outcomes

During this project I gained practical experience with:

- Gameplay sequencing and level flow design
- Puzzle system implementation in Unreal Engine
- Camera control and cinematic systems
- Spline-based camera movement
- Blueprint Interfaces for gameplay communication
- Event-driven Blueprint architecture
- Structuring multi-room gameplay experiences

---

## Tested On

- Unreal Engine 5.6
- Windows 10/11

---

## About

This project was developed as part of a university assignment focused on gameplay sequencing and puzzle-based level design in Unreal Engine.

The repository has been prepared as part of a programming portfolio to showcase experience in Unreal Engine 5 using Blueprints.
