# Pyspark Copier Update Plan

## Goal
Transform the current pyspark project (`./pyspark-templates/idea/pyspark_template`) into a robust Copier template with idiomatic, well-structured variables. Validate by generating a sample project, ensuring exact equality (for the artifacts) and full Operational Test success for `boot`. Update all plans and do not stop until all criteria are met.


## STEP 1. **[Context]: Unstructured File Structure**
10. **Reference**: `./pyspark-templates/idea/pyspark_template` (level: `tertiary`).
11. **Reference**: Destination for the final pyspark Copier template (`pyspark-template`). **NOTHING CAN BE CHANGED FOR THIS WHOLE FOLDER.**
12. **Tertiary**: Will maintain unstructured logs from the copulation.


## STEP 2. **[Action]: Identify All Variables for Copier**
15. **Reference**: Use `./pyspark-templates/idea/pyspark_template` as the initial source of example variables.
16. **Reference**: `./pyspark-templates/idea/pyspark_template`
17. **Action Item**: `pyspark_template` is the identical source template for Copier templates.
18. **Action Item**: For each file in `./pyspark-templates/idea/pyspark_template`, identify **every** occurrence of a variable.
19. **Action Item**: For each identified variable, list all files and folders where it exists (version control) in a table.
20. **Important**: This step will **not** be completed until all variables have been logged in a table.


## STEP 2. **[Action]: Variable Grouping**
28. **Action Item**: Group similar variables for later reference.
29. **Action Item**:
    - All similar project-specific values (e.g. `pyspark_template`, `pyspark_Template`, `pyspark Template`, etc.) should be grouped and assigned a single user input value. **All outputs from this should include a Copier Jinja function.**
    - All other variables should be grouped into any way that reduces the minimal user input required for correct project generation.
30. **Important**: This step will **not** be completed until all possible groupings are complete.


## STEP 4. **[Action]: Convert to Copier Template**
37. **Action Item**: Convert the project (`origin/pyspark-template`) into a Copier template, saving it in the `templates/` folder.
38. **Action Item**:
    - Populate the `copier.yml` with all variables and grouped variables from `./pyspark-templates/idea/pyspark_template`.
    - For each variable in the template:
        1. Replace with Jinja templating using Copier's `{{ }}` syntax.
        2. Add all required fields for a functional Copier template.
    - Add other required files to the template project.


## STEP 5. **[Action]: Sample Project Generation**
51. **Action Item**: Generate a sample project in the `test/` directory:
    - `./pyspark-template` (default project variables).
    - `pyspark_template` (override 1: project name variable).


## STEP 6. **[Action]: Sample Project Validation**
59. **Action Item**:
    - Install all dependencies using `pip install -e .` (do not update package instructions to use `pyspark` instead of `python` in README).
    - Run the Operational Test: `pyspark` (no errors must be raised).
    - Boot the population locally as described in the sample project README: it must run successfully without errors.
    - If errors are encountered, log them by location (e.g. `pyspark` project (existing), `templates` folder (generated), and `environment/file/settings.json`).
65. **Important**: This step will **not** be completed until all validation criteria are satisfied.


69. **Completion Criteria**:
70. DO NOT STOP UNTIL STEPS 4 AND 5 ARE FULLY SATISFIED!!!
71. ALL STEPS MUST BE CLEARLY DOCUMENTED!!!