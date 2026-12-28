# Crew Scheduling Optimization for Airlines

An end-to-end Python and IBM CPLEX optimization pipeline for airline crew assignment under operational, safety, duty-hour, and qualification constraints, paired with automated Excel preprocessing and visual diagnostics.

## Overview

Airline crew scheduling is a high-constraint combinatorial problem where small inefficiencies in pairing or roster allocation cascade into delays, overtime, and regulatory breaches. This project implements a **Mixed-Integer Linear Programming (MILP)** workflow using CPLEX Optimizer to generate feasible crew assignments while surfacing utilization patterns through Gantt charts and Seaborn time-series plots.

> **Metric note:** The reported 18% reduction in crew utilization reflects the benchmark configuration used during development; replace placeholders with exact dataset-level results before publishing production claims.

## Architecture

The pipeline separates data ingestion, mathematical modeling, and reporting so solver logic stays independent of spreadsheet schemas:

```text
Excel Inputs (Schedules, Duty Caps, Qualifications)
        │
        ▼
[src/preprocess.py]  ──► Validation, Feasible Pairing/Matrix Builders
        │
        ▼
[src/model_cplex.py] ──► MILP Formulation, CPLEX Solver, Status Logs
        │
        ▼
[src/visualize.py]   ──► Interactive Gantt Rosters & Seaborn Time-Series
        │
        ▼
outputs/ (CSV/Excel Rosters, Solver Logs, PNG/HTML Charts)

Key Design NotesConstraint separation: Duty-hour limits, rest windows, and aircraft/role qualifications are parameterized in config/input tables rather than hardcoded inside objective coefficients.Reproducibility: Preprocessing outputs normalized intermediate tables before invoking CPLEX so infeasible runs can be triaged at the data layer.Visualization decoupling: Solver solutions export to a standardized assignment table (crew_id, flight_id, start_ts, end_ts, role) consumed directly by plotting routines.Repository Structurecrew-scheduling-cplex/
├── data/
│   ├── flight_schedules.xlsx
│   ├── duty_constraints.xlsx
│   └── crew_qualifications.xlsx
├── src/
│   ├── __init__.py
│   ├── config.py
│   ├── preprocess.py
│   ├── model_cplex.py
│   └── visualize.py
├── outputs/
│   ├── rosters/
│   ├── logs/
│   └── charts/
├── tests/
│   └── test_preprocess.py
├── requirements.txt
└── README.md
Input Data SchemaFileKey ColumnsPurposeflight_schedules.xlsxflight_id, origin, dest, dep_time, arr_time, aircraft_type, required_crewFlight legs to coverduty_constraints.xlsxrule_name, max_duty_hours, min_rest_hours, max_consec_legsRegulatory and union limitscrew_qualifications.xlsxcrew_id, role, base, qualified_types, availability_windowEligibility and base matchingSetup & InstallationPrerequisitesPython 3.10+IBM ILOG CPLEX Optimization Studio / Python API (cplex and/or docplex) with a valid academic or commercial licenseQuickstartBashgit clone [https://github.com/](https://github.com/)<your-username>/crew-scheduling-cplex.git
cd crew-scheduling-cplex

python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

pip install -r requirements.txt
UsageBash# 1. Validate and preprocess Excel inputs
python -m src.preprocess --input-dir data/ --output-dir outputs/processed/

# 2. Solve the MILP crew assignment model
python -m src.model_cplex --input-dir outputs/processed/ --time-limit 300 --mip-gap 0.01

# 3. Generate Gantt rosters and Seaborn utilization plots
python -m src.visualize --assignments outputs/rosters/assigned_crew.csv --output-dir outputs/charts/
MILP Formulation SummaryDecision variables: Binary assignment variables $x_{i,j} \in \{0, 1\}$ indicating whether crew member $i$ covers flight/duty block $j$ (plus optional slack/unassigned penalty variables for infeasibility diagnostics).Objective: Minimize weighted crew utilization, deadhead/positioning cost, and balance deviations across eligible pools.Core constraints:Coverage requirements for every scheduled leg/role.Qualification and base compatibility filters.Maximum duty duration, minimum turnaround/rest buffers, and overlapping-leg exclusions.Limitations & Future WorkScale & column generation: Pure monolithic MILP formulations degrade on large multi-hub networks; integrating column generation or crew-pairing pre-filtering is the next scaling step.Disruption recovery: Current modeling assumes deterministic block times; stochastic delay buffers and reserve-crew re-optimization are out of scope.Privacy: Keep proprietary airline rosters out of version control; use anonymized synthetic fixtures in data/.LicenseAdd your preferred license (for example, MIT) and citation/acknowledgment notes before making the repository public.
<FollowUp label="Want me to draft a matching requirements.txt and sample preprocess.
