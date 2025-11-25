# Project Instructions

> **Purpose**: This document guides AI assistants through building an MVP (Minimum Viable Product) that processes raw data and generates insights.

---

## Project Overview

**Goal**: Build an MVP that demonstrates [DESCRIBE WHAT YOUR MVP SHOWS/DOES] using raw data from `00-Sources/`.

---

## Phase 1: Generate Sample Data

**Objective**: Create 100 exemplary source files for testing.

**Instructions for AI**:
1. Generate 100 sample files in `00-Sources/`
2. Each file should represent: [DESCRIBE YOUR SOURCE FILE TYPE - e.g., "customer feedback forms", "sensor readings", "transaction logs"]
3. Include realistic variations in the data
4. Use consistent file naming: `source_001.json`, `source_002.json`, etc.

**Expected Output**: 100 files in `00-Sources/` directory

---

## Phase 2: Process Data with AI

**Objective**: Apply AI-driven analysis to the source files.

**Instructions for AI**:
1. Read all files from `00-Sources/`
2. Perform the following task: [DESCRIBE YOUR AI TASK - e.g., "sentiment analysis", "anomaly detection", "text summarization", "classification"]
3. Save processed results to `02-Outputs/`
4. Maintain traceability between source and output files

**Expected Output**: Processed files in `02-Outputs/` directory

---

## Phase 3: Validate Results

**Objective**: Examine and verify the AI-generated outputs.

**Instructions for AI**:
1. Compare outputs against source files
2. Check for: accuracy, completeness, consistency
3. Generate a validation report in `03-Validation/`
4. Flag any anomalies or errors

**Expected Output**: Validation report with pass/fail status for each processed file

---

## Phase 4: Visualize the Pipeline

**Objective**: Create a visual representation of the entire data processing workflow.

**Instructions for AI**:
1. Create a flowchart or diagram showing:
   - How source files enter the system
   - What processing steps occur
   - How insights are generated
   - Where outputs are stored
2. Include key metrics (e.g., files processed, success rate)
3. Save visualization to `04-Visualization/`

**Expected Output**: Visual diagram + summary dashboard

---

## Directory Structure

```
project-root/
├── 00-Sources/          # Raw input data (100 sample files)
├── 01-Instructions/     # This instruction file
├── 02-Outputs/          # AI-processed results
├── 03-Validation/       # Validation reports
└── 04-Visualization/    # Pipeline diagrams and dashboards
```

---

## How to Use This Template

Replace the bracketed placeholders with your specific project details:

| Placeholder | Replace With | Example |
|-------------|--------------|---------|
| `[DESCRIBE WHAT YOUR MVP SHOWS/DOES]` | Your MVP's main function | "extracts key insights from customer reviews" |
| `[DESCRIBE YOUR SOURCE FILE TYPE]` | Type of data you're working with | "product reviews in JSON format" |
| `[DESCRIBE YOUR AI TASK]` | The analysis you want performed | "sentiment classification and keyword extraction" |

---

## Notes for Students

- **Be Specific**: The more detailed your descriptions, the better the AI output
- **Iterate**: Run through all phases, then refine based on results
- **Document**: Keep notes on what works and what needs adjustment
