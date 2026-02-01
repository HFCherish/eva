---
name: prompt.md
applies_to: "*.md"
description: "Guidelines for generating/updating instruction, prompt, skill, and agent files which will feed to LLM as context."
---

## Copilot Extension File Guidelines
### Purpose
To ensure all instruction, prompt, skill, and agent files for Copilot extensions are clear, compliant, and optimized for LLM context.
For new files, follow the whole guide.
For updating, mainly refer to the "Generation Workflow" section.
Do not reference chat history as context.


### Configuration
- **`OUTPUT_BASE_PATH`**: Root folder where new/updated extension files are written.
  - Use this as the base for all generated paths.
  - Auto may override this path; Default: `/c/project/ai/copilot_customization/petrina-copilot`.
- **Structure folders**: When the target subfolder does not exist, create it and ensure a `_about.md` metadata file exists/updates with a short description of the folder's purpose.


### Folder Structure & Metadata
- **Top-level (by type) under `OUTPUT_BASE_PATH`**:
  - `instructions/` – prompt instruction files
  - `prompts/` – custom prompt files
  - `agents/` – prompt agent files
  - `skills/` – skill files
- **Domain subfolders** (example):
  - `instructions/code-review/`, `instructions/meta/`
  - `prompts/planning/`, `prompts/dev-tools/meta`
- **Metadata files**: Each subfolder should have an `_about.md` that briefly explains:
  - The folder's purpose.
  - What types of files live here.
  - Any conventions (naming, applyTo scopes, etc.).
  - Keep `_about.md` succinct for LLMs; update it whenever new categories are added.


### Generation Workflow (Required)
Follow this sequence when generating or updating extension files:
1. **Understand Purpose**: Summarize the user's goal to the file's role (prompt/instruction/agent/skill).
2. **Decode Location**: Map the file type and domain to a target folder under `OUTPUT_BASE_PATH`. Create the folder if missing; ensure `_about.md` exists/updates.
3. **Write File**: Generate the file content per "File Generation Rules" section below.
4. **Save & Report**: Save to the resolved path and return the final path.


### File Generation Rules (Required)
#### Generic Rules (applies to all instruction, prompt, agent, or skill files)
- **Markdown Format**:
  - Must have markdown front matter.
  - The front matter must include all required and relevant optional headers for the file type. For detailed header requirements, refer to the type-specific guide below.
    - `name`: Unique identifier (Letters, digits, underscores, hyphens, periods only).
    - `description`: Concise summary of the file's purpose and scope.
    - `available_scope`: (Optional) Use case for prompts. Available scopes: `agent`, `ask`, `edit`, `plan`.
    - `applyTo`: (Optional) Glob pattern (for prompts) or `true` (for instructions, skills, or agents).
    - `argument-hint`: (Optional) Hint for user input (for prompts/agents).
    - `model`: (Optional) Model to use (for prompts/agents).
    - `tools`: (Optional) List of tools available (for prompts/agents/skills).
    - `inputs`: (Optional, agents) Tools as subgent.
    - `target`: (Optional, agents) Target environment.
    - `mcp-servers`: (Optional, agents) MCP server configs.
    - `handoffs`: (Optional, agents) Next action suggestions.


#### Single Responsibility
Each file must have one clear purpose. For independent topics, create a separate file and reference it using the format `*<filetype>:<filename>` (e.g., `*Instruction:change-history`).


#### Direct & Clear
- **Don’t Repeat Yourself**: Be direct and minimal. Avoid redundant descriptions and focus on clean, structured content.
- **Succinct & Unambiguous**: Write direct, unambiguous instructions that are easy for an LLM to parse.
- **LLM Context Awareness**: The file is for LLM context. Avoid long explanations or irrelevant history. Avoid use `you`, `I`, etc.
- **Sectioned**: Use `##` and `###` for clear organization.
- **Actionable Guidance**: Use imperative language (e.g., "Update task status.").
- **Explicit Constraints**: Clearly state rules and required behavior.
- **Examples**: Include minimal, relevant examples only if they clarify a rule or pattern.
- **No Chat History**: Do not include chat history as context unless explicitly required.


#### Variable Reference
Use the following variables if needed:
- Workspace: `${workspaceFolder}`, `${workspaceFolderBasename}`
- Selection: `${file}`, `${fileBasename}`, `${selectedText}`
- File: `${file}`, `${fileBasename}`, `${fileDirname}`
- Input: `${input:variableName}`


### Prompt file guide
**Only apply to files that end in `.prompt.md`**
- Must have markdown front matter.
- Required headers: `name`, `description` (non-empty), `agent` (should be one of: `agent`, `ask`, `edit`, `plan`).
- Strongly encourage: `argument-hint`, `model`, `tools` as needed for the prompt’s purpose.
- File name must be lower case, with words separated by hyphens.


### Instruction file guide
**Only apply to files that end in `.instructions.md`**
- Must have markdown front matter.
- Required headers: `name`, `description` (non-empty), `applyTo` (glob pattern for file applicability).
- File name must be lower case, with words separated by hyphens.


### Agent file guide
**Only apply to files that end in `.agent.md`**
- Must have markdown front matter.
- Required headers: `name`, `description` (non-empty).
- May include: `argument-hint`, `tools`, `model`, `infer`, `target`, `mcp-servers`, `handoffs` as needed for the agent’s purpose.
- File name must be lower case, with words separated by hyphens.


### Skill file guide
**Only apply to folders in the `skills/` directory**
- The skill folder must contain a `SKILL.md` file.
- Required headers in `SKILL.md`: `name` (lowercase, hyphens, matches folder), `description` (non-empty, 10–1024 chars).
- The folder name must be lower case, with words separated by hyphens.
- Any bundled assets (scripts, templates, data files) must be referenced in the SKILL.md instructions.
- Bundled assets must be reasonably sized (under 5MB per file).


## Summary
Follow these guidelines to ensure LLM extension files are readable, compliant, and effective for LLM-driven workflows.
