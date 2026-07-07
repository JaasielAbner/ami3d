# Domain Model
 
## Purpose
 
This document defines the conceptual model used by the MVP.
 
It describes the objects that exist inside the system.
 
It does not describe implementation details.
 
---
 
# Philosophy
 
The domain represents crochet-aware geometry.
 
It does not represent rendered meshes.
 
Every entity must have mathematical meaning.
 
---
 
# Entity: Project
 
Represents the complete editing session.
 
Contains:
 
* scene
* project metadata
* configuration
A project is the root of the object graph.
 
---
 
# Entity: Scene
 
Represents the collection of objects currently being edited.
 
Responsibilities:
 
* store primitives
* store boolean operations
* maintain hierarchy
The scene contains no rendering information.
 
---
 
# Entity: Primitive
 
Abstract concept.
 
Every geometric object derives from Primitive.
 
Common properties:
 
* unique identifier
* transform
* parameters
* visibility
A primitive is defined entirely by parameters.
 
---
 
# Entity: Sphere
 
Represents a parametric sphere.
 
Parameters:
 
* radius
Future versions may include additional parameters, but the MVP intentionally keeps the primitive minimal.
 
---
 
# Entity: Cylinder
 
Represents a parametric cylinder.
 
Parameters:
 
* radius
* height
Nothing else.
 
---
 
# Entity: Transform
 
Represents the position of an object.
 
Contains:
 
* translation
* rotation
* scale
Transform is independent from geometry.
 
Changing a transform never changes the primitive itself.
 
---
 
# Entity: Boolean Operation
 
Represents the combination of two primitives.
 
Supported operations:
 
* Union
* Intersection
A boolean operation is itself considered a geometric object.
 
This allows nested operations.
 
Example:
 
Union(
 
Sphere,
 
Intersection(
 
Cylinder,
 
Sphere
 
)
 
)
 
---
 
# Entity Relationships
 
```text
Project
 
└── Scene
 
      ├── Sphere
 
      ├── Cylinder
 
      └── BooleanOperation
```
 
---
 
# Domain Rules
 
Rule 1
 
Every object must have a deterministic mathematical definition.
 
---
 
Rule 2
 
Every object must be reconstructable from its parameters.
 
---
 
Rule 3
 
Meshes are never stored.
 
Only mathematical descriptions.
 
---
 
Rule 4
 
Boolean operations never modify the original primitives.
 
They create new derived objects.
 
---
 
Rule 5
 
The scene is immutable from the renderer's perspective.
 
Rendering never changes domain state.
 
---
 
# Identity
 
Every entity should possess a stable identifier.
 
Identifiers are used only to reference objects.
 
They carry no semantic meaning.
 
---
 
# Future Extensions
 
The following concepts intentionally do not exist yet:
 
* Recipe
* Crochet Piece
* Stitch
* Row
* Yarn
* Hook
* Material
These belong to later research phases.
 
Adding them now would unnecessarily complicate the MVP.
 
---
 
# Success Criteria
 
The domain model succeeds if every scene can be fully reconstructed from the mathematical description alone.
 
No rendering information should be required to recreate a project.