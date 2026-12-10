# ConfuseEngine

![ConfuseEngine, real-time 3D graphics in C++](assets/confuse-engine-banner.png)

## Project Overview

ConfuseEngine is a closed-source 3D engine project by Nicromis, developed in C++ for Windows. It pairs an OpenGL renderer with **ConfusEd**, a desktop scene editor for composing, inspecting, and previewing 3D scenes.

## Key Features

- **Scene editing.** View the scene hierarchy, select objects, and edit their transforms using viewport gizmos.
- **Mesh and material support.** Import meshes with Assimp and inspect their materials under configurable lighting.
- **Runtime preview.** Switch between editing and play mode in the editor.
- **Physics and scripting.** The inspected build includes Box2D and PhysX integration and C# scripting through Mono.

## Technology Stack

| Area | Technologies |
|---|---|
| Language and platform | C++17, Windows x64, Visual Studio, Premake |
| Graphics | OpenGL, GLSL, GLFW |
| Editor | Dear ImGui, ImGuizmo |
| Asset import | Assimp |
| Simulation and scripting | PhysX, Box2D, C# / Mono |

## Graphics & Rendering

The renderer supports physically based materials, HDR environment lighting, and directional lights. The editor exposes lighting and material controls so a scene can be evaluated from different camera angles. Meshes can carry albedo and normal maps alongside surface properties such as roughness and metalness.

## Screenshots & Demonstration

These viewport captures show a studio scene rendered in ConfusEd on Windows using a software OpenGL driver. The ring, sculpture, and display stands were made for this demonstration.

![ConfusEd viewport showing the studio scene with a teal ring and an amber sculpture](assets/studio-scene.png)

![A second angle of the same studio scene rendered in ConfusEd](assets/studio-alternate.png)

## Project Status

This showcase documents a Windows development snapshot of ConfuseEngine 0.4.8. The engine is closed source. The local demonstration verified editor startup, scene loading, and viewport rendering. Physics and scripting are listed from the project files.
