# LangGraph Learning & Practice

This repository contains my hands-on learning and experimentation with LangGraph, LangChain, and Large Language Model (LLM) workflows.

## Overview

LangGraph is a framework for building stateful, multi-step AI applications using graph-based workflows.

In this project, I explored:

- Graph-based workflow design
- State management
- Nodes and edges
- Conditional routing
- Multi-step execution flows
- Agent orchestration
- Memory handling
- Integration with LLMs

---

## Technologies Used

- Python
- LangGraph
- LangChain
- Google Gemini / OpenAI
- Jupyter Notebook

---

## Concepts Learned

### State Management

Managing shared state across workflow nodes.

### Nodes

Each node performs a specific task in the workflow.

### Edges

Edges define how execution moves between nodes.

### Conditional Routing

Dynamic decision-making based on workflow state.

### Memory

Maintaining context across multiple interactions.

### Agent Workflows

Building intelligent systems capable of planning and executing tasks.

---

## Project Workflow

```text
START
  │
  ▼
Node A
  │
  ▼
Node B
  │
  ▼
Decision Node
 ├── Path 1
 └── Path 2
  │
  ▼
 END
```

---

## Installation

```bash
pip install -r requirements.txt
```

---

## Environment Variables

Create a `.env` file:

```env
GOOGLE_API_KEY=your_api_key
```

---

## Run

Open the notebook:

```bash
langgraph.ipynb
```

Run all cells to explore the workflow.

---

## Learning Outcomes

Through this project I learned:

- How LangGraph differs from LangChain
- How graph-based execution works
- How to create stateful workflows
- How routing decisions are implemented
- How memory is maintained across steps
- How agents can be orchestrated using graphs

---

## Author

Meghana Ravalkol