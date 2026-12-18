![Felipe Ascari, Senior Software Engineer. Go, Distributed Systems, Agent skills](assets/banner.svg)

English · [Português](README.pt-BR.md)

---

Hey, I'm Felipe. I've built software for more than 15 years, in Go since 2022, on high-volume distributed systems where a wrong number costs real money. Fintech, payments, crypto and blockchain are where Go earns its keep for me, thanks to how naturally it handles concurrency. Today I build an offer pricing orchestrator at McGraw Hill.

I came up as a Java fanboy who defended *Spring Boot* to anyone within earshot and once wrote a `JOptionPane.showInputDialog` call on paper for a college exam, imports included. Along the way I shipped *JavaScript*, *Angular* and *React*, and wrote production code in *Kylix* (*Delphi for Linux*, I promise I'm not making it up), *PowerBuilder* and *Dataflex*. A dinosaur on paper, not in practice: I still chase whatever shows up new in IT with the energy of someone who graduated yesterday.

Hope you find something in these repos worth your time. Cheers. :beers:

---

## Agent skills and tooling

Good practices in code, architecture and process still matter when an AI agent writes the code. These two projects turn them into something an agent can load and run.

| Project | What it does |
|---|---|
| [skills](https://github.com/fascari/skills) | Agent skills for software engineering: a task flow from an unclear ticket to a reviewed commit, Go rules drawn from the Google and Uber guides and Effective Go, and one installer for Claude Code, Codex, Copilot and OpenCode. [Browse the skills](https://felipeascari.dev/skills/) |
| [go-gates](https://github.com/fascari/go-gates) | A command line tool that checks a Go change in one command: gofmt, go vet, golangci-lint, style rules, the commands your CI runs and tests, each with a clear PASS or FAIL. Skipped checks never count as a pass, and no AI model is involved. |

```bash
go install github.com/fascari/go-gates/cmd/go-gates@v0.1.1
```

---

## Areas of interest

- Distributed systems, coordination and consensus
- Event-driven architectures and async messaging
- Fintech, payments and crypto infrastructure
- Concurrency and synchronization in Go
- Observability, SLOs and reducing MTTR
- Clean architecture, DDD and explicit system boundaries
- Agent skills and deterministic checks for AI-assisted engineering

---

## Stack

**Languages**

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Solidity](https://img.shields.io/badge/Solidity-363636?style=flat&logo=solidity&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-003B57?style=flat&logo=sqlite&logoColor=white)

**Backend & messaging**

![gRPC](https://img.shields.io/badge/gRPC-244c5a?style=flat&logo=google&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat&logo=apachekafka&logoColor=white)
![NATS](https://img.shields.io/badge/NATS-27AAE1?style=flat&logo=natsdotio&logoColor=white)
![GraphQL](https://img.shields.io/badge/GraphQL-E10098?style=flat&logo=graphql&logoColor=white)

**Cloud & infra**

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonaws&logoColor=white)
![GCP](https://img.shields.io/badge/GCP-4285F4?style=flat&logo=googlecloud&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat&logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)

**Data & observability**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)
![DynamoDB](https://img.shields.io/badge/DynamoDB-4053D6?style=flat&logo=amazondynamodb&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-425CC7?style=flat&logo=opentelemetry&logoColor=white)
![Datadog](https://img.shields.io/badge/Datadog-632CA6?style=flat&logo=datadog&logoColor=white)
![New Relic](https://img.shields.io/badge/New_Relic-008C99?style=flat&logo=newrelic&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat&logo=grafana&logoColor=white)

**Blockchain**

![Ethereum](https://img.shields.io/badge/Ethereum-3C3C3D?style=flat&logo=ethereum&logoColor=white)
![Hardhat](https://img.shields.io/badge/Hardhat-FFF100?style=flat&logo=hardhat&logoColor=black)
![Foundry](https://img.shields.io/badge/Foundry-000000?style=flat&logoColor=white)

**AI tooling**

![Claude](https://img.shields.io/badge/Claude-D97757?style=flat&logo=claude&logoColor=white)
![OpenAI Codex](https://img.shields.io/badge/OpenAI_Codex-412991?style=flat&logo=openai&logoColor=white)
![GitHub Copilot](https://img.shields.io/badge/GitHub_Copilot-181717?style=flat&logo=githubcopilot&logoColor=white)
![opencode](https://img.shields.io/badge/opencode-2D2D2D?style=flat&logo=opencode&logoColor=white)
![Grok](https://img.shields.io/badge/Grok-000000?style=flat&logo=grok&logoColor=white)

---

## Featured projects

Each started as a question I could not answer cleanly at work. A repo to isolate the problem and push it until something broke or clicked.

| Project | What it explores |
|---|---|
| [cashback-platform](https://github.com/fascari/cashback-platform) | Go monorepo issuing cashback as ERC-20 tokens on Ethereum via go-ethereum and Solidity, with NATS JetStream and gRPC |
| [tcp-message-processor](https://github.com/fascari/tcp-message-processor) | Stateful TCP server handling concurrent job distribution with cryptographic validation |
| [exchange-crypto-service-api](https://github.com/fascari/exchange-crypto-service-api) | REST API for crypto exchange operations, covering order routing, rate handling and third-party integrations |
| [token-swap-workbench](https://github.com/fascari/token-swap-workbench) | Go + React workbench for quoting, submitting and orchestrating bot transactions against a simulated Rust chain service |
| [kv-store](https://github.com/fascari/kv-store) | Key-value store built from scratch, focused on correctness and the internals most databases abstract away |
| [go-runtime-demo](https://github.com/fascari/go-runtime-demo) | Go runtime mechanics and blockchain primitives, kept minimal on purpose |
| [offer-eligibility-service](https://github.com/fascari/offer-eligibility-service) | Rule engine for offer eligibility, designed around extensible business constraints |

---

## Writing

I write about Go internals, concurrency patterns, distributed systems and OpenTelemetry instrumentation. Long-form on [felipeascari.dev](https://felipeascari.dev), cross-posted on [dev.to](https://dev.to/felipe_ascari), [Medium](https://medium.com/@felipe.ascari_49171) and [LinkedIn](https://www.linkedin.com/in/felipe-ascari/). Writing helps me think through things I am not fully sure about yet.

---

## Get in touch

Want to chat or just say hi? Easiest paths below. For the long form of who I am and what I've shipped, head to [felipeascari.dev](https://felipeascari.dev).

[![Website](https://img.shields.io/badge/felipeascari.dev-111827?style=flat&logo=githubpages&logoColor=white)](https://felipeascari.dev)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/felipe-ascari/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:felipe.ascari@gmail.com)
[![dev.to](https://img.shields.io/badge/dev.to-0A0A0A?style=flat&logo=devdotto&logoColor=white)](https://dev.to/felipe_ascari)
[![Medium](https://img.shields.io/badge/Medium-000000?style=flat&logo=medium&logoColor=white)](https://medium.com/@felipe.ascari_49171)
