# Ceramic Operations Skills

Two reusable Agent Skills for a ceramic sample and product evaluation workflow:

- [Ceramic Sample QC](skills/ceramic-sample-qc/SKILL.md) — sample intake, lab testing, comparison, approvals, and record integrity.
- [Ceramic Factory Trials](skills/ceramic-factory-trials/SKILL.md) — pilot and production-line trials, scale-up, corrective action, and release decisions.

Each skill is a standalone SKILL.md with the standard Agent Skills YAML frontmatter. The instructions are based on the sample tracker workflow: permanent sample IDs, supplier records, separate technical and commercial decisions, append-only QC/history, and factory trials linked to their source sample.

## Use in Iconik

Import each skill from its SKILL.md file in the Harness Builder. If the builder accepts a GitHub source URL, use the repository or raw file URL for the corresponding skill. Keep the two skills separate so each can be added only to the harness or workstream where it applies.

## Files

- skills/ceramic-sample-qc/SKILL.md
- skills/ceramic-factory-trials/SKILL.md
