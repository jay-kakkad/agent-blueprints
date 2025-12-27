# Agent Blueprints 🤖

![License](https://img.shields.io/badge/license-MIT-blue.svg) ![Status](https://img.shields.io/badge/status-active-success.svg) ![PRs](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)

**Agent Blueprints** is a curated registry of system prompts, persona architectures, and instruction sets for Large Language Models (LLMs). 

This repository treats prompts as **code**—version-controlled, modular, and designed for integration into AI applications, agents, or evaluation pipelines.

## 📂 Repository Structure

The repository is organized by function and complexity:

```
/agent-blueprints
├── /personas               # The "Who" (Complex identity definitions)
│   ├── /health-fitness     # e.g., Coach Silas, Nutritionist
│   ├── /coding             # e.g., Senior Architect, Code Reviewer
│   └── /creative           # e.g., Screenwriter, Ghostwriter
├── /tasks                  # The "What" (Specific, stateless capabilities)
│   ├── /summarization
│   ├── /data-extraction
│   └── /generation
├── /chains                 # The "How" (Multi-step workflows)
│   └── /reasoning-chain    # Chain-of-Thought templates
└── /tests                  # Example inputs and expected outputs for validation
```
