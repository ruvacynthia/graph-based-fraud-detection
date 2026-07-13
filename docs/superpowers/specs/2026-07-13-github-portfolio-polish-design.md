# Design: Polishing Graph-Based Fraud Detection for GitHub/Portfolio

**Date:** 2026-07-13
**Status:** Approved

## Goal

Prepare the existing "Graph-Based Fraud Detection System" capstone project for publication on the user's personal GitHub, so it reads as a strong, credible portfolio piece to recruiters. Scope is polish-and-present: no new analysis, no code refactor, no new features. The analytical work itself (Neo4j/Cypher/GDS analysis of the PaySim dataset) is already strong and stays as-is.

## Context

- Source material: `R_Mabika_Final_Assn.ipynb` (130 cells, 3-part structure: EDA via Cypher, deeper analytical queries, GDS algorithms) and `Fraud Detection Project.pdf` (a Canvas assignment brief with due date, points, and a university course URL).
- This was a 3-person group capstone (Ruvarashe Mabika, Chidochashe Makanga, Arnold Muzarurwi), Spring 2026.
- The notebook already contains a polished narrative (problem statement, dataset description, graph data model, roadmap, and a detailed "Key Findings" section) written in cells 0 and 127 — this is reused rather than rewritten.
- Four chart images already exist as notebook cell outputs (cells 27, 38, 104, 114) and can be extracted directly as PNGs without rerunning the notebook (which requires a live local Neo4j instance with the full 15.4M-node graph).
- The PDF is course-internal (due dates, points, `yu.instructure.com` course link) and must **not** be included in the repository.

## Decisions

1. **Authorship**: Credit all three contributors explicitly in the README (e.g., a Contributors section). Repo lives under the user's personal GitHub account since they are doing the polishing/publishing work.
2. **Scope**: Polish & present only — no code refactor into modules, no new dashboard/app.
3. **Repo layout**: Organized folders, not flat:
   ```
   graph-based-fraud-detection/
   ├── README.md
   ├── LICENSE
   ├── requirements.txt
   ├── .gitignore
   ├── notebooks/
   │   └── fraud_detection_analysis.ipynb
   └── images/
       ├── fig1_transaction_distribution.png
       ├── fig2_fraud_rate_by_type.png
       ├── fig3_wcc_component_sizes.png
       └── fig4_pagerank_distribution.png
   ```

## README.md content plan

1. Title + one-line hook referencing the 99.81% evasion rate finding
2. Badges (Python, Neo4j, GDS, License)
3. The Problem (adapted from notebook cell 0's problem statement)
4. Key Results up front — 3-4 headline stats from the Key Findings cell (127), before methodology
5. Architecture — bipartite graph model diagram (`(Client)-[:INITIATED]->(Transaction)-[:CREDITED]->(Client)`)
6. Approach — condensed 3-phase roadmap (EDA → analytical queries → GDS algorithms), reworded away from assignment-style "Query 1/2/3" framing
7. Results with the 4 embedded images, one-sentence captions each
8. The Fraud Mechanism — placement/layering/integration table (cell 126/127 content)
9. Tech stack table
10. How to reproduce — setup steps + link to public PaySim dataset source + citation
11. Contributors section (all three names)
12. Citation for the PaySim paper (Lopez-Rojas, Elmir, Axelsson, 2016, EMSS)

## Notebook edits

- Rename `R_Mabika_Final_Assn.ipynb` → `notebooks/fraud_detection_analysis.ipynb`
- In-notebook header: generalize `Course: Spring 2026 Capstone` → `Academic capstone project` (removes institution-identifying specificity)
- Check cell 4 (Neo4j connection cell) for hardcoded credentials/URIs and strip/redact if present — mandatory, not optional
- Leave all analytical content (Parts I–III) unchanged

## Data & reproducibility

- No CSV/data files committed to the repo. `.gitignore` excludes `*.csv` and `/data/`.
- README links to the public PaySim dataset source (Kaggle) and the original paper citation, not the course-distributed `paysim_sample.csv`.
- Document Neo4j setup steps (create local DB, run ingestion query already in the notebook, connect via `graphdatascience` client) so the analysis is actually reproducible by a third party.

## Supporting files

- `requirements.txt`: `graphdatascience`, `pandas`, `numpy`, `matplotlib`, `jupyter` — loose compatible version ranges, not exact pins.
- `LICENSE`: MIT.
- `.gitignore`: standard Python/Jupyter ignores (`.ipynb_checkpoints/`, `__pycache__/`, `.env`) plus data exclusions above.

## Repo naming & discoverability

- Repo name: `graph-based-fraud-detection`
- GitHub "About" description: one-liner summarizing the project
- GitHub topics: `neo4j`, `graph-data-science`, `fraud-detection`, `cypher`, `pagerank`, `community-detection`

## Out of scope (explicitly not doing)

- Refactoring Cypher/GDS calls into a `src/` Python module
- Building a Streamlit/dashboard demo
- Rewriting or re-running any analysis
- Including the assignment PDF or course-specific references anywhere in the published repo
