# KJM-AJOU Computational Research

This organization collects reusable computational research skills, command recipes, scripts, templates, and minimal examples for lab members and Codex-style coding assistants.

## Repository Map

- `Setting`: installation, environment setup, cluster usage, coupling, and verification guides.
- `LAMMPS`: LAMMPS calculation skills and input templates.
- `PLUMED`: metadynamics, collective variables, FES, and reweighting skills.
- `VASP`: DFT calculation setup, convergence, DOS, band, SQS, and defect skills.
- `Kwant`: transport, topological model, and band-structure skills.
- `COMSOL`: multiphysics model setup, parameter sweeps, and result export skills.
- `LLM`: scientific screening, recipe generation, literature extraction, and validation skills.

## Standard Repository Structure

Each tool repository should use this structure where applicable:

```text
README.md
AGENTS.md
skills/
commands/
scripts/
templates/
examples/
docs/
tests/
```

## Required Content For Each Skill

Each folder under `skills/` should include:

- `SKILL.md`: Codex-readable execution guide.
- `README.md`: human-readable explanation.
- `metadata.yaml`: tool, goal, required inputs, expected outputs, validation, limitations.
- `templates/`: safe input templates.
- `scripts/`: reusable preparation or analysis scripts.
- `examples/`: minimal non-sensitive examples.
- `tests/`: lightweight checks for scripts and parsers.
- `docs/`: theory notes, assumptions, and limitations.

## Security And Data Policy

Do not commit credentials, private cluster details, license files, proprietary binaries, raw unpublished data, restricted potentials, VASP `POTCAR`, COMSOL license/server details, or large generated outputs.

## Naming Rule

Repository names follow the user-facing tool name. Calculation folders under `skills/` follow the target goal or output quantity.
