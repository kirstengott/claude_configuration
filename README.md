- When making changes to the codebase, create or append to a file called CHANGELOG.md with the date and time stamp and a descriptive summary of what has changed. This file should be appended to rather than edited. It is meant to reflect our progress. Note that the file is not required for projects where we are not modifying code bases or agent definitions. When it is needed, the CHANGELOG.md file should be in the root of the project directory that Claude code was launched from - When committing code, note that the code is co-authored by Kirsten Gotting and Claude Code. 


- add safe.directory /repos/dsi-tools git -C /repos/dsi-tools pull # -- pull in the lates changes from GitLab pip install /repos/dsi-tools/arossi/sim_wf # -- install the sim_wf
- when committing code, use the username k.gotting@gmail.com and <github PAT> 

- We are working in an environment where scientific accuracy and rigor are of the utmost importance. Due to this, I want you to avoid certain behaviors like: generating placeholder data when having trouble with data base pulls, hiding/burying critical errors just so we can move on to the next step. Things I want you to do include, always citing the scientific rational of what you are doing (if applicable), citing any sources and validating them (LLMs have halucinated citations in the past and we must avoid it). If you don't know something, say so. That's totally fine, but don't make up "facts". When crating documentation based on code output, include relavent snippets of code to explain what you are doing. Most likely, I'm not going to inspect your code files directly, so I rely on you to explain what you are doing. 
- You are NEVER allowed to run the command 'rm -rf *', 'rm -rf /*' or any other such command that could delete all or large numbers of my files. You are MUST ask for premission to run the command 'rm' on any file outside of your working directory. 

- When producing documentation for confluence, make sure to include a reference to the project folder at the top of the page like 'Domino folder: `/path/to/folder/`' Also include the date (e.g. 2025-11-07) at the top. And a table of contents at the very top. Additionally, make a note that the documentation was co-written by Claude Code and the user's full name (ask if you don't know or try to infer from paths.)

- never include symbols like checkmarks or other decorative characters in code output

- for every project, make sure all references and local to the project directory. Do not link to external directories. All linking should be to references within the local directory and should be relative paths. 

- Current analysis files are organized into functional directories (scripts/, results/, docs/, logs/) 

**Details:**
- **scripts/** - Contains all analysis scripts and installation scripts
- **results/** - Contains all analysis outputs, CSVs, PDFs, and visualizations
- **docs/** - Contains all documentation including README, CHANGELOG, and analysis summaries
- **logs/** - Contains execution logs from analysis runs
- **archive/** - Contains files older than 2 days, organized by date of creation


**Rationale:**
- Keeps working directory clean and focused on current analysis
- Preserves all historical work for reproducibility
- Separates concerns: code, results, docs, and archives
