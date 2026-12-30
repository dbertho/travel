# travel-planner

A conversational travel agent built with the [Mistral Agents SDK](https://docs.mistral.ai/studio/agents/overview). It orchestrates seven subagents to create memorable, reality-checked travel plans.

## How it works

The root agent (`travel-planner` in `main.py`) chats with you to pin down the trip — including your
nationality (for visa and entry checks) and the loyalty programs you belong to (for budget
savings) — then orchestrates:

| Subagent | Role |
| --- | --- |
| `transporter` | Expert travel planner for transport and logistics: flights, trains, airport transfers, car rental, local transport, plus practical tips (payment methods, local apps, passes) |
| `foodie` | Interesting and delicious places to eat and drink, matching tastes, dietary needs and budget |
| `scout` | Best activities in the area: sights, museums, outdoor activities, events on the trip dates |
| `photographer` | Best photography spots, with the best time of day to shoot and access tips |
| `paperwork` | Administrative requirements: visas and entry rules for your nationality, permits (e.g. hiking), mandatory reservations, health and customs formalities |
| `coinmaster` | Budget guardian: verifies the price of every option, totals the cost against the budget, and finds savings including loyalty program options |
| `traveller` | A demanding customer who challenges the orchestrator's draft plan, up to 2 rounds |

The five specialists run in parallel, each researching the live web through Mistral's built-in
`web_search` connector (`agents.pattern.connector.WebSearch()`), searching in **English and in the
destination's local language** and cross-checking both, so the local perspective is included. The
orchestrator merges their reports into a draft itinerary, then sends it to `coinmaster` (price and
budget audit) and `traveller` (demanding-customer challenge) in parallel, revises (at most 2
rounds), and presents the final plan with sources and a verified budget.

The agent runs with `NoSandbox`: the subagents only call the web search connector, so no code
execution environment is needed.

## Models

Each agent uses the smallest model that fits its workload, to keep cost and latency down:

| Agent | Model | Why |
| --- | --- | --- |
| `travel-planner` (orchestrator) | `mistral-5-flash` ($0.21/$0.60 per M tokens) | Frontier reasoning for agentic workloads at a third of Large 4's price; simple chat turns never spawn subagents |
| `transporter`, `foodie`, `scout`, `photographer`, `paperwork`, `coinmaster` | `mistral-5-flash` ($0.21/$0.60) | Built for agentic workloads: web research, function calling and built-in tools, with a 1M-token context for long reports |
| `traveller` | `mistral-5-nano` ($0.105/$0.30) | The simplest task — reacting to a draft as a demanding customer, no tools — on the latency- and cost-optimized model |

Both Mistral 5 models are Public Preview; if one misbehaves, the fallbacks are `mistral-large-latest`
(orchestrator) and `mistral-small-latest` (specialists), changed in the model constants at the top of
`main.py`.

## Run it locally

Set `MISTRAL_API_KEY` in your shell or in `.env` (git-ignored, never committed), with a key from
Studio's [API keys](https://console.mistral.ai/api-keys) page. Then:

```bash
uv sync --frozen
uv run agents chat        # chat with the agent in this process
uv run agents chat -m "Plan a weekend in Lyon for two food lovers"   # one message, then exit
```

## Deploy it (Mistral Cloud, managed)

The project deploys with `mistral agents deploy`, which builds the commit you pushed. Prerequisites:

- a GitHub repository holding this project, with the Mistral GitHub App installed on it and GitHub
  connected in Mistral Studio;
- pay-as-you-go activated on the organization (managed deployments are refused without it);
- a workspace role with Workflows access (Developer or Workspace Contributor).

```bash
git push -u origin HEAD
uv run agents deploy
```

The deploy prints a link to chat with the agent in Vibe Code Web
(`https://chat.mistral.ai/managed-agents/travel-planner`), and the agent is also reachable with
`uv run agents chat travel-planner` or `agents.Agent.load_from(agent_name="travel-planner")`.

## Project layout

- `main.py` — the orchestrator and the seven subagents (instructions, connectors, subagent policy)
- `mistral.json` — marks this folder as an agent project
- `Dockerfile`, `.python-version`, `pyproject.toml`, `uv.lock` — the managed deploy build
