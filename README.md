# MeshGeneration

English | [Español](README.es-ES.md)

MeshGeneration is a Unity sandbox for learning and experimenting with procedural
mesh construction, editing, processing, and shader-driven rendering. The
repository collects small, scene-based prototypes rather than presenting a
finished game or a production-ready Unity package.

## What is included

- Reusable mesh-building helpers for vertices, triangles, transforms, and mesh
  composition.
- Procedural primitives such as quads, circles, cubes, rectangular cuboids,
  cylinders, cones, spheres, curved planes, and tunnels.
- Object-generation experiments for castles, chests, pumpkins, and ropes.
- Mesh-editing and processing prototypes covering extrusion, subdivision, mesh
  union, and two experimental simplification strategies.
- Built-in Render Pipeline shader experiments, including surface, vertex,
  geometry, bubble, curved-surface, and ray-marching examples.
- An isolated eye-rendering experiment under `Assets/Experiments/01_Eyes`.

## Requirements

- Unity **2020.3.15f2**. The exact editor revision is recorded in
  `ProjectSettings/ProjectVersion.txt`.

The project uses Unity's Built-in Render Pipeline and packages listed in
`Packages/manifest.json`. Opening it with a different Unity version may trigger
an upgrade and modify serialized project files.

## Getting started

1. Clone this repository.
2. In Unity Hub, add the repository directory as an existing project.
3. Open it with Unity 2020.3.15f2 and allow the Package Manager to resolve the
   dependencies.
4. Open one of the sample scenes described below.
5. For components with custom inspectors, use actions such as **Generate** or
   **Simplify** in the Inspector to run the experiment.

Most examples are intended to be opened directly from the Project window. The
Build Settings scene list does not serve as a catalog of every experiment.

## Suggested scenes

| Area | Scenes |
| --- | --- |
| Basic solids | `Assets/Scenes/SolidsGeneration/CubeGeneration.unity`, `Assets/Scenes/SolidsGeneration/RectCuboidGeneration.unity` |
| Procedural objects | `Assets/Scenes/ObjectsGeneration/ProceduralCastle.unity`, `Assets/Scenes/ObjectsGeneration/Chest.unity`, `Assets/Scenes/ObjectsGeneration/Pumpkin.unity` |
| Mesh tools | `Assets/Scenes/MeshEditor.unity`, `Assets/Scenes/MeshSimplification.unity`, `Assets/Scenes/SVR19Prototype/MeshExtrusion.unity` |
| Other generators | `Assets/Scenes/CubeSphere.unity`, `Assets/Scenes/PCGRope.unity` |
| Shaders | `Assets/Scenes/ShaderExperiments/Circle.unity`, `Assets/Scenes/ShaderExperiments/RayMarching.unity`, `Assets/Scenes/Bubble.unity`, `Assets/Scenes/CircularDot.unity` |
| Standalone experiment | `Assets/Experiments/01_Eyes/Scene/01_Eyes.unity` |

## Repository layout

- `Assets/Scripts` — Mesh builders, generators, editor tools, and processing
  experiments.
- `Assets/Scripts/MeshSimplification` — Random and vertex-distance-based mesh
  simplification prototypes.
- `Assets/Scenes` — Sample scenes grouped by experiment where applicable.
- `Assets/Experiments` — Self-contained experiments with their own scenes and
  assets.
- `Assets/Shaders` — ShaderLab shaders and shared `.cginc` files.
- `Assets/Material`, `Assets/Materials`, and `Assets/Textures` — Materials and
  textures used by the samples.
- `Packages` — Unity Package Manager dependency declarations.
- `ProjectSettings` — Unity editor and project configuration.

## Project status

This is an experimental learning repository. APIs, scenes, and assets may change
without compatibility guarantees, and the examples have not been prepared or
validated for production use.

## Contributing

Before proposing a change, read [CONTRIBUTING.md](CONTRIBUTING.md), including the
policy for automated and AI-assisted contributions.
