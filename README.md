# Crew-Scheduling-Optimization-for-Airlines
A Python–CPLEX MILP pipeline for airline crew scheduling optimization with automated Excel preprocessing and Gantt/Seaborn utilization visualizations
Built an end-to-end crew scheduling optimization pipeline in Python and IBM CPLEX to assign flight crews under operational, safety, and qualification constraints while surfacing utilization trade-offs visually.

Key Highlights
MILP Optimization Engine: Formulated a Mixed-Integer Linear Programming (MILP) crew assignment model in CPLEX Optimizer, reducing crew utilization by 18% while respecting duty-hour and safety limits.

Data Preprocessing Pipeline: Automated ingestion and validation of Excel datasets covering flight legs, duty-hour caps, and crew qualification matrices.

Diagnostic Visualizations: Generated interactive Gantt charts for roster inspection and Seaborn time-series plots to track utilization peaks and bottlenecks.
