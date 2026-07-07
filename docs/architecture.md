# Architecture
 
## Purpose
 
This document defines the high-level architecture of the MVP.
 
The architecture exists to support research.
 
It is intentionally simpler than the expected architecture of the final application.
 
---
 
# Design Goals
 
The architecture should satisfy the following principles:
 
* deterministic;
* modular;
* testable;
* easy to modify;
* independent of rendering technology.
The project should evolve through small iterations without requiring major rewrites.
 
---
 
# High-Level Architecture
 
```text
                User
                  │
                  ▼
             Editor UI
                  │
                  ▼
          Scene Controller
                  │
                  ▼
          Mathematical Model
                  │
        ┌─────────┴─────────┐
        ▼                   ▼
 Geometry Generator     Future Recipe Generator
        │
        ▼
     Mesh Builder
        │
        ▼
     Three.js Renderer
```
 
The renderer is the last step of the pipeline.
 
It never owns project data.
 
---
 
# Source of Truth
 
The mathematical model is the only authoritative representation of the scene.
 
Everything else is derived from it.
 
Never use rendered geometry as project data.
 
Never edit meshes directly.
 
---
 
# Layers
 
## Editor
 
Responsible for user interaction.
 
Examples:
 
* selection
* gizmos
* object creation
* boolean commands
The editor never performs mathematical calculations directly.
 
---
 
## Scene Controller
 
Coordinates communication between the editor and the mathematical model.
 
Responsibilities:
 
* object lifecycle
* command execution
* validation
* scene updates
---
 
## Mathematical Model
 
The heart of the project.
 
Contains:
 
* primitives
* parameters
* transformations
* boolean operations
This layer contains no rendering code.
 
---
 
## Geometry Generator
 
Transforms the mathematical representation into geometric data.
 
Produces vertices suitable for visualization.
 
This layer is replaceable.
 
Different rendering engines should be able to consume its output.
 
---
 
## Renderer
 
Displays geometry.
 
Nothing more.
 
Responsibilities:
 
* camera
* lighting
* selection highlighting
* rendering loop
The renderer should never contain business logic.
 
---
 
# Data Flow
 
Every operation follows the same sequence.
 
```text
User Action
 
↓
 
Editor
 
↓
 
Scene Controller
 
↓
 
Mathematical Model
 
↓
 
Geometry Generator
 
↓
 
Renderer
```
 
This flow must remain unidirectional.
 
---
 
# Dependencies
 
Allowed:
 
Editor
 
↓
 
Scene Controller
 
↓
 
Mathematical Model
 
↓
 
Geometry Generator
 
↓
 
Renderer
 
Forbidden:
 
Renderer → Mathematical Model
 
Renderer → Editor
 
Geometry Generator → UI
 
The lower layers must never depend on upper layers.
 
---
 
# Future Evolution
 
The architecture intentionally reserves space for future modules:
 
* recipe generation;
* persistence;
* export;
* validation;
* simulation.
These modules should consume the mathematical model without modifying it.
 
---
 
# Architectural Rule
 
Whenever a new feature is proposed, ask:
 
Can it be implemented without violating the one-way flow?
 
If the answer is no, the architecture should be reconsidered before implementation.