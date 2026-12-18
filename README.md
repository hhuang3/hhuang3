### Hi, I'm Hongzhou Huang 👋

Data & ML engineer in Tokyo. I take models from prototype to production on GCP and Snowflake, and make sure the numbers can be trusted.

📫 noahuang3@gmail.com · 🎓 M.S. Econometrics, UW–Madison · 🗣️ Chinese · Japanese (JLPT N1) · English

I enjoy building small tools with AI in my spare time. Here are a few of them, each with a demo or a sample output.

> The source code is private: one project includes reproduction code for other authors' papers, one runs on a client's business data, and one holds notes from my client work.

---

## Research replication pipeline

One command turns a research theme into a decision-ready summary of screened papers. Papers I pick then go through reproduction, or are redone with Japanese data, on a shared execution framework.

```mermaid
flowchart LR
  T[Theme definition<br/>theme.yaml] --> D[Paper discovery<br/>OpenAlex]
  D --> DB[(DuckDB)]
  DB --> S[Screening and scoring<br/>LLM]
  S --> C[Stage-1 cards<br/>+ SUMMARY]
  C -->|papers I pick| B[Feasibility brief]
  B --> R[Reproduce]
  B --> J[Transfer to<br/>Japanese data]
  R --> X[Case execution]
  J --> X
```

- One theme end to end: 626 papers discovered → 20 screened cards, about $0.66 of model cost
- Started with environmental economics; now running data-driven dynamical systems (SINDy / Koopman) for edge devices
- Built with Python and Claude Code

Sample from the SINDy / Koopman theme summary:

| Paper | One-line summary | Value | Difficulty |
|---|---|---|---|
| brunton2016 | Foundational SINDy paper: sparse regression finds governing equations from data | High | B |
| kaptanoglu2022 | PySINDy, the de facto open-source SINDy toolkit | High | B |
| korda2018 | Highly cited method combining Koopman linear predictors with MPC | High | B |
| abdelraouf2026 | Survey of distributed learning for IoT, unrelated to SINDy / Koopman | Low | B |

---

## progress-map

A local tool for long, AI-assisted projects that span many conversations. Each conversation's changes are captured onto a map of how the system's data actually flows, with a timeline and a phase view, so a finished project can be reviewed and rebuilt elsewhere.

![progress-map demo](assets/progress-map.gif)

- React Flow front end, local MCP server so Claude can read the map and propose patches
- Status, open questions and to-dos sit on the node or edge they belong to

---

## US grad program database

A requirements database of 120+ US master's programs (data science, statistics, analytics, CS, EE, OR), built and maintained for an independent study-abroad consultancy so its school-selection advice rests on fast, accurate and up-to-date information.

```mermaid
flowchart LR
  S[Official lists<br/>DHS STEM · CIP · IPEDS · Scorecard] --> P[Program candidates]
  P --> R[Registry<br/>programs · pages · robots/ToS]
  R --> F[School websites<br/>weekly fetch + manual saves]
  F --> N[Snapshots +<br/>normalization]
  N --> C[Change detection]
  C --> E[LLM extraction<br/>+ evidence check + review]
  E --> X[Exports<br/>consultants · students]
```

Sample rows (5 of 120+):

| School | Program | TOEFL min | GRE | Next deadline |
|---|---|---|---|---|
| UVA | M.S. in Data Science, Residential | 100 | Not accepted | 2027-03-01 (Regular Decision) |
| UW–Madison | Statistics MS | 92 | Not required | 2027-01-02 |
| Georgia Tech | MS in Computer Science | 100 | Optional | 2027-02-01 |
| WashU | MS in Business Analytics | 90 | Optional | 2027-01-07 (Round 2) |
| UC Berkeley | MEng in Industrial Engineering and Operations Research | 90 | Waiver available | 2027-01-06 (Final Deadline) |
