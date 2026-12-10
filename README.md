# RobRun Session Manager

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0f766e?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-0284c7?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a> <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-b45309?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-ea580c?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a> <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-db2777?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a>
</div>

## Overview

RobRun Session Manager is a robust, extensible, and easy‑to‑use library that empowers developers to create, maintain, and terminate interactive sessions for robotic automation, testing frameworks, and remote execution environments. Built on top of modern Python standards and designed with a clear separation of concerns, the package abstracts away the low‑level details of process orchestration, state persistence, and resource cleanup while exposing a clean, type‑annotated API that can be integrated into both small scripts and large‑scale CI/CD pipelines.

The core philosophy behind RobRun Session Manager is **reliability** and **clarity**. Every session is tracked with a unique identifier, its lifecycle events are logged in a structured manner, and the manager guarantees that resources (such as file descriptors, network sockets, and temporary directories) are reclaimed even in the presence of unexpected failures. By providing a consistent interface across different execution back‑ends (local processes, Docker containers, or remote SSH hosts), developers can focus on the business logic of their automation tasks rather than on the intricacies of process management.

This repository contains the full source code, comprehensive documentation, test suites, and example projects that illustrate typical usage patterns. Whether you are building a robotics test harness, a distributed simulation platform, or a custom command‑line utility that needs reliable session handling, RobRun Session Manager offers a solid foundation that can be extended to meet your specific requirements.

---

## Key Features

- **Unified Session API**
 - One consistent set of classes (`Session`, `SessionPool`, `SessionFactory`) works across multiple execution environments.
 - Supports synchronous and asynchronous workflows with native `asyncio` integration.

- **Pluggable Back‑Ends**
 - **LocalProcessBackend** – runs commands directly on the host machine.
 - **DockerBackend** – launches containers using the Docker Engine API, with automatic image pull and volume management.
 - **SSHBackend** – executes commands on remote hosts over SSH, with optional key‑based authentication.

- **Automatic Resource Management**
 - Context‑manager support (`with Session(...) as sess:`) ensures graceful termination.
 - Background watchdog threads monitor child processes and force cleanup if they become orphaned.

- **Persistent Session Store**
 - Session metadata (ID, start time, status, environment variables, exit code) is persisted to a configurable SQLite database or JSON file.
 - Query interface (`SessionStore.query(...)`) enables reporting and audit trails.

- **Extensive Logging & Telemetry**
 - Structured JSON logs are emitted for each lifecycle event (creation, start, stop, error).
 - Integration hooks for popular observability platforms (Prometheus, ELK) are provided out of the box.

- **Configurable Isolation**
 - Per‑session temporary directories are created automatically and cleaned up after termination.
 - Environment variable isolation prevents cross‑session contamination.

- **Graceful Error Handling**
 - Custom exception hierarchy (`SessionError`, `BackendError`, `TimeoutError`) gives precise control over failure modes.
 - Automatic retries for transient backend errors (configurable back‑off strategy).

- **Testing‑Friendly Design**
 - Mock back‑ends (`MockBackend`) allow unit tests to run without spawning real processes.
 - Built‑in fixtures for `pytest` simplify test suite development.

- **Comprehensive Documentation**
 - API reference generated with Sphinx, hosted on Read the Docs (auto‑injected).
 - Step‑by‑step tutorials covering common patterns (single session, pool management, remote execution).

- **Security‑Conscious Defaults**
 - All external inputs are validated against a whitelist of allowed commands.
 - SSH connections enforce strict host‑key verification and optional two‑factor authentication.

---

## Configuration

RobRun Session Manager can be configured via a single `config.yaml` file placed at the repository root or via environment variables. The configuration system uses **pydantic** for validation, ensuring that any misconfiguration is caught early with clear error messages.

### Sample `config.yaml`

```yaml
# Global settings
log_level: INFO # DEBUG, INFO, WARNING, ERROR
log_format: json # plain, json
session_store:
 type: sqlite # sqlite, json_file
 path: ./data/sessions.db

# Backend specific sections
backends:
 local:
    enabled: true
    max_concurrent: 10

 docker:
    enabled: true
    socket_path: /var/run/docker.sock
    default_image: python:3.11-slim
    pull_policy: if_not_present       # never, always, if_not_present

 ssh:
    enabled: false
    hosts:
      - name: dev-server
        hostname: 10.0.0.42
        port: 22
        user: robot
        auth:
          method: key                # password, key
          key_path: ~/.ssh/id_rsa
        keep_alive: true
        timeout_seconds: 30
```

### Environment Variable Overrides

| Variable | Description | Example |
|------------------------------|--------------------------------------------------------|---------------------------------|
| `RSM_LOG_LEVEL` | Overrides `log_level` in the config file. | `RSM_LOG_LEVEL=DEBUG` |
| `RSM_SESSION_STORE_TYPE` | Overrides the store type (`sqlite` or `json_file`). | `RSM_SESSION_STORE_TYPE=json_file` |
| `RSM_DOCKER_ENABLED` | Enables or disables the Docker backend (`true/false`). | `RSM_DOCKER_ENABLED=false` |
| `RSM_SSH_HOSTS` | JSON‑encoded list of SSH host definitions. | `RSM_SSH_HOSTS='[{"name":"prod","hostname":"10.1.2.3"}]'` |

The library loads configuration in the following order of precedence:

1. Environment variables (highest priority)
2. `config.yaml` located in the current working directory
3. Built‑in defaults

If no configuration file is found and no environment variables are set, the manager falls back to a minimal default configuration that enables the local backend with a concurrency limit of 4.

### Advanced Options

- **Custom Session Store** – Implement the `AbstractSessionStore` interface and reference it via `session_store.type: custom` and `session_store.class_path: mypackage.MyStore`.
- **Backend Plugins** – New back‑ends can be registered at runtime using `BackendRegistry.register('my_backend', MyBackendClass)`.
- **Telemetry Exporters** – Add exporters by subclassing `TelemetryExporter` and configuring them under `telemetry.exporters` in the YAML file.

---
