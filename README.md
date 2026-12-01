# LangChain Course

A hands-on learning repository for exploring LangChain and the components used to build applications with large language models (LLMs). Lessons are added as the course progresses.

## Course progress

### 1. Introduction

**Lesson:** [1.1 — Introduction](src/lang_chain_course/1-Introduction/1.1-Introduction.ipynb)

This lesson introduces LangChain, the problems it helps solve, and the main building blocks used in LLM applications. It is currently an explanatory notebook with diagrams; later lessons can add implementation examples and exercises.

Topics covered:

- **What LangChain is:** an open-source framework for connecting language models with data sources, APIs, tools, and application logic. LangChain is not itself an LLM.
- **Why use a framework:** LLM applications commonly need prompt and message formatting, document loading and processing, retrieval, tool/API integration, conversation history, multi-step workflows, and handling of errors and structured output. LangChain offers reusable components for these tasks.
- **Language models and chat models:** language models generate or process content; chat models work with conversational messages. The lesson introduces system, human, AI, and tool messages.
- **Prompt templates:** reusable prompts that accept variable values.
- **Chains and runnable sequences:** composing prompts, models, and output parsers into connected steps.
- **Document loaders:** reading data from sources such as PDFs, text files, websites, and databases.
- **Text splitters:** breaking large documents into smaller chunks for downstream indexing and retrieval.
- **Embeddings:** representing text as numerical vectors that capture aspects of its meaning.
- **Vector databases and retrievers:** storing vectors and finding relevant documents or chunks for a query. The lesson names FAISS, Chroma, Pinecone, Weaviate, and Qdrant as examples.
- **Tools and agents:** enabling a model-driven application to call external capabilities, such as web search, calculations, database queries, or APIs.
- **Example application:** a document question-answering assistant can retrieve relevant material from private PDFs and pass it to a model to help answer a question.

The lesson's central idea is that an LLM is one part of an application. LangChain helps connect it to the other parts needed to deliver useful behavior.

## Repository layout

```text
.
├── README.md
├── pyproject.toml
├── requirements.txt
└── src/
    └── lang_chain_course/
        ├── __init__.py
        └── 1-Introduction/
            ├── 1.1-Introduction.ipynb
            └── resources/
                ├── lang_chain_1.png
                └── lang_chain_2.png
```

The notebook is the course material. The Python package scaffold is present, but the current lesson does not yet provide a command-line course or executable application.

## Getting started

The project requires Python 3.13 or newer. Create and activate a virtual environment, then install the dependencies:

```bash
python3.13 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Alternatively, if you use [uv](https://docs.astral.sh/uv/), install the project dependencies from `pyproject.toml`:

```bash
uv sync
```

Start JupyterLab and open the lesson notebook:

```bash
jupyter lab
```

Then open `src/lang_chain_course/1-Introduction/1.1-Introduction.ipynb` in the JupyterLab file browser.

## Dependencies

The project configuration includes the LangChain ecosystem and notebook tooling. As lessons add code, these dependencies support integrations such as OpenAI, Anthropic, Google, Tavily, community document loaders, text splitters, MCP, LangGraph, LangSmith, PDF processing, and audio-related experiments. Not every dependency is used by the current introductory notebook.

If a future notebook calls a hosted model or external service, it may require provider credentials in environment variables. Configure credentials according to that lesson's instructions; never commit API keys or other secrets to the repository.

## Suggested learning path

1. Read the [introduction notebook](src/lang_chain_course/1-Introduction/1.1-Introduction.ipynb) to learn the vocabulary and overall architecture.
2. As the course grows, continue through the numbered lesson folders and notebooks.
3. Run code cells in order and record experiments or questions alongside the lesson material.

## Project configuration

- `pyproject.toml` defines the package metadata, Python requirement, dependencies, and build configuration.
- `requirements.txt` provides a pip-installable dependency list.
- `src/lang_chain_course/` contains the Python package and course lessons.
