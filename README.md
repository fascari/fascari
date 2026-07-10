# Felipe Ascari

Senior Go Engineer · Distributed Systems · Financial Infrastructure

---

Hey, I'm Felipe, a senior software engineer with 15+ years in the trade. These days I spend most of my time in Go, especially in the spaces where it really earns its keep, like fintech, crypto, blockchain, payments, and anything else that benefits from how naturally the language handles concurrency and parallelism.

I came up as a Java fanboy, the kind who'd defend *Spring Boot* to anyone within earshot, who actually read books about *CDI* (yes, that was a thing), and who'd swear on a stack of *Effective Java* that *JPA* was the greatest *ORM* ever conceived. I once hand-wrote a `JOptionPane.showInputDialog` call on paper for a college exam, every import, every parameter, from memory (and not particularly proud of that, in hindsight). I've stared down `NullPointerException`s for entire afternoons, scrolled through stack traces too long for a 4K monitor, and joked about running containers with 100GB of RAM (only half joking, I swear).

Along the way I've also shipped *JavaScript*, *Angular*, *AngularJS*, and *React*, fancy stuff, sure, but I've also written real production code in *Kylix* (*Delphi for Linux*, I promise I'm not making it up), *PowerBuilder*, and *Dataflex*, names that probably mean nothing to anyone under thirty. So yeah, I'm a bit of a dinosaur on paper, but not really in practice. I'm still out here chasing whatever shows up new in IT with the same restless energy as someone who graduated yesterday and won't shut up about it.

Hope you find something in these repos worth your time. Cheers. :beers:

---

## Areas of interest

- Distributed systems, coordination and consensus
- Event-driven architectures and async messaging
- Fintech, payments and crypto infrastructure
- Concurrency and synchronization in Go
- Observability, SLOs and reducing MTTR
- Clean architecture, DDD and explicit system boundaries
- AI-assisted engineering workflows and agent orchestration

---

## Stack

**Languages**

![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Solidity](https://img.shields.io/badge/Solidity-363636?style=for-the-badge&logo=solidity&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

**Backend & messaging**

![gRPC](https://img.shields.io/badge/gRPC-244c5a?style=for-the-badge&logo=google&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
![NATS](https://img.shields.io/badge/NATS-27AAE1?style=for-the-badge&logo=natsdotio&logoColor=white)
![GraphQL](https://img.shields.io/badge/GraphQL-E10098?style=for-the-badge&logo=graphql&logoColor=white)

**Cloud & infra**

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

**Data & observability**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![DynamoDB](https://img.shields.io/badge/DynamoDB-4053D6?style=for-the-badge&logo=amazondynamodb&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-000000?style=for-the-badge&logo=opentelemetry&logoColor=white)
![Datadog](https://img.shields.io/badge/Datadog-632CA6?style=for-the-badge&logo=datadog&logoColor=white)
![New Relic](https://img.shields.io/badge/New_Relic-008C99?style=for-the-badge&logo=newrelic&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)

**Blockchain**

![Ethereum](https://img.shields.io/badge/Ethereum-3C3C3D?style=for-the-badge&logo=ethereum&logoColor=white)
![Solidity](https://img.shields.io/badge/Solidity-363636?style=for-the-badge&logo=solidity&logoColor=white)
![Smart Contracts](https://img.shields.io/badge/Smart_Contracts-627EEA?style=for-the-badge&logo=ethereum&logoColor=white)
![Hardhat](https://img.shields.io/badge/Hardhat-FFF100?style=for-the-badge&logo=hardhat&logoColor=black)
![Foundry](https://img.shields.io/badge/Foundry-000000?style=for-the-badge&logoColor=white)

**AI tooling**

![Copilot](https://img.shields.io/badge/Copilot%20CLI-000000?style=for-the-badge&logo=githubcopilot&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=anthropic&logoColor=white)
![Grok](https://img.shields.io/badge/Grok-000000?style=for-the-badge&logo=x&logoColor=white)
![Agentic Workflows](https://img.shields.io/badge/Agentic_Workflows-000000?style=for-the-badge&logo=githubcopilot&logoColor=white)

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

Want to chat or just say hi? Easiest paths below. If you prefer the long form of who I am and what I've shipped, head to [felipeascari.dev](https://felipeascari.dev).

[![Website](https://img.shields.io/badge/felipeascari.dev-111827?style=for-the-badge&logo=githubpages&logoColor=white)](https://felipeascari.dev)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/felipe-ascari/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:felipe.ascari@gmail.com)
[![dev.to](https://img.shields.io/badge/dev.to-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white)](https://dev.to/felipe_ascari)
[![Medium](https://img.shields.io/badge/Medium-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@felipe.ascari_49171)
