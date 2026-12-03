# Kilo Multi-Agent Workflow

![License](https://img.shields.io/badge/license-MIT-blue)
![Kilo CLI](https://img.shields.io/badge/Kilo%20CLI-7.8.40-orange)
![Platform](https://img.shields.io/badge/tested%20on-Windows%2011-blue)
![Status](https://img.shields.io/badge/status-experimental-yellow)

A structured, model-independent multi-agent development workflow for Kilo CLI, combining role-based permissions, manual agent transitions, operational autonomy, and strict quality gates.

## Why this project?

AI coding agents are powerful, but giving them unrestricted autonomy introduces several problems:

- Unauthorized architectural decisions.
- Unnecessary refactoring and scope expansion.
- Agents approving their own work.
- Tasks marked as completed without functional verification.
- Accumulated permissions allowing unintended operations.
- Unnecessary repetition of analysis across agents.

This project addresses these problems by separating implementation, planning, review, and technical validation into four distinct roles.

The goal is not to eliminate human supervision. It is to reduce unnecessary supervision while keeping consequential decisions under human control.

## Core philosophy

**Operational autonomy. Human-controlled decisions. Evidence-based completion.**

Agents should independently execute authorized work, resolve ordinary implementation problems, and perform verification.

Architectural changes, security decisions, business requirements, and substantial scope changes remain under user control.

## Workflow

```mermaid
flowchart TD
    U[User] --> P[Planner]
    P --> C[Code]
    C --> A[Ask]
    A --> D[Debug]
    D --> R[Planner: Final Decision]
    R -->|Quality gates passed| F[Completed]
    R -->|Corrections required| C
    R -->|Blocked or major decision| U
```

Every transition is performed manually by the user.

The agents do not automatically invoke each other.

### Agent responsibilities

| Agent | Responsibility | Output |
| --- | --- | --- |
| `planner` | Planning, coordination, architectural consistency and final decision | PLAN.md |
| `code` | Implementation and test development | IMPLEMENTATION.md |
| `ask` | Independent critical review and evaluation of decisions | REVIEW.md |
| `debug` | Technical validation, testing and bug investigation | VALIDATION.md |

All agents share a workflow state file: `STATE.md`.

## Two layers of control

The workflow separates technical permissions from procedural authorization.

### Technical layer — kilo.jsonc

Controls which tools and file operations each agent is permitted to use.

### Procedural layer — AGENTS.md

Defines agent responsibilities, task boundaries, decision-making authority, acceptance criteria, and workflow transitions.

Automatic tool approval does not constitute architectural approval or task completion.

## Permission model

| Operation | planner | code | ask | debug |
| --- | --- | --- | --- | --- |
| Read project files | Allow | Allow | Allow | Allow |
| Modify source code | Deny | Allow | Deny | Deny |
| Write own report | Allow | Allow | Allow | Allow |
| Write other reports | Deny | Deny | Deny | Deny |
| Update workflow state | Allow | Allow | Allow | Allow |
| Execute terminal commands | Ask | Ask | Ask | Ask |
| Modify AGENTS.md | Deny | Deny | Deny | Deny |
| Launch subagents | Deny | Deny | Deny | Deny |

This table describes the intended configuration. See the validation report for the specific operations that have been experimentally verified.

## Repository structure

```text
kilo-multi-agent-workflow/
├── config/
│   ├── global.kilo.jsonc
│   └── project.kilo.jsonc
├── docs/
│   ├── TROUBLESHOOTING.md
│   └── VALIDATION.md
├── AGENTS.md
├── README.md
└── LICENSE
```

## Getting started

### 1. Prerequisites

- Kilo CLI installed.
- An existing development project or a disposable test project.
- Access to compatible AI models.

This workflow does not require a specific model provider, programming language, framework, or Git repository.

### 2. Clone this repository

```bash
git clone https://github.com/leosalazar97/kilo-multi-agent-workflow.git
cd kilo-multi-agent-workflow
```

### 3. Configure global permissions

Back up your existing global Kilo configuration.

On Windows, the configuration was located at:

```text
%USERPROFILE%\.config\kilo\kilo.jsonc
```

Review [config/global.kilo.jsonc](config/global.kilo.jsonc) and merge or apply its permission settings to your global configuration.

Do not overwrite existing provider settings or credentials unintentionally.

The provided configuration uses restrictive defaults:

- File reading and searching are allowed.
- File modifications and terminal commands require authorization by default.
- Automatic subagent execution is disabled.

Changes to global permissions affect other projects.

### 4. Configure project permissions

Copy the contents of [config/project.kilo.jsonc](config/project.kilo.jsonc) into a file named `kilo.jsonc` in your project root.

If your project already contains a Kilo configuration, merge the relevant settings instead of overwriting unrelated configuration.

The project configuration defines the four agent roles and their individual permissions.

It also introduces a custom primary agent named `planner` to avoid the report-writing restriction observed with the built-in `plan` agent.

### 5. Install the operating protocol

Copy [AGENTS.md](AGENTS.md) into your project root.

Your project should now contain:

```text
your-project/
├── AGENTS.md
├── kilo.jsonc
└── ...existing project files
```

The coordination files are created during workflow initialization:

```text
.agent/
├── STATE.md
├── PLAN.md
├── IMPLEMENTATION.md
├── REVIEW.md
└── VALIDATION.md
```

If Git is available, consider excluding `.agent/` from version control because it contains temporary workflow state and implementation reports.

### 6. Restart Kilo

Restart Kilo to load the configuration.

Use the manual agent selector to switch between:

- planner
- code
- ask
- debug

Model selection remains independent of the workflow configuration.

### 7. Validate permissions

Before using the workflow on an important project, reproduce the permission tests described in [docs/VALIDATION.md](docs/VALIDATION.md).

A disposable project is recommended for initial verification.

Do not assume that configuration syntax alone proves effective permission enforcement.

## Starting your first task

Select the `planner` agent and provide an initial instruction:

```text
Read AGENTS.md and follow the operating protocol.

Inspect the project and initialize the coordination files
if necessary.

Task:
[Describe the task here]

Define the implementation plan, authorized scope,
acceptance criteria, and required verification.

Make ordinary planning decisions autonomously.

Request user approval only for consequential decisions
that have not already been authorized.

Do not modify source code.

Complete your report and hand off to the next agent.
```

Follow the next-agent instruction recorded in `.agent/STATE.md`.

Each agent completes its assigned phase, writes its report, updates the shared state, and stops.

## Quality gates

A task is not completed merely because the implementation exists or static analysis passes.

Required verification uses explicit statuses:

| Status | Meaning |
| --- | --- |
| PASS | Actually executed and successful |
| FAIL | Actually executed and unsuccessful |
| NOT_RUN | Applicable but not executed |
| BLOCKED | Missing prerequisite |
| N/A | Genuinely not applicable |

Mandatory checks marked FAIL, NOT_RUN, or BLOCKED prevent task completion.

The workflow supports up to three corrective cycles before requiring user intervention.

See [AGENTS.md](AGENTS.md) for the complete Definition of Done.

## Problems addressed

The configuration and operating protocol were developed after encountering real issues with:

- Persistent global command approvals.
- Built-in planning agent write restrictions.
- Permission path matching on Windows.
- Agents reporting previous tool results as newly executed operations.
- Incorrect completion of partially validated tasks.
- Confusion between automatic tool approval and architectural authorization.

Detailed explanations and verified workarounds are available in [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md).

## Tested environment

| Component | Version or configuration |
| --- | --- |
| Operating system | Windows 11 |
| Kilo CLI | 7.8.40 |
| Shell | PowerShell |
| Configuration | JSONC |
| Agent transitions | Manual |

The permission smoke tests confirmed:

- Dedicated report writing for all four agents.
- Selected unauthorized file operations are blocked.
- Terminal authorization is required in the tested scenario.
- The custom `planner` agent can write its execution plan.

The complete revised workflow and all permission combinations have not yet been exhaustively validated.

See [docs/VALIDATION.md](docs/VALIDATION.md) for the full results and remaining tests.

## Limitations and security

This project is experimental.

It provides procedural safeguards and role-based tool restrictions, not a complete security sandbox.

Authorized shell commands may bypass native file-edit restrictions. Agents may also misinterpret instructions or produce inaccurate reports.

Always review consequential operations and validate permissions after configuration changes or Kilo updates.

Compatibility with other operating systems and Kilo versions has not yet been verified.

## Contributing

Contributions are welcome, especially:

- Reproducible permission tests.
- Linux and macOS compatibility reports.
- Compatibility testing with other Kilo versions.
- Improvements to workflow reliability.
- Clearer documentation and troubleshooting guides.

When reporting a problem, include the Kilo version, operating system, relevant configuration, expected behavior, and observed tool output.

Never include API keys, credentials, or sensitive project information.

## References

- [Kilo documentation](https://kilo.ai/docs)
- [Kilo GitHub repository](https://github.com/Kilo-Org/kilocode)
- [Kilo configuration schema](https://app.kilo.ai/config.json)
- [Related planning agent permission issue](https://github.com/Kilo-Org/kilocode/issues/13581)

## License

This project is licensed under the [MIT License](LICENSE).

This is an independent community project and is not officially affiliated with Kilo.