# Book Summary
# Game Engine Architecture

## Overview
Examination of Game Engine Architecture systems, including:
- Low-level foundation systems, rendering, collision, physics simulation, audio, scripting, cameras, etc.
- How these systems interact as a whole.
- Taught routinely in C++.

---

## 1. Introduction

### 1.1 Overview of Disciplines
- **Game Team Disciplines**: Engineers, artists, designers, producers, and management/support staff (less critical).
- **Agent-Based Simulation**: Used for 3D games, focusing on object-oriented interactions (e.g., fireballs, particles, players).
- **Interactive Temporal Simulations**: Real-time graphical interfaces that respond dynamically to player input with strict real-time constraints.

### 1.2 Time in Game Simulations
- **Deadlines**:
  - Examples: Screen refresh rate (fps), physics simulation, AI system, audio library.
  - **Soft Real-Time Systems**: Missing deadlines isn’t catastrophic.
  - **Hard Real-Time Systems**: Missing deadlines is critical.
- **Analytic vs Numerical Models**:
  - Analytic: Evaluated for any variable value (e.g., gravity, velocity).
  - Numerical: Relies on repeated loops (e.g., physics for rigid body motion).

### 1.3 Definition of a Game Engine
- **Game vs Game Engine**:
  - Distinction often melds (e.g., rendering predefined or real-time).
  - **Data-Driven Architecture**: Enables reusability of engines across multiple games.

### 1.4 Engine Genre Differences
- **FPS**: Emphasis on hyperrealistic worlds and optimized rendering.
- **Platformers/3rd Person**: High animation fidelity due to player scrutiny.
- **Fighting Games**: Small, prerendered worlds; focus on controls and character physics.
- **Racing Games**: Focus on vehicles and immediate surroundings.
- **Strategy Games**: Grid perspectives allow rendering optimization.
- **MMOGs**: Prioritize server performance over graphical fidelity.
- **Player-Authored Content**: Focus on user interactivity and community.
- **AR/VR**: Stereoscopic rendering (90 fps minimum) to prevent nausea.

### 1.5 Notable Game Engines
- **Unreal Engine**:
  - Graphical interface with powerful game logic programming.
- **Unity**:
  - Cross-platform development; support for C#, JavaScript, and Boo scripting.

### 1.6 Runtime Engine Architecture
- **Circular Dependency Cycle**: Avoid to improve code reuse.
- **Platform Independence Layer**: Insulates code from hardware/OS variations.
- **Rendering Engine**:
  - **Low-Level Renderer**: Processes primitives.
  - **Culling Optimizations**: Frustum and spatial subdivision for performance.
- **Collision & Physics**: Rigid body dynamics, animation systems (skeletal, morph).

---

## 2. Tools of the Trade

### 2.1 Version Control
- Importance of version control (e.g., Git, Subversion).
- Client-server architecture allows centralized repository management.

---

## 3. Fundamentals of Software Engineering for Games

### 3.1 C++ Practices
- **RAII Pattern**: Ensures resource cleanup.
- **Version Considerations**: Prioritize simplicity and readability.

### 3.2 Error Handling
- **Developer Errors**: Make errors visible during development.
- **Exception Handling**: Use try-catch carefully, wrap API calls, and manage performance.

---

## 4. Parallelism and Concurrent Programming

### 4.1 Definitions
- **Concurrency**: Coordination of shared data access.
- **Parallelism**: Simultaneous hardware operations.
- **Flynn’s Taxonomy**: SISD, MIMD, SIMD, MISD.

### 4.2 Implicit Parallelism
- **Pipelining**: CPU stages (fetch, decode, execute, etc.).
- **Latency vs Throughput**: Optimize pipeline depth and instruction reordering.

### 4.3 Explicit Parallelism
- **Multicore CPUs**:
  - Symmetric: Homogeneous cores.
  - Asymmetric: Specialized cores.

### 4.4 OS Fundamentals
- **Kernel**: Manages privileged operations.
- **Context Switching**: Transfers CPU state between threads.

---

## 5. 3D Math for Games

### 5.2 Points and Vectors
- **Vectors**: Magnitude and direction.
- **Dot Product**: Test for collinearity or perpendicularity.
- **Cross Product**: Finds vectors perpendicular to two others.

### 5.3 Matrices
- Represent transformations (rotation, translation, scale).
- **Coordinate Spaces**:
  - Model space (mesh coordinates).
  - World space (global reference).
- **Change of Basis Matrices**: Converts local to global coordinates.
