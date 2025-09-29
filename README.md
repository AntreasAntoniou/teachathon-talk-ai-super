# AI Superpowers: A Strategic Framework for High-Velocity Research

## Overview

This repository contains the materials for the **AI Superpowers** talk. It provides a strategic framework for using Generative AI to accelerate research prototyping while simultaneously improving code quality, documentation, and testing.

The superpower isn't just speed; it's a sustainable, high-quality development loop that breaks the classic trade-off between moving quickly and building robust, well-documented projects.

## The Core Idea: The AI-Accelerated Development Loop

The heart of this framework is a structured, 6-step iterative loop that integrates an AI assistant as a core partner at every stage:

1.  **Plan:** Discuss the goal with the AI, document the plan, and write failing tests to define success upfront.
2.  **Implement & Fix:** Use the AI to generate code to pass the tests in a tight inner loop.
3.  **Review:** Conduct a rigorous `git diff` review as a human validation gate.
4.  **Document:** Capture the "why"—the trajectory and outcomes—as invaluable context for the next loop.
5.  **Demo & Critique:** Create visual demos to critique the results with the AI and find the next goal.
6.  **Evaluate & Repeat:** Assess the outcome and begin the loop again.

---

## How to Use This Repository

### 1. View the Interactive Presentation

The presentation is a self-contained web application. To run it locally:

```bash
# Navigate to the website directory
cd 15_codebases/teachathon-talk-ai-super/website

# Start the local server
python server.py
```
Now, open your web browser and go to `http://localhost:8000`.

### 2. Use the AI Persona (`.cursorrules`)

The `.cursorrules` file provides a pre-configured persona for an AI assistant like Cursor. When placed in the project root, it instructs the AI to follow the systematic, test-driven workflow detailed in the talk. This is the key to automating and enforcing the **AI-Accelerated Development Loop**.

### 3. Leverage the Context Engineering Toolkit

The `scripts/` directory contains Python tools to help you curate and provide high-quality context to your AI assistant:

-   `map_directory.py`: Generates a high-level, tree-like map of the repository structure.
-   `ingest_content.py`: Bundles the content of key local files into a single, context-rich text file.
-   `ingest_github_repo.py`: Clones a remote GitHub repository and bundles its content for analysis.

---

## The Three Pillars of the Framework

This workflow is built on three core pillars:

| Pillar                               | Description                                                                                                                                                                                            |
| :----------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1. Strategic Oracle Selection**    | Don't use a single generalist AI. Build a team of specialists (e.g., The Architect for planning, The Builder for coding, The Specialist for hard problems) and match the tool to the task.              |
| **2. The Art of Context Engineering** | Act as a **"Context Conductor,"** artfully composing the input for your AI. Blend the essential "melody" (core code, docs, tests) with high-value "harmony" (risky ideas, obscure papers) to drive breakthroughs. |
| **3. The Collaborative Hub**         | Use your IDE as a hub where the human is the **Strategist** and the AI is the **Implementer**. The `git diff` is not just for approval; it's the critical validation point for the implementation.         |

---

## Repository Structure

-   `slides/`: Markdown source for the presentation (`slides.md`) and high-level outline (`outline.md`).
-   `website/`: The self-contained, interactive web presentation and local server.
-   `tests/`: `pytest`-based checks to ensure the talk's narrative anchors stay intact.
-   `scripts/`: The Context Engineering toolkit.
-   `.cursorrules`: The AI assistant persona that codifies the development workflow.

## Case Study: LeRobot Hackathon

This framework was stress-tested in a 90-minute sprint during the LeRobot Hackathon. The project, which uses a multimodal LLM to generate rich, hierarchical instructions from robot videos, **won 7th place out of over 1000 international teams**.

## References

Content and concepts draw from the private `AI-assisted-development` repository, specifically modules on prompt engineering, `.cursorrules` design, and AI-assisted workflow phases.


