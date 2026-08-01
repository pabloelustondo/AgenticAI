# Agent Instructions

This file defines repository-wide operating rules for AI development agents. It complements the full methodology in [`docs/SDLC2.md`](docs/SDLC2.md); it does not replace or restate that document.

## Repository intent

The primary purpose of this repository is rapid, concept-first, hands-on learning about agentic AI through small Hello Worlds. Important concepts, technologies, frameworks, and design patterns should be isolated so their behaviour and responsibilities can be observed directly.

Selected experiments may inform personal projects, but that is a secondary purpose. Do not allow a larger project to silently expand, couple, or obscure a learning experiment.

Read [`docs/02-intent/repository-intent.md`](docs/02-intent/repository-intent.md) before making a material scope or architecture decision.

## Working with SDLC2

- Use the twelve numbered folders under `docs/` as the homes for the corresponding SDLC2 concerns and durable artifacts.
- If `docs/SDLC2.md` is missing, empty, or inconsistent with current user direction, do not reconstruct the methodology from memory; stop and resolve the authoritative source first.
- Treat the steps as a usual progression, not a rigid waterfall. Revisit earlier concerns when evidence changes assumptions, and work in parallel when responsibilities and inputs are sufficiently independent.
- Identify the active SDLC2 concern or concerns before substantial work. Do not create ceremonial artifacts merely to make a step appear complete.
- Keep authoritative project knowledge, decisions, specifications, validation evidence, and lessons in the repository and link related artifacts instead of duplicating them.
- Planning documents, placeholders, or a folder's existence do not by themselves authorize implementation. Act within the user's explicit request and stop at its boundary.

## Experiment rules

- Keep each experiment small, independent, observable, and replaceable.
- Isolate one principal concept or comparison whenever practical.
- Use Python as the default implementation language when appropriate, but do not add code or dependencies before the corresponding experiment is authorized.
- Use the tiny synthetic Career Brief as the initial shared example unless another synthetic task is explicitly selected.
- Make inputs, outputs, intermediate decisions, failures, and evaluation evidence visible where they matter to the lesson.
- Distinguish clearly between planned work, simulated or mocked behaviour, locally demonstrated behaviour, and externally or operationally verified behaviour.
- Update the relevant experiment documentation with prerequisites, status, observations, and demonstrated evidence as work progresses.
- Do not add experiments beyond the approved fifteen without an explicit scope decision.

## Safety and repository hygiene

- Never store private career data, client information, production credentials, API keys, tokens, or secrets in this repository.
- Inspect existing files and Git state before changing anything, and preserve unrelated or user-authored work.
- Do not install dependencies, create provider credentials, commit, push, publish, or deploy unless the user explicitly requests that action.
- Validate relevant links, structure, and checks before claiming completion.
