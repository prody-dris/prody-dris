# Nihaan Mohammed

B.Com grad who went from managing government field projects in Punjab to managing AI-powered SaaS products. Somewhere in between, Eliezer Yudkowsky and Nate Soares broke my brain in the best way possible.

I'm a Product Manager at [Dhwani RIS](https://dhwaniris.com), where I run multiple product lines -- grants management (mGrant), CSR compliance, NGO tooling, and the company's AI implementation strategy. The stack is Frappe/ERPNext, the clients are enterprises and governments, and the problems are the kind where getting it wrong means real money doesn't reach real people.

Before this, I spent two years on the ground with the Government of Punjab -- started in the field, ended as Digital Team Lead running IT at the district level. That taught me more about how systems actually work (and fail) than any MBA ever could. Before that, freelance consulting in project management, and a stint at Global Governance Initiative doing policy research.

The rationality rabbit hole started in 2020. Read the wrong LessWrong post, then the next one, then the sequences, then MIRI papers, and now I double-check everything -- my assumptions, my models, my priors. Yudkowsky, Soares, Bostrom -- they didn't teach me AI. They taught me how to think about thinking. That turned out to be more useful for product management than any framework ever published.

I run Claude Code in bypass mode every day. I built a [safety kit](https://github.com/prody-dris/claude-code-pm-toolkit) for it because the alternative was waiting for something to go catastrophically wrong. The map is not the territory, especially when the territory has `rm -rf` in it.

---

## What I'm working on

**Day job:** mGrant platform -- grant lifecycle management for corporate donors (CSR/FCRA), NGO-facing sub-grant management, MCA Section 135 compliance. Enterprise SaaS where the edge cases are literally laws.

**Side quest:** Figuring out how non-technical PMs can use AI agents without accidentally destroying production servers. Turns out the answer is "hooks, guardrails, and healthy paranoia."

**Always:** Updating my priors.

---

## Repos

### mGrant -- Grant Management Platform

| Repo | What | Stack |
|------|------|-------|
| [mgrant-v3](https://github.com/prody-dris/mgrant-v3) | Core platform -- Donor, CSR, NuO, client apps | Frappe/Python/JS |
| [mgrant-nuo](https://github.com/prody-dris/mgrant-nuo) | NGO-facing -- sub-grants, FCRA, results framework | Frappe/Python/JS |
| [mgrant-v2-legacy](https://github.com/prody-dris/mgrant-v2-legacy) | V2 legacy -- migration artifacts | Node/MongoDB |

### mForm -- Data Collection (Legacy)

| Repo | What | Stack |
|------|------|-------|
| [mform-v2-legacy](https://github.com/prody-dris/mform-v2-legacy) | Mobile data collection platform | Node/Angular/React |
| [dashboard_idh](https://github.com/prody-dris/dashboard_idh) | IDH dashboard POC | Standalone |
| [dashboard_idh_mForm](https://github.com/prody-dris/dashboard_idh_mForm) | IDH mForm dashboard | Standalone |

### AI and Tools

| Repo | What | Status |
|------|------|--------|
| [claude-code-pm-toolkit](https://github.com/prody-dris/claude-code-pm-toolkit) | Claude Code Safety Kit -- 6 hooks for bypass mode | Public |
| [dhwani-ris-ai-hub](https://github.com/prody-dris/dhwani-ris-ai-hub) | AI skills hub -- product + builder skills for the team | Active |
| [token-burn](https://github.com/prody-dris/token-burn) | LLM token usage and cost tracking | Active |
| [mcp-m365-config](https://github.com/prody-dris/mcp-m365-config) | Microsoft 365 MCP integration for Claude Code | Blocked on admin consent |

### Company Infrastructure

| Repo | What |
|------|------|
| [security-hub](https://github.com/prody-dris/security-hub) | Security policies, VAPT, ISO 27001, DPDP compliance |

### Personal

| Repo | What |
|------|------|
| [life-as-a-career](https://github.com/prody-dris/life-as-a-career) | Career development -- resume, certs, portfolio |
