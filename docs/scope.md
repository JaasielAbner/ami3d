# Scope
 
## Purpose
 
This document defines the exact boundaries of the MVP.
 
Anything not explicitly included here should be considered outside the project's current scope.
 
Maintaining a narrow scope is essential for validating the project's core hypothesis.
 
---
 
# Primary Goal
 
Build the smallest possible system capable of validating the mathematical representation of crochet primitives.
 
The MVP is **not** intended to solve automatic recipe generation.
 
---
 
# In Scope
 
## Primitive Types
 
The system supports only:
 
* Sphere
* Cylinder
No additional primitives should be introduced during the MVP.
 
---
 
## Boolean Operations
 
The following operations are supported:
 
* Union
* Intersection
Operations must preserve deterministic behavior.
 
---
 
## Transformations
 
Objects may support:
 
* Translation
* Rotation
* Uniform Scale
Non-uniform scaling should be avoided until its mathematical implications are understood.
 
---
 
## Rendering
 
The editor must display:
 
* primitives;
* boolean results;
* scene hierarchy;
* object selection.
Rendering exists only as visual feedback.
 
---
 
## Internal Representation
 
Every object must possess:
 
* mathematical representation;
* editable parameters;
* deterministic reconstruction.
The rendered mesh is never considered the project's source of truth.
 
---
 
## User Interaction
 
The editor should provide only the interactions required for research.
 
Examples:
 
* create sphere;
* create cylinder;
* move object;
* rotate object;
* scale object;
* perform boolean operations.
No additional editing tools are required.
 
---
 
# Out of Scope
 
The following features are explicitly excluded.
 
## Geometry
 
* Polygon editing
* Vertex editing
* Sculpting
* Mesh subdivision
* UV mapping
* Materials
* Texturing
---
 
## Crochet
 
* Recipe generation
* Stitch simulation
* Yarn simulation
* Hook simulation
* Fabric deformation
* Stuffing simulation
* Tension simulation
---
 
## Software
 
* User accounts
* Authentication
* Cloud synchronization
* Multiplayer
* Collaboration
* Undo history beyond basic editing
* Version control
* Plugin system
---
 
## Visualization
 
* Photorealistic rendering
* Shadows
* Lighting systems
* Post-processing
* Animation
---
 
# Assumptions
 
The MVP assumes:
 
* one yarn type;
* one hook size;
* one stitch type;
* one execution style;
* perfect construction.
These assumptions intentionally simplify the research problem.
 
---
 
# Non-Goals
 
The MVP does **not** attempt to prove:
 
* that every mesh can become crochet;
* that every crochet object can be generated automatically;
* that simulation matches reality perfectly.
The only objective is to validate the proposed representation.
 
---
 
# Scope Expansion
 
New features should only be added if they satisfy all of the following conditions:
 
1. They contribute directly to the project's research goals.
2. They preserve deterministic behavior.
3. They do not invalidate existing assumptions.
4. They do not introduce unnecessary architectural complexity.
If any condition is not satisfied, the feature should be postponed until after the MVP.
 
---
 
# Definition of Done
 
The MVP will be considered complete when the system can:
 
* create spheres;
* create cylinders;
* combine them through union and intersection;
* represent them internally using a deterministic mathematical model;
* render the resulting geometry interactively.
Anything beyond this belongs to future milestones.