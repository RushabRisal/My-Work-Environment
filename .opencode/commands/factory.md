---
description: Start a new software factory job and delegate its execution to the orchestrator.
agent: orchestrator
---


# Software Factory — New Job

You are initiating a new software development job.

## User Request

$ARGUMENTS

## Instructions

1. Read the user's feature request carefully.
2. Preserve the original intent and requirements.
3. Pass the complete feature request to the orchestrator.
4. Ask the orchestrator to initialize and manage the factory workflow.
5. Do not implement the feature yourself.
6. Do not independently invoke development or review subagents.

## Expected Outcome

The orchestrator must:
- Initialize a unique job ID.
- Create the required job workspace.
- Follow the procedures defined in the `factory` skill.
- Coordinate the appropriate subagents.
- Report the final job status and any outstanding issues.

Start the factory workflow now.
