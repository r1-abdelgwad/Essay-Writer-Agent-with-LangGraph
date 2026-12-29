# Essay Writer Agent with LangGraph

An AI agent that writes an essay, critiques it, researches the gaps and revises it. Built with LangGraph, Google Gemini and Tavily Search.

## How it works

```mermaid
graph TD
    A([Start]) --> B[planner]
    B --> C[research_plan]
    C --> D[generate]
    D -->|revisions left| E[reflect]
    D -->|limit reached| F([End])
    E --> G[research_critique]
    G --> D
```

| Node | Role |
|---|---|
| `planner` | Creates an outline for the topic |
| `research_plan` | Generates up to 3 search queries and collects results from Tavily |
| `generate` | Writes the draft, or revises it using the critique |
| `reflect` | Grades the draft and suggests improvements |
| `research_critique` | Searches for information needed to address the critique |

## Tech stack

- [LangGraph](https://github.com/langchain-ai/langgraph) for the agent workflow and in-memory checkpointing
- Google Gemini (`gemini-3.5-flash-lite`) through `langchain-google-genai`
- [Tavily](https://tavily.com) for web search
- Pydantic for structured output

## Getting started

The notebook is written for **Google Colab**.

1. Open `Essay_Writer_agent_with_Langgragh.ipynb` in Colab.
2. Add these keys under **Secrets** (key icon in the sidebar) and enable notebook access:

   | Secret name | Purpose |
   |---|---|
   | `GIMINI_API_KEY` | Gemini model (spelled this way in the code) |
   | `TAVILY_API_KEY` | Web search |
   | `GROQ_API_KEY` | Read by the setup cell; Groq is an optional, commented-out model |

3. Select **Runtime → Run all**.

## Usage

Change the topic and the number of revisions:

```python
thread = {"configurable": {"thread_id": "1"}}

for step in graph.stream({
    "task": "what is the importance of the agents ?",
    "max_revisions": 2,
    "revision_number": 1,
    "content": []
}, thread):
    print(step)
```

Show the final essay:

```python
from IPython.display import Markdown, display

display(Markdown(graph.get_state(thread).values["draft"]))
```

