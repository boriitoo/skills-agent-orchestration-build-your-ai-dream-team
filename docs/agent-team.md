# Agent team

I will build Mona's Project Pulse dashboard with four custom agents orchestrated through GitHub Copilot CLI in a Codespace.

## Orchestrator

- **Target model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Coordinates the specialist agents, converts the Planner's work into ordered phases, assigns explicit file scopes, sequences or parallelizes tasks, and verifies the integrated dashboard.
- **Definition:** [`.github/agents/orchestrator.agent.md`](../.github/agents/orchestrator.agent.md)

## Planner

- **Target model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Researches the repository and requirements, identifies edge cases and dependencies, and produces a practical implementation plan with file assignments and validation expectations.
- **Definition:** [`.github/agents/planner.agent.md`](../.github/agents/planner.agent.md)

## Designer

- **Target model:** Gemini 3.7 Flash (copilot)
- **Responsibility:** Defines the dashboard's UI/UX, accessibility, responsive layout, visual hierarchy, project cards, status badges, and overall Project Pulse visual direction.
- **Definition:** [`.github/agents/designer.agent.md`](../.github/agents/designer.agent.md)

## Coder

- **Target model:** GPT-5.5 (copilot)
- **Responsibility:** Implements the planned dashboard code and runnable app support, follows repository patterns, and validates behavior and configuration.
- **Definition:** [`.github/agents/coder.agent.md`](../.github/agents/coder.agent.md)
