# Decisions
 
This document records architectural decisions made during the project.
 
Its purpose is to explain **why** a decision was made.
 
Chronological order should always be preserved.
 
---
 
## 2026-07-07
 
### Decision 001
 
The MVP will validate mathematical representation rather than crochet recipe generation.
 
Reason
 
Recipe generation introduces scientific uncertainty that depends on a stable geometric model.
 
Validating geometry first reduces project risk.
 
---
 
### Decision 002
 
Meshes are not the project's source of truth.
 
Reason
 
Meshes cannot preserve parametric information.
 
The mathematical representation is deterministic and reconstructable.
 
---
 
### Decision 003
 
Only two primitives are supported.
 
* Sphere
* Cylinder
Reason
 
Limiting the domain allows faster scientific validation.
 
---
 
### Decision 004
 
Only two boolean operations are supported.
 
* Union
* Intersection
Reason
 
They are sufficient to investigate compositional geometry.
 
Difference will be evaluated later.
 
---
 
### Decision 005
 
The MVP ignores physical crochet behavior.
 
Reason
 
The project initially investigates mathematical representation only.
 
Physics introduces unnecessary variables.
 
---
 
### Decision 006
 
Only one yarn and one hook size are assumed.
 
Reason
 
This removes variables that are irrelevant during the first validation stage.
 
---
 
### Decision 007
 
Rendering is never the source of truth.
 
Reason
 
Rendering exists solely for visualization.
 
All editing operations must occur on the mathematical model.
 
---
 
### Decision 008
 
Scientific uncertainty must always be documented explicitly.
 
Reason
 
Engineering decisions should not be mistaken for scientific facts.