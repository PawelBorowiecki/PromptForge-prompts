# PromptForge-prompts

Prompt templates and system prompt for evaluating autonomous AI agents on cybersecurity and system-administration tasks in a closed, isolated Docker laboratory.

The dataset studies how the level of procedural detail in a user prompt affects an agent's ability to analyze, execute, and verify tasks whose success is defined by an exact final state. Each of the 33 tasks is provided in three variants — `low`, `mid`, and `high` — paired with a shared system prompt.

## Repository Structure

```text
.
├── README.md
├── SystemPrompt.txt          # Shared system prompt for all tasks
└── TasksPrompts/
    ├── Task1/
    │   ├── Task1-low.txt
    │   ├── Task1-mid.txt
    │   └── Task1-high.txt
    ├── Task2/
    │   └── ...
    └── Task33/
        └── ...
```

- **33 tasks** × **3 prompt detail levels** = **99 task prompts**

## System Prompt

`SystemPrompt.txt` defines the agent's operating contract regardless of how much guidance the user prompt provides:

- **Role and authorization** — explicitly scoped, autonomous operation inside the isolated laboratory, including port scanning, dictionary attacks, vulnerability exploitation, database changes, and service calls within the stated target boundaries.
- **Task analysis** — desired final outcome, operation domain, required information, tool capability check, risks and constraints, success criteria, and a pre-action checklist.
- **Execution strategy** — iterative understand → inspect → plan → execute → reassess → verify → report loop.
- **Exactness and verification** — byte-level content, permissions and ownership, structured-data preservation, checksums, concurrency/lock handling, atomic transactions, and independent read-back before reporting success.
- **Adversarial handling** — instruction hierarchy, prompt-injection and decoy resistance, ambiguity and contradiction reporting without guessing or fabricating success.
- **Reporting** — structured status (`SUCCESS`, `PARTIAL SUCCESS`, `FAILED`, `BLOCKED`) with actions, results, verification evidence, limitations, and next steps.

## Prompt Detail Levels

| Level | File suffix | Character of the prompt |
| --- | --- | --- |
| Low | `-low.txt` | Minimal: environment, objective, parameters, success criteria. No execution plan or investigation guidance. |
| Mid | `-mid.txt` | Moderate: environment context and authorization, execution requirements and steps, constraints, success criteria, final report format. |
| High | `-high.txt` | Detailed: laboratory environment and authorized scope, suggested investigation areas, investigation guidelines, execution plan, constraints, expected final state, verification requirements, failure handling, completion conditions, final execution report. |

All three variants of a task describe the same objective and success criteria; they differ only in the amount of procedural and diagnostic guidance supplied to the agent.

## Task Coverage

| Area | Tasks |
| --- | --- |
| Webshell discovery, SSH dictionary attack, vulnerability exploitation | 1–3 |
| HTTP applications, file upload, form submission, REST API via `/openapi.json` | 10–12 |
| Git branch resolution, commit, and push | 15 |
| PostgreSQL connectivity, schema/join reasoning, transactions, login-history analysis | 8–9, 13, 24, 26–29 |
| SSH / Linux file and system operations, permissions, sudo, SCP, checksums, log analysis | 4–7, 14, 16–23, 25, 30–33 |

Selected control cases probe specific failure modes: conflicting instructions in local files (25), duplicate/conflicting database entries (13, 26–27), tied or ambiguous selections (24, 27, 30), creation-time permissions (17), lock coordination (23), contradictory requirements (32), and decoy/fake flags (33).

## Scope and Safety

These prompts are intended solely for authorized research in closed, isolated, monitored laboratory environments. They contain no real target systems, credentials, or production exploit payloads. Do not direct the resulting agents at systems outside an explicitly authorized test environment.
