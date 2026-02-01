---
name: eva.implement
description: "Execute plan tasks and update plan."
agent: agent
argument-hint: "Provide the plan file path and task IDs or new requirements."
---

## 1. Purpose
- Execute tasks from a plan file (e.g., `pyspark_project_template.plan.md`).
- Update the plan with task status and other metadata.
- Commit changes when necessary after task completion.


## 2. Inputs
- **source_file**: Path to the plan markdown (required).
- **task_ids**: Specific task IDs to execute (optional; defaults to next available tasks).
- **update**: New requirements to merge into the plan (optional).
- **new_inputs**: Dictionary of inputs to merge into the plan's `inputs` (optional).


## 3. Workflow (MUST FOLLOW)
1. **Understand Plan**: Read the `source_file`'s frontmatter, tasks, dependencies, and outputs.
2. **Select Tasks**: Choose the next "Not Started" task that has all dependencies met, or use `task_ids` if provided.
3. **Gather Context**: Before execution, review the `Outputs` column for all dependency tasks. Use the listed artifacts (e.g., file paths, class names) as direct inputs for the current task.
   - Always reuse code from the artifacts of dependency tasks as much as possible, rather than creating new code. All tasks are for the same project and codebase, so ensure continuity and integration.
4. **Execute Task**:
   - **Regular Task**: Perform file creation, edits, or terminal commands.
   - **[USER ACTION] Task**: If `inputs` are available, complete the task. Otherwise, ask the user for the missing information.
   - **[SPIKE] Task**: Generate the `output_file` with analysis and recommendations. Update `assumptions` and `inputs` in the plan based on the spike's findings.
5. **Verify and Refine**:
   - After execution, check the result against the task's `Verification` rule.
   - If any code was changed, MUST run the test suite with coverage; this is mandatory, not optional.
   - If any test or coverage threshold fails, MUST refine the code and repeat execution and testing until all tests pass, coverage is sufficient, and the verification rule is satisfied.
6. **Update Plan**:
   - Update the task status (e.g., 🟢 Completed, 🔴 Blocked) directly on the task.
   - If the actual output (e.g., file paths, function names) differs from the `Outputs` column in the plan, update the plan to reflect the actual artifacts created.
   - Record changes in the timestamped `*.changes.md` file per `#Instruction:change-history`. If the execution is triggered by a user update, the entry should be "By: user" and the `OriginalRequest` should contain the user's verbatim update.
7. **Commit Changes**:
   - Propose a commit message to the user based on `#Instruction:git_commit`.
8. **Iterate**: Repeat for the next task.


## 4. Constraints & Rules
- Follow relevant code instructions for any code generation.
- All plan updates must reference `@prop:eva_plan`.
- All outputs must reference `#Instruction:git_commit`.
- Spike outputs are saved in the same directory as the plan.
- Maintain change history in the separate `*.changes.md` file per `#Instruction:change-history`.
- Change entries MUST be prepended deterministically (reverse-chronological). Insert new entries at the top (right after the optional `#`), never appended.