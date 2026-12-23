# AI Command Center — a team of business agents, and one place to approve what they recommend

> Scheduled AI agents watch sales, cash, margin, materials, operations and customers on live data. A CEO agent writes the daily brief, and leadership approves or rejects each recommended action.

**Live demo (synthetic data):** https://chitransh1410.github.io/ai-command-center/

![Today — what the agents found, each with the chain of evidence](docs/images/today.png)

## The business problem

Leadership had plenty of dashboards and still had to *find* the problems themselves. The important signals were cross-functional, for example a customer with large late orders who is also over the credit limit and has cheques bouncing. They sat across sales, finance and operations data, and nobody owned joining them. Decisions were made in meetings with no record of what was recommended or why.

## Who uses it

- **CEO, CFO, Director**: read the brief, decide on actions
- **Analyst (me)**: owns the agents, data gaps and the platform

## Use case: how it works day to day

1. Each morning the agents run on fresh BI data. Each writes its findings and a status (on track / watch / blocked) to a shared store.
2. The **CEO agent** reads all the findings and writes *Today's call*: the 3 decisions that matter and who should make each one.
3. The Today view shows the top findings, each with the evidence chain (e.g. *Open orders → Receivables → Credit limits*) and a **Send to CFO** button.
4. Each recommended action lands in the **approval queue** with its value, priority and reasoning. Approve or reject it, and add a condition if needed.
5. What-if, Forecast, Cash flow and Customers views let leadership test a decision before making it. **Ask** answers ad-hoc questions in plain English.

## What I built

- 10 agent roles: Cash & Receivables, Sales & Pipeline, Finance & Margin, Materials & Procurement, Operations & Fulfilment, Customer Health, Growth & Strategy, People, Quality, and the CEO agent that synthesises the rest
- Shared document store (`hq/kpis`, `hq/brain`, `hq/brief`, `agents/*`, `actions/*`) as the contract between the agents and the UI
- Approval workflow with audit trail (who decided, when, with what condition)
- Data-gap register: agents report what data they *couldn't* trust instead of guessing
- Text-to-speech brief, voice questions, and a scenario (what-if) calculator

## Architecture

![Architecture](docs/images/architecture.png)

## How I delivered it (FDE approach)

- Designed the agents around **decisions leadership actually takes** (release orders against cheques, lift credit holds, reprice below-cost orders), not around data domains
- Made "blocked / no data" a first-class status so the system admits gaps instead of hiding them
- Started with the three agents tied to cash, then added the others as each one proved useful

## Outcome

- Cross-functional risks show up as one finding with its evidence, instead of three partial reports
- Every recommendation has an owner, a value and a recorded decision
- Leadership's morning check is now a single screen

## Screenshots

**Decide — today's call and the approval queue**

![Decide — today's call and the approval queue](docs/images/overview.png)

**Agent roster and data gaps**

![Agent roster and data gaps](docs/images/agents.png)

**Customers**

![Customers](docs/images/customers.png)

**What-if**

![What-if](docs/images/whatif.png)

## Tech stack

LLM agents on a schedule · BI-layer queries · shared document DB · vanilla JS UI · canvas/SVG charts · TTS & dictation

## Run it

```bash
python -m http.server 8000
# open http://localhost:8000   (seeded from demo-seed.js)
```

## About the data

This tool was built for and used inside a mid-size manufacturer in the GCC. **Everything in this repository is demo data.** Companies, people, products, item codes and every figure are generated from scratch; none of it comes from the real business. The code is the real code that ran in production. It has a small shim (`demo-runtime.js`) that stands in for the hosted runtime it used (shared database, signed-in user, LLM and MCP calls), so it runs as a static page.

## Author

**Chitransh Meena** — Data Analyst working as a forward-deployed builder inside a manufacturing business: sitting with the people who run sales, the plant, procurement and finance, then shipping the tool that fixes their problem.

[GitHub](https://github.com/Chitransh1410) · [LinkedIn](https://www.linkedin.com/in/chitransh141) · [Portfolio](https://chitransh1410.github.io)
