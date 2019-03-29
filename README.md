# state-weaver

A framework for managing persistent state, dynamic rule execution, token exchange, and remote system communication via timed middleware.

State-Weaver provides a robust foundation for complex systems requiring coordinated state management, dynamic decision-making, secure token handling, and reliable asynchronous network interaction. It acts as the central orchestrator for defining workflows and executing operations across distributed systems using timed middleware patterns.

## Features

*   **Persistent State Management:** Tools for managing persistent lists and data structures to ensure state integrity.
*   **Dynamic Rule Execution:** Framework for defining and executing dynamic rules based on system state.
*   **Token Exchange:** Secure handling and management of tokens used for inter-system communication.
*   **Timed Middleware:** Implementation of timed middleware to orchestrate sequential or conditional remote system communication.
*   **Remote System Communication:** Facilitates communication with external systems using specialized clients (e.g., CH Client).
*   **API and Collection:** Mechanisms for collecting data (e.g., AST Collector) and interacting with system endpoints.

## Getting Started

### Prerequisites

*   Go (1.18+)

### Installation

Clone the repository and build the project:

```bash
git clone https://github.com/myranarka/state-weaver.git
cd state-weaver

# Build the application
go build .
```

### Workflow Setup

Workflows are defined using configuration files (e.g., `workflow.yaml`) which dictate the execution path, rule application, and communication sequence of the system.

## Core Modules

The framework is built around several core components:

*   **`state-weaver/src/core`:** Contains the fundamental logic for state persistence, token management (`token.go`, `token_exchange.go`), and cycle tracking (`cycle.go`).
*   **`state-weaver/src/network`:** Handles all external communication through timed middleware mechanisms (`chclient.go`, `ch_timing_middleware.go`).
*   **`state-weaver/src/db`:** Provides interfaces for persistent data storage (`persistent_list.go`, `cmount.go`).
*   **`state-weaver/src/api`:** Manages external interactions and data collection endpoints (`ast_collector.go`).

## Testing

Comprehensive unit and integration tests are included to ensure the reliability of state transitions, token exchanges, network communication, and core logic execution.

To run all tests:

```bash
go test ./...
```