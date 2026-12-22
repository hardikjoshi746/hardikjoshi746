<!--
  The animated graphics are in assets/: a desktop and a phone version of each, in dark and light.
  The missing space in "prefers-color-scheme:dark" is on purpose. GitHub rewrites the spaced form for
  anyone who fixes their theme, and then the phone images would show up on desktops.
-->

<p>
  <a href="https://github.com/hardikjoshi746">
    <picture>
      <source media="(max-width: 656px) and (prefers-color-scheme:dark)" srcset="assets/header-phone-dark.svg">
      <source media="(max-width: 656px)" srcset="assets/header-phone-light.svg">
      <source media="(prefers-color-scheme: dark)" srcset="assets/header-desktop-dark.svg">
      <source media="(min-width: 1px)" srcset="assets/header-desktop-light.svg">
      <img alt="Hardik Joshi. I build AI agents, and the checks they have to pass. The animation shows tasks being routed to Claude Haiku, Sonnet or Opus. An agent check sends one back, and the rest pass tests and review and are merged." src="assets/header-phone-light.svg">
    </picture>
  </a>
</p>

I'm a software engineer working on multi-agent systems, RAG and LLM evaluation. I co-founded **Zeus AI**, where our agents saved customers 10+ hours a week of manual Salesforce work. I've also built React and Spring Boot applications at Ipser Labs and cloud infrastructure at Virim Infotech, and I have a master's in Information Systems from Northeastern.

I care most about what happens after an agent says it's done: evaluation, tests, tracing and cost. In one project I cut token costs 4x. The best way to reach me is [LinkedIn](https://www.linkedin.com/in/hardikjoshi746).

## Projects

### [DevDocs Copilot](https://github.com/hardikjoshi746/DevDocs-Copilot)

Ask a question about a codebase and get an answer with its sources. When the evidence is weak, it declines instead of guessing.

<p>
  <a href="https://github.com/hardikjoshi746/DevDocs-Copilot">
    <picture>
      <source media="(max-width: 656px) and (prefers-color-scheme:dark), (min-width: 768px) and (max-width: 900px) and (prefers-color-scheme:dark)" srcset="assets/devdocs-phone-dark.svg">
      <source media="(max-width: 656px), (min-width: 768px) and (max-width: 900px)" srcset="assets/devdocs-phone-light.svg">
      <source media="(prefers-color-scheme: dark)" srcset="assets/devdocs-desktop-dark.svg">
      <source media="(min-width: 1px)" srcset="assets/devdocs-desktop-light.svg">
      <img alt="DevDocs Copilot demo. Asked what BackgroundTasks does in FastAPI, it finds strong sources and answers with a citation. Asked who approved a billing change, it finds too little evidence and declines to answer." src="assets/devdocs-phone-light.svg">
    </picture>
  </a>
</p>

- **Search:** embeddings and BM25, then cross-encoder reranking
- **In Claude Code:** an MCP server lets you ask without leaving your session
- **Measured:** prompt tuning cut unnecessary refusals from 18% to 8% on 50 answerable questions
- **Hardened:** prompt-injection checks, PII masking, OpenTelemetry traces and 100+ tests in CI

### [InfraLogs](https://github.com/hardikjoshi746/InfraLogs)

A self-hosted log platform I'm building now. The goal is to link errors across services and explain the likely cause in plain words.

- [x] Three FastAPI services that fail about 1 request in 5, so there is error traffic to study
- [x] One Docker image and Compose file that runs them all
- [ ] Log shipper and a Redis Streams queue, with a dead letter queue for failed entries
- [ ] Workers that clean up each entry and store it in Postgres
- [ ] Root cause analysis with Claude Haiku, behind a rule-based filter that keeps costs low

## Results from work

| Result | How |
| :-- | :-- |
| **45%** faster agents | Sent simple tasks to Claude Haiku and Sonnet, and heavy research to Opus |
| **40%** fewer errors | Added an agent that reviews AI-generated code before it reaches the tests |
| **500+** APIs under test | Built an API test framework with 1,500+ automated tests that run in CI/CD |
| **7,500+** concurrent requests | Load-tested the multi-agent system behind Zeus AI |
| **50%** faster deployments | Automated releases with GitHub Actions and AWS CodePipeline |
| **30%** faster API responses | Tuned Java Spring Boot services and their SQL schemas |

## Stack

**Languages** &nbsp; `Python` `TypeScript` `JavaScript` `Java` `Go` `SQL`

**AI** &nbsp; `Claude API` `MCP` `RAG` `LangGraph` `LangChain` `AWS Bedrock`

**Testing** &nbsp; `Playwright` `pytest` `Postman` `LLM evaluation` `load testing`

**Backend and web** &nbsp; `FastAPI` `Spring Boot` `Node.js` `React` `PostgreSQL` `Redis`

**Cloud** &nbsp; `AWS` `Docker` `Kubernetes` `Terraform` `GitHub Actions` `OpenTelemetry`
