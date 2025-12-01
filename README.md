# complex-systems-in-r
Small R models and simulations for cyber, operations, and decision analysis.

This repository collects small R projects I use to think about complex systems, cyber risk, operations, and decision-making under constraints. These are not production analytics pipelines; they are models, simulations, and exploratory analyses intended to clarify assumptions and tradeoffs.

## Themes

- Cyber and operational risk modeling
- Queueing and congestion in complex systems
- Incident frequency, detection, and response dynamics
- Resource allocation and readiness under constraints
- Policy and strategy questions explored through simple models

## Repository structure

Planned structure (may evolve over time):

- `incident_dynamics/`  
  Models of incident occurrence, detection, and response over time.

- `resource_allocation/`  
  Simple models of how different allocation policies affect outcomes.

- `queueing_and_congestion/`  
  Experiments with queueing theory and bottlenecks.

- `experiments/`  
  One-off notebooks and prototypes that may become more formal later.

Each subdirectory will generally contain:

- One or more R scripts (`.R`) and/or notebooks (`.Rmd`, `.qmd`)
- A short `README.md` describing:
  - The question being explored
  - The key assumptions
  - How to run the code
  - What to pay attention to in the results

## Example: Incident dynamics model (planned)

As an example of the kind of work that will live here:

- Simulate a simple environment with:
  - A baseline incident rate
  - Detection probabilities
  - Response times
- Explore how changes in:
  - Observability
  - Automation
  - Staffing
  affect:
  - Mean time to detect (MTTD)
  - Mean time to respond (MTTR)
  - Overall incident burden

The point is not to produce a “one true model,” but to make assumptions explicit and see how they behave when stressed.

## How to use this repository

- If you’re comfortable with R:
  - Clone the repository
  - Open a directory of interest in RStudio or your preferred environment
  - Run the scripts or notebooks as described in the local `README.md`

- If you’re not an R user:
  - You can still read the local `README.md` files and code comments to understand how I’m framing problems and reasoning about tradeoffs.

---

These models are teaching and thinking tools. They’re intentionally small enough to read, understand, and adapt.
