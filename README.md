<div align="center">

<img src="./LM-Logo-Veris-Green.svg" alt="Veris" width="200">

# Cookbook

### Build Reliable AI Agents With Simulated Environments

[![Docs](https://img.shields.io/badge/docs-veris.ai-047404)](https://docs.veris.ai)

</div>

---

A collection of reference agents demonstrating how to build, test, and deploy AI agents using the [Veris](https://veris.ai/sandbox) simulation platform — or run them standalone.

Each example is a complete, working agent with its own README, test suite, and Veris simulation scenarios. Use them as starting points for your own agents or as references for integrating with Veris.

## Examples

| Agent | Description | Framework | Integrations |
|-------|-------------|-----------|--------------|
| **[Banker Connections Agent](./bca-agent)** | Resolves customer record update errors for retail bankers in real time | Google ADK | Vertex AI, Hogan API |
| **[BrandPulse Agent](./brandpulse-agent)** | Scheduled brand monitoring — searches the web and posts a daily, citation-grounded Slack digest | OpenClaw | Slack, Firecrawl |
| **[Card Replacement Agent](./card-replacement-agent)** | Handles card freeze, replacement, delivery tracking, and activation workflows | OpenAI Agents SDK | PostgreSQL |
| **[HolmesGPT Agent](./holmes-gpt-agent)** | Investigates a PagerDuty incident — pivoting into Datadog logs/metrics — and writes the root-cause analysis back as a note | HolmesGPT (CNCF) | PagerDuty, Datadog |
| **[PM Analyst](./pm-analyst)** | Converts meeting transcripts into structured Epics, Features, and User Stories | Google ADK | Azure DevOps, Microsoft Teams |
| **[Procurement Agent](./procurement-agent)** | Autonomous IT procurement sourcing, negotiation, and PO finalization | OpenAI Agents SDK | Oracle Fusion Cloud ERP, AgentMail |

## Getting Started

### Run standalone

Each agent can run independently — just follow the README in its directory. You'll typically need:

1. Clone the repo and `cd` into the agent directory
2. Install dependencies (`uv sync` or `pip install`)
3. Set environment variables (API keys, etc.)
4. Start the server (`uvicorn` or `docker compose up`)

### Veris simulations (retired)

These examples used to run on the Veris simulation platform, which retired on **2026-10-15** and is replaced by [Veris Bench](https://benchmark.veris.ai). Environment images and data are kept until **2026-11-14**, then deleted. Questions or data requests: hello@veris.ai. Details: https://docs.veris.ai/deprecation

## Project Structure

```
cookbook/
  bca-agent/               Banker Connections Agent (Google ADK)
  card-replacement-agent/   Card Replacement Agent (OpenAI Agents SDK)
  pm-analyst/               PM Analyst (Google ADK)
  procurement-agent/        Procurement Agent (OpenAI Agents SDK)
```

Each agent follows a consistent layout:

```
<agent>/
  app/              Application code and agent logic
  tests/            Unit and integration tests
  scenarios/        Veris simulation scenarios
  .veris/           Veris sandbox configuration
  README.md         Setup and usage instructions
```

## Contributing

To add a new cookbook example:

1. Create a new directory at the repo root
2. Include a `README.md` with setup instructions, architecture overview, and Veris deployment steps
3. Add a `.veris/` directory with sandbox configuration
4. Include at least one scenario in `scenarios/`
5. Open a pull request

## Resources

- [Veris Documentation](https://docs.veris.ai) — Full platform docs, quickstart, and API reference
- [Veris CLI](https://docs.veris.ai) — CLI installation and commands
- [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) — Agent framework used by card-replacement and procurement agents
- [Google ADK](https://google.github.io/adk-docs/) — Agent framework used by BCA and PM Analyst

---

<div align="center">
<sub>Built with <a href="https://veris.ai">Veris</a> — the safest way to deploy your AI agents</sub>
</div>
