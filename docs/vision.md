# Vision
 
## Purpose
 
This project exists to investigate whether crochet structures can be modeled computationally through constrained parametric geometry.
 
The goal is **not** to create another 3D modeling application.
 
Instead, the goal is to build a modeling environment where every geometric object corresponds to a structure that can eventually become a valid crochet pattern.
 
Geometry is therefore a consequence of crochet logic—not the opposite.
 
---
 
# The Core Question
 
The project is built around a single research question.
 
> Can a restricted set of geometric primitives be represented mathematically in such a way that they can be converted into valid crochet structures while preserving the intended three-dimensional shape?
 
Everything developed during the MVP exists only to answer this question.
 
---
 
# Vision
 
Imagine a designer creating an amigurumi in the same way an engineer creates a mechanical part.
 
Instead of sculpting polygons, the designer combines mathematically defined crochet primitives.
 
Every modification immediately updates:
 
* the mathematical representation;
* the predicted geometric shape;
* the future crochet structure.
The editor becomes a design environment for crochet instead of a generic modeling application.
 
---
 
# Why This Approach
 
Traditional 3D software solves a different problem.
 
Applications such as Blender allow unrestricted polygon editing.
 
Crochet, however, is highly constrained.
 
A crochet object cannot contain arbitrary topology.
 
It must obey construction rules imposed by stitches, rows and structural continuity.
 
Trying to convert arbitrary meshes into crochet instructions introduces unnecessary complexity.
 
This project inverts the problem.
 
Instead of converting arbitrary geometry into crochet, users construct geometry that is already compatible with crochet.
 
---
 
# Research Philosophy
 
The project follows an engineering-first approach.
 
Every new feature should answer one of these questions:
 
* Does this improve the mathematical model?
* Does this improve crochet representation?
* Does this improve predictability?
If not, the feature probably does not belong in the MVP.
 
---
 
# Fundamental Principles
 
## Recipe First
 
The final objective of the project is the recipe.
 
Geometry exists only to visualize it.
 
---
 
## Determinism
 
The same input should always generate the same output.
 
The system should avoid randomness and hidden behavior.
 
---
 
## Scientific Foundation
 
Whenever possible, implementation should be based on published research rather than intuition.
 
Approximations are acceptable, but they must be explicitly documented.
 
---
 
## Incremental Validation
 
Large assumptions should never be accepted without validation.
 
Every development phase must validate one specific hypothesis before introducing additional complexity.
 
---
 
# What Success Looks Like
 
The MVP will be considered successful if it demonstrates that:
 
* constrained geometry can be represented mathematically;
* the representation is stable;
* primitives can be combined consistently;
* the representation is suitable for future recipe generation.
The MVP does not need to generate complete crochet patterns.
 
It only needs to demonstrate that the proposed representation is viable.
 
---
 
# Long-Term Vision
 
If the mathematical model proves successful, future versions may support:
 
* automatic recipe generation;
* additional crochet primitives;
* stitch-aware boolean operations;
* multi-piece projects;
* validation tools;
* export to printable formats.
These objectives intentionally remain outside the MVP.
 