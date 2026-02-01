---
agent: agent
name: eva.plan
description: Generate or update an iterative plan with clear modes (new, update, reevaluate, restartover), deterministic change history, and atomic, verifiable tasks.
argument-hint: Provide one of: 'requirement' (string)/'source_file' (plan path), 'update' (string), or 'start_over', or 'reevaluate'. See Node Overview.
---

## 1. Purpose
This workflow is for creating a detailed, iterative plan file where each task is a clear, unambiguous prompt for GitHub Copilot. It’s designed for a collaborative workflow where Copilot executes granular tasks and the user drives, reviews, and validates. No implementation is needed. Do not rely on chat history unless required.


## 2. Core Principles
- **Adopt Prototyping**: Treat the plan as iterative and adjustable. When a spike finishes or new inputs are provided/generated, reevaluate and update subsequent tasks, dependencies, and assumptions before proceeding.
- **Clarify Ambiguities**: Identify unclear requirements and present them as blocking questions or user-facing "[SPIKE]" tasks to get a decision.
- **No Hidden Context**: The plan is a dynamic markdown file, updated with task statuses as work progresses.
- **No Chat Dependencies**: Do not rely on chat history unless required; include all needed detail in the plan.
- **Incremental Development**: The result must have a testable Minimum Viable Product (MVP) and incrementally add features. Each iteration must deliver working, tested code.
- **Granular Development**: Reality must be broken down into the smallest possible concrete tasks. Each task should represent a single, logical step.
- **Prompt-based Tasks**: Each task description must be written as a direct, actionable prompt for an LLM. The prompt should be enclosed in quotes.
- **Verifiable Tasks**: Every task must have a clear, objective verification rule. For code generation, behavioral correctness MUST be validated by a separate test task.


## 3. Inputs
- **`requirement` (string, optional):** A direct, natural language description of the user’s goal.
- **`source_file` (path, optional):** The path to a markdown file to be generated or updated. Normally, this is attached as context.
- **`update` (string, optional):** Changes to apply to an existing plan, updated or requested in the file or provided by the user.
- **`start_over_requested` (bool, optional):** If true, discard all incomplete tasks and regenerate from completed tasks.


### Argument Hints:
- New: `requirement: "Create a PySpark project template...", source_file: ".../pyspark_project_template_plan.md", (no 'update', no 'start_over_requested')`.
- Reevaluate: `source_file: ".../pyspark_project_template_plan.md", update: "Switch logging to Serilog and add request tracing."`.
- Update (logs to change history): `source_file: ".../pyspark_project_template_plan.md", start_over: (not set)`.
- Restartover (Regenerate): `source_file: ".../pyspark_project_template_plan.md"`.

Inputs can be passed via chat or by editing the plan frontmatter in `source_file`. When `update` or inputs change, a `.changes.md` entry is required.


## 4. Output
A markdown output file MUST be generated or updated. The file has three main parts: Frontmatter, the Plan Body, and a separate Change History file.


### 4.1. Frontmatter
The frontmatter contains metadata about the plan.

| Key               | Description                                                                 | Example                                  |
|-------------------|-----------------------------------------------------------------------------|------------------------------------------|
| `requirement`     | The user’s full, original requirement.                                      | `Create a PySpark project template...`   |
| `status`          | A concise summary of the current requirement.                               | `A template for PySpark projects...`     |
| `status`          | The current status of the plan.                                             | `planning`                               |
| `created`         | The date the plan was created.                                              | `2025-01-20`                             |
| `updated`         | The date the plan was last updated.                                         | `2025-01-20`                             |
| `version`         | The version of the plan.                                                    | `1`                                      |
| `inputs`          | User-provided values for the plan.                                          | `project_path: "src/my_project"`         |
| `assumptions`     | Default values used if inputs are not provided.                             | `database: "PostgreSQL"`                 |
| `references`      | List of related documents.                                                  | `understanding_file: "doc/understanding.md"` |
| `spikes`          | A list of research tasks to resolve ambiguities.                            | `doc: "51"`                              |
| `change_history_path` | Absolute path to the change history file derived from `source_file`. | `/c/projects/ai/copilot_customization/petrina-copilot/exercises/pyspark-project-template/pyspark_project_template.plan.changes.md` |


