# EliteA SDK

SDK for building LangChain and LangGraph agents that use resources from the EliteA Platform.

## Project Description

`elitea_sdk` (version 0.13.17) is a Python SDK for building agents for the EliteA Platform. It is built on LangChain and LangGraph. It includes a runtime for agents and pipelines, a large set of toolkits that connect to external services, and a CLI. A Streamlit app lets you debug and test toolkits locally. It is for developers who build EliteA agents or add new toolkits.

## Key Features

- **Agent runtime:** LangChain and LangGraph agents, pipeline builder and validator, middleware (planning, summarization, input guard, sensitive tool guard, project context) and guardrails.
- **Toolkits:** integrations for ADO, Aha, AWS/Azure/GCP/Kubernetes, Bitbucket, Confluence, Figma, GitHub, GitLab, Gmail, Jira, Keycloak, Microsoft Graph, Outlook, Teams, Postman, QTest, Salesforce, ServiceNow, SharePoint, Slack, SQL, Tavily, TestRail, Xray, Zephyr (several variants) and more.
- **Indexing and vector stores:** base, code and non-code indexer toolkits, Tree-sitter code chunkers, semantic chunkers, and vector adapters. Chroma and pgvector are among the dependencies.
- **Document loaders:** CSV, Excel, PDF, DOCX, PPTX, HTML, JSON, Markdown, image, email, and others.
- **MCP support:** MCP client discovery and management, OAuth and adapters.
- **Sandboxes:** Pyodide and remote sandboxes, and a Deno sandbox.
- **CLI:** the `elitea` command with an interactive agent chat, a test-case runner, and filesystem, planning, terminal and approval tools.
- **Local debugging UI:** a Streamlit app with a toolkit testing tab and breakpoint support in toolkit code.
- **System trust store TLS:** the SDK uses the OS trust store via `truststore`.
- **Code knowledge graph:** `community/inventory` has parsers for many languages.

## Tech Stack

- Python ≥ 3.10
- LangChain, LangGraph, Pydantic, FastAPI, SQLAlchemy, OpenAI and Anthropic clients
- Streamlit (local debugging), Click and Rich (CLI)
- Docker and Docker Compose, pgvector
- pytest for testing

## Project Structure

```text
.
├── elitea_local.py            # Streamlit app for local debugging and toolkit testing
├── docker-compose.yml         # Test container + pgvector-db (port 5435)
├── docker-compose.mutation.yml, Dockerfile.mutation-worker  # Mutation testing
├── infra/                     # Base image Dockerfile, Deno sandbox
├── scripts/check_dependencies.sh
├── elitea_sdk/
│   ├── cli/                   # CLI (chat, agent/MCP/toolkit loaders, test cases, tools)
│   ├── community/inventory/   # Code knowledge graph and language parsers
│   ├── configurations/        # Credential/config models per integration
│   ├── runtime/               # Clients, guardrails, langchain, middleware, pipeline, toolkits, tools, utils
│   └── tools/                 # Toolkits (each has __init__.py and api_wrapper.py), chunkers, vector adapters
├── tests/                     # Unit tests
├── docs/                      # CLI, guides, indexer, inventory and tools docs
├── .elitea/                   # Agent definitions, mcp.json, tool configs, pipeline integration tests
└── .github/                   # Workflows, actions, Copilot agents, skills
```

## Prerequisites

- Python 3.10 or newer
- Access to an EliteA Platform deployment (deployment URL, API key and project ID)
- Docker and Docker Compose (optional, for containerized tests)
- Credentials for any external service whose toolkit you use

## Setup / Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/dkaranfilov/elitea-sdk.git
   cd elitea-sdk
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   source .venv/bin/activate
   ```

3. Install the SDK with all extras:

   ```bash
   pip install -U '.[all]'
   ```

4. Create a `.env` file:

   ```env
   DEPLOYMENT_URL=<your EliteA deployment URL>
   API_KEY=<your API key>
   PROJECT_ID=<your project id>
   ```

### Optional dependency groups

| Group | Contents |
|---|---|
| `runtime` | LangChain, LangGraph, LLM clients, vector stores, MCP adapters, document processing |
| `tools` | Third-party service SDKs used by toolkits |
| `community` | `retry-extended`, `elitea-analyse`, `networkx` |
| `all` | `runtime`, `tools` and `community` |
| `dev` | pytest, black, flake8, mypy, deepeval, testcontainers, streamlit |
| `reporting` | pytest-reportportal, pytest-dotenv |
| `cli` | click, rich, pyyaml, mcp |

### Environment variables

| Variable | Description |
|---|---|
| `DEPLOYMENT_URL` | EliteA Platform deployment URL |
| `API_KEY` | API key for the platform |
| `PROJECT_ID` | Project ID |
| `ELITEA_ENV_FILE` | Overrides the env file location. By default the CLI looks for `.elitea/.env`, then `./.env`. |
| `ELITEA_DISABLE_SYSTEM_CA` | Set to `1` to disable use of the OS trust store |
| `SSL_CERT_FILE` | Custom CA bundle. Takes precedence when set. |

When the SDK uses the OS trust store, it also exports CA settings to the Deno and Node subprocesses it spawns.

## How to Run the Project

### CLI

```bash
elitea agent chat [agent]
```

<!-- TODO: The README also refers to the command as `elitea-cli`; the installed script in pyproject.toml is `elitea`. -->

Chat commands: `/help`, `/model`, `/add_mcp`, `/add_toolkit`, `/clear`, `/history`, `/save`, `exit`. Tab completion and history are supported.

### Local debugging UI (Streamlit)

```bash
pip install -U '.[dev]'
streamlit run elitea_local.py
```

Streamlit serves the UI at `http://localhost:8501` by default. Use the "Toolkit testing" tab to test toolkits.

### Docker

```bash
docker compose up
```

- The `elitea-sdk` service uses the image `ghcr.io/eliteaai/elitea-sdk:pyodide092026`. It mounts `.elitea`, `elitea_sdk`, `.git` and `./github` into `/app`.
- Its default command is `.elitea/tests/test_pipelines/run_all_suites.sh --local suites/github`.
- The service reads credentials for the integrations from environment variables.
- The `pgvector-db` service (`ankane/pgvector`) listens on port `5435`.

> **Note:** `docker-compose.yml` hardcodes a database password. Change it before you use it outside local development.

### Tests

Unit tests:

```bash
pip install -U '.[dev]'
pytest
```

Pytest writes a JUnit report to `tests/reports/test-results.xml`.

Pipeline integration tests (per-toolkit suites in `.elitea/tests/test_pipelines/suites/`):

```bash
.elitea/tests/test_pipelines/run_all_suites.sh --local suites/github
```

## Usage Examples

### Add a new toolkit

1. Create `elitea_sdk/tools/<name>/`.
2. In `api_wrapper.py`, write a `BaseToolApiWrapper` subclass with Pydantic argument schemas and a `get_available_tools()` method.
3. In `__init__.py`, implement `toolkit_config_schema()`, `get_tools()` and `get_toolkit()`.
4. Register the toolkit in `elitea_sdk/tools/__init__.py`.
5. Test it in the Streamlit "Toolkit testing" tab.

## Contributing

Tests are mostly named by ticket number (for example `tests/.../test_7149_*.py`). CI workflows in `.github/workflows/` run tests on pull requests.

<!-- TODO: No CONTRIBUTING.md was reviewed; add contribution guidelines if they exist. -->

## License

Apache-2.0. See `LICENSE`.
