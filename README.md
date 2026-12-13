# ShopLens AI | Product Photography Concept

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?logo=tailwindcss&logoColor=white)

**Architecture study and proof of concept — public visual artifacts, not a deployable application.**

The concept explores AI-assisted background replacement for e-commerce product photography.

## Before and after

| Original product image | Generated background example |
| --- | --- |
| ![Original](Test.jpg) | ![Processed](Test%202.png) |

## Proposed architecture

```mermaid
flowchart LR
 A[Product image and prompt] --> B[Frontend]
 B --> C[FastAPI service]
 C --> D[External image generation API]
 D --> E[Output validation]
 E --> F[Image preview and export]
```

The diagram describes the intended design, not a verified deployed system.

## Technical design

- Frontend prototype: Vite and Tailwind CSS.
- API orchestration: FastAPI and an external generative image API.
- Image handling: Pillow and NumPy.
- Credential management: server-side environment variables; never expose API tokens in browser code or commit secrets.
- Example prompt: studio tabletop, soft shadow, minimal.

## Public repository contents

- [Original image](Test.jpg)
- [Processed example](Test%202.png)
- README — concept, intended architecture and demonstration artifacts.

The original documentation states functional code is private. No source code, deployment or independent benchmarks are included in this public repository.

## Author

Paramdeep Nijjer | Boston University, MS Data Science
