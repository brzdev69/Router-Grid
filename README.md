# Router-Grid

A runtime system focused on dynamic flow routing, agent instruction execution, and testing complex asynchronous processing paths.

Router-Grid provides a framework for managing complex workflows and asynchronous operations by allowing dynamic flow routing, secure agent instruction execution, and comprehensive stress/flow testing of multi-stage processing environments.

## ✨ Features

*   **Dynamic Flow Routing:** Implement flexible routing logic to dynamically direct workflows based on state and input.
*   **Agent Instruction Execution:** Define and execute complex instructions for autonomous agents or modules in a controlled runtime environment.
*   **Asynchronous Path Testing:** Execute tests designed to verify the correctness, latency, and robustness of complex, asynchronous processing chains.
*   **Chaos Execution:** Implement mechanisms (via `chaos_tag_generator`) to inject disruptions for realistic failure scenario testing within the system.
*   **Observability & Tracing:** Built-in utilities for deep tracing (e.g., Pino), state visualization (D3 Sankey charts), and operational reporting.
*   **Module Processing & VFS Patches:** Tools for running isolated module code and applying specific, runtime file system patch operations.

## 🛠️ Setup and Installation

This project is designed to be run within a containerized environment and relies on specified dependency manifests.

### Prerequisites

*   Node.js runtime environment
*   Terraform (for module infrastructure)
*   Docker

### Setup Instructions

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/brzdev69/Router-Grid.git
    cd Router-Grid
    ```

2.  **Install Dependencies:**
    Install necessary node packages and install vendor packages defined in the lock file.
    ```bash
    npm install
    ```

3.  **Configure Infrastructure (Optional):**
    The repository includes Terraform configuration for setting up the infrastructure, which may be used for deploying related services. Review and configure `terraform_config.tf` and associated files according to your target environment specification.

4.  **Run Container Environment:**
    Utilize the provided Docker configuration to spin up the necessary services and environment for the runtime system.
    ```bash
    docker-compose up -d
    ```

## 📂 Project Structure Overview

The repository is structured to separate routing logic, core agent functionality, utility scripts, and testing suite.

*   `src/`: Contains the core runtime systems, including routing logic (`gateway_router.js`), agent instruction processors (`agent_instructions.mjs`), and utility functions (Pino logging, Shell Handlers, Observability).
*   `tests/`: Houses comprehensive test suites dedicated to verifying the robustness of routing, state management, and error handling paths.
*   `src/core/`: Holds primary classes responsible for agent management, value observable states, identifier generation, and gateway routing.
*   `src/utils/`: Contains general utility functions for specific operations, such as asynchronous buffer comparison and logging interfaces.
*   `src/network/`: Defines components for system triggers and external communication points.
*   `terraform_`: Configuration files (`main.tf`, `terraform_plan`, `terraform_module_documentation`) defining the infrastructure state required to host Router-Grid operations.
*   `docker_compose.yml`: Defines the operational services for the entire Router-Grid system.