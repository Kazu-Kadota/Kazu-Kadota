<h1 align="center">Hi, I'm Kazuyuki Kadota 👋</h1>

<p align="center">
  <b>Senior Software Engineer &amp; Tech Lead</b> · TypeScript / Node.js · AWS serverless · São Paulo, Brazil
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/kazuyuki-kadota/"><img src="https://img.shields.io/badge/LinkedIn-kazuyuki--kadota-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:kadota.kazuyuki@gmail.com"><img src="https://img.shields.io/badge/Email-kadota.kazuyuki%40gmail.com-EA4335?logo=gmail&logoColor=white" alt="Email" /></a>
</p>

I build whole systems, not just tickets: discovery with the business, architecture, code, infrastructure as code,
and the production rollout. Over 6+ years I've built my own serverless SaaS platforms from zero to paying clients,
owned regulatory payment work at a fintech, led the engineering team of a health-tech launch, and now build retail
integrations across Latin America.

I work **AI-native**: AI agents (Claude Code) take part in every step, from discovery and planning to implementation
and code review. I build the workflows, skills and MCP tools that make that reliable.

## 🔭 Right now

- **Product Engineer at [Zubale](https://www.zubale.com)**, building retailer and delivery-platform integrations
  for a gig-workforce platform that runs picking, delivery and in-store operations across Latin America.
- **Running my own products**: three B2B SaaS platforms for driver and vehicle risk analysis.

## 💼 Experience

### Zubale · Product Engineer
<sub>Sep 2026 – present · Remote</sub>

I work in Enterprise Solutions / Integrations, where retailer and delivery-platform systems meet Zubale's platform.

- Run technical discovery with retail clients and design how each one integrates, from Plug-and-Play standard
  contracts to custom order flows.
- Delivered picking-only and end-to-end (pick + deliver) order flows for a Brazilian supermarket chain on Zubale's
  Elixir order engine: per-order operation types, fraud-review statuses and strict order validation.
- Rolled out delivery-platform integrations (iFood v2 behind a per-merchant flag, Instaleap order IDs) and a
  weight-correction rule for weighable products, all switched on by configuration instead of deploys.
- Built integration-adoption analytics in NestJS + BigQuery with a Next.js portal: order volume by channel, weekly
  trends, connected vs. unconnected customers and an 800-day backfill, giving leadership a live view of integration impact.
- Created an AI-first integration knowledge base, where each client's requirements, decisions and playbooks live as
  files that AI agents read and update. Also extended the MCP server that lets Claude and Cursor manage the
  company's planning platform.

`Elixir` `TypeScript` `NestJS` `Next.js` `Kubernetes` `BigQuery` `Zookeeper / etcd` `Feature flags`

### EON 2Life · Lead Software Engineer
<sub>Mar 2026 – Sep 2026 · São Paulo</sub>

- Led the technology team (front end, back end and infrastructure) for a new health product launch, and set the
  technical direction, architecture standards and the engineering "constitution" every service was built against.
- Shaped the backend as hexagonal (ports & adapters) microservices in a TypeScript monorepo, with shared Terraform
  modules and integration tests on LocalStack.
- Designed an AI-native delivery workflow covering the whole cycle: discovery → epics → stories → tasks → Jira sync →
  implementation → PR review, with Claude Code agents at each step.
- Architected authentication and authorization on Auth0 (email/password, Google, Apple). Roles and permissions ship
  as a shared package used by every backend service, the mobile app and the back office, with per-route RBAC across
  11 microservices rolled out behind a log-only flag.
- Rebuilt wearable health-data ingestion (Apple HealthKit and Health Connect) as a hexagonal microservice, collapsing
  15 SQS queues into 4 and adding idempotent persistence to stop duplicate records.
- Removed the root cause of a production incident (per-request metric recomputation starving the upstream health API)
  with a materialized metrics store, a background orchestrator and a sync-completion signal for the app, backfilled
  to production with a one-shot ECS job.
- Top contributor to the backend monorepo: ~1,000 commits, over twice the next engineer.

`TypeScript` `Node.js` `AWS Lambda · SQS · SNS · EventBridge · ECS` `PostgreSQL` `Prisma` `Redis` `Terraform` `Auth0`

### Founder & Tech Lead · own B2B SaaS products
<sub>Feb 2023 – present · Remote</sub>

Three multi-tenant platforms for person and vehicle risk analysis, used by logistics and risk-management companies
in Brazil. Each one covers the whole flow: requests from the web app or the API, automated checks with government
and private data providers, analyst review, and reports.

- Shipped the first platform in 15 days and the second in 30. The third is a multi-provider evolution of the first.
- Fully serverless on AWS: 140 Lambda functions across the three platforms, behind API Gateway, with DynamoDB, S3,
  SNS/SQS workers and Step Functions. All infrastructure in Terraform, separate sandbox and production accounts,
  and CI/CD on GitHub Actions.
- Integrated biometric identity checks, court records, driver's licence and vehicle registries through several data
  providers, with a plug-and-play provider design so a supplier can change without changing the public API.
- Recent work: automatic rejection of documents an analyst has already rejected (cutting paid provider calls and
  analyst time), atomic DynamoDB transactions to fix partial writes on large answers, presigned S3 uploads for
  analyst evidence, multi-person + vehicle orchestration with two-phase rollback, and role-based access with
  per-company data isolation.
- Lead a small team (back end, front end, UX), and wrote nearly all of the back end and infrastructure myself
  (~1,300 commits across back end, front end and infra).

`TypeScript` `Node.js` `AWS Lambda · API Gateway · DynamoDB · S3 · SNS/SQS · Step Functions` `Terraform` `Next.js` `GitHub Actions`

### Ton (Stone group) · Software Engineer
<sub>May 2022 – Feb 2024 · Remote</sub>

- Owned the backend for Central Bank Resolution 363/23, redesigning payment-anticipation rules and infrastructure
  under a one-month regulatory deadline. Delivered before the cutoff, and it let Ton launch a new product that
  anticipates receivables from competitors' transactions.
- Found that MDR was applied after anticipation rates, so transactions were over-taxed. Refactored the MDR and
  anticipation logic across plans, payment types and card brands with zero downtime, saving about R$1M a year.
- Came into engineering from Ton's tech recruiting team (Aug 2021 – May 2022), where I hired for every technology team.

`TypeScript` `Node.js` `AWS` `Serverless` `Terraform` `Payment systems`

### Earlier · Grupo Maringá
<sub>2019 – 2021</sub>

Production-planning automation: a product-mix tool that cut raw-material shortages by 50%, and an ERP data pipeline
that cut data-entry time by about 70%.

🎓 B.Eng. in Industrial Engineering, UNESP (2017 – 2021)

## 🧭 How I work

- **End to end.** Discovery, architecture, code, infrastructure as code, rollout and the follow-up in production.
- **Sandbox before production.** Every change runs in a sandbox environment before it is merged; production goes last.
- **Clean boundaries.** Hexagonal architecture: domain and use cases free of infrastructure, adapters you can swap.
- **Everything as code.** Terraform for infrastructure, configuration-driven rollouts and feature flags for risky paths.
- **AI-native.** Agents in every step of the cycle, with the guardrails, reviews and tests that keep them honest.

## 🛠️ Tech

<p>
  <img src="https://skillicons.dev/icons?i=ts,js,nodejs,nestjs,express,elixir,python&perline=10" alt="Languages and frameworks" />
</p>
<p>
  <img src="https://skillicons.dev/icons?i=aws,dynamodb,terraform,docker,kubernetes,githubactions,gcp&perline=10" alt="Cloud and infrastructure" />
</p>
<p>
  <img src="https://skillicons.dev/icons?i=postgres,redis,mongodb,prisma,kafka,react,nextjs,tailwind,jest,vitest,postman&perline=11" alt="Data, front end and testing" />
</p>

Also: Lambda, API Gateway, SQS/SNS, EventBridge, Step Functions, ECS/EKS · Serverless Framework · Auth0 · BigQuery ·
Zookeeper / etcd · OpenTelemetry · Claude Code and MCP

## 📚 Public projects

- **[study-kubernetes](https://github.com/Kazu-Kadota/study-kubernetes)**: a 47-lab curriculum from Docker and
  Kubernetes by hand, through Terraform and AWS (ECR, ECS Fargate, EKS on Graviton), to a migration to GCP. arm64 end to end.
- **[hexagonal-study](https://github.com/Kazu-Kadota/hexagonal-study)**: a microservices lab with hexagonal
  architecture: Node.js/TypeScript, Express and NestJS, Postgres and MongoDB, Redis, Kafka, OpenTelemetry and Stripe.

<sub>Most of my professional work lives in private repositories.</sub>

## 📫 Get in touch

The best way is [LinkedIn](https://www.linkedin.com/in/kazuyuki-kadota/) or
[kadota.kazuyuki@gmail.com](mailto:kadota.kazuyuki@gmail.com).
