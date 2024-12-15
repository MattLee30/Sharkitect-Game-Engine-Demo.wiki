# Sharkitect Game Engine Demo

## 1. Overview

**Purpose**: To develop a 2D physics-based game engine that demonstrates collision detection and response using vector mathematics.

**Scope**: The project focuses on implementing core physics functionalities, including collision detection and user interaction, within a 2D environment.

---

## 2. High-Level Architecture

### Core Components:
- **Physics Engine**: Handles collision detection and response using vector mathematics.
- **Rendering System**: Manages the visualization of game objects within a 2D space.
- **Input Handling**: Processes user inputs to interact with the game environment.

---

## 3. Detailed Breakdown

### a. Functional Components
- **Collision Detection Module**: Calculates intersections between objects using vector math.
- **User Interaction Module**: Allows users to interact with game objects, influencing physics calculations.

### b. Layers
- **Application Layer**: Contains the core game logic and physics calculations.
- **Presentation Layer**: Responsible for rendering graphics and displaying the game state to the user.

---

## 4. Technology Stack
- **Programming Language**: C
- **Graphics Library**: OpenGL
- **Build System**: Make

---

## 5. Key Relationships and Dependencies
- The **Physics Engine** relies on the **Input Handling** module to receive user inputs that affect physics calculations.
- The **Rendering System** depends on the **Physics Engine** to obtain the current state of game objects for visualization.

---

## 6. Deployment Architecture

### Development Environment:
- **Dependencies**: Homebrew (for package management), OpenGL

### Compilation:
- Navigate to the `2D_Engine` directory and run `make compile` to build the project.

### Execution:
- After compilation, execute the binary to run the application.

---

## 7. Scalability and Extensibility
- The modular design allows for future enhancements, such as adding more complex physics interactions or expanding the rendering capabilities.

---

## 8. Security Considerations
- Ensure that user inputs are properly sanitized to prevent unexpected behaviors.

---

## 9. Performance and Optimization
- Utilizes efficient vector mathematics for real-time collision detection.
- Optimized rendering pipeline to maintain interactive frame rates.

---

## 10. Challenges and Trade-offs
- Balancing accuracy of physics calculations with real-time performance constraints.
- Choosing C for performance benefits, while managing manual memory management complexities.

---

## 11. Maintenance and Documentation
- Code is organized with clear module separations to facilitate maintenance.
- Documentation is provided within the codebase and the `README.md` file for setup and usage instructions.

---

For more details, visit the project's GitHub repository: [Sharkitect Game Engine Demo](https://github.com/MattLee30/Sharkitect-Game-Engine-Demo)
