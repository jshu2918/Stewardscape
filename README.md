# Stewardscape

An operational framework for managing state, lifecycle, authentication, and policy enforcement across distributed agents and persistent data stores.

Stewardscape is designed to provide a robust system for monitoring, managing, and governing complex distributed environments. It facilitates the orchestration of state across multiple persistent data stores, handles agent lifecycles, manages authentication protocols, and enforces dynamic policies using distributed agents.

## Features

*   **Distributed Agent Management:** Framework for deploying, discovering, and managing distributed agents within a cluster.
*   **State Management:** Robust mechanisms for tracking and managing the state of distributed entities and persistent data store relations.
*   **Policy Enforcement:** An analytical engine and processor capable of auditing, managing, and enforcing dynamic policies across the distributed system.
*   **Authentication and Security:** Integrated handling of authentication, keyring management, and secure access policies.
*   **Data Operations:** Utilities for handling data storage persistence, relation extraction, journaling, and stream flushing.
*   **Cluster Requirements:** Defined criteria for agent deployment based on cluster operational necessities.
*   **System Interaction:** APIs and endpoints for configuring service status and handling incoming requests.

## Setup

Stewardscape relies on Terraform for infrastructure management and a suite of compiled Go packages for agent operation and data handling.

### Prerequisites

*   Go (version >= 1.x)
*   Terraform

### Installation

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/jshu2918/Stewardscape.git
    cd Stewardscape
    ```

2.  **Infrastructure Setup:** Use Terraform files to provision the necessary base infrastructure.
    ```bash
    terraform init
    terraform plan
    terraform apply
    ```

3.  **Agent and Service Setup:** Compile and deploy the application services using the defined Go modules.
    *(Specific service deployment instructions should be implemented here, likely referencing the `src/*.go` packages.)*

## Usage

The framework exposes various tools for both infrastructure provisioning and operational control:

1.  **Infrastructure Definitions (`infrastructure.tf`):** Defines the underlying cloud or infrastructure resources for the stewardscape system.
2.  **Agent Deployment (`src/agent_deploy.go`, `src/discovery.go`):** Manages the lifecycle and discovery of distributed agents within the infrastructure.
3.  **Policy Analysis (`src/policy_engine_analyzer.go`, `src/audit_processor.go`):** Analyzes system state, extracts journal data, and enforces configured operational policies.
4.  **State Persistence (`src/postgres_relation_extraction.go`, `src/acknowledgment_store_impl.go`):** Extracted and stored operational state data for persistence in relational stores.
5.  **API Interactions (`src/daemon_endpoint.go`, `src/protomcp.go`):** Exposes endpoints for querying status and communication interfaces for cluster synchronization.