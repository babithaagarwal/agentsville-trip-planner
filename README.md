# AgentsVille Trip Planner

A multi-agent travel-planning system that builds day-by-day itineraries from real activity data, validates them with an evaluation harness, and revises plans until they pass.

## How it works
- **Structured outputs** with Pydantic models (VacationInfo, TravelPlan)
- **Evaluation loop** — candidate plans are scored by run_evals_tool before a final answer is allowed
- **Revision agent** — a THINK-ACT-OBSERVE cycle that fixes incompatible activities, weather conflicts, and budget overruns

*Notebook and run outputs are being added.*
