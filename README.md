# AccessPilot AI

AccessPilot AI is a multi-agent accessibility audit framework that inspects webpages, detects common accessibility barriers, and generates clear remediation guidance for developers and content teams.

## Problem

Many websites still ship with preventable accessibility issues such as:
- missing alt text,
- weak heading structure,
- vague link text,
- unlabeled form controls,
- and inconsistent interactive behavior.

These problems make pages harder to use for people relying on screen readers, keyboard navigation, and other assistive technologies. They also slow down QA and create avoidable compliance risk.

## Solution

AccessPilot AI automates the first pass of accessibility review using a multi-agent workflow.

Instead of one monolithic checker, the system uses specialized agents:
- **Router Agent** decides which checks should run.
- **Structure Agent** reviews headings and semantic structure.
- **Media Agent** checks images and alt text.
- **Interaction Agent** reviews links, buttons, and form controls.
- **Report Agent** combines the findings into one prioritized remediation report.

The result is a readable, reproducible accessibility audit that is easy to demo and easy to extend.

## Why Agents?

Accessibility review is naturally divided into specialized sub-tasks.  
Different page elements require different checks, and agent specialization keeps the workflow organized and easier to debug.

Agents help here because they can:
- separate responsibilities,
- route work based on page content,
- apply focused instructions from `SKILL.md`,
- and combine specialist findings into one final output.

## Architecture

The project is organized into four main layers:

1. **Safe page loader**
   - Loads approved demo HTML files only.
   - Keeps the workflow read-only and scoped.

2. **Router**
   - Chooses which specialists should inspect the page.

3. **Specialist agents**
   - Structure, media, and interaction agents each run targeted checks.

4. **Report synthesis**
   - Aggregates issues into a prioritized remediation table.

### Flow diagram

```text
[Approved Demo HTML]
        |
        v
[Safe Page Loader]
        |
        v
[Router Agent]
   |      |      |
   v      v      v
[Structure] [Media] [Interaction]
   \         |         /
    \        |        /
     v       v       v
        [Report Agent]
              |
              v
     [Prioritized Report]
```

## Course Concepts Demonstrated

This project is designed to demonstrate the following course concepts:
- **Agent / Multi-agent system (ADK)** through specialized cooperating agents.
- **MCP-style tool layer** through safe, read-only page inspection.
- **Security features** through scoped inputs and no write access to page content.
- **Agent skills** through focused `SKILL.md` instruction files.

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/accesspilot-ai.git
cd accesspilot-ai
```

### 2. Create a virtual environment

```bash
python -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the notebook

Open `accesspilot-ai.ipynb` in Jupyter or VS Code and run all cells from top to bottom.

### 5. Optional: run the demo app

If you add a Streamlit or FastAPI interface later, document the launch command here.

## How It Works

1. The notebook loads a demo HTML page.
2. The router agent decides which specialists are relevant.
3. Each specialist applies its own accessibility checks.
4. The report agent combines all issues into one table.
5. The final report shows severity, evidence, and suggested fixes.

## Example Output

The final report includes:
- issue name,
- severity,
- affected element,
- evidence,
- recommended fix.

## Security Notes

The project uses read-only inspection of approved demo files and does not modify the source HTML pages.  
Inputs are scoped to local demo assets so the workflow remains reproducible and safe.

## Future Improvements

Possible next steps:
- add more accessibility specialists,
- integrate automated browser checks,
- export reports to HTML or PDF,
- and create a simple web UI for uploads and results.
