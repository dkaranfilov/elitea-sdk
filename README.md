# EliteA SDK

SDK for building LangChain agents using resources from the EliteA Platform.

## Overview

EliteA SDK (`elitea_sdk`, v0.13.17) is built on top of LangChain. It lets you create intelligent agents on the EliteA Platform using project-specific prompts and data sources. It is for developers who want to add AI capabilities to their projects. It includes a Python client, a library of integration toolkits, an interactive CLI, a Streamlit app for local development and debugging, and a pipeline and test runner.

- Homepage: <https://elitea.ai>
- Issues: <https://github.com/EliteaAI/elitea-sdk/issues>

## Key Features

- **Platform client**: `EliteAClient` connects to an EliteA deployment and loads agents, prompts and toolkits.
- **Agent runtime**: LangChain and LangGraph-based assistants, a pipeline builder, a validator and a node registry.
- **Middleware and guardrails**: input guard, sensitive-tool guard, summarization and planning.
- **Built-in tools**: code sandbox, code mode, human-in-the-loop, `ask_user`, skills, MCP and vector store tools.
- **Many integration toolkits**: Azure DevOps, AWS, Azure AI, Bitbucket, Confluence, Jira, GitHub, GitLab, Figma, Postman, qTest, Rally, Report Portal, Salesforce, ServiceNow, SharePoint, Teams, Outlook, MS Graph, Slack, Gmail, SQL, Elasticsearch, Keycloak, TestRail, Xray, Zephyr, OpenAPI, Pandas, PPTX, Tavily, BigQuery, local Git, memory and more.
- **Indexing and retrieval**: document loaders, chunkers, retrievers, an indexer and vector store adapters.
- **Interactive CLI**: chat with local or platform agents, run agents non-interactively, and switch models, MCP servers and toolkits mid-session.
- **Streamlit app**: chat with agents, test toolkits and debug tool code with breakpoints.
- **Enterprise-ready TLS**: uses the OS trust store by default, which works with DLP and TLS-inspection proxies.
- **Toolkit pipeline tests**: end-to-end test suites for toolkits that run locally or in Docker.

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Optional Extras](#optional-extras)
- [Environment Setup](#environment-setup)
- [Project Structure](#project-structure)
- [Using the CLI](#using-the-cli-for-interactive-chat)
- [Streamlit for Local Development](#using-the-sdk-with-streamlit-for-local-development)
- [Streamlit Web Application](#streamlit-web-application)
- [Debugging Toolkits](#using-elitea-toolkits-and-tools-with-streamlit-for-local-development)
- [How to Create a New Toolkit](#how-to-create-a-new-toolkit)
- [Testing](#testing)
- [Docker](#docker)
- [Building the Package](#building-the-package)
- [Documentation](#documentation)
- [Contributing and CI](#contributing-and-ci)
- [License](#license)

## Prerequisites

- Python 3.10+
- An active deployment of Project EliteA
- Access to a personal project on the platform

## Installation

Use a Python virtual environment to avoid dependency conflicts and keep your environment isolated.

### 1. Create and activate a virtual environment

**Unix/macOS:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

**Windows:**

```bat
python -m venv .venv
.venv\Scripts\activate
```

### 2. Install dependencies

Install the SDK with all toolkits and runtime dependencies:

```bash
pip install -U '.[all]'
```

To install only what you need, see [Optional Extras](#optional-extras).

## Optional Extras

| Extra | Contents |
|-------|----------|
| `runtime` | LangChain, LangGraph, ChromaDB, pgvector, unstructured, document libraries, OpenTelemetry and related packages |
| `tools` | Integration dependencies such as PyGithub, python-gitlab, atlassian, jira, Azure, boto3, pandas, tree_sitter and slack_sdk |
| `community` | `retry-extended`, `elitea-analyse`, `networkx` |
| `all` | `runtime` + `tools` + `community` |
| `dev` | pytest, pytest-cov, black, flake8, mypy, deepeval, testcontainers, streamlit |
| `reporting` | `pytest-reportportal`, `pytest-dotenv` |
| `cli` | click, rich, pyyaml, MCP adapters |

Example:

```bash
pip install -U '.[all,dev]'
```

## Environment Setup

Before you run agents, set your environment variables. Create a `.env` file in the root directory of your project with your Project EliteA credentials:

```dotenv
DEPLOYMENT_URL=<your_deployment_url>
API_KEY=<your_api_key>
PROJECT_ID=<your_project_id>
```

| Variable | Description |
|----------|-------------|
| `DEPLOYMENT_URL` | URL of your EliteA deployment |
| `API_KEY` | Your EliteA API key |
| `PROJECT_ID` | ID of your EliteA project |

> **Note:** You can get these values from your EliteA platform configuration page.

![Platform configuration](docs/readme_imgs/platform_config.png "Platform configuration")

### Custom .env File Location

The CLI looks for the environment file in this order:

1. The path in the `ELITEA_ENV_FILE` environment variable
2. `.elitea/.env` (recommended)
3. `.env` in the current directory

To use a custom location:

```bash
export ELITEA_ENV_FILE=/path/to/your/.env
elitea agent chat
```

### Enterprise TLS / DLP Environments

Most Python HTTP libraries validate TLS certificates against the bundled [`certifi`](https://pypi.org/project/certifi/) CA store and ignore the operating system trust store. In corporate environments that perform TLS inspection (DLP proxies), traffic is re-signed with a private root CA that is installed in the **system** trust store. Those libraries don't see that CA, which causes `CERTIFICATE_VERIFY_FAILED` errors.

To avoid this, the SDK routes TLS verification through the operating system trust store via [`truststore`](https://pypi.org/project/truststore/). This is enabled by default and needs no configuration. Install your corporate root CA into the OS trust store as usual.

**Child processes.** An in-process TLS patch does not cross a process boundary. The SDK therefore also exports CA settings for the subprocesses it spawns. These are the Deno/Pyodide code sandbox and Node-based stdio MCP servers (for example `npx @playwright/mcp`):

| Runtime | Linux | macOS / Windows |
|---------|-------|-----------------|
| Deno    | `DENO_CERT` → system PEM + `DENO_TLS_CA_STORE=system` | `DENO_TLS_CA_STORE=system` (Deno ≥ 1.36) |
| Node    | `NODE_EXTRA_CA_CERTS` → system PEM | `NODE_OPTIONS=--use-system-ca` (Node ≥ 22.15 only) |

If `SSL_CERT_FILE` is set and points at a PEM bundle, that file takes precedence. It is propagated to every runtime on all platforms.

To disable all of this, fall back to the `certifi` bundle and set nothing for subprocesses:

```bash
export ELITEA_DISABLE_SYSTEM_CA=1
```

**Known limitations**

- On **macOS/Windows with Node < 22.15**, Node's system-store flag is unavailable and the OS roots can't be exported as a file. Set `SSL_CERT_FILE` to a PEM containing your organization's root CA.
- On minimal Linux images without `ca-certificates` installed, also set `SSL_CERT_FILE`.
- Git operations (dulwich/paramiko) also honor `SSL_CERT_FILE`.

## Project Structure

```text
elitea-sdk/
├── elitea_sdk/
│   ├── cli/              # CLI: agent loader/executor/UI, context management, testcases, tools
│   ├── community/        # Community extras (e.g. inventory: knowledge graph and parsers)
│   ├── configurations/   # Pydantic configuration models per integration
│   ├── runtime/          # Clients (EliteAClient), LangChain assistant, LangGraph agent,
│   │                     # indexer, document loaders, retrievers, middleware, pipeline
│   │                     # builder/validator/node registry, guardrails, toolkits,
│   │                     # tools (sandbox, code mode, HITL, ask_user, skills, MCP, vectorstore)
│   └── tools/            # Integration toolkits (ado, aws, confluence, jira, github, gitlab, ...),
│                         # chunkers, vector adapters
├── tests/                # Unit and integration tests
├── docs/                 # Documentation (cli, guides, indexer, tools, inventory, readme_imgs)
├── .elitea/              # Local agents, mcp.json, tool_configs, E2E pipeline tests
├── .github/              # Workflows, actions, skills
├── infra/                # Infrastructure files
├── scripts/              # Helper scripts
├── elitea_local.py       # Streamlit app for local development and debugging
├── docker-compose.yml
├── docker-compose.mutation.yml
├── Dockerfile.mutation-worker
├── setup.py              # Includes the generate_docs custom build hook
└── pyproject.toml        # Package metadata, extras, CLI entry point
```

## Using the CLI for Interactive Chat

The SDK includes a CLI for interactive agent chat sessions. The installed script is **`elitea`**. It is registered in `pyproject.toml` as `elitea_sdk.cli.cli:main`.

> **Note:** Earlier versions of this README used `elitea-cli` in the examples. This README uses `elitea`, the script name defined in `pyproject.toml`. If an `elitea-cli` command is available in your environment, it is the same CLI.

### Starting a Chat Session

```bash
# Interactive selection (shows all available agents + direct chat option)
elitea agent chat

# Chat with a specific local agent
elitea agent chat .elitea/agents/my-agent.agent.md

# Chat with a platform agent
elitea agent chat my-agent-name
```

### Running an Agent Non-Interactively

```bash
elitea agent run .elitea/agents/pr-impact-analyzer.agent.md --dir . 'Analyze PR 123'
```

### Direct Chat Mode (No Agent)

You can chat directly with the LLM without any agent configuration:

```bash
elitea agent chat
# Select option 1: "Direct chat with model (no agent)"
```

This is useful for quick interactions or for testing without setting up an agent.

### Chat Commands

| Command | Description |
|---------|-------------|
| `/help` | Show all available commands |
| `/model` | Switch to a different model (preserves chat history) |
| `/add_mcp` | Add an MCP server from your local `mcp.json` (preserves chat history) |
| `/add_toolkit` | Add a toolkit from `$ELITEA_DIR/tools` (default `.elitea/tools`; preserves chat history) |
| `/clear` | Clear conversation history |
| `/history` | Show conversation history |
| `/save` | Save conversation to file |
| `exit` | End conversation |

### Enhanced Input Features

The chat interface includes readline-based input enhancements:

| Feature | Key/Action |
|---------|------------|
| **Tab completion** | Press `Tab` to autocomplete commands (e.g., `/mo` → `/model`) |
| **Command history** | `↑` / `↓` arrows to navigate through previous messages |
| **Cursor movement** | `←` / `→` arrows to move within the current line |
| **Start of line** | `Ctrl+A` jumps to the beginning of the line |
| **End of line** | `Ctrl+E` jumps to the end of the line |
| **Delete word** | `Ctrl+W` deletes the word before the cursor |
| **Clear line** | `Ctrl+U` clears from the cursor to the beginning of the line |

### Dynamic Model Switching

Use `/model` to switch models on the fly:

```text
> /model

🔧 Select a model:

#    Model              Type
1    gpt-4o             openai
2    gpt-4o-mini        openai
3    claude-3-sonnet    anthropic

Select model number: 1

✓ Selected: gpt-4o
╭──────────────────────────────────────────────────────────────╮
│ ℹ Model switched to gpt-4o. Agent state reset, chat history  │
│ preserved.                                                    │
╰──────────────────────────────────────────────────────────────╯
```

### Adding MCP Servers Dynamically

Use `/add_mcp` to add MCP servers during a chat session. Servers are loaded from your local `mcp.json` file (typically `.elitea/mcp.json`):

```text
> /add_mcp

🔌 Select an MCP server to add:

#    Server       Type     Command/URL
1    playwright   stdio    npx @playwright/mcp@latest
2    filesystem   stdio    npx @anthropic/mcp-fs

Select MCP server number: 1

✓ Selected: playwright
╭──────────────────────────────────────────────────────────────╮
│ ℹ Added MCP: playwright. Agent state reset, chat history     │
│ preserved.                                                    │
╰──────────────────────────────────────────────────────────────╯
```

### Adding Toolkits Dynamically

Use `/add_toolkit` to add toolkits from your `$ELITEA_DIR/tools` directory (default: `.elitea/tools`):

```text
> /add_toolkit

🧰 Select a toolkit to add:

#    Toolkit    Type    File
1    jira       jira    jira-config.json
2    github     github  github-config.json

Select toolkit number: 1

✓ Selected: jira
╭──────────────────────────────────────────────────────────────╮
│ ℹ Added toolkit: jira. Agent state reset, chat history       │
│ preserved.                                                    │
╰──────────────────────────────────────────────────────────────╯
```

## Using the SDK with Streamlit for Local Development

1. Make sure Streamlit is installed (it is included in the `dev` extra):

    ```bash
    pip install streamlit
    ```

2. Run the Streamlit app:

    ```bash
    streamlit run elitea_local.py
    ```

> **Note:** If Streamlit throws an error related to **pytorch**, add the `--server.fileWatcherType none` argument. Streamlit sometimes tries to index **pytorch** modules, which are C modules, and this raises an exception.

Example launch configuration for Streamlit. Make sure to set the correct paths to your `.env` file and to `streamlit`.

![Launch configuration example](docs/readme_imgs/launch_config.png "Launch configuration")

## Streamlit Web Application

The SDK includes a Streamlit web application (`elitea_local.py`) with a user-friendly interface for working with EliteA agents.

### Key Features

- **Agent Management**: Load and interact with agents created in the EliteA Platform
- **Authentication**: Connect to your EliteA deployment using your credentials
- **Chat Interface**: Chat with your agents
- **Toolkit Integration**: Add and configure toolkits for your agents
- **Session Management**: Maintain conversation history and thread state

### Using the Web Application

1. **Authentication**
   - Open the "EliteA Settings" tab in the sidebar.
   - Enter your deployment URL, API key and project ID.
   - Click "Login" to authenticate with the EliteA Platform.

2. **Loading an Agent**
   - After authentication, a list of available agents appears.
   - Select an agent from the dropdown menu.
   - Specify a version name (default: `latest`).
   - Optionally, select an agent type and add custom tools.
   - Click "Load Agent" to initialize the agent.

3. **Interacting with the Agent**
   - Use the chat input at the bottom of the screen to send messages.
   - The agent's responses appear in the chat window.
   - Your conversation history is kept until you clear it.

4. **Clearing Data**
   - "Clear Chat" resets the conversation history.
   - "Clear Config" resets toolkit configurations.

## Using Elitea Toolkits and Tools with Streamlit for Local Development

Toolkits are part of the SDK (`elitea_sdk/tools`), so you can use them in your local development environment. To debug them, use `elitea_local.py`. It lets you interact with your agents and toolkits and set breakpoints in the code of the corresponding tool.

### Example: Debugging an Agent with Streamlit

This example debugs the user's agent called `Questionnaire`, which uses the `Confluence` toolkit and its `get_pages_with_label` method.

**Prerequisites**

- Set the correct variables in your `.env` file.
- Set breakpoints in the `get_pages_with_label` method in `elitea_sdk/tools/confluence/api_wrapper.py`.

**Steps**

1. Run the Streamlit app (in debug mode):

    ```bash
    streamlit run elitea_local.py
    ```

2. Log in with your credentials (populated from the `.env` file):
   - Enter your deployment URL, API key and, optionally, project ID.
   - Click "Login" to authenticate with the EliteA Platform.

   ![login](docs/readme_imgs/login.png "login")

3. Select the `Questionnaire` agent.

   ![agent_selection](docs/readme_imgs/agent_selection.png "agent_selection")

4. Query the agent with the required prompt:

   ```text
   get pages with label `ai-mb`
   ```

5. Debug the agent's code:
   - The Streamlit app calls the `get_pages_with_label` method of the `Confluence` toolkit.
   - Execution stops at the breakpoint you set in `elitea_sdk/tools/confluence/api_wrapper.py`.
   - You can inspect variables, step through the code and analyze the flow of execution.

   ![debugging](docs/readme_imgs/debugging.png "debugging")

## How to Create a New Toolkit

A toolkit is a collection of pre-built tools that simplify building AI agents. Toolkits provide the APIs and data connectors needed to work with external services and systems.

First, decide on the toolkit's capabilities so you can design the required tools and their argument schemas. For example, the TestRail toolkit offers:

- `get_test_cases`: Retrieve test cases from TestRail
- `get_test_runs`: Retrieve test runs from TestRail
- `get_test_plans`: Retrieve test plans from TestRail
- `create_test_case`: Create a new test case in TestRail
- and so on

### 1. Create the toolkit package

Create a new package under `elitea_sdk/tools/` for your toolkit, for example `elitea_sdk/tools/mytoolkit/`.

### 2. Implement the API wrapper

Create an `api_wrapper.py` file in your toolkit directory. This file should:

- Define a config class that subclasses `BaseToolApiWrapper`.
- Implement a method for each tool or action.
- Provide a `get_available_tools()` method that returns each tool's metadata and argument schema.

Notes:

- Define argument schemas with Pydantic models. This validates the input parameters of each tool.
- Keep tool descriptions clear and concise. The LLM uses them to decide on the tool execution chain.
- Define the input parameters of each tool clearly, and say whether each is required or optional. The LLM uses them to generate the correct input. See the [Pydantic docs](https://docs.pydantic.dev/2.2/migration/#required-optional-and-nullable-fields) if needed.

**Example:**

```python
# elitea_sdk/tools/mytoolkit/api_wrapper.py
from ...elitea_base import BaseToolApiWrapper
from pydantic import create_model, Field


class MyToolkitConfig(BaseToolApiWrapper):
    # Define config fields (e.g., API keys, endpoints)
    api_key: str

    def do_something(self, param1: str):
        """Perform an action with param1."""
        # Implement your logic here
        return {"result": f"Did something with {param1}"}

    def get_available_tools(self):
        return [
            {
                "name": "do_something",
                "ref": self.do_something,
                "description": self.do_something.__doc__,
                "args_schema": create_model(
                    "DoSomethingModel",
                    param1=(str, Field(description="Parameter 1")),
                ),
            }
        ]
```

### 3. Implement the toolkit configuration class

Create an `__init__.py` file in your toolkit directory. This file should:

- Define a `toolkit_config_schema()` static method for the toolkit's configuration. The UI uses it to render the toolkit configuration card.
- Implement a `get_tools(tool)` function that reads the toolkit's configuration parameters from the UI configuration.
- Implement a `get_toolkit()` class method that instantiates the tools.
- Return a list of tool instances via `get_tools()`.

**Example:**

```python
# elitea_sdk/tools/mytoolkit/__init__.py
from pydantic import BaseModel, Field, create_model
from langchain_core.tools import BaseToolkit, BaseTool
from .api_wrapper import MyToolkitConfig
from ...base.tool import BaseAction

name = "mytoolkit"


def get_tools(tool):
    return MyToolkit().get_toolkit(
        selected_tools=tool['settings'].get('selected_tools', []),
        url=tool['settings']['url'],
        password=tool['settings'].get('password', None),
        email=tool['settings'].get('email', None),
        toolkit_name=tool.get('toolkit_name')
    ).get_tools()


class MyToolkit(BaseToolkit):
    tools: list[BaseTool] = []

    @staticmethod
    def toolkit_config_schema() -> BaseModel:
        return create_model(
            name,
            url=(str, Field(title="Base URL", description="Base URL for the API")),
            email=(str, Field(title="Email", description="Email for authentication", default=None)),
            password=(str, Field(title="Password", description="Password for authentication", default=None)),
            selected_tools=(list[str], Field(title="Selected Tools", description="List of tools to enable", default=[])),
        )

    @classmethod
    def get_toolkit(cls, selected_tools=None, toolkit_name=None, **kwargs):
        config = MyToolkitConfig(**kwargs)

        available_tools = config.get_available_tools()
        tools = []
        for tool in available_tools:
            if selected_tools and tool["name"] not in selected_tools:
                continue
            tools.append(BaseAction(
                api_wrapper=config,
                name=tool["name"],
                description=tool["description"],
                args_schema=tool["args_schema"],
            ))
        return cls(tools=tools)

    def get_tools(self) -> list[BaseTool]:
        return self.tools
```

### 4. Register the toolkit in the SDK

Update `elitea_sdk/tools/__init__.py` to include your new toolkit:

```python
# elitea_sdk/tools/__init__.py

def get_tools(tools_list, elitea: 'EliteAClient', llm: 'LLMLikeObject', *args, **kwargs):
    ...
    # add your toolkit here with the proper type
    elif tool['type'] == 'mytoolkittype':
        tools.extend(get_mytoolkit(tool))


# add the toolkit's config schema
def get_toolkits():
    return [
        ...,
        MyToolkit.toolkit_config_schema(),
    ]
```

### 5. Test your toolkit

Use the Streamlit application (`elitea_local.py`) to load and interact with your toolkit:

- Log in to the platform.
- Open the `Toolkit testing` tab.
- Choose your toolkit from the dropdown menu.
- Adjust the configuration parameters as needed, then test the tools by sending queries to them.

> **Note:** Use `function mode` to test a specific tool.

![custom_toolkit_config](docs/readme_imgs/custom_toolkit_config.png "custom_toolkit_config")
![custom_toolkit_testing_interface](docs/readme_imgs/toolkit_testing_interface.png "custom_toolkit_testing_interface")

## Testing

### Unit and integration tests

Install the `dev` extra, plus `pytest-timeout` if it isn't installed. Then run:

```bash
python -m pytest tests/ \
  --ignore=tests/runtime/test_elitea_llm.py \
  --ignore=tests/runtime/langchain/document_loaders \
  --ignore=tests/tools/index \
  --timeout=60 --timeout-method=signal
```

A plain `pytest` run uses `tests` as its `testpaths`.

### End-to-end toolkit pipeline tests

E2E toolkit tests live in `.elitea/tests/test_pipelines`:

```bash
cd .elitea/tests/test_pipelines

# Run a test case against the platform
./run_test.sh --all suites/ado ADO01

# Run a test case locally
./run_test.sh --local suites/ado ADO01

# Run several suites
./run_all_suites.sh ado github
```

## Docker

`docker-compose.yml` defines the `elitea-sdk` and `pgvector-db` services:

```bash
docker compose up
```

By default the container runs `run_all_suites.sh --local suites/github`. Override the command with the `DOCKER_COMMAND` environment variable:

```bash
DOCKER_COMMAND="./run_all_suites.sh --local suites/ado" docker compose up
```

<!-- TODO: Mutation testing (docker-compose.mutation.yml, Dockerfile.mutation-worker, cosmic-ray) is present in the repository, but its configuration files were not confirmed on main. Document usage once verified. -->

## Building the Package

```bash
python setup.py generate_docs
python -m build
```

`generate_docs` is a custom build hook defined in `setup.py`.

## Documentation

- [CLI Guide](docs/cli/CLI_GUIDE.md)
- [CLI Quick Reference](docs/cli/CLI_QUICKREF.md)
- [Agent CLI Guide](docs/cli/AGENT_CLI_GUIDE.md)
- [Tools documentation](docs/tools/)
- [Guides](docs/guides/)
- [CLI module README](elitea_sdk/cli/README.md)
- [Community module README](elitea_sdk/community/README.md)

## Contributing and CI

Contributions are welcome. Open an issue or pull request at <https://github.com/EliteaAI/elitea-sdk/issues>. GitHub Actions workflows in `.github/workflows` cover:

- Pull request verification
- Publishing to PyPI
- Docker image build and push
- Dependabot dependency updates

Before opening a pull request, run the tests described in [Testing](#testing).

## License

Distributed under the Apache License 2.0 (`Apache-2.0`).
