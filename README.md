# EPAM Systems Engineer Revision

A production-quality revision repository for fresh graduates preparing for Cloud, DevOps, and Systems Engineering roles at EPAM-style delivery standards.

## How to use this repository

1. Start with the **Concept** sections to understand why a technology exists.
2. Study the **Internal working** sections to build troubleshooting depth.
3. Run the **Labs** in a disposable Linux VM or container.
4. Use **Interview questions** for spaced repetition.
5. Revisit **Common mistakes** before production work.

## Learning paths

| Level | Goal | Recommended approach |
|---|---|---|
| Beginner | Become comfortable with commands and terminology | Read concepts, run basic commands, explain outputs aloud. |
| Intermediate | Diagnose common failures | Practice debugging scenarios and labs without looking at answers first. |
| Production | Operate safely under real incidents | Focus on systemd, logs, permissions, networking, SSH hardening, and rollback thinking. |

## Sections

- [Linux](linux/README.md) — file systems, permissions, processes, users, groups, services, SSH, networking commands, shell scripting, systemd, logs, and cron.

## Repository principles

- Prefer understanding over memorization.
- Explain **why** before **how**.
- Treat every command as potentially production-impacting.
- Practice in isolated environments before running commands on shared systems.
- Keep notes on symptoms, hypotheses, commands, outputs, and conclusions.

## Suggested revision loop

```mermaid
flowchart LR
    A[Read concept] --> B[Run commands]
    B --> C[Break a lab safely]
    C --> D[Debug from symptoms]
    D --> E[Write incident notes]
    E --> F[Answer interview questions]
    F --> A
```