### 4.2. Plan Body
The body of the plan contains the iterations and tasks. It MUST follow the structure defined in "Full Plan Example" below.


### 4.3. Change History
A separate markdown file (`<plan_basename>.changes.md`) in the same folder as plan file tracks changes to the requirement. Entries MUST follow #Instruction:change-history.

Deterministic rules:
- Derive the change file path from the plan `source_file` only; do not infer from chat or defaults.
- Let `plan_dir = dirname(source_file)` and `plan_base = basename(source_file)`.
- Let `changes_name = plan_base.replace(/\.md1/, "") + ".changes.md"`.
- Let `change_history_path = join(plan_dir, changes_name)` and set this value in frontmatter.
- Always place the change history file in the SAME directory as the plan file.


## Node Overview
Four mutually exclusive modes with deterministic triggers and actions:


### **New**
- **Trigger**: `source_file` with `requirement` frontmatter or `requirement` provided.
- **Action**: Create a new plan from an empty state using `requirement`, `references`, and defaults. Compute and set `change_history_path` and create the change file if missing with an initial entry summarizing plan creation.


### **Update**
- **Trigger**: `update` provided, or a "[SPIKE]" has completed, or `inputs` changed.
- **Action**: BEFORE modifying the plan, write a new entry to `change_history_path` (derived deterministically) with the verbatim update and metadata; then update `requirement` / `requirement_summary` / `inputs`; reevaluate all incomplete tasks against the new context (including `references`).


### **Reevaluate**
- **Trigger**: Existing plan with incomplete tasks; refinement requested.
- **Action**: Replan and refine all incomplete tasks considering current frontmatter (including `references`) and any recent inputs; do not alter completed tasks.


### **Startover/Regenerate**
- **Trigger**: `start_over_requested: true` (or explicit user request to start over/regenerate).
- **Action**: Remove all incomplete tasks; re-decompose from the current state using completed tasks and updated context (including `references`) as anchors; generate new iterations and tasks following the full workflow.


