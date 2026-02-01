---
name: change-history.md
applies_to: "*.changes.md"
description: "Standardized guidelines for maintaining change history files, ensuring clear authorship, summaries, original requests, and detailed LLM execution metadata."
---

## Purpose
Provide a simple, high-signal format for change history files. Entries are prepended (reverse-chronological) and concise for efficient LLM generation.


## Scope
- Applies to files ending with `.changes.md` that track updates.
- Used by LLM when adding or updating change history entries.


## File Structure
- **(Optional but Recommended)**: A top-level `#` title can be used to describe the file’s purpose (e.g., `# Change History: <Project/Plan Name>`). This is for human readability and is **not** processed by the LLM.
- **Change Groups (Optional)**: Use an `##` title (e.g., `## Feature Name or High-level Task`) to group a series of related entries. This is useful for organizing changes related to a single feature or epic.
- **Change Entries**: Each individual change is an `###` title (e.g., `### YYYY-MM-DD – Short title`) followed by the entry details.
- **Separators**: Use `-----` to create a visual separation between distinct groups of changes, such as between different release versions or unrelated features.


## Workflow
1. **Identify Grouping**: Understand the purpose and scope of the new entry.
2. **Determine the Group**:
   - Check if the new entry belongs to the most recent change group.
   - If it does, prepend the new entry under the existing (topmost) title (`##`).
   - If it does not, create a new change group with a descriptive title and prepend it to the file.
3. **Create the Entry**: Add the new entry as an `###` title (`### YYYY-MM-DD – Short title`) followed by the required fields.
4. **Prepend**: Ensure the new entry or group is at the top of the file, after the main `#` title.


## Entry Requirements
Each entry MUST be an `###` heading and include:
- **`title`**: `### YYYY-MM-DD – Short Title`
- **`by`**: `user` or `LLM` (who initiated the change)  
  *Example: `by: You, 4 days ago • extension: improve change history instruction a.`*
- **`Summary`**: One-paragraph description of the change.
- **`OriginalRequest`**: Verbatim user request if applicable; else `N/A`.
- **`UpdatedAt`**: Timestamp of the change in `YYYY-MM-DD HH:MM:SS` format (UTC).

Optional **`Details` block (recommended for LLM-executed changes)**:
- **`tasks`**: IDs or names touched (e.g., `1.3b, 1.3c, 1.3d`).
- **`Inputs`**: Changed/Updated inputs: `keys:Values`.
- **`Spikes`**: Spike IDs and output files.
- **`Notes`**: Key implementation notes/decisions.
- **`Impacted areas`**: Modules/files/services affected.
- **`Tests`**: Summary of tests and pass/fail counts.
- **`Version`**: Incremented plan version (if applicable).
- **`Artifacts`**: New/updated file paths.


## Author Mapping Rules
- **`by: user`**: A change requested directly by the user. The `OriginalRequest` field MUST contain the user’s verbatim request.
- **`by: LLM`**: A change initiated autonomously by the agent to satisfy plan updates (e.g., refactoring, implementing a step in a plan). The `OriginalRequest` field is typically `N/A`.


## Example
```markdown
# Change History: My Awesome Project

## Feature: User Authentication
### 2026-01-20 – Add password hashing
- **By**: user
- **Summary**: Implemented password hashing using bcrypt for enhanced security, as requested by the user.
- **OriginalRequest**: "Secure the user passwords."
- **UpdatedAt**: 2026-01-20 10:00:00

### 2026-01-19 – Create login endpoint
- **By**: LLM
- **Summary**: Added the `/api/login` endpoint as part of the user authentication feature implementation.
- **OriginalRequest**: N/A
- **UpdatedAt**: 2026-01-19 15:30:00

-----

## Refactor: Database Connection Pooling
### 2026-01-16 – Execute: Shared tests passing for httpx migration
- **By**: LLM
- **Summary**: Finished Task 1.3d. Installed httpx, resolved circular imports, disabled HTTP/2, fixed test UUID expectations; shared tests all pass.
- **OriginalRequest**: N/A
- **UpdatedAt**: 2026-01-16 14:32:10
- **Details**:
  - **tasks**: 1.3d
  - **Inputs**: Changed: None
  - **Spikes**: None
  - **Notes**: Adjusted test mocks for httpx; propagated x-trace-id where available.
  - **Impacted areas**: src/shared/rest_client/, auth client, choreographer client, logging emitter
  - **Tests**: 8/8 shared tests passing
  - **Version**: 7
  - **Artifacts**: Updated rest_client.py, auth/choreographer/logging modules, test files
```