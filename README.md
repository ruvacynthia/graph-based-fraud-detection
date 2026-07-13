# Graph-Based Fraud Detection System

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Neo4j](https://img.shields.io/badge/Neo4j-GDS-008CC1)
![License](https://img.shields.io/badge/License-MIT-green)

Uncovering a financial fraud network that evaded a rule-based detection system **99.81% of the time**, using a bipartite property graph, Cypher, and Neo4j's Graph Data Science library.

## The Problem

Financial fraud costs the global economy hundreds of billions of dollars annually. Traditional detection systems rely on **rule-based thresholds** — flagging transactions above a certain dollar amount or from unusual locations. These systems are straightforward to defeat: a sophisticated fraudster simply stays below the threshold and strikes once.

The dataset analyzed here demonstrates exactly this problem: its built-in rule-based system flagged only **16 out of 8,213 fraud transactions** — a **99.81% evasion rate** — missing over **$12 billion** in fraudulent transfers.

The core insight of this project is that **fraud is not a property of individual transactions; it is a property of relationships between accounts**. A transaction that appears entirely legitimate in isolation may be part of a coordinated network of money movement that only becomes visible when the full transaction graph is analyzed.

## Key Results

- **15,436,520-node graph** (9,073,900 accounts + 6,362,620 transactions) built from 6.36M simulated mobile money transactions
- **99.81% evasion rate**: the dataset's built-in rule-based flagging system caught only 16 of 8,213 fraud transactions, missing $12.06B in fraud volume
- **Zero circular trading rings** across the entire graph, confirmed by six independent structural tests — the fraud here is not "rings," it's thousands of small, disposable, one-and-done accounts
- **Three independent methods converge on the same accounts**: manual Cypher traversal, PageRank centrality, and In-Degree centrality all surfaced the same 10 high-risk "money mule" sink accounts without consulting each other or the fraud labels
- **~65% of fraud found unsupervised**: Louvain community detection identified 2,660 fraud pairs from network topology alone, with no access to fraud labels

## Architecture

Rather than analyzing the data in tabular form, it's loaded into a **bipartite property graph** in Neo4j. The key design decision is to promote every financial transaction to a first-class **node** rather than a simple edge, allowing multi-hop traversal and direct reasoning about transaction properties.

```
(Client) -[:INITIATED]-> (Transaction) -[:CREDITED]-> (Client)
```

- **Client** — account holder (customer or merchant). Properties: `id`, `accountType`
- **Transaction** — one financial transfer. Properties: `txId`, `step`, `type`, `amount`, `oldbalanceOrg`, `newbalanceOrig`, `oldbalanceDest`, `newbalanceDest`, `isFraud`, `isFlaggedFraud`

## Approach

**Phase 1 — Exploratory Data Analysis (Cypher).** Establish baseline structure: node/relationship counts, transaction type profiles, balance depletion patterns, out-degree distribution, merchant role verification.

**Phase 2 — Analytical Queries (Cypher).** Targeted multi-hop traversal: transaction-type risk profiling, money mule sink account identification, a six-test proof that no circular trading rings exist, fraud mechanism characterization, and time-based fraud clustering.

**Phase 3 — Graph Algorithms (Neo4j GDS).** Four scalable graph algorithms, cross-validated against each other and against Phase 2 findings:

| Algorithm | What It Measures | Key Result |
|---|---|---|
| Weakly Connected Components | Network isolation | 2,711,280 components; size-3 components show 4.9x fraud enrichment |
| Louvain Community Detection | Tight sub-communities | 2,711,306 communities, modularity 0.9999940, 2,660 fraud pairs found unsupervised |
| PageRank Centrality | Network influence | Zero fraud accounts in the top 20 — high PageRank is a legitimacy signal |
| In-Degree Centrality | Sink detection | 10/10 match with manually-identified Cypher sink accounts |

## Results

![Transaction Type Distribution](images/fig1_transaction_distribution.png)
*Figure 1 — CASH_OUT dominates by raw volume (2.24M transactions, 35% of all activity).*

![Fraud Rate by Transaction Type](images/fig2_fraud_rate_by_type.png)
*Figure 2 — TRANSFER carries the highest fraud rate (0.77%); three of five transaction types carry zero fraud.*

![WCC Component Size Distribution](images/fig3_wcc_component_sizes.png)
*Figure 3 — Small, isolated components are disproportionately fraud-enriched.*

![PageRank Score Distribution](images/fig4_pagerank_distribution.png)
*Figure 4 — Fraud accounts cluster at the low end of the influence spectrum, not the high end.*

## The Fraud Mechanism

| Phase | Mechanism | Evidence | Scale |
|---|---|---|---|
| Placement | Victim accounts drained via TRANSFER | 4,097 fraud TRANSFER events | Avg $910,647 per victim |
| Layering | Funds pool in sink accounts | Top sink: 99 sources, $177.9M received | 2.7M sink accounts identified |
| Integration | Funds extracted via CASH_OUT at a behavioral ceiling | 4,116 fraud CASH_OUT events, up to $10M | $12.06B total fraud volume |

The fraud network is a **distributed, flat, deliberately fragmented operation** — thousands of small isolated clusters, each executing one transaction at or near maximum amount, with no circular flows and no shared coordinator. This structure is precisely why the rule-based flagging system missed 99.81% of it, and why graph-based detection was necessary to find it at all.

## Tech Stack

| Tool | Purpose |
|---|---|
| Neo4j | Graph database engine and Cypher query execution |
| Neo4j GDS Library | In-memory graph projections and scalable algorithm execution |
| Python `graphdatascience` | Neo4j Python client for Jupyter integration |
| Pandas / NumPy | Data manipulation and batch CSV ingestion |
| Matplotlib | Chart generation |
| Jupyter Notebook | Analysis environment |

## How to Reproduce

1. Install [Neo4j Desktop](https://neo4j.com/download/) and the Graph Data Science plugin, and create a local database named `FraudAnalytics`.
2. Download the PaySim Synthetic Financial Dataset — search "PaySim Synthetic Financial Dataset for Fraud Detection" on Kaggle (originally published alongside Lopez-Rojas et al., 2016, cited below) — and place the CSV in the project root as `paysim_full.csv`.
3. Set your database password as an environment variable rather than hardcoding it:
   ```bash
   export NEO4J_PASSWORD="your-local-password"
   ```
4. Install dependencies and launch the notebook:
   ```bash
   pip install -r requirements.txt
   jupyter notebook notebooks/fraud_detection_analysis.ipynb
   ```
5. Run all cells — the ingestion cell checks the current node count and skips re-loading if the full 15.4M-node graph is already present.

## Contributors

- Ruvarashe Mabika
- Chidochashe Makanga
- Arnold Muzarurwi

## Citation

Lopez-Rojas, E.A., Elmir, A., & Axelsson, S. (2016). *PaySim: A financial mobile money simulator for fraud detection.* 28th European Modelling and Simulation Symposium (EMSS), Larnaca, Cyprus.
