# Game Theory Project — Server Assignment & Task Scheduling

## Project summary
This project studies the assignment of users' computation tasks to heterogeneous edge servers placed randomly in a 2×2 area. Two models are implemented and compared:

- **Q1 (synchronous slots):** Many-to-one stable matching vs. nearest-server assignment under a slotted (synchronous) model. Metrics: throughput (tasks/slot) and average computation delay per task as a function of slot length `L` and system load.
- **Q2 (asynchronous arrivals):** Poisson task arrivals with server buffers and processing dynamics. Simulates asynchronous arrivals (rate `λ`) and evaluates system performance (throughput, average delay) under different scheduling/assignment policies.

The repository contains two Python simulations (Q1 and Q2) together with utility functions for geometry, matching and statistics. The code is intended for reproducible experiments and for producing the figures/tables used in the project report.