## Full Plan Example
```yaml
---
requirement: |
  <The user's full requirement description is copied here.>
requirement_summary: |
  <a concise summary of the current requirement after updates and clarifications.>
status: "planning"
created: "YYYY-MM-DD"
updated: "YYYY-MM-DD"
version: 1
inputs:
  project_path: "<REQUIRED: e.g., src/Services/>"
  database: "<OPTIONAL: e.g., PostgreSQL>"
  logging.framework: "<OPTIONAL: e.g., Serilog>"
assumptions:
  project_path: "Defaults to src/Services/ if unspecified."
  database: "Defaults to PostgreSQL unless an org standard applies."
  logging.framework: "Defaults to Serilog; otherwise use built-in logger."
references:
  understanding_file: "exercises/pyspark-project-template/referenced_project_understanding.md"
spikes:
  - id: "S1"
    title: "Evaluate database choice vs org standards"
    output-file: "spike-S1-database-choice.md"
    status: "Not Started"
---


## Plan: <Brief Title Derived From Requirement>


## Questions & Clarifications (Optional)
*The following points are unclear and need your input before a detailed plan can be finalized.*
- What database technology should be used (e.g., SQL Server, PostgreSQL, SQLite)?
- Is there a preferred logging framework for this project?


## Quick Fill Guide
- To provide inputs, edit the frontmatter `inputs:` values directly.
  - Example: set `inputs.project_path: "src/Services/"`.
- If you prefer defaults, review and confirm the frontmatter `assumptions:` values.
  - Example: confirm `assumptions.project_path: "Defaults to src/Services/..."`.
- Note: Updating any `assumptions` value may change the execution plan. Subsequent tasks and dependencies will be adjusted accordingly.


## Iteration 1: Foundational MVP
**Goal: Deliver a minimal, end-to-end testable version of the core feature.**

| Task ID | Description (as a prompt for Copilot) | Verification | Dependencies | Outputs | CEP | Status |
|---------|---------------------------------------|--------------|--------------|---------|-----|--------|
| 1.1     | **[USER ACTION]** Provide `inputs.project_path` (e.g., `src/Services/`) or confirm `assumptions.project_path` as the default. | `inputs.project_path` has a non-default value or the user has confirmed the default. |  |  |  | ⚪ Not Started |
| S1      | **[SPIKE]** Compare SQL Server vs PostgreSQL based on org standards and existing tooling. Produce `spike-S1-database-choice.md` summarizing pros, cons, risks, and recommended default. | The file `spike-S1-database-choice.md` exists and contains the analysis. |  | `spike-S1-database-choice.md` | 2 | ⚪ Not Started |
| 1.2     | Create a new C# class `Calculator` in the directory defined by `inputs.project_path` with an empty public class named `Calculator`. | The file `Calculator.cs` exists at the correct path and contains a public class `Calculator`. | 1.1 |  |  | ⚪ Not Started |
| 1.3     | In `Calculator.cs`, add a public method `int Add(int a, int b)` that returns the sum of `a` and `b`. | The `Add` method exists in `Calculator.cs` with the correct signature and implementation. | 1.2 |  |  | ⚪ Not Started |
| 1.4     | Create an xUnit test file `CalculatorTests.cs` in `tests/Services/`. Add a test method `AddShouldReturnCorrectSum` that asserts `new Calculator().Add(2, 3)` returns `5`. | The test file `CalculatorTests.cs` exists and the `AddShouldReturnCorrectSum` test passes. | 1.3 |  | 2 | ⚪ Not Started |


## Iteration 2: Feature Enhancements
**Goal: Add division capability with error handling.**

|| Task ID | Description (as a prompt for Copilot) | Verification | Dependencies | Outputs | CEP | Status |
|---------|---------------------------------------|--------------|--------------|---------|-----|--------|
| 2.1     | In `Calculator.cs`, add a public method `double Divide(double a, double b)`. | The `Divide` method exists in `Calculator.cs` with the correct signature. | 1.3 | `Calculator.Divide` |  | ⚪ Not Started |
| 2.2     | In the `Divide` method, add logic to throw an `ArgumentException` if the divisor `b` is zero. | The `Divide` method contains a check for `b == 0` and throws an `ArgumentException`. | 2.1 |  |  | ⚪ Not Started |
| 2.3     | In `CalculatorTests.cs`, add a test `Divide_ShouldReturnCorrectQuotient` for the successful division case and a test `Divide_ByZero_ShouldThrowArgumentException` for the error case. | Both new tests in `CalculatorTests.cs` pass. | 2.2 |  | 2 | ⚪ Not Started |
```

## 5. Workflow
This multi-layered, reflective workflow MUST be followed to generate and maintain the plan.

```pseudocode
FUNCTION generate_plan(requirement, requirement_summary, source_file, update, start_over_requested):
    // Phase 1: Node Resolution & Setup
    existing_plan = load_source_file() // returns null if file missing
    mode = resolve_mode(existing_plan, requirement, update, start_over_requested)

    // Phase 2: Mode-Specific Processing
    SWITCH mode:
        CASE "New":
            plan = create_new_plan(requirement)
            iterations = decompose_into_iterations(plan.requirement, plan.requirement_summary)

        CASE "Update":
            assert existing_plan is null
            write_change_history_entry(existing_plan, update) // #Instruction:change-history
            plan = merge_update(existing_plan, update) // updates requirement, summary, inputs, spikes
            iterations = reevaluate_incomplete_iterations(plan) // only incomplete

        CASE "Reevaluate":
            assert existing_plan is null
            plan = existing_plan
            iterations = reevaluate_incomplete_iterations(plan)

        CASE "Startover":
            assert existing_plan is null
            plan = remove_incomplete_tasks(existing_plan)
            iterations = decompose_into_iterations(plan.requirement, plan.requirement_summary, starting_from=get_completed_iterations(plan))

    // Phase 3 & 4: Task Generation and Refinement
    FOR each iteration in iterations where iteration.status != "Completed":
        draft_tasks = generate_draft_tasks_for_iteration(iteration)
        refined_tasks = []
        FOR each task in draft_tasks:
            refined_task = refine_task(task) // see Phase 4
            refined_tasks.append(refined_task)
        iteration.tasks = refined_tasks

    // Phase 5
    review_iteration() // Phase 5

    // Phase 6: Final Plan Review & Save
    final_plan = review_final_plan(iterations)
    validate_and_refine_details(final_plan)
    RETURN final_plan


## Phase 4 Refinement Details
FUNCTION refine_task(task):
    // Optional: Pre-Task Inquiry for technology choices
    IF task.requires_tech_choice:
        ask_question_for_best_practice()

    // Define core components
    task.description = "quoted, imperative prompt for LLM"
    task.verification = "precise, checkable statement of completion"
    task.outputs = "key artifact created, e.g., file path or class name"

    // Self-Correction Loop:
    LOOP until task is robust:
        // Post-Task Review Questions
        is_atomic = review("Is this task atomic and single-responsibility?")
        is_verifiable = review("Is this verification rule unambiguous and automatically checkable?")
        is_testable = review("Does this produce a testable outcome that will be verified in a subsequent test task?")
        other_possible_issues = review("Are there any other issues with this task?")

        IF NOT (is_atomic AND is_verifiable AND is_testable AND other_possible_issues):
            modify_task(task)
        ELSE: BREAK_LOOP

    // Categorize and Finalize:
    IF task.requires_user_input:
        task.add_category("[USER ACTION]")
    IF task.is_research:
        task.add_category("[SPIKE]")

    // Generate paired test task if code is generated
    IF task.generates_code:
        generate_paired_test_task(task)

    assign_dependencies(task)
    estimate_cep(task)

    RETURN task
```

