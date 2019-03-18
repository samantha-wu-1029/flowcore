# flowcore

A Rust-based framework designed for coordinating complex execution environments through robust state synchronization, file operations, and logical flow management.

`flowcore` provides the underlying mechanisms necessary to manage asynchronous state consistency and orchestrate tasks across distributed systems, combining core algorithmic structures with specialized utilities for spatial, data, and network interactions.

## Features

*   **State Synchronization:** Core functionalities handle complex state tracking using concepts like Raft loops and shared events to ensure consistency across execution environments.
*   **Logical Flow Management:** Coordinates the logical progression of complex operations through defined internal frameworks.
*   **Workspace State Tracking:** Implements systems to track the state of workspaces, incorporating domain-specific backends (e.g., KDE backend).
*   **Advanced Utility Layer:** Provides a comprehensive suite of utilities for complex operations, including spatial calculations, file searching, statistical metrics, and collection algorithms.
*   **API Exposure:** Defines clear interfaces for interaction, including LSP server logic and application error handling.
*   **Network Handling:** Includes modules for handling network interaction, proxies, and shell command checking.

## Architecture

The framework is architected into core areas responsible for synchronization, application logic, and specific utility functions.

### Core Coordination

The heart of `flowcore` resides in the core modules which manage coordination and synchronization:

*   **Raft Loop Management:** Mechanisms for coordinating consistency through distributed state management (`raft_loop.rs`).
*   **Workspace State Tracking:** Components responsible for tracking, updating, and synchronizing the state of execution contexts (`workspace_state_tracker.rs`).
*   **Shared Events:** Defines channels and patterns for inter-process or inter-component communication (`shared_events.rs`).
*   **Cell Ordering:** Provides specialized ordering and arrangement mechanisms for data handling (`cell_order.rs`).
*   **Data Backend:** Integration layers for specialized storage logic (e.g., `kde_backend.rs`).

### API and Network Layers

The architecture exposes logic through specialized API endpoints and network components:

*   **LSP Server:** Functions to support language server protocol interactions (`lsp_server.rs`).
*   **Application Error Handling:** Defines structured error reporting for applications (`app_error.rs`).
*   **DevQL Context:** Management of query contexts to enrich execution capabilities (`devql_context.rs`).
*   **Proxy/Shell Handlers:** Modules for interfacing external environments and network services (`proxy_handlers.rs`, `shell_checker.rs`).

### Utilities

A rich set of mathematical and operational utilities used to perform specific flow operations:

*   **Spatial Operations:** Functions for managing and calculating spatial relationships (`spatial_functions.rs`, `anchor_utils.rs`).
*   **File & Data Operations:** Utilities for file operations, searching, and metric calculation (`file_search.rs`, `metric_value.rs`, `percentage_calc.rs`).
*   **Collection & Statistical Logic:** Algorithms for managing collections and grouping data (`sieve_collection.rs`).
*   **DML Planning:** Helpers for Data Manipulation Language (DML) planning support (`dml_planning_helpers.rs`).

## Setup

`flowcore` is written in Rust.

### Prerequisites

*   Rust compiler (stable release)
*   Cargo (Rust package manager)

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/samantha-wu-1029/flowcore.git
    cd flowcore
    ```

2.  Build and run the project using Cargo:
    ```bash
    cargo run
    ```

### Configuration Notes

The framework leverages configuration files defined in `steps.yaml` and integrates build configurations via `github_actions.yml` for typical complex execution environment setups.