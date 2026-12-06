# CSC495 – Lab 09 (`SP24-BSE-033_CSC495_Lab09`)

**Course:** CSC495 – Game Development  
**Student Registration ID:** SP24-BSE-033  
**Name:** Laiba Liaqat  
**Engine:** Unity 6 (`6000.6.2f1`) / Universal Render Pipeline (URP)

---

## Overview
This repository contains the Unity project implementation for **CSC495 Lab 09**, demonstrating 3D character locomotion, NavMesh-based AI navigation and enemy detection, interactive scenario triggers, and core gameplay loop management.

## Key Features Implemented
- **3D Player Controller & Animation:** Smooth directional movement and sprinting driven by Unity's `CharacterController` and Animator state transitions (`Idle`, `Walk`, `Run`).
- **Enemy AI & Line-of-Sight Detection:** `NavMeshAgent` patrolling/pursuit behavior paired with field-of-view angle and raycast line-of-sight checks.
- **Scenario & State Management:** Interactive win/escape trigger zones, encounter decision handling, and instant level restart (`R`) / progression controls.

## Controls

| Action | Key / Input |
| :--- | :--- |
| Move | `W`, `A`, `S`, `D` or Arrow Keys |
| Sprint | `Left Shift` |
| Look / Camera | `Mouse` |
| Restart Level | `R` |

## Project Structure

```text
SP24-BSE-033_CSC495_Lab09/
├── Assets/              # Scenes, C# scripts, 3D character models, materials, and prefabs
├── Packages/            # Unity Package Manager manifest and dependencies
├── ProjectSettings/     # Input, physics, tags/layers, and URP project settings
└── .gitignore           # Excludes Library/, Temp/, Logs/, UserSettings/, and IDE files
