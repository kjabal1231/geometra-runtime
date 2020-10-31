# geometra-runtime

**An integrated system for managing agent execution, spatial context, and automated workflow protocols.**

geometra-runtime is a modular and integrated platform designed to oversee complex execution environments for autonomous agents. It binds together real-time spatial awareness, comprehensive workflow orchestration, and secure agent management, providing a unified framework for deploying, monitoring, and communicating across spatially referenced processes.

## ✨ Features

*   **Agent Execution Management:** Control and monitor the lifecycle of automated agents through robust runtime protocols, including advanced agent runtime configuration (`agent_runtime_config.py`).
*   **Spatial Context Engine:** Define, manage, and utilize geospatial and geometric entities (`geometry_module.py`, `geometry_entities.py`), allowing agents to interact within defined physical or abstract contexts.
*   **Automated Workflow Protocols:** Define structured protocols for automated workflows, enabling complex, multi-step task execution and state management (journaling).
*   **API-First Interaction:** Provides secure RESTful endpoints for managing sessions, task sharing, and plugin services, ensuring external integration capability via `api_session.py` and `plugin_service.py`.
*   **Tool and Asset Registry:** Implement a versioned tool registry and pricing cache for controlling access to external utilities and resources (`versioned_tool_registry.py`, `pricing_cache.py`).
*   **Container/Network Orchestration:** Seamless integration with container systems, leveraging services like `podman_launcher.py` for managed execution environments.
*   **Utility Functions:** Provides highly performant utility modules for file system operations, diagnostic formatting, and dynamic prompt construction (`file_system_utils.py`, `prompt_builder.py`).
*   **Infrastructure Provisioning:** Supports deployment and infrastructure definition using Terraform modules for repeatable system setups (`main.tf`, `terraform_plan`, `terraform_report`).

## 🚀 Setup and Installation

### Prerequisites

*   Python 3.x
*   Terraform CLI
*   Podman Environment (for containerized agent execution)

### Installation Steps

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/kjabal1231/geometra-runtime.git
    cd geometra-runtime
    ```

2.  **Configuration (Infrastructure):** Use the included Terraform files to define and provision the necessary runtime environments for agents.
    ```bash
    terraform plan
    terraform apply
    ```

3.  **Runtime Setup:** Install dependencies and configure the necessary runtime context variables.
    ```bash
    # Virtual environment recommended
    python -m venv .venv
    source .venv/bin/activate
    pip install -r requirements.txt # (Assumes a requirements.txt exists defining dependencies)
    ```

## ⚙️ Usage

### Command Line Interface (CLI)

The primary interface for managing agent interactions and orchestrating runtime operations is available via the adapter:

```bash
python src/cli/agt_adapter_cli.py [commands]
```

### API Endpoints

Agents and external systems can interact with the runtime via the API session services, allowing for:

*   Session management and authentication.
*   Plugin registration and task sharing (`share_router.py`).

### Developer Workflow

New feature development and system upgrades should be accompanied by comprehensive testing:

*   Unit tests cover core logic and utility functions (e.g., `tests/test_context_engine.py`).
*   Protocol execution verification ensures reliability in workflow triggering (e.g., `tests/test_runtime_executor_protocol.py`).
*   Testing for agent security and access controls (e.g., `tests/test_secretsmanager.py`, `tests/rbac_matrix_tests.py`).