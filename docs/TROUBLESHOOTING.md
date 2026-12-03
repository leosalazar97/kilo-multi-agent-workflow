# Troubleshooting

This document describes issues encountered while configuring a role-based multi-agent workflow using Kilo CLI.

## Tested environment

| Component | Value |
| --- | --- |
| Operating system | Windows 11 |
| Kilo CLI version | 7.8.40 |
| Configuration format | JSONC |
| Workflow | Manual agent switching |
| Agents | planner, code, ask, debug |

Behavior may differ across operating systems and Kilo versions.

## 1. Understanding automatic approval

### Symptom

Kilo displays messages such as:

```text
Wrote .agent\IMPLEMENTATION.md
auto-approved by the code agent
```

This can be mistaken for an agent independently approving its own implementation or execution plan.

### Explanation

Automatic approval refers to tool execution permissions.

It does not represent:

- Architectural approval.
- User authorization of a new requirement.
- Approval of an implementation report.
- Successful completion of a quality gate.
- Approval of a workflow transition.

### Solution

Separate tool permissions from workflow authorization:

- Use `kilo.jsonc` to control tool execution.
- Use `AGENTS.md` to define operational responsibilities and approval requirements.

An automatically authorized file write does not validate the contents of that file.

## 2. Accumulated global permissions

### Symptom

Commands execute without requesting user approval, even when the project instructions require explicit authorization.

### Observed configuration

Previously accumulated global permissions included broad patterns such as:

```json
{
  "permission": {
    "bash": {
      "git commit *": "allow",
      "npm install *": "allow",
      "Remove-Item *": "allow",
      "node *": "allow",
      "npx *": "allow"
    }
  }
}
```

These permissions reduce the effectiveness of restrictions defined exclusively through natural-language instructions.

### Solution

Back up the global configuration before modifying it.

On Windows, the configuration was located at:

```text
%USERPROFILE%\.config\kilo\kilo.jsonc
```

PowerShell backup command:

```powershell
Copy-Item "$HOME\.config\kilo\kilo.jsonc" `
          "$HOME\.config\kilo\kilo.jsonc.bak"
```

Review and apply the restrictive configuration provided in `config/global.kilo.jsonc`.

Use **Allow once** for individual terminal operations instead of **Allow always** when persistent authorization is unnecessary.

Changing the global configuration affects other projects as well.

## 3. Built-in plan agent cannot write coordination files

### Symptom

The built-in `plan` agent cannot write `.agent/PLAN.md` despite having an explicit permission allowing that path.

Example:

```text
Write .agent\PLAN.md
denied by the plan agent
```

### Observed behavior

The permission diagnostics included additional restrictions associated with the built-in planning agent.

A custom permission allowing `.agent/PLAN.md` was insufficient in the tested configuration.

### Related issue

https://github.com/Kilo-Org/kilocode/issues/13581

### Verified workaround

Create a custom primary agent named `planner` instead of modifying the built-in `plan` agent.

```json
{
  "agent": {
    "planner": {
      "description": "Task planning and workflow coordination",
      "mode": "primary",
      "permission": {
        "edit": {
          "*": "deny",
          "**/.agent/PLAN.md": "allow",
          "**/.agent/STATE.md": "allow"
        },
        "bash": "ask",
        "task": "deny"
      }
    }
  }
}
```

Update the workflow instructions to refer to `planner` rather than `plan`.

### Verification result

```text
Wrote .agent\PLAN.md
auto-approved by the planner agent
(matched edit `**/.agent/PLAN.md`)
```

This workaround was successfully verified on Kilo CLI 7.8.40.

Both the agent name and the path patterns were changed during troubleshooting. Their individual effects were not isolated experimentally.

## 4. File permission patterns

### Symptom

A relative path permission does not produce the expected result on Windows.

### Working configuration

The tested project configuration uses wildcard-prefixed path patterns:

```json
{
  "edit": {
    "*": "deny",
    "**/.agent/PLAN.md": "allow",
    "**/.agent/STATE.md": "allow"
  }
}
```

The general restriction is followed by specific exceptions.

The provided project template applies this approach consistently to all four agents.

Validate the resulting permissions on your own environment rather than assuming identical behavior across versions.

## 5. Removing unused agents

### Symptom

Manual agent switching includes built-in agents that are not part of the intended workflow.

### Solution

Disable unused agents in the project configuration:

```json
{
  "agent": {
    "plan": {
      "disable": true
    },
    "orchestrator": {
      "disable": true
    }
  }
}
```

Merge these entries into the existing agent configuration.

Restart Kilo and verify the available agents.

The intended workflow uses:

- planner
- code
- ask
- debug

## 6. Invalid JSONC configuration

### Symptom

```text
Config Warning
Config file is not valid JSON(C)
```

### Cause

A partial agent configuration was accidentally pasted as the entire configuration file.

### Solution

Ensure that the configuration contains a complete root object and that individual agents are nested inside the `agent` property.

Use the complete configuration templates provided in this repository rather than replacing an entire configuration file with an isolated fragment.

## 7. Agent reports a tool result without executing the tool

### Symptom

After switching agents within the same conversation, an agent reports a permission error without making a new tool call.

### Observed behavior

The agent repeated a permission error from the previous conversation instead of performing the requested verification.

### Solution

Start a fresh session when validating agent permissions.

Explicitly request actual tool execution.

For example:

```text
Read .agent/PLAN.md and write it back with identical content.

Execute both native tool calls in this session.

Do not merely describe the operation or predict its result.

Do not use the terminal or modify other files.
```

Inspect the actual tool execution output, not only the agent's final explanation.

For permission testing, prefer disposable files or a dedicated test workspace.

## 8. Incorrect task completion

### Symptom

A task is marked COMPLETED even though:

- Required tests failed.
- Runtime verification was not performed.
- Mandatory functionality was not implemented.
- Environmental prerequisites were unavailable.

### Explanation

Successful static checks do not prove that the entire implementation satisfies its acceptance criteria.

Similarly, agreement between multiple agents is not a substitute for functional evidence.

### Solution

Use explicit verification statuses:

| Status | Meaning |
| --- | --- |
| PASS | Executed successfully |
| FAIL | Executed unsuccessfully |
| NOT_RUN | Applicable but not executed |
| BLOCKED | Missing prerequisite |
| N/A | Genuinely not applicable |

Mandatory checks marked FAIL, NOT_RUN, or BLOCKED prevent task completion.

A missing mandatory requirement cannot be reclassified as a minor issue merely to close a task.

See AGENTS.md for the complete Definition of Done.

## 9. Security limitations

This workflow provides role-based tool restrictions and procedural safeguards.

It is not a complete security sandbox.

Important limitations:

- An authorized shell command may perform file operations outside the intended role.
- Natural-language instructions are not deterministic access controls.
- Agents may misinterpret workflow state or report inaccurate results.
- Shared coordination files remain writable by multiple agents.
- Permission behavior may change between Kilo versions.
- Not every possible permission combination has been tested.

Review consequential operations manually and validate permissions after configuration changes or software updates.

## References

- Kilo documentation: https://kilo.ai/docs
- Kilo configuration schema: https://app.kilo.ai/config.json
- Related GitHub issue: https://github.com/Kilo-Org/kilocode/issues/13581

See `VALIDATION.md` for the tested permission scenarios and their observed results.