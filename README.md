<p align="center"><img src="assets/banner.svg" alt="OpenGL Testing" width="100%"></p>

# OpenGL Testing

**Renderer experiments in C++/OpenGL — buffers, shaders, textures and a small test harness.**

![C++](https://img.shields.io/badge/C%2B%2B-informational?style=flat-square) ![OpenGL](https://img.shields.io/badge/OpenGL-informational?style=flat-square) ![GLFW](https://img.shields.io/badge/GLFW-informational?style=flat-square) ![GLSL](https://img.shields.io/badge/GLSL-informational?style=flat-square)

## Overview

A hands-on OpenGL learning project: building a small renderer abstraction layer by layer — vertex/index buffers, vertex arrays and layouts, shaders, textures, and a test harness for clear-color and texture tests — following the modern programmable pipeline rather than fixed-function OpenGL.

## Features

- **Buffer abstractions** — `VertexBuffer`, `IndexBuffer`, `VertexArray`, `VertexBufferLayout`.
- **Shader system** — load/compile/link GLSL (`basic.shader`) with uniform handling.
- **Textures** — image loading and sampling (`Texture`).
- **Renderer** — draw-call wrapper over the abstractions.
- **Test harness** — `TestClearColor` and `TestTexture` scenes under `src/test/`.

## Demo preview

![Demo preview](assets/demo.svg)

*Animated preview illustrating the project's visuals (not a screen capture). Replace with a real capture when available.*

## Tech stack

- C++
- OpenGL
- GLFW
- GLSL

## Build & run

Windows + Visual Studio: open `Osman.slnx` and run the `Osman` project. Dependencies are vendored in `Dependencies/`.

## Project structure

```text
Osman/src/    renderer, buffers, shader, texture, test scenes
Dependencies/ vendored libraries
```

## Status

Learning/experiment repository (companion to OpenGL-Learning). Animated demo preview is an illustrative preview.

---

Built by [Usman Javed](https://github.com/UsmanJ-Graphics) · Graphics programmer & systems developer
