# Architecture

This document describes the architecture of the Engineering Team multi-agent project. It's written for a senior engineer and includes component and sequence diagrams (Mermaid) plus notes on dataflow, responsibilities, and integration points.

## Goals

- Explain the major components and responsibilities.
- Show how data flows through the crew pipeline (design → implementation → frontend → tests).
- Provide a Mermaid component diagram and a sequence diagram for onboarding and quick reasoning.

---

## Component overview

Components:

- Runner (`src/engineering_team/main.py`)
  - Composes inputs and kicks off the Crew.
  - Responsible for wiring runtime options (module_name, class_name, requirements).

- Crew (`src/engineering_team/crew.py`)
  - Builds agents, tasks and assembles the sequential process.
  - Configures agent roles and code execution settings (safe execution, sandboxing).

- Config (`src/engineering_team/config/*.yaml`)
  - `agents.yaml`: agent backstories, goals, and LLM/instruction settings.
  - `tasks.yaml`: task definitions for design/code/frontend/test phases.

- Tools (`src/engineering_team/tools/custom_tool.py`)
  - Custom tool scaffolding that agents can call for helper operations.

- Generated artifacts (`example_output_*/`)
  - `accounts.py`: produced backend module (Account class and helpers).
  - `app.py`: simple Gradio frontend that exercises the backend API.
  - `test_accounts.py`: unit tests corresponding to generated backend.

- Knowledge store (`knowledge/user_preference.txt`)
  - Priming information or user preferences used by agents.

---

## Dataflow and sequence (high-level)

```mermaid
sequenceDiagram
    participant User
    participant Runner as Runner (main.run)
    participant Crew
    participant DesignAgent as Engineering Lead
    participant BackendAgent as Backend Engineer
    participant FrontendAgent as Frontend Engineer
    participant TestAgent as Test Engineer
    participant Sandbox as Safe Exec
    User->>Runner: provide requirements, module_name, class_name
    Runner->>Crew: kickoff(inputs)
    Crew->>DesignAgent: design_task(inputs)
    DesignAgent-->>Crew: design_doc (module API, types)
    Crew->>BackendAgent: code_task(design_doc)
    BackendAgent->>Sandbox: run unit checks (optional)
    Sandbox-->>BackendAgent: execution feedback
    BackendAgent-->>Crew: accounts.py (module)
    Crew->>FrontendAgent: frontend_task(accounts.py)
    FrontendAgent-->>Crew: app.py (gradio UI)
    Crew->>TestAgent: test_task(accounts.py)
    TestAgent-->>Sandbox: run tests
    Sandbox-->>TestAgent: test results
    TestAgent-->>Crew: test_accounts.py
    Crew-->>Runner: assembled artifacts (module, app, tests)
    Runner-->>User: artifacts ready
```
```

---

## Component diagram

```mermaid
graph TD
  subgraph Repo
    MAIN[main.run]
    CREW[EngineeringTeam (crew.py)]
    CONFIG[config/*.yaml]
    TOOLS[tools/custom_tool.py]
    KNOW[knowledge/user_preference.txt]
    EXAMPLES[example_output_*]
  end

  MAIN --> CREW
  CREW --> CONFIG
  CREW --> TOOLS
  CREW --> SANDBOX[Safe Execution (sandbox/Docker)]
  CREW --> EXAMPLES
  CREW --> KNOW
```
```

---

## Integration and extension points

- To change behavior: edit `src/engineering_team/config/tasks.yaml` and `agents.yaml`.
- To add helper functions available to agents: implement and register tools in `src/engineering_team/tools/`.
- To change execution mode: update `crew.py` where agents are configured with `allow_code_execution` and `code_execution_mode`.

## Operational notes

- Example outputs demonstrate variability in generated API; pick or canonicalize one example when adding CI.
- Tests in the `example_output_*` folders are small and self-contained; they can be reused as fixtures for CI.

## Appendix: Quick checklist for standardizing the repo

- [ ] Pick canonical API and update configs/tasks.
- [ ] Move canonical example to `src/` or `tests/` for CI.
- [ ] Add GH Actions to run tests in a safe sandbox.


---

End of document.
