# CodeSilo

CodeSilo is a local-first knowledge-silo analysis tool for Git repositories.  
It helps engineering teams identify files where contribution history suggests
concentrated ownership and limited contributor coverage.

## Why CodeSilo?

When critical files depend heavily on a single developer,
engineering teams face knowledge-transfer and maintenance risks.
This is commonly associated with the bus factor problem.

CodeSilo helps teams identify these risks using measurable
contribution evidence from Git history, supporting better
knowledge sharing, code reviews, and maintenance planning.

CodeSilo analyzes a repository locally. A user provides a local repository
path, and the application runs Git commands on that machine to read structured
commit and file-change history.

The core workflow does not upload source code or require a cloud token. This
makes CodeSilo suitable for teams working with proprietary or client code where
minimizing external data exposure is important.

## What it does

- Analyzes a local Git repository’s commit and file-change history
- Calculates per-file contributor activity and ownership concentration
- Distinguishes total contributors from meaningful contributors using a
  configurable activity-share threshold
- Flags potentially important paths using configured path keywords
- Presents repository-level ownership recommendations
- Lets users filter files by risk and search by file path
- Opens a file detail page with ownership evidence and a recommended action
- Preserves an analysis-run history so repeated analyses remain separate
- Exports file-level ownership and risk analysis results to CSV

## How ownership is assessed

For each file, CodeSilo calculates each contributor’s share of the file’s
total recorded change activity:

$$
\text{Activity share} =
\frac{\text{Contributor activity}}{\text{Total file activity}} \times 100
$$

A contributor is considered meaningful when their activity share is at least
10%, the current configurable threshold.

These results are ownership-risk signals based on Git history. They do not
prove that a contributor is currently available, nor do they prove that a file
is poorly maintained.

## Tech stack

- Python
- Flask
- SQLite
- Git command-line integration
- HTML, CSS, and Jinja templates

## System architecture

```mermaid
flowchart TD
    A[Local Git Repository] --> B[Git History Extraction]
    B --> C[Data Cleaning and Processing]
    C --> D[(SQLite Database)]
    D --> E[Ownership and Risk Analysis]
    E --> F[Flask Dashboard]
    F --> G[File-Level Risk Details]
    F --> H[Maintenance Recommendations]
    F --> I[CSV Export]
```

CodeSilo extracts Git history, processes contributor activity, stores
analysis data in SQLite, and calculates file-level ownership risk.
The Flask dashboard presents the results, recommendations, and
CSV export functionality.

## Getting started

### Prerequisites

- Python 3.10 or newer
- Git installed and available in the terminal

### Clone the repository

```bash
git clone https://github.com/jaswithamedikonda/codesilo.git
cd codesilo
```

### Create a virtual environment

```bash
python -m venv .venv
```

Activate the environment on Windows (PowerShell):

```powershell
.\.venv\Scripts\Activate.ps1
```

On macOS or Linux:

```bash
source .venv/bin/activate
```

### Install dependencies

```bash
python -m pip install -r requirements.txt
```

### Run CodeSilo

```bash
python web/app.py
```

Then open this address in your browser:

http://127.0.0.1:5000

## How to use CodeSilo

1. Open the Home page.
2. Enter the path to a local Git repository.
3. Select **Analyze repository**.
4. View the dashboard, filter files by risk, and open a file for details.

You can also analyze one of the included public sample repositories. The first
time a sample is selected, CodeSilo clones it locally.

## Privacy

CodeSilo’s local-first workflow is intended to keep the analyzed repository on
the developer’s machine.

Remote Git URL support is a potential future integration. If implemented, it
should use narrowly scoped, read-only authorization and clear data-retention
controls.

## Project status

This is a portfolio project focused on demonstrating:

- Local Git-history analysis
- Ownership-risk signal calculation
- Practical dashboard design
- Analysis-run tracking
- File-level decision support

## Testing and validation

CodeSilo was manually tested on Windows using Python 3.13.7
and Flask 3.1.3 in a fresh virtual environment.

| Test | Result |
|---|---|
| Dependency installation | Passed |
| Application startup | Passed |
| Repository analysis | Passed |
| Risk filtering | Passed |
| Filename search | Passed |
| File-level details | Passed |
| Analysis history navigation | Passed |
| Invalid repository path handling | Passed |
| Non-Git directory handling | Passed |
| Arrow CSV export | 27/27 records |
| HTTPie CSV export | 194/194 records |

During validation, a hardcoded 100-record CSV export limit
was identified and removed. Retesting confirmed that all
194 records from HTTPie were exported successfully.

These results represent manual functional testing rather
than exhaustive automated test coverage.