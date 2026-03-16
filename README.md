# Canton DAML Template

Fill project description here!

## Introduction

This is a template project for building smart contract applications using **DAML** (Digital Asset Modelling Language) running on the **Canton** distributed ledger platform. It provides a foundational starting point with a working asset transfer workflow and DAML Script integration.

## Features

- DAML smart contract template with `Asset` model
- Party-based access control with `signatory` and `observer` roles
- `Give` choice for transferring asset ownership
- DAML Script setup for automated ledger initialization and testing
- Canton runtime integration (v3.4.11)
- Dev container with pre-configured tooling

## Project Structure

```
helloworld/
├── daml.yaml          # Project configuration and SDK version
└── daml/
    ├── Main.daml      # Asset template and setup script
    └── Hello.daml     # Utility functions and examples
```

## Installation

### Prerequisites

- **DAML SDK** (v3.4.11 or compatible) — installed via `dpm`
- **Canton** (v3.4.11 or higher)
- **Java** (v25 or higher)
- **Git**
- **Docker** (if using the dev container)

### Setup Instructions

1. **Clone the repository**

```bash
git clone <repository-url>
cd learn-daml
```

2. **Install the DAML SDK** (if not using the dev container)

```bash
curl https://get.digitalasset.com/install/install.sh | sh
```

3. **Install the project SDK version**

```bash
dpm install 3.4.11
```

4. **Build the project**

```bash
cd helloworld
daml build
```

### Dev Container Setup

This project includes a fully configured dev container. Open the repository in VS Code and select **"Reopen in Container"** to get a ready-to-use environment with DAML SDK, Canton, and all recommended extensions pre-installed.

### Configuration

The project is configured via `helloworld/daml.yaml`:

| Field | Value |
|---|---|
| `sdk-version` | `3.4.11` |
| `name` | `helloworld` |
| `source` | `daml/` |
| `init-script` | `Main:setup` |
| `version` | `0.0.1` |

## Usage

### Development Commands

#### Building

```bash
# Build the DAML project (compiles to .dar archive)
daml build
```

#### Running the Init Script

```bash
# Start the DAML sandbox and run the init script
daml start
```

#### Running DAML Studio

```bash
# Open the DAML visual editor in the browser
daml studio
```

#### Running Scripts Directly

```bash
# Run a specific DAML Script
daml script --dar .daml/dist/helloworld-0.0.1.dar --script-name Main:setup --ledger-host localhost --ledger-port 6865
```

#### Testing

```bash
# Run all DAML tests (scripts)
daml test

# Run a specific test module
daml test --files daml/Hello.daml
```

#### REPL

```bash
# Launch the interactive DAML REPL
daml repl --dar .daml/dist/helloworld-0.0.1.dar
```

### Canton Node

```bash
# Start the embedded Canton sandbox (included with DAML SDK)
daml sandbox

# Start Canton with a custom config
canton -c <config-file>.conf
```

### Ledger Navigation (HTTP JSON API)

```bash
# Start the HTTP JSON API server
daml json-api --ledger-host localhost --ledger-port 6865 --http-port 7575
```

Once running, the HTTP JSON API is accessible at:

- **JSON API**: `http://localhost:7575`
- **Swagger UI**: `http://localhost:7575/docs`

## Smart Contracts

### Asset Template (`Main.daml`)

The core `Asset` template models an owned asset on the ledger:

```daml
template Asset
  with
    issuer : Party
    owner  : Party
    name   : Text
  where
    ensure name /= ""
    signatory issuer
    observer owner
    choice Give : ContractId Asset
      with
        newOwner : Party
      controller owner
      do create this with owner = newOwner
```

| Field | Type | Description |
|---|---|---|
| `issuer` | `Party` | The party who created the asset |
| `owner` | `Party` | The current owner of the asset |
| `name` | `Text` | Non-empty name of the asset |

**Choice: `Give`** — Transfers ownership to `newOwner`. Only the current `owner` can exercise this choice.

### Setup Script (`Main:setup`)

Allocates two parties (`Alice` and `Bob`), creates an asset, and demonstrates a full transfer workflow:

1. Alice creates a `TV` asset
2. Alice gives the TV to Bob
3. Bob gives it back to Alice

## Development Tools

- **DAML SDK**: Smart contract language and toolchain
- **Canton**: Privacy-first distributed ledger platform
- **DAML Script**: Functional test/init scripts running on the ledger
- **DAML Studio**: VS Code extension for DAML development
- **Java 25**: Canton runtime dependency

### Recommended VS Code Extensions

- **DAML** (`DigitalAssetHoldingsLLC.daml`) — Syntax highlighting, type checking, scenario visualization
- **GitLens** (`eamodio.gitlens`) — Git history and blame
- **YAML** (`redhat.vscode-yaml`) — YAML schema support
- **Git Graph** (`mhutchie.git-graph`) — Visual Git history

### Development Guidelines

- Keep template names descriptive and follow DAML naming conventions (`PascalCase` for templates, `camelCase` for fields)
- Use `ensure` clauses to enforce invariants at creation time
- Prefer `observer` over `signatory` for read-only stakeholders
- Write DAML Scripts for every workflow to serve as both tests and documentation
- Use `daml test` in CI to validate all scripts pass

## License

This project is licensed under the Apache 2.0 License — see the [daml.yaml](helloworld/daml.yaml) for version details.

---

**Canton DAML Template** — Built with ❤️ using DAML & Canton
