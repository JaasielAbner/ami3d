# Roadmap
 
## Purpose
 
This roadmap describes the incremental evolution of the MVP.
 
Each phase exists to validate one hypothesis.
 
The project should never move to the next phase until the current phase is considered stable.
 
---
 
# Guiding Principle
 
The project evolves by validating assumptions.
 
Every milestone should answer one important question.
 
If the answer is negative, the roadmap should be reconsidered before proceeding.
 
---
 
# Phase 0 — Project Foundation
 
Objective
 
Create the initial project structure.
 
Deliverables
 
* documentation
* repository
* development environment
* build system
Validation
 
The project can be built successfully.
 
No application logic exists yet.
 
---
 
# Phase 1 — Scene Graph
 
Research Question
 
Can we represent crochet-aware geometry using a deterministic scene graph?
 
Deliverables
 
* Scene
* Primitive
* Transform
* CSG Tree
Validation
 
Objects can be created, moved and stored entirely through the mathematical model.
 
---
 
# Phase 2 — Sphere Primitive
 
Research Question
 
Can a sphere be represented parametrically?
 
Deliverables
 
* sphere primitive
* parameter editing
* mesh generation
* rendering
Validation
 
Changing the radius deterministically updates the rendered geometry.
 
---
 
# Phase 3 — Cylinder Primitive
 
Research Question
 
Can cylindrical structures be represented using the same model?
 
Deliverables
 
* cylinder primitive
* rendering
* parameter editing
Validation
 
Cylinder behaves consistently with the sphere implementation.
 
---
 
# Phase 4 — Boolean Operations
 
Research Question
 
Can primitives be composed without breaking the mathematical representation?
 
Deliverables
 
* union
* intersection
* CSG evaluation
Validation
 
Complex objects remain deterministic.
 
---
 
# Phase 5 — Editor
 
Research Question
 
Can users manipulate the mathematical model efficiently?
 
Deliverables
 
* object selection
* transform gizmos
* hierarchy
* inspector
Validation
 
Editing never requires direct mesh manipulation.
 
---
 
# Phase 6 — Mathematical Validation
 
Research Question
 
Does the representation support future crochet generation?
 
Deliverables
 
* mathematical review
* comparison with literature
* validation notes
Validation
 
The model appears capable of representing crochet primitives consistently.
 
---
 
# After MVP
 
Only after all previous phases have been validated should the project investigate:
 
* crochet recipe generation
* stitch modeling
* topology constraints
* automatic construction
* export formats
* persistence
* collaboration
These topics intentionally remain outside the MVP.