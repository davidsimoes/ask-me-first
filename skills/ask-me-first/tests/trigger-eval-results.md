# Trigger check, 29.12.2026

One blind pass: a tool-less `claude -p` (claude-opus-5-5) saw only the skill's description and the 20 prompts from `trigger-evals.json`, shuffled, without the expected answers, and said for each whether it would load the skill.

Result: 20 of 20 right. 10 of 10 should-fire prompts fired, 0 of 10 near-misses fired.

This is a judgment of the description on its own, not the skill-creator harness that runs real Claude Code sessions. It shows the description separates the cases; it does not prove how often Claude loads it among many other skills.
