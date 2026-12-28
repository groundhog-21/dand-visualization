# Data Analysis - Visualization

Start with [the project checklist](TODO.md). Keep cleaned files in starter/data/processed, optional chart exports in starter/figures and the final ZIP in submission.

Open the .code-workspace file in VS Code. For both notebooks select Python Environments and choose the project .venv (Python 3.12.10). Run each notebook from the top with starter as the working directory.

These local outlines follow the instructions in Project Documentation. The Udacity template ZIP was unavailable. Compare the section questions with the official templates before submission.

1. Choose a dataset and put the source file in starter/data/raw. Record its URL and any sampling decisions. The course suggests Ford GoBike, flights, Prosper loans or PISA and allows other sources.
2. In Part I, complete all seven visualizations. State assumptions, ask a question before each chart and record observations afterward. Preserve ordinal order, address overplotting and annotate useful values.
3. In Part II, develop one story with 3–5 questions and polished figures from Part I. Duplicate a finding section if needed. Include titles, units, labels, ticks, scales and legends. Remove prompts and review against the rubric.
4. Restart each kernel, run all cells and save outputs. Use meaningful names, four spaces, comments and documented functions for repeated work. Record any feedback and revisions.
5. From the project root in PowerShell, export the saved notebooks alongside their sources.

    .\.venv\Scripts\python.exe -m nbconvert --to html starter/Part_I_exploration.ipynb starter/Part_II_explanatory.ipynb

Review both HTML files and ZIP the notebooks, exports and necessary data or retrieval instructions for local submission. Exclude the virtual environment.

## Environment and typography

Recreate the environment with Python 3.12.10 and install the pinned packages from the project root.

    py -3.12 -m venv .venv
    .\.venv\Scripts\python.exe -m pip install -r requirements.txt

Both notebooks register Inter locally on each kernel restart. Keep fonts/ beside starter/ and include the font files and OFL.txt when sharing the notebooks. The fonts are also available from the previous Pandas and NumPy project.

