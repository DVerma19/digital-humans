# Digital Humans

A C++23 procedural world simulation prototype focused on deterministic generation, reproducible computational models, and interactive terrain visualization with Vulkan.

The long-term goal is an inspectable civilization simulation in which the user can explore a generated world and trace the events and decisions that shape it. The current implementation develops the world-generation and rendering foundation; population simulation, cognition and causal replay are future milestones.

## Current implementation

- **Reproducible world generation:** seeded value noise, versioned chunks, world/chunk coordinate conversion and canonical chunk hashes.
- **Environmental modeling:** elevation, roughness, hydrological basins, water-flow accumulation and biome classification.
- **Spatial streaming:** chunk caching, asynchronous generation using a worker pool, level-of-detail selection and frustum culling.
- **Graphics:** SDL3 window and input handling, Vulkan terrain rendering, shaders and a navigable camera.
- **Verification:** nine Catch2 test targets covering coordinates, hashing, random-number generation, noise, chunks, chunk management, hydrology and biomes. Golden hashes provide regression checks for generated chunks.

## Diagnostic outputs

These images are lossless PNG conversions of the diagnostic BMP files already included in the repository. They show computational outputs, not screenshots of a completed civilization simulator.

| Chunk data | Basin flow accumulation | Basin elevation |
| :---: | :---: | :---: |
| ![Grayscale generated chunk diagnostic](docs/images/chunk_42.png) | ![Basin water accumulation diagnostic](docs/images/basin_accum.png) | ![Grayscale basin elevation diagnostic](docs/images/basin_elev.png) |

Original outputs: [chunk](chunk_42.bmp), [accumulation](basin_accum.bmp), [elevation](basin_elev.bmp).

## Architecture

```mermaid
flowchart TD
    A["Seed + generation version + spatial coordinates"] --> B["Hashing / random streams / value noise"]
    B --> C["Chunk generation"]
    C --> D["Hydrology and biomes"]
    D --> E["Chunk manager and terrain streaming"]
    E --> F["Vulkan terrain rendering"]
    C --> G["Diagnostic image output"]
    C --> H["Determinism and regression tests"]
```

The implementation separates world generation, data modeling, rendering and verification. Design decisions, subsystem contracts and implementation goals live in [docs](docs/).

## Build and run

Prerequisites:

- C++23-capable compiler and Git
- CMake 3.25+ (the included presets use schema version 6) and Ninja
- Vulkan SDK, including `glslc`, and a Vulkan-capable GPU/driver for the interactive viewer
- Internet access for the first dependency download (Catch2, BLAKE3, SDL3 and vk-bootstrap are fetched by CMake)

```bash
git clone https://github.com/DVerma19/digital-humans.git
cd digital-humans
cmake --preset debug
cmake --build --preset debug
ctest --preset debug
```

Run the terrain viewer from the repository root:

```bash
./build/debug/dh_vk_terrain
```

On Windows, run `build\debug\dh_vk_terrain.exe` from the repository root.

Generate sample diagnostics (the final arguments are output paths/prefixes):

```bash
./build/debug/dh_dump 42 1 0 0 4 4 chunk_example.bmp elevation
./build/debug/dh_hydro_dump 42 1 basin_example
```

The native build and graphics demo require a suitable local development environment.

## Repository layout

| Path | Purpose |
| --- | --- |
| [include/dh/](include/dh/) and [src/](src/) | Core generation, coordinate systems, environment modeling and rendering |
| [shaders/](shaders/) | GLSL vertex and fragment shaders |
| [tests/](tests/) | Catch2 verification and golden-hash tests |
| [docs/](docs/) | Architecture, subsystem specifications and engineering decisions |

## Engineering notes

- [Architecture baseline](docs/ARCHITECTURE.md) — overall goals and future milestones.
- [Determinism contract](docs/DETERMINISM.md) — reproducibility requirements.
- [Chunk design](docs/CHUNKS.md) and [streaming](docs/STREAMING.md) — spatial organization and memory lifecycle.
- [Hydrology](docs/HYDROLOGY.md) and [biomes](docs/BIOMES.md) — environmental model design.
- [Decision log](docs/DECISIONS.md) — design trade-offs and the golden-hash regression protocol.

**Status:** development prototype. The world-generation and visualization components are the focus of the current codebase; the architecture document describes the intended larger system, not a claim that every subsystem has been completed.
