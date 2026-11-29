# Databases Assignment: MongoDB and Neo4j

## Repository structure

```
.
├── notebooks/
│   └── q1_mongodb_exploration.ipynb   # Q1A data exploration (MongoDB Sample Analytics)
├── docs/
│   ├── decision_log.md                # Decision log, maintained throughout the assignment
│   └── report_draft.txt               # Working draft of the report
├── .env.example                       # Template for database credentials
├── requirements.txt
└── README.md
```

## Setup

1. Create and activate a virtual environment, then install the dependencies:
   ```bash
   python -m venv .venv
   source .venv/bin/activate        # Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```
2. Copy `.env.example` to `.env` and add your MongoDB Atlas credentials. The `.env` file is listed in `.gitignore`, so credentials are never committed.
3. Open the notebooks in the `notebooks/` folder and run all cells.
