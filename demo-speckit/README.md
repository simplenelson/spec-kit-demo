# SpecKit Demo: Photo Album Application

This repository contains a demo setup for showcasing **SpecKit (Spec-Driven Development)** using GitHub Copilot.

## Overview

SpecKit uses a structured approach to development:
1.  **Constitution**: Defines core principles.
2.  **Spec**: Describes what to build (User Stories).
3.  **Plan**: Details technical implementation.
4.  **Tasks**: Breaks down work into actionable items.
5.  **Implement**: Executes the plan.

## Getting Started

### Prerequisites

-   **VS Code** with **GitHub Copilot** extension installed.
-   **Python 3.11+** (Verified: 3.14.0 available).
-   **specify-cli** (Optional but recommended).

### Installation (Optional)

If you want to use the CLI tool to manage the workflow automatically:

```bash
pip install git+https://github.com/github/spec-kit.git
# OR if using uv (recommended):
# uv tool install specify-cli --from git+https://github.com/github/spec-kit.git
```

### Running the Demo

1.  **Open this folder in VS Code**: `File > Open Folder... > demo-speckit`
2.  **Open Chat**: Click the Copilot icon in the sidebar.
3.  **Run SpecKit Commands**:
    *   `/speckit.constitution`: Creates/Updates `CONSTITUTION.md`.
    *   `/speckit.specify`: Defines the `SPEC.md`. (Already populated for this demo).
    *   `/speckit.plan`: Generates the `PLAN.md` based on the spec.
    *   `/speckit.tasks`: Generates `TASKS.md` from the plan.
    *   `/speckit.implement`: Writes the actual code based on tasks.

### Manual Workflow (Without CLI)

If you don't have the CLI installed, you can simulate the workflow using Copilot Chat:

1.  **Open `CONSTITUTION.md`** and review the principles.
2.  **Open `SPEC.md`** and ask Copilot: *"Based on this spec and the constitution, generate a technical plan in PLAN.md."*
3.  **Open `PLAN.md`** (after generating content) and ask: *"Create a list of implementation tasks in TASKS.md based on this plan."*
4.  **Open `TASKS.md`** and ask: *"Implement the first task: Initialize the project structure."*

## Demo Scenario

We are building a **Photo Album Application**:
-   **Features**: Create albums, upload photos, reorder albums via drag-and-drop.
-   **Tech Stack**: Simple HTML/CSS/JS frontend, Python/Node backend, Local storage.
-   **Goal**: Demonstrate how SpecKit guides Copilot to build a complete, principled solution.
