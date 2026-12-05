# AWS Cheat Sheet — One Line per Service

Quick daily revision for the [AWS & AI on AWS Interview Guide](AWS_and_AI_on_AWS_Interview_Guide.md). Each line says **what problem the service solves**, in plain words. Read it top to bottom in 5 minutes; open the guide section when a line doesn't "click" yet.

---

## 1. Compute — "where does my code run?"

*From "you manage most" to "you manage nothing": EC2 → ECS/EKS on EC2 → Fargate → Lambda.*

| Service | In one line |
|---|---|
| **EC2** | Rent a virtual computer by the second — you control everything on it. |
| **Auto Scaling Group** | Keeps the right number of identical EC2 servers running; replaces sick ones, adds/removes with traffic. |
| **Lambda** | Runs a function only when an event happens; pay per millisecond; no servers (max 15 min). |
| **ECS** | Runs and looks after your Docker containers (AWS's own, simpler orchestrator). |
| **EKS** | Managed Kubernetes — the standard, portable way to run containers at scale. |
| **Fargate** | Run containers without managing the servers underneath (works with ECS and EKS). |
| **ECR** | Private storage for your container images. |
| **App Runner / Elastic Beanstalk** | "Give me your code, I'll run it" — fastest path to a running web app. |

## 2. Networking — "how does traffic reach it, privately and safely?"

| Service | In one line |
|---|---|
| **VPC** | Your own private network in AWS (a gated housing society). |
| **Subnet (public / private)** | A section of the VPC; public = reachable from the internet, private = not. |
| **Security Group** | Stateful firewall on each instance (guard at each door) — your main control. |
| **NACL** | Stateless firewall on a whole subnet (gate of the block) — use for explicit denies. |
| **Internet Gateway / NAT Gateway** | IGW = two-way internet door for public subnets; NAT = outbound-only door for private subnets. |
| **VPC Endpoints** | Private doors to AWS services (S3, DynamoDB…) without the internet — gateway type is free. |
| **VPC Peering** | A direct cable between two VPCs (not transitive). |
| **Transit Gateway** | A central hub connecting many VPCs and on-prem networks. |
| **PrivateLink** | Share one service privately with other VPCs/accounts, not the whole network. |
| **VPC Lattice** | Let services call each other across VPCs/accounts by name, with IAM auth — no network wiring. |
| **ALB** | Layer 7 load balancer for HTTP — routes by path/host, WAF, auth. |
| **NLB** | Layer 4 load balancer for TCP/UDP — extreme speed, static IPs. |
| **Route 53** | DNS — turns names into addresses; can route by health, latency or location. |
| **CloudFront** | CDN — caches content near users worldwide so sites load fast. |
| **Global Accelerator** | Fast lane over AWS's network with 2 static IPs and quick regional failover (no caching). |
| **Direct Connect / Site-to-Site VPN** | DX = private dedicated cable to AWS; VPN = encrypted tunnel over the internet. |

## 3. Storage — "where do my files live?"

| Service | In one line |
|---|---|
| **S3** | Unlimited, super-durable file (object) storage over an API — buckets and keys. |
| **S3 Glacier / Intelligent-Tiering** | Cheaper storage classes for rarely used data; Intelligent-Tiering moves data automatically. |
| **EBS** | A hard disk attached to one EC2 instance. |
| **EFS** | A shared network folder many servers can mount at once. |
| **FSx** | Specialist file systems — Windows, Lustre (HPC/ML), NetApp ONTAP, OpenZFS. |
| **AWS Backup** | One place to schedule, copy and lock backups across services. |

## 4. Databases — "which database fits this data?"

| Service | In one line |
|---|---|
| **RDS** | A normal SQL database (Postgres, MySQL…) that AWS runs, backs up and patches. |
| **Aurora** | AWS's faster, more resilient MySQL/Postgres — 6 copies across 3 AZs. |
| **Aurora DSQL** | Distributed SQL with active-active writes across regions. |
| **RDS Proxy** | A shared pool of DB connections — stops Lambda floods from exhausting the database. |
| **DynamoDB** | Serverless key-value database with millisecond speed at any scale — design keys around queries. |
| **ElastiCache (Redis/Valkey)** | In-memory cache in front of a database. |
| **MemoryDB** | Durable Redis/Valkey you can use as a primary database. |
| **Redshift** | Data warehouse for big analytics and BI dashboards. |
| **Athena** | Run SQL directly on files in S3; pay per data scanned. |
| **OpenSearch** | Search engine — full-text, logs, and vector/hybrid search. |
| **Neptune** | Graph database — for relationships (fraud rings, recommendations). |
| **DocumentDB** | MongoDB-compatible document database. |

## 5. Messaging & Integration — "how do services talk without waiting on each other?"

| Service | In one line |
|---|---|
| **SQS** | A queue — one consumer takes each message; buffers spikes; retries; DLQ for failures. |
| **SNS** | A loudspeaker — pushes one message to many subscribers (fan-out). |
| **EventBridge** | Smart event router — rules send events to targets based on content; scheduler; replay. |
| **Kinesis Data Streams** | Ordered, replayable real-time stream that many consumers read independently. |
| **MSK** | Managed Apache Kafka. |
| **Firehose** | Delivers streaming data into S3/Redshift/OpenSearch automatically. |
| **Step Functions** | A flowchart that runs itself — workflows with retries, waits, parallel steps, sagas. |
| **API Gateway** | Front door for APIs — auth, throttling, routing to Lambda/services. |
| **AppSync** | Managed GraphQL with real-time subscriptions. |

## 6. Security & Identity — "who can do what, and are we safe?"

| Service | In one line |
|---|---|
| **IAM** | Who can do what on which resource — users, roles, policies; deny by default. |
| **IAM Role** | A temporary "visitor badge" an app or person puts on — no permanent keys. |
| **STS** | Hands out the temporary credentials when a role is assumed. |
| **Organizations / SCPs / RCPs** | Manage many accounts; SCPs/RCPs are "never allowed" guardrails for whole accounts. |
| **Control Tower** | Sets up a well-governed multi-account landing zone automatically. |
| **IAM Identity Center** | Single sign-on for employees into AWS accounts. |
| **Cognito** | Sign-up and login for your app's customers (User Pools = who; Identity Pools = AWS access). |
| **KMS** | Holds encryption master keys; they never leave it (envelope encryption). |
| **Secrets Manager** | Stores passwords/API keys and rotates them automatically. |
| **SSM Parameter Store** | Cheap storage for configuration values (no rotation). |
| **WAF** | Blocks bad web requests — SQL injection, bots, rate limits. |
| **Shield** | DDoS protection (Standard free; Advanced for critical apps). |
| **GuardDuty** | Burglar alarm — detects active threats (stolen keys, crypto-mining). |
| **Inspector** | Vulnerability scanner for instances, containers and Lambda. |
| **Macie** | Finds sensitive data (PII) in S3. |
| **Security Hub** | One dashboard collecting all security findings and compliance checks. |
| **CloudTrail** | Who did what — log of every API call. |
| **AWS Config** | What changed and is it compliant — configuration history and rules. |
| **Verified Permissions** | Central rulebook (Cedar) for permissions inside your own app. |
| **Verified Access** | VPN-less, zero-trust access to internal apps. |

## 7. Observability — "is it healthy, and why not?"

| Service | In one line |
|---|---|
| **CloudWatch** | Metrics, logs and alarms — AWS's health monitor. |
| **X-Ray / ADOT** | Follow one request through many services (tracing); ADOT = AWS's OpenTelemetry. |
| **Managed Prometheus / Grafana** | Open-source-style metrics storage and dashboards, managed by AWS. |
| **DevOps Guru** | Learns "normal" and flags unusual behavior with a likely cause. |
| **CodeGuru Profiler** | Shows which code uses the most CPU/memory in production. |

## 8. Infrastructure as Code & CI/CD — "how do we build and ship safely?"

| Service | In one line |
|---|---|
| **CloudFormation** | Describe resources in YAML/JSON; AWS creates/updates/rolls back them as a stack. |
| **CDK** | Write infrastructure in TypeScript/Python; generates CloudFormation. |
| **SAM** | CloudFormation shortcuts + CLI for serverless apps. |
| **CodePipeline / CodeBuild / CodeDeploy** | Pipeline stages / build-and-test / safe rollouts (blue-green, canary). |

## 9. Architecture & Operations ideas — "the words interviewers love"

| Term | In one line |
|---|---|
| **Multi-AZ** | Copies in several data centers in one region — survives a data-center failure. |
| **Multi-region** | Copies in several regions — survives a region outage; much more complex. |
| **RTO / RPO** | How long you can be down / how much data you can lose. |
| **Backup & restore → pilot light → warm standby → active-active** | DR strategies from cheapest/slowest to most expensive/fastest. |
| **Static stability** | Keeps working during a failure without needing to change anything. |
| **Cell-based architecture** | Many small independent copies; one failure hits only a few customers. |
| **Idempotency** | Doing the same request twice has the same effect as once. |
| **Exponential backoff + jitter** | Wait longer between retries, with randomness, so clients don't retry in sync. |
| **Circuit breaker / bulkhead** | Stop calling a failing service / isolate resources so one failure doesn't spread. |
| **Saga / outbox / CQRS** | Multi-step transactions with undo / reliable event publishing / separate read and write models. |
| **Strangler Fig** | Replace a monolith piece by piece behind a router. |
| **Shared responsibility** | AWS secures the cloud; you secure what you put in it. |
| **Well-Architected (6 pillars)** | Operations, Security, Reliability, Performance, Cost, Sustainability. |
| **7 Rs** | Retire, Retain, Rehost, Relocate, Replatform, Repurchase, Refactor. |
| **Savings Plans / Spot** | Commit for a discount on steady usage / up to ~90% off interruptible capacity. |

## 10. AI / GenAI on AWS — "how do we build with AI?"

| Service | In one line |
|---|---|
| **Bedrock** | One API for many foundation models (Claude, Llama, Nova…) — no GPUs to manage. |
| **Bedrock Knowledge Bases** | Managed RAG — finds relevant parts of your documents and gives them to the model. |
| **Bedrock Agents** | Configured AI assistants that plan steps and call your APIs. |
| **Bedrock Guardrails** | Safety filters on inputs/outputs — topics, prompt attacks, PII, hallucination checks. |
| **Bedrock Evaluations / Distillation / Prompt Management / Flows** | Test answer quality / shrink models / version prompts / chain steps visually. |
| **AgentCore** | Production toolkit for agents — isolated runtime, memory, identity, tool gateway, observability. |
| **Amazon Nova** | Amazon's own low-cost models (text, multimodal, speech, browser automation). |
| **Strands Agents** | Open-source SDK to build agents in a few lines — the model decides which tools to call. |
| **MCP (AWS MCP servers)** | Universal plug (like USB-C) connecting AI assistants to tools and data. |
| **Q Developer** | AI assistant for coding and AWS operations. |
| **Kiro** | AI code editor that plans (spec) before it codes. |
| **Q Business** | AI assistant for employees over company data, respecting permissions. |
| **SageMaker AI** | Full ML workshop — train, deploy and monitor your own models. |
| **Trainium / Inferentia** | AWS's own chips for training / running AI models, often cheaper than GPUs. |
| **RAG** | Retrieve relevant documents first, then let the model answer from them (with citations). |
| **Embeddings / vector store** | Numbers that capture meaning / a database that finds similar meanings fast. |
| **Prompt injection** | Malicious instructions hidden in input or documents that try to hijack the model. |

---

## Commonly confused pairs (asked all the time)

| Pair | Remember it as |
|---|---|
| **SQS vs SNS** | Queue (one worker takes it) vs loudspeaker (everyone gets a copy). |
| **SNS vs EventBridge** | Fast simple fan-out vs smart content-based routing with replay. |
| **SQS vs Kinesis** | To-do list (delete when done) vs recorded TV channel (many replay it). |
| **ALB vs NLB** | HTTP-smart (Layer 7) vs fast TCP/UDP with static IPs (Layer 4). |
| **Security Group vs NACL** | Stateful door guard per instance vs stateless subnet gate with denies. |
| **EBS vs EFS vs S3** | Disk for one server vs shared folder vs unlimited files via API. |
| **Multi-AZ vs Read Replica** | Standby for availability vs readable copy for scale. |
| **GSI vs LSI** | Any keys, anytime, eventual reads vs same partition key, at creation, strong reads. |
| **ECS vs EKS** | Simpler AWS-native vs standard portable Kubernetes. |
| **Fargate vs EC2 launch type** | No servers to manage vs cheaper at steady scale, GPUs, more control. |
| **Lambda vs containers** | Short, spiky, event-driven vs long-running, steady, heavy. |
| **Reserved vs Provisioned concurrency** | Guaranteed + capped, free vs pre-warmed (no cold starts), paid. |
| **CloudTrail vs Config vs CloudWatch** | Who did what vs what changed / compliant? vs how is it performing? |
| **Secrets Manager vs Parameter Store** | Rotation for credentials vs cheap config storage. |
| **Identity Center vs Cognito** | Employees into AWS vs customers into your app. |
| **User Pool vs Identity Pool** | Who are you (JWT) vs AWS credentials. |
| **SCP vs IAM policy** | Account-wide "never allowed" guardrail vs grants permissions. |
| **CloudFront vs Global Accelerator** | Caches web content vs fast lane + static IPs for any TCP/UDP. |
| **Gateway vs Interface endpoint** | Free, route-based, in-VPC only vs paid, private IPs, reachable from on-prem. |
| **Athena vs Redshift** | Occasional SQL on S3 vs frequent heavy BI warehouse. |
| **HA vs DR** | Survive small failures automatically vs recover from disasters by plan. |
| **Orchestration vs choreography** | Conductor tells services what to do vs services react to events. |
| **Bedrock vs SageMaker AI** | Use ready-made models via API vs train/host your own. |
| **RAG vs fine-tuning** | Give the model knowledge at question time vs change its behavior/style. |
| **MCP vs A2A** | Agent ↔ tools vs agent ↔ other agents. |