### Phase 1: Node Resolution & Setup
1. **Resolve Mode** (deterministic):
   - **Startover**: If `start_over_requested: true`, choose Startover/regenerate.
   - **Update**: If `update` provided OR any [SPIKE] marked completed OR `inputs` changed, choose Update.
   - **Reevaluate**: If `existing_plan` exists with incomplete tasks, choose Reevaluation.
   - **New**: Else if `requirement` provided OR no plan exists, choose New.
   - **Otherwise**: Raise "requirement" block until provided.

2. **Path & File Handling**:
   - Resolve the target path under `${OUTPUT_BASE_PATH}/exercises/` when creating new plans.
   - Always derive `plan_dir = dirname(source_file)` and `change_history_path = join(plan_dir, basename(source_file).replace(/\.md1/, "") + ".changes.md")`.
   - Create the plan file if missing. Spike output files and the change history file must be stored in the SAME directory as the plan.
   - Preserve the path style (Windows vs POSIX) provided by source_file; do not convert separators.

3. **Deterministic Input Acquisition**:
   - Read `requirement` from the `source_file` frontmatter when present.
   - For **"New" Mode**: If `source_file` does not exist, create it and prepend an initial entry noting plan creation.
   - For **"Update" Mode**: Append a new entry to `change_history_path` (per #Instruction:change-history) capturing verbatim `update` and context; then update `requirement`, `requirement_summary`, `inputs`, and any `spikes`.

4. **Ambiguity Handling & Spikes**:
   - Add blocking questions to **Questions & Clarifications**.
   - When an ambiguity can be explored by the LLM, add a `[SPIKE]` task with `spikes[*].output_file`.
   - After a spike completes or `inputs` change, reevaluate and adjust subsequent tasks. This triggers **"Update" mode**.


## Phase 2: Decompose into Iterations
- Break down the high-level goal into logical, sequential iterations (e.g., "Iteration 1: Foundational MVP", "Iteration 2: Add Feature X").


## Phase 3: Per-Iteration Task Generation
For each iteration, perform the following steps:
1. **Draft Initial Tasks**: Generate a list of atomic tasks required to meet the iteration’s goal. This process MUST consider the `requirement`, `requirement_summary`, `inputs`, `assumptions`, and `references` from the frontmatter.
2. **Perform Task Refinement (Phase 4)**: For each drafted task, follow the detailed refinement process below.
3. **Per-Iteration Review (Phase 5)**: Once all tasks in the iteration have been refined, conduct a holistic review of the iteration.


## Phase 4: Per-Task Refinement Loop
For each individual task, perform this refinement and validation loop:
1. **Pre-Task Inquiry (Optional)**: If the task involves a technology choice (e.g., selecting a library), ask a question to determine the best practice first.
2. **Define Core Components**: Write a draft of the task’s `Description` (as a quoted, imperative prompt) and its `Verification` rule (a precise, checkable statement of completion).
3. **Self-Correction & Revision**: Critically review the drafted task:
   - "Is this task consistent with the `requirement`, `inputs`, `assumptions`, and `references` in the frontmatter?"
   - "Is this task atomic and single-responsibility?"
   - "Is this verification rule unambiguous and automatically checkable?"
   - "Does this task produce a testable outcome that will be verified in a subsequent test task?"
4. **Iterate if Needed**: If the review reveals a flaw, modify the task and repeat the review until the task is robust.
5. **Categorize & Finalize**:
   - Mark tasks requiring user input as `[USER ACTION]`.
   - Mark research/clarification tasks as `[SPIKE]`.
   - If the task generates code, draft a corresponding test task within the same iteration.
   - If the task has dependencies, its prompt MUST reference the output or artifact from the dependency.
   - Assign dependencies (by Task ID) and estimate its CEP (Copilot Effort Points).


## Example: Self-Correction Workflow
1. **Pre-Task Inquiry**: "What is the standard library for creating a command-line interface in Python?"
2. **Draft Task**: "Add the `argparse` library to the project."
3. **Post-Task Review**: "Is this task sufficiently granular? Should it include creating the initial parser object?"
4. **Refined Task**: "In `main.py`, import `argparse` and create a top-level `ArgumentParser` instance."

#### Copilot Effort Points (CEP) Guide
- **1 CEP**: A simple, atomic prompt or a quick user decision. (e.g., create a file, generate a simple function).
- **2-3 CEP**: A moderately complex prompt requiring some iteration. (e.g., implement a class with a few methods and tests).
- **5+ CEP**: A complex task that should be broken down into smaller, prompt-based tasks.


### Phase 5: Iteration & Final Plan Review
1. **Per-Iteration Review**: After all tasks for an iteration are finalized, review it holistically:
   - **Check for Gaps**: Does the set of tasks fully achieve the iteration’s goal?
   - **Validate Dependencies**: Are all dependencies correct?
   - **Ensure Test Coverage**: Is every feature task validated by a corresponding test task?
   - **Refine if Needed**: If any issues are found, go back to Phase 3 to add, remove, or modify tasks.

2. **Final Plan Review & Re-evaluation**: Once all iterations are complete, or when in **Regeneration/Reevaluate Mode**, conduct a final review of the entire plan:
   - **Holistic Review**: Does the plan fully address the user’s `requirement`?
   - **Handle Updates & Re-evaluation (Default)**: When new information is available (from a user, a completed `[SPIKE]`, or changed `inputs:`), re-evaluate all incomplete or subsequent tasks. The goal is to adjust the plan with minimal disruption.
     - **Review existing tasks**: For each incomplete task, ask: "Does this task need to be modified, removed, or replaced based on the new information?"
     - **Identify new tasks**: Ask: "Are new tasks required to incorporate the new information?"
     - **Update dependencies and estimates**: Adjust dependencies and CEPs for all affected tasks.
   - **Handle "Start Over" Request**: If the user explicitly requests to "start over," discard all incomplete tasks from the current point forward. Re-run the planning process from Phase 2 (`Decompose into Iterations`) to generate a new set of tasks based on the completed work and updated context.
   - **Final Polish**: Make any final adjustments to task descriptions, dependencies, or estimates for clarity and consistency.


### Phase 6: Validation & Save
1. **Validate Frontmatter**: Ensure all required keys are present (`requirement`, `status`, `created`, etc.).
2. **Validate Body**: Confirm `[USER ACTION]` tasks have `inputs:` keys, `[SPIKE]` tasks have `spikes` entries, and all tasks use readable status flags (⚪, ⚫, ⚫, ⚫), have quoted descriptions, and include CEPs.
3. **Save (Atomic)**:
   - For **Update Mode**: Write the change entry first, then save the plan updates.
   - For **New Mode**: Ensure the change file exists with an initial entry, then save the plan.
   - Always save both files in the same directory derived from `source_file`.
4. **Report**: In chat, return only the file path, a concise summary of changes, and any references used.