# LangChain Course

A practical, notebook-based course for learning how to build applications and agents with LangChain and LangGraph. The material progresses from core LLM concepts to tool use, conversation memory, multimodal messages, workflow state, runtime context, and multi-agent systems.

The notebooks are the course: open them in order, read the explanations, and run their code cells as you go. Some lessons call hosted model providers or external services and need API credentials; see [Environment variables](#environment-variables).

## Course contents

### 1. Introduction

| Lesson | Topics |
| --- | --- |
| [1.1 — Introduction](src/lang_chain_course/1-Introduction/1.1-Introduction.ipynb) | LangChain's role in an LLM application; chat models and messages; prompt templates; chains; document loading and splitting; embeddings, vector stores, retrievers, tools, and agents. |

### 2. Create an agent

| Lesson | Topics |
| --- | --- |
| [2.1 — Foundational models](src/lang_chain_course/2-Create-Agent/2.1_foundational_models.ipynb) | Foundation models, initializing and invoking models, model settings, providers, agents, and streamed output. |
| [2.2 — Prompting](src/lang_chain_course/2-Create-Agent/2.2_prompting.ipynb) | Basic and few-shot prompting, structured prompts, and structured output. |
| [2.3 — Tools](src/lang_chain_course/2-Create-Agent/2.3_tools.ipynb) | Defining tools as functions, writing useful tool descriptions, and connecting tools to an agent. |
| [2.4 — Web search](src/lang_chain_course/2-Create-Agent/2.4_web_search.ipynb) | Giving an agent access to current web information with Tavily search. |
| [2.5 — Memory](src/lang_chain_course/2-Create-Agent/2.5_memory.ipynb) | Using conversation history so an assistant can respond to follow-up messages with context. |
| [2.6 — Multimodal messages](src/lang_chain_course/2-Create-Agent/2.6_multimodal_messages.ipynb) | Working with text, image, and audio inputs, depending on model capabilities. |
| [2.7 — Practical session: personal chef](src/lang_chain_course/2-Create-Agent/2.7_Practicle-Session-personal_chef.ipynb) | A practical agent-building session. |

### 3. Advanced agents

| Lesson | Topics |
| --- | --- |
| [3.1 — Runtime context](src/lang_chain_course/3-Advanced-Agent/3.1_runtime_context.ipynb) | Passing request-time information and dependencies, such as user or configuration details, into an agent and its tools. |
| [3.2 — State](src/lang_chain_course/3-Advanced-Agent/3.2_state.ipynb) | Reading and updating workflow state, including messages, user inputs, intermediate results, and tool outputs. |
| [3.3 — Multi-agent systems](src/lang_chain_course/3-Advanced-Agent/3.3_multi_agent.ipynb) | Coordinating specialized agents to research, analyze, write, and manage a larger task. |

## Getting started

### Requirements

- Python 3.13 or newer (the project declares `requires-python = ">=3.13"`)
- `pip` or [uv](https://docs.astral.sh/uv/)
- JupyterLab, installed with the project dependencies
- Provider credentials for lessons that make hosted model or search requests

### Install with `venv` and pip

From the repository root, create and activate a virtual environment, then install the dependencies:

```bash
python3.13 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### Install with uv

The project metadata and lockfile are managed with uv:

```bash
uv sync
```

### Launch the notebooks

Start JupyterLab from the repository root:

```bash
jupyter lab
```

Open the notebook you want from the Jupyter file browser. Begin with `src/lang_chain_course/1-Introduction/1.1-Introduction.ipynb`, then work through the numbered sections and lessons. Select the project virtual environment as the notebook kernel if Jupyter prompts you to choose one. Run cells from top to bottom; some later cells rely on variables or setup from earlier cells.

You can also open the `.ipynb` files in an editor with Jupyter notebook support.

## Environment variables

Several lessons may contact model providers or external APIs. Set the credentials required by the provider used in the notebook before running those cells. For example, OpenAI and Tavily integrations commonly use `OPENAI_API_KEY` and `TAVILY_API_KEY`; other provider integrations may need their own credentials or cloud configuration. Check each notebook for the specific provider and setup it uses.

You can put local credentials in a `.env` file at the repository root if the notebook loads it with `python-dotenv`, or export them in your shell before launching Jupyter. Keep real keys private: do not commit `.env` files or paste secrets into notebooks. If a key was accidentally committed, revoke it with its provider and replace it.

## Repository layout

```text
.
├── README.md
├── pyproject.toml          # package metadata and dependency declarations
├── requirements.txt        # pip dependency list
├── uv.lock                 # locked dependency resolution for uv
└── src/
    └── lang_chain_course/
        ├── 1-Introduction/
        │   ├── 1.1-Introduction.ipynb
        │   └── resources/  # diagrams used by the notebook
        ├── 2-Create-Agent/
        │   ├── 2.1_foundational_models.ipynb
        │   ├── ...
        │   └── resources/  # lesson images and media
        └── 3-Advanced-Agent/
            ├── 3.1_runtime_context.ipynb
            ├── 3.2_state.ipynb
            ├── 3.3_multi_agent.ipynb
            └── resources/
```

The `src/lang_chain_course/` directory organizes lesson notebooks and their supporting resources. The project also has a Python package scaffold; the primary learning interface is Jupyter, and the notebooks should be treated as the source of truth for lesson-specific setup and behavior.

## Dependencies

The dependency lists include Jupyter tooling and integrations for LangChain, LangGraph, and LangSmith, along with packages for OpenAI, Anthropic, Google, Tavily, MCP, PDFs, and audio-related examples. Not every package is needed by every notebook. The project uses broad minimum versions; `uv.lock` records a resolved environment for uv users.

## Suggested learning approach

1. Read the lesson explanation and inspect any diagrams before running code.
2. Run the notebook cells in order, changing prompts or inputs to see how the result changes.
3. Note which lessons make external requests so you can configure the required credentials first.
4. Treat model output as an experiment: results can vary by model, settings, provider updates, and input.
5. Revisit the advanced lessons after the agent-building section; runtime context, state, and memory solve related but distinct problems.

## Troubleshooting

- **The notebook kernel cannot import a package:** confirm that dependencies were installed in the same environment selected as the notebook kernel.
- **A request fails with an authentication error:** verify that the expected credential is present in the environment used to launch Jupyter, or that the notebook loads your local `.env` file.
- **A model or API name is unavailable:** check the provider and model configuration in that lesson; provider APIs and available models can change.
- **A lesson references a file:** keep the notebook in its repository location so its relative resource paths resolve correctly.
