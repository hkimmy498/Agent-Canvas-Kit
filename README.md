# Agent-Canvas-Kit

An architecture for designing, testing, and deploying dynamic agents through integrated workflow and geometric rendering.

The Agent-Canvas-Kit provides a comprehensive framework for orchestrating complex agent workflows. It seamlessly integrates workflow planning, geometric representation for visualizing agent states, and robust mechanisms for dynamic testing, code review, and external interaction.

## ✨ Features

*   **Integrated Workflow Design:** Define complex sequences of agent actions and interactions within a structured, visual workflow context.
*   **Geometric Rendering:** Utilize geometric principles (Canvas system) to visually represent the state, progression, and relationships between different nodes and agents in a dynamic manner.
*   **Dynamic Agent Lifecycle:** Tools for managing, resolving, and validating agent operations across a worktree.
*   **Extensibility:** Modular design focused on core components, allowing for easy integration of custom plugins, network tools, and database adapters.
*   **Extensive Testing:** Comprehensive test suites ensuring the reliability and correctness of agent logic, API interactions, and system stability.
*   **Advanced Interaction:** Support for external services through dedicated networking tools (web search, scraping) and secure data management.

## 🧠 Architecture Overview

The Agent-Canvas-Kit is built on three core pillars:

1.  **Workflow and Agent Management (`src/core/`):** Manages the lifecycle of dynamic agents, plugins, and the underlying worktree structure. This includes resolving actor identities and managing complex execution logic.
2.  **Geometric Canvas (`src/components/`):** The visual interface layer where workflows and agent projections are rendered, allowing complex relationships to be translated into actionable visual data.
3.  **External Services and Persistence (`src/network/`, `src/db/`, `src/api/`):** Provides standardized modules for agents to interact with the outside world, retrieve data, and handle sensitive services (e.g., Azure KMS).

## 🚀 Getting Started

### Prerequisites

*   Node.js (LTS version)
*   Docker (for containerized deployment)

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/hkimmy498/Agent-Canvas-Kit.git
    cd Agent-Canvas-Kit
    ```

2.  Build and run the development environment using Docker Compose:
    ```bash
    docker-compose up --build
    ```

### Usage Overview

The kit is designed to be used by plugging workflows, geometric descriptions, and external tool integrations into the central core. Developers can focus on defining agent logic and viewing real-time execution paths on the generated canvas.

### Running Tests

Full system functionality and agent logic validity are ensured via comprehensive unit and integration tests.

```bash
# Run core feature tests
npx jest tests/*.test.ts

# Run fastify server tests
npx jest tests/fastify_server_test.ts
```

## ⚙️ Contribution Guide

Contributions are welcomed to expand the functionality, introduce new geometric elements, or integrate novel networking and data persistence methods into the Agent-Canvas-Kit framework. Please ensure all new features adhere to the modular and tested structure.