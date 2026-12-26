# Current work: agentic-jade

Status: `active`. Everything built so far is on `main`, including starting from the current settings. The project moved here from transformer-explainer on 2026-12-26. Gate: G4, conditional.

Known gaps: no run with a real language model, no real simulator (the plant is invented), a simulation that hangs is not stopped, DLLs are untested.

Next action: the owner runs it with an LLM key on a laptop (README, "On your laptop"). To compare a model with the rules, run `agentic-jade bench --advisor claude --repeats 5` (or `--advisor llm`) and add the result to `docs/BENCHMARK.md`.
