# AI Log Analysis Crew

## Overview

This project uses a sequential CrewAI workflow to analyse application logs and produce a structured incident report. Three agents review the same log data at different levels of responsibility, moving from basic profiling to detailed investigation and finally senior review.

All agents run locally through Ollama using the `llama3.1:8b` model. No OpenAI API key is required.

## Workflow

The crew runs in this order:

1. **Junior Data Analyst** profiles the logs, checks formatting, identifies services and severity levels, and flags unusual entries.
2. **Data Analyst** investigates the flagged activity, groups related events, classifies findings, and assigns severity and confidence scores.
3. **Senior Data Analyst** validates the findings, removes duplicates, rejects unsupported conclusions, and writes the final Markdown report.

The final report is written to:

```text
output/incident_report.md
```

## Agents

| Agent | Responsibility |
|---|---|
| `junior_data_analyst` | Log profiling, data quality checks, initial anomaly detection |
| `data_analyst` | Investigation, event correlation, classification, severity scoring |
| `seniordataanalyst` | Validation, deduplication, final incident report |

## Local Model Configuration

Each agent uses the following model:

```json
"llm": "ollama/llama3.1:8b"
```

Planning and delegation are disabled in every agent configuration:

```json
{
  "verbose": false,
  "allow_delegation": false,
  "planning": false,
  "max_iter": 10,
  "respect_context_window": true,
  "max_retry_limit": 2
}
```

This is important. If planning or delegation remains enabled without an explicitly configured model, CrewAI can attempt to use its default OpenAI model and fail with a missing API-key error.

## Prerequisites

- Python environment with CrewAI installed
- Ollama installed and running
- The `llama3.1:8b` model pulled locally

Check the model:

```bash
ollama list
```

Start Ollama:

```bash
ollama serve
```

## Running the Project

From the project root:

```bash
crewai run
```

To remove an earlier report before a fresh run:

```bash
rm -f output/incident_report.md
crewai run
```

## Verifying the Configuration

Check that every agent uses Ollama:

```bash
grep -R '"llm":' agents
```

Expected result:

```text
agents/seniordataanalyst.jsonc:   "llm": "ollama/llama3.1:8b",
agents/junior_data_analyst.jsonc: "llm": "ollama/llama3.1:8b",
agents/data_analyst.jsonc:        "llm": "ollama/llama3.1:8b",
```

Check that planning and delegation are disabled:

```bash
grep -R '"planning": true' agents
grep -R '"allow_delegation": true' agents
```

Both commands should return no output.

Check for accidental OpenAI model references:

```bash
grep -R '"llm": "openai' agents
```

This should also return no output.

## Example Findings

A completed run produced a report covering:

- Repeated failed login attempts against the `admin` account
- Database connection pool exhaustion in `order-service`
- Order creation latency and an open circuit breaker
- SQL injection and path traversal attempts against `web-frontend`

The report included severity levels, confidence scores, supporting log evidence, and recommended next actions.

## Current Limitations

The workflow runs correctly, but the quality of the analysis depends heavily on the local model. With `llama3.1:8b`, the final report showed several issues:

- Some important events were omitted, including privilege escalation, bulk data export, account lockout, and administrative path scanning.
- Brute-force login attempts were classified as an operational anomaly instead of a security event.
- The same brute-force finding appeared twice in the report.
- SQL injection and path traversal were merged into a single finding.
- Related operational incidents were presented separately without explaining their connection.

These are analysis-quality issues, not pipeline failures. The agents completed successfully and wrote the report as expected.

## Improving Report Accuracy

The senior agent should be required to account for every source event before writing the final report. A useful instruction is:

```text
Create a checklist of every distinct event in the source logs. Mark each event as Validated, Rejected, or Needs Human Review. Do not omit any event. Do not report the same event twice. Classify brute-force attempts, injection attempts, path traversal, privilege changes, and bulk data exports as security events. Explain relationships between related operational incidents instead of presenting them as unrelated.
```

Adding an event coverage table to the expected output also helps:

| Event | Status | Category | Reason |
|---|---|---|---|
| Failed admin logins | Validated | Security | Repeated attempts from one source |
| Bulk user export | Validated | Security | Unusual volume outside expected behaviour |

A larger local model, such as `qwen2.5:14b`, may also improve consistency if system memory allows it.

## Project Structure

```text
ai_project/
├── agents/
│   ├── junior_data_analyst.jsonc
│   ├── data_analyst.jsonc
│   └── seniordataanalyst.jsonc
├── output/
│   └── incident_report.md
├── crew.json
└── explanation.md
```

## Key Takeaway

The project demonstrates a working local multi-agent log-analysis pipeline using CrewAI and Ollama. The main lesson is that model selection and explicit agent instructions matter as much as the workflow itself. Disabling planning and delegation prevents unexpected OpenAI usage, while stricter validation rules improve the completeness and consistency of the final incident report.
