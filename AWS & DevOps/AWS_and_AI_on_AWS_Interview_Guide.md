# AWS & AI on AWS — Senior Software Engineer Interview Guide

Each section explains **what the service is, why it exists, key concepts, real-world uses**, followed by **5+ frequently asked interview questions with senior-level answers** (trade-offs, internals, failure modes — not just definitions).

**How to use this guide**

- Start each section with the **"In simple words"** line — it says what the service is in everyday language, before the technical detail.
- Interview answers begin with a **one-line direct answer**, followed by short points. **Bold words are the key terms interviewers listen for** — make sure you can say them.
- For quick daily revision, use the **[AWS Cheat Sheet](AWS_Cheat_Sheet.md)** — one line per service, grouped by family, plus commonly confused pairs.

> Service limits and features evolve fast. Numbers here reflect AWS as of 2025–2026; always double-check the latest docs before quoting exact limits in an interview.

---

**Interview frequency rating** (on every topic and every interview question, relative to each other)

| Rating | Meaning |
|---|---|
| ⭐⭐⭐ | Asked very often. Know it cold. |
| ⭐⭐ | Asked often, especially in senior rounds. |
| ⭐ | Asked sometimes, usually as a follow-up. |
| (no star) | Rarely asked. Read once for depth. |

## Table of Contents

**Part 1 — Core AWS**

1. Compute: [EC2 ⭐⭐⭐](#1-ec2-elastic-compute-cloud-) · [Auto Scaling ⭐⭐](#2-auto-scaling-groups-asg-) · [Lambda ⭐⭐⭐](#3-aws-lambda-) · [ECS/Fargate/ECR ⭐⭐](#4-ecs-fargate--ecr-) · [EKS ⭐⭐](#5-eks-elastic-kubernetes-service-) · [App Runner & Beanstalk](#6-app-runner--elastic-beanstalk)
2. Networking: [VPC ⭐⭐⭐](#7-vpc-virtual-private-cloud-) · [VPC Connectivity ⭐⭐](#8-vpc-connectivity-peering-transit-gateway-privatelink-endpoints-) · [Load Balancers ⭐⭐⭐](#9-elastic-load-balancing-alb-nlb-gwlb-) · [Route 53 ⭐⭐](#10-route-53-) · [CloudFront ⭐⭐](#11-cloudfront-) · [Hybrid & Global ⭐](#12-direct-connect-site-to-site-vpn-global-accelerator-)
3. Storage & DB: [S3 ⭐⭐⭐](#13-s3-simple-storage-service-) · [EBS/EFS/FSx ⭐⭐](#14-ebs-efs-fsx-) · [RDS & Aurora ⭐⭐⭐](#15-rds--aurora-incl-aurora-dsql-rds-proxy-) · [DynamoDB ⭐⭐⭐](#16-dynamodb-) · [ElastiCache/MemoryDB ⭐⭐](#17-elasticache--memorydb-redis--valkey-) · [Analytics & Purpose-built DBs ⭐](#18-purpose-built-data-services-redshift-athena-opensearch-neptune-documentdb-)
4. Messaging & Integration: [SQS ⭐⭐⭐](#19-sqs-simple-queue-service-) · [SNS ⭐⭐](#20-sns-simple-notification-service-) · [EventBridge ⭐⭐](#21-eventbridge-) · [Kinesis & MSK ⭐⭐](#22-kinesis--msk-) · [Step Functions ⭐⭐](#23-step-functions-) · [API Gateway ⭐⭐⭐](#24-api-gateway-) · [AppSync](#25-appsync)
5. Security & Identity: [IAM ⭐⭐⭐](#26-iam-identity-and-access-management-) · [Organizations/SCP/Control Tower ⭐⭐](#27-aws-organizations-scps-rcps-control-tower-) · [Identity Center & Cognito ⭐⭐](#28-iam-identity-center--cognito-) · [KMS/Secrets/SSM ⭐⭐](#29-kms-secrets-manager-ssm-parameter-store-) · [Security Services ⭐⭐](#30-security-services-waf-shield-guardduty-inspector-security-hub-macie-cloudtrail-config-) · [Verified Permissions/Access](#31-verified-permissions--verified-access)
6. Observability: [CloudWatch ⭐⭐](#32-cloudwatch-) · [X-Ray, ADOT, AMP, AMG ⭐](#33-x-ray-adot-managed-prometheus--grafana-)
7. Architecture: [Well-Architected ⭐⭐⭐](#34-well-architected-framework-) · [HA & DR ⭐⭐⭐](#35-high-availability--disaster-recovery-) · [Multi-Region & Cells ⭐⭐](#36-multi-region--cell-based-architecture-) · [Architecture Styles & Patterns ⭐⭐⭐](#37-architecture-styles--distributed-system-patterns-) · [Cost/FinOps ⭐⭐](#38-cost-optimization--finops-) · [Migration 7 Rs ⭐](#39-migration-strategies-the-7-rs-) · [Shared Responsibility ⭐⭐](#40-shared-responsibility-model-)
8. IaC & CI/CD: [CloudFormation ⭐](#41-cloudformation-) · [CDK ⭐](#42-aws-cdk-) · [SAM](#43-aws-sam) · [CodePipeline/Build/Deploy ⭐](#44-codepipeline-codebuild-codedeploy-)

**Part 2 — AI / GenAI on AWS**

[Bedrock ⭐⭐⭐](#45-amazon-bedrock-) · [Knowledge Bases ⭐⭐⭐](#46-bedrock-knowledge-bases-managed-rag-) · [Bedrock Agents ⭐⭐](#47-bedrock-agents-) · [AgentCore ⭐](#48-bedrock-agentcore-) · [Guardrails ⭐⭐](#49-bedrock-guardrails-) · [Evals/Distillation/Prompt Mgmt/Flows ⭐](#50-bedrock-evaluations-model-distillation-prompt-management-flows-) · [Nova](#51-amazon-nova-models) · [Strands Agents](#52-strands-agents-sdk) · [Q Developer](#53-amazon-q-developer) · [Kiro](#54-kiro) · [Frontier Agents](#55-aws-frontier-agents-devops-agent-security-agent-kiro-autonomous-agent) · [AWS MCP Servers ⭐](#56-aws-mcp-servers-) · [Q Business](#57-amazon-q-business) · [SageMaker AI ⭐](#58-sagemaker-ai-) · [DevOps Guru & CodeGuru](#59-devops-guru--codeguru) · [Trainium & Inferentia](#60-trainium--inferentia) · [GenAI System Design ⭐⭐](#61-genai-system-design-on-aws--scenario-questions-)

---

# PART 1 — CORE AWS

---

## 1. EC2 (Elastic Compute Cloud) ⭐⭐⭐

> **In simple words:** EC2 is **renting a computer in AWS's data center**. You choose how big it is, install what you want, and pay while it's running — like renting a flat instead of buying a house.

**What it is:** Resizable virtual machines (instances) in AWS data centers. The foundational IaaS building block — almost every other compute service (ECS on EC2, EKS nodes, EMR, SageMaker) runs on EC2 underneath.

**Purpose:** Full control over the OS, runtime, networking and storage when managed/serverless options don't fit (legacy apps, licensed software, GPU workloads, custom kernels, long-running stateful processes).

**Key concepts**

- **Instance types & families:** An instance type sets the vCPU, memory, network bandwidth and local storage. Naming: `m7g.large` = family `m`, generation `7`, attribute `g`, size `large`. Newer generations usually give better price-performance at the same or lower price, so default to the latest one. The families, attributes and sizes are explained in the tables below.

**Instance families**

| Family | Category | What it's optimised for | Typical use cases | Examples |
|---|---|---|---|---|
| `t` | General purpose (burstable) | Low **baseline** CPU with the ability to **burst** using CPU credits (see the burstable bullet below). Cheapest way to run small workloads that are idle most of the time | Dev/test, small websites, low-traffic APIs, bastion hosts, CI agents that run occasionally | `t3`, `t3a`, `t4g` |
| `m` | General purpose (balanced) | A balanced ratio of CPU to memory (about **1 vCPU : 4 GiB**) with fixed, consistent performance. The safe default when you don't know the workload's profile yet | Web and app servers, microservices, backend services, small/medium databases, caching fleets | `m7i`, `m7g`, `m8g`, `m7i-flex` |
| `c` | Compute optimised | A high ratio of CPU to memory (about **1 vCPU : 2 GiB**) with high-performance processors. You pay for CPU, not for memory you don't need | Batch processing, video encoding, high-traffic web servers, game servers, scientific modelling, ML inference on CPU, ad serving | `c7i`, `c7g`, `c8g`, `c7gn` |
| `r` | Memory optimised | A high ratio of memory to CPU (about **1 vCPU : 8 GiB**), for workloads that keep large data sets in RAM | Relational and NoSQL databases, in-memory caches (Redis), real-time analytics, JVM apps with large heaps | `r7i`, `r7g`, `r8g`, `r7iz` |
| `x` | Memory optimised (extra large) | Even more memory per vCPU (about **1 : 16** up to **1 : 32**), with up to several TiB per instance | SAP HANA, large in-memory databases, big in-memory analytics, electronic design automation (EDA) | `x2idn`, `x2iedn`, `x8g` |
| `u` | High memory | Multiple **terabytes** of RAM (up to tens of TiB) in a single instance | The largest SAP HANA and in-memory database deployments | `u7i-12tb`, `u7in-32tb` |
| `z` | Memory optimised (high frequency) | Very high **single-core clock speed** plus plenty of memory | Workloads licensed per core (pay for fewer, faster cores), EDA, some relational databases, gaming | `z1d` |
| `i` | Storage optimised (IOPS) | Large, very fast **local NVMe SSD** (instance store) with very high random IOPS and low latency. Remember the data is **ephemeral** | NoSQL databases (Cassandra, MongoDB, ScyllaDB), OLTP databases with replication, search engines (OpenSearch), real-time analytics | `i4i`, `i4g`, `i7ie` |
| `d` | Storage optimised (dense) | Large amounts of **local HDD** storage at a low cost per TB, with high sequential throughput | Hadoop/HDFS, data lakes, distributed file systems, log processing, data warehousing | `d3`, `d3en` |
| `p` | Accelerated computing (GPU, high end) | The most powerful **NVIDIA GPUs** with fast GPU-to-GPU interconnect and very high network bandwidth (EFA) for multi-node training | Training large ML and generative AI models, HPC simulations | `p4d`, `p5`, `p5e`, `p6` |
| `g` | Accelerated computing (GPU, graphics/inference) | Cheaper NVIDIA GPUs aimed at graphics and **inference** rather than large-scale training | ML inference, small/medium model training and fine-tuning, video transcoding, 3D rendering, game streaming, remote workstations | `g5`, `g6`, `g6e` |
| `trn` | Accelerated computing (AWS Trainium) | AWS-designed **Trainium** ML chips for training, with lower cost per training run than comparable GPUs | Training deep learning and generative AI models with the Neuron SDK | `trn1`, `trn2` |
| `inf` | Accelerated computing (AWS Inferentia) | AWS-designed **Inferentia** chips for low-cost, high-throughput **inference** | Serving LLMs, recommendation, vision and speech models at scale | `inf2` |
| `f` | Accelerated computing (FPGA) | Programmable **FPGA** hardware you can configure for custom acceleration | Genomics, financial analytics, real-time video processing, custom hardware acceleration | `f2` |
| `hpc` | HPC optimised | High core counts with high-bandwidth, low-latency networking (EFA), priced for large tightly coupled jobs | Weather forecasting, computational fluid dynamics, crash simulations | `hpc7g`, `hpc7a` |
| `mac` | macOS | Apple Mac hardware (Intel or Apple silicon) running macOS on **Dedicated Hosts** | Building, signing and testing iOS/macOS apps in CI | `mac2`, `mac2-m2pro` |

**Attributes (letters after the generation)**

| Attribute | Meaning | Example |
|---|---|---|
| `g` | AWS **Graviton** (ARM) processor: usually the best price-performance | `m7g`, `c8g` |
| `a` | **AMD** processor: usually a bit cheaper than Intel | `m7a`, `t3a` |
| `i` | **Intel** processor | `m7i`, `c7i` |
| `d` | Has **local NVMe** instance-store disks | `m6gd`, `c6id` |
| `n` | **Higher network bandwidth** | `c7gn`, `m6in` |
| `e` | **Extra** memory or storage | `x2iedn`, `i7ie` |
| `z` | **High CPU frequency** | `r7iz`, `m5zn` |
| `b` | **Higher EBS** (block storage) performance | `r5b` |
| `-flex` | Lower price; delivers full CPU most of the time but not guaranteed 100% of the time | `m7i-flex` |

**Sizes:** `nano` → `micro` → `small` → `medium` → `large` → `xlarge` → `2xlarge` … `48xlarge`. Each step up roughly **doubles** vCPU and memory (and the price) within a family. `metal` gives you the whole physical server with no hypervisor, for software that needs direct hardware access or its own virtualization.

**How to choose:** start with `m` (or `t` for small/dev), measure with CloudWatch (plus the CloudWatch Agent for memory), then move to `c` if CPU-bound or `r` if memory-bound. Use Compute Optimizer for recommendations, and prefer Graviton when your software supports ARM (see Q4).

- **Burstable instances (`t3`/`t4g`) & CPU credits:** They run at a **baseline** CPU (e.g. 20% for `t3.medium`), **earn credits** while below it and **spend credits** to burst above it. *Standard mode*: when credits run out, the CPU is **throttled to baseline**, so the app suddenly slows down. *Unlimited mode* (default for `t3`/`t4g`): it keeps bursting, but you **pay extra** for surplus credits if average usage stays above baseline. Good for dev/test and low, spiky workloads. A `t` instance that's busy all the time is cheaper and more predictable as an `m`/`c`.
- **Nitro System:** AWS's modern virtualization platform. Networking, EBS storage, monitoring and security run on **dedicated Nitro cards**, and a lightweight hypervisor handles only CPU and memory. Result: near-bare-metal performance, more of the host's resources available to you, ENA enhanced networking, EBS-optimized by default, bare-metal (`.metal`) instance options, and **Nitro Enclaves** (isolated environments for processing sensitive data). Every current-generation instance runs on Nitro.
- **AMI (Amazon Machine Image):** The template an instance is launched from: OS + pre-installed software + configuration + block device mapping (which volumes to attach). **Region-scoped**, but can be copied to other regions (e.g. for DR) and shared with other accounts or AWS Organizations. Sources: AWS-provided (Amazon Linux 2023, Ubuntu, Windows), Marketplace, or **custom "golden" AMIs** built with EC2 Image Builder or Packer. Baking dependencies into an AMI makes launches faster and more consistent than installing them at boot.
- **Instance lifecycle (stop vs terminate vs hibernate):**
    - **Stop** (EBS-backed only): the OS shuts down and the EBS volumes are kept. No compute charge while stopped, but you **still pay for EBS** (and Elastic IPs). On start, the instance usually lands on a **different physical host**, keeps its **private IP**, and gets a **new public IP** unless it has an Elastic IP. Instance store data is lost.
    - **Terminate:** the instance is permanently deleted. The **root EBS volume is deleted by default** (`DeleteOnTermination=true`). Extra data volumes are kept by default, so check this flag to avoid losing data or paying for orphaned volumes. Use **termination protection** on critical instances.
    - **Hibernate:** RAM contents are saved to the (encrypted) EBS root volume, and on start the instance **resumes where it left off** (processes and in-memory caches intact). Must be enabled at launch. Useful for apps with long warm-up times. ASG warm pools can use hibernated instances.
    - **Reboot:** same host, same public IP, nothing is lost.
- **Public IP vs Elastic IP vs private IP:** The **private IP** is fixed for the life of the instance and used inside the VPC. The auto-assigned **public IP** comes from an AWS pool and is **released on every stop/start**. An **Elastic IP** is a static public IPv4 address owned by your account that you can move between instances (all public IPv4 addresses are billed hourly since 2024, see §7). In production, avoid depending on instance IPs at all: put instances behind a **load balancer** or a **DNS name**.
- **Key pairs & access:** A key pair (RSA or ED25519) is used for SSH to Linux, or to decrypt the Windows admin password. AWS keeps only the **public key** (placed in `~/.ssh/authorized_keys` at launch), and you download the **private `.pem` key once**. AWS can't recover it. Alternatives that avoid managing keys: **EC2 Instance Connect** (pushes a short-lived public key through an IAM-authorized API call) and **SSM Session Manager** (no inbound port 22 at all, IAM-controlled, sessions logged). Session Manager is the best-practice default.
- **IAM roles & instance profiles:** The way an app on EC2 gets AWS permissions (e.g. read from S3) **without access keys on disk**. You attach an IAM role to the instance through an **instance profile** (a container for the role). AWS delivers **temporary credentials** through IMDS and **rotates them automatically**, and the AWS SDKs/CLI pick them up with no code changes. Never hard-code keys or put them in user data. Apply least privilege to the role.
- **Security groups:** The instance-level virtual firewall attached to the instance's network interface: **stateful**, **allow rules only**, default deny for inbound and allow for outbound. Rules can reference other security groups (e.g. DB-SG allows 5432 only from App-SG), which keeps working as IPs change. See §7 for SG vs NACL.
- **User data:** A bootstrap script (shell or cloud-init) that runs **as root on the first boot only** by default, e.g. install packages, pull config, start the app. Limited to 16 KB. It's readable by anyone on the instance through IMDS, so **never put secrets in it**: fetch them from Secrets Manager or Parameter Store using the instance role. For fast and reliable scaling, keep user data short and bake the heavy setup into the AMI.
- **Instance metadata (IMDS):** A local endpoint at `169.254.169.254` that lets an instance learn about itself: instance ID, AZ, IPs, user data, the role's **temporary credentials**, and Spot interruption notices. **IMDSv2** (session tokens) is required for security because it mitigates SSRF credential theft (see Q3). Enforce it in launch templates or with account-level defaults.
- **Status checks & recovery:** *System status check*: AWS-side problem with the host (power, network, hardware). Fix by stop/start, which moves the instance to new hardware. *Instance status check*: problem inside your OS (kernel panic, full disk, misconfigured network). Fix by checking the system log or serial console. *Attached EBS status check*: an attached volume is unreachable. **Auto-recovery** (on by default for supported types) or a CloudWatch alarm action can recover an instance on a system failure, keeping its IDs, IPs and EBS volumes.
- **Placement groups:** Control how instances are placed on hardware. *Cluster*: packed close together in one AZ for the lowest latency and highest throughput between nodes (HPC, tightly coupled jobs), at the cost of a shared failure domain. *Spread*: each instance on distinct hardware (max **7 running instances per AZ** per group), for a small number of critical instances that must not fail together. *Partition*: groups of instances on separate racks with no shared hardware between partitions, for large distributed, rack-aware systems (Kafka, HDFS, Cassandra).
- **Storage:** **EBS** = network-attached block volume. Persistent, independent of the instance's lifecycle, AZ-scoped, can be snapshotted, resized and changed in type while attached (see §14). **Instance store** = NVMe disks physically attached to the host. Very fast, but **ephemeral**: data is lost on stop, terminate, hibernate or host failure (see Q6). **EFS** = a shared NFS file system that many instances across AZs can mount at once.
- **Monitoring:** CloudWatch collects CPU, network, disk I/O and status check metrics (5-minute basic, 1-minute with detailed monitoring). **Memory and disk-space usage are not visible from the hypervisor**, so you need the **CloudWatch Agent** for them. **Compute Optimizer** recommends right-sizing based on usage history.
- **Shared responsibility:** AWS secures the physical hosts, network and hypervisor. **You** are responsible for the guest OS (patching, e.g. with SSM Patch Manager), security groups, IAM roles, data encryption (EBS encryption) and the application.

**Pricing models**
| Model | Discount | Use for |
|---|---|---|
| On-Demand | 0% | Spiky, unknown workloads |
| Savings Plans (Compute / EC2 Instance) | up to ~66–72% | Steady baseline, flexible across family/region (Compute SP also covers Fargate & Lambda) |
| Reserved Instances (Standard/Convertible) | up to ~72% | Steady, specific instance type; can sell Standard RIs |
| Spot | up to ~90% | Fault-tolerant, stateless, batch, CI, Karpenter nodes — 2-min interruption notice |
| Dedicated Hosts | — | BYOL licensing, compliance |

**Uses:** Web/app servers, batch processing, GPU training/inference, self-managed databases, CI runners, Windows workloads.

**Terms**

| Term | Short description |
|---|---|
| **Spot interruption** | AWS reclaims a **Spot instance** (spare EC2 capacity at up to ~90% off) when it needs the capacity back. You get a **2-minute warning** via instance metadata and an EventBridge event (sometimes earlier via a *rebalance recommendation*). Handle it by draining/checkpointing work, using many instance types and AZs, and running only stateless or fault-tolerant workloads on Spot. |

### Interview Questions

**Q1. How do you choose between On-Demand, Savings Plans, Reserved Instances and Spot?** ⭐⭐⭐
Mix them in layers, like paying for a gym: a yearly plan for what you use every day, pay-per-visit for extras.

- **Steady 24×7 usage** (the minimum you always run) → **Compute Savings Plans**: commit to an hourly spend for 1–3 years and get a big discount. More flexible than **Reserved Instances** (works across instance families, sizes, regions, and even Fargate/Lambda).
- **Extra capacity that can be interrupted** (batch jobs, CI, stateless web servers) → **Spot**: up to ~90% cheaper. Spread across many instance types and AZs, and use the `price-capacity-optimized` allocation strategy.
- **Unpredictable remainder** → **On-Demand**.
- Review coverage monthly in **Cost Explorer**.

**Q2. How do you handle Spot interruptions gracefully?** ⭐⭐
AWS can take a Spot instance back with a **2-minute warning**, so design the app so losing one instance doesn't matter.

- **Listen for the warning:** it arrives via **instance metadata** and an **EventBridge** event; a **rebalance recommendation** can come even earlier.
- **Stay stateless:** save progress (**checkpoint**) to S3/DynamoDB and make work **idempotent** so it can safely restart elsewhere.
- **Diversify:** many instance types (10+) across all AZs, so one shortage doesn't hit everything.
- **ASG Capacity Rebalancing** launches a replacement before the old one is taken.
- **Mixed instances policy** with an On-Demand base for the critical minimum.
- On EKS, **Karpenter** or the **Node Termination Handler** drains the node gracefully.

**Q3. What is IMDSv2 and why does it matter?** ⭐⭐
Every EC2 instance can ask a local address (`169.254.169.254`) "who am I?" — and that service also hands out the instance role's **temporary credentials**. IMDSv2 protects them.

- **IMDSv1** was a simple GET. An **SSRF** bug (app tricked into fetching a URL) could leak the credentials — this caused the **Capital One breach**.
- **IMDSv2** requires a **PUT** first to get a **session token**, then sends the token as a header — SSRF attacks usually can't do that.
- The token has a **hop limit of 1**, so containers/proxies can't easily forward it.
- Enforce it with `HttpTokens=required` in launch templates, account defaults or an **SCP**.

**Q4. Why would you move to Graviton, and what are the risks?** ⭐
**Graviton** = AWS's own ARM chips: usually **20–40% better price-performance** and lower energy use.

- **Risks:** native libraries built only for x86, container images without an `arm64` version, some commercial agents.
- **How:** build **multi-arch images** (`docker buildx --platform linux/amd64,linux/arm64`), **canary** a slice of traffic onto Graviton, compare **p99 latency** and cost, then roll out.
- Java, Node.js, Python and Go apps usually move with **zero code changes**.

**Q5. An EC2 instance is unreachable via SSH. How do you troubleshoot?** ⭐⭐
Check it **layer by layer**, from the machine outwards:

1. **Status checks:** *system check* failed → stop/start (moves to a healthy host); *instance check* failed → OS problem (look at the **system log / serial console**).
2. **Security group:** allows port 22 from your IP?
3. **NACL:** allows inbound 22 **and outbound ephemeral ports (1024–65535)** — NACLs are stateless.
4. **Routing:** public subnet has a route to the **Internet Gateway**, and the instance has a public IP/EIP?
5. **Key pair and username** correct?
6. **Disk full / sshd crashed** → use **EC2 Serial Console** or SSM.
- **Best answer:** don't use SSH at all — use **SSM Session Manager** (no open ports, IAM-controlled, logged in **CloudTrail**).

**Q6. Instance store vs EBS — when would you use instance store?** ⭐
**Instance store** = a super-fast disk physically inside the host, but **temporary**: data is lost on stop, terminate or host failure.

- Use it for **caches, scratch/temp files, buffers**, or databases that **replicate data themselves** (Cassandra, Kafka with replication factor 3, Elasticsearch).
- Use **EBS** for anything that must survive the instance (it's a network disk that persists).

**Q7. The instance's public IP changed after a stop/start and clients broke. Why, and how do you fix it?** ⭐
The automatic public IP is **borrowed from AWS's pool** and returned when the instance stops; on start you get a new one. (A reboot keeps it; the **private IP** never changes.)

- **Quick fix:** attach an **Elastic IP** — a static IP that stays with your account and can move to a new instance.
- **Better fix:** clients shouldn't depend on an instance IP at all. Put it behind an **ALB/NLB** (or **Global Accelerator** for static IPs) and point a **Route 53** record at it — then you can replace or scale instances freely.

**Q8. An app on a `t3` instance was fine for hours and then suddenly became slow. What happened?** ⭐
It most likely **ran out of CPU credits**.

- `t3` is a **burstable** instance: it earns credits when idle and spends them when busy. Under steady load the credits run out, and in **standard mode** the CPU is **throttled to baseline** (e.g. 20%).
- **Confirm:** CloudWatch `CPUCreditBalance` dropping to zero while `CPUUtilization` is capped.
- **Fix:** switch to **unlimited mode** (pays for extra credits), or for steady load move to a fixed-performance **`m`/`c` instance** — usually cheaper. Use **Compute Optimizer** to pick the size.

**Q9. An application on EC2 needs to read from S3. How do you give it credentials?** ⭐⭐⭐
Give the instance an **IAM role**, never access keys.

- Create a role with a **least-privilege** policy (e.g. `s3:GetObject` on one bucket prefix) and attach it through an **instance profile**.
- The SDK automatically gets **temporary credentials** from IMDS, and AWS **rotates** them — no keys in code, config, env vars or user data.
- Enforce **IMDSv2** so an SSRF bug can't steal them.
- Optional: an **S3 gateway endpoint** + a bucket policy limiting access to that endpoint.
- Long-lived keys on an instance are a red flag in any review.

**Q10. You've lost the private key (`.pem`) for a Linux instance. How do you get back in?** ⭐
AWS keeps only the **public** key, so the private key can't be recovered — you get in another way:

1. **SSM Session Manager** (if the SSM agent runs and the role has `AmazonSSMManagedInstanceCore`) → then add a new key to `authorized_keys`.
2. **EC2 Instance Connect** (if installed and port 22 is reachable).
3. **EC2 Serial Console** for OS-level recovery.
4. **Last resort:** stop the instance, **detach the root volume**, attach it to a helper instance, edit `~/.ssh/authorized_keys`, reattach and start (or make an **AMI** and launch with a new key).
- Long term: use **Session Manager** and stop depending on SSH keys.

**Q11. Stop vs terminate vs hibernate: what happens to data, IPs and billing?** ⭐⭐
Think of it as: **stop** = switch off, **hibernate** = sleep, **terminate** = throw away.

- **Stop:** EBS disks kept (you pay storage, not compute); **instance store wiped**; private IP kept; **public IP released**; usually moves host on start.
- **Hibernate:** like stop, but **RAM is saved to the encrypted root EBS volume**, so the app resumes where it left off (must be enabled at launch).
- **Terminate:** instance gone; **root volume deleted by default** (`DeleteOnTermination=true`); extra volumes kept unless flagged.
- **Traps:** terminating by mistake (lost data) or **orphaned volumes** still billing → use **termination protection**, snapshots/**AWS Backup**, tag-based cleanup.

**Q12. How do you make an application running on EC2 highly available?** ⭐⭐⭐
Never rely on one machine — run several, in different data centers, behind a load balancer.

- **Auto Scaling Group across 2–3 AZs** behind an **ALB** with health checks; use **ELB health checks** in the ASG so broken instances are replaced.
- Keep instances **stateless**: sessions in ElastiCache/DynamoDB, files in S3/EFS, database on **RDS/Aurora Multi-AZ**.
- Launch from a **golden AMI** via a **launch template** so replacements are identical and boot fast.
- **Static stability:** enough capacity that **N-1 AZs** carry full load.
- For regional DR: **Route 53 health checks** and a second region.

**Q13. How do you reduce EC2 costs?** ⭐⭐
Pay less per hour, use fewer hours, and delete what nobody uses.

- **Right-size** with **Compute Optimizer** (add the CloudWatch agent for memory metrics) — many instances are oversized.
- **Newer generation / Graviton** instances for better price-performance.
- **Savings Plans** for the steady baseline, **Spot** for interruptible work (see Q1).
- **Auto-scale**, and **schedule** non-prod to stop at nights/weekends (Instance Scheduler).
- **Clean up waste:** unattached EBS volumes, old snapshots, idle Elastic IPs/public IPv4, forgotten stopped instances.
- Move **gp2 → gp3** volumes.
- Ask whether it belongs on **Fargate or Lambda** instead. Track with **Cost Explorer** and **cost allocation tags**.

---

## 2. Auto Scaling Groups (ASG) ⭐⭐

> **In simple words:** An Auto Scaling Group is a **manager for a team of identical servers**: it keeps the right number running, replaces sick ones, and adds or removes servers as traffic goes up and down.

**What it is:** A managed group of EC2 instances that maintains desired capacity, replaces unhealthy instances, and scales out/in based on policies.

**Purpose:** Elasticity (pay for what you need), self-healing, and AZ-balanced high availability.

**Key concepts**

- **Launch Template:** Versioned instance config (AMI, type, SG, user data, IAM profile). Launch Configurations are legacy.
- **Min / Desired / Max** capacity.
- **Scaling policies:**
    - *Target tracking* — "keep average CPU at 50%" or ALB `RequestCountPerTarget` (most common, recommended).
    - *Step scaling* — add N instances based on alarm breach size.
    - *Scheduled* — known patterns (business hours).
    - *Predictive* — ML forecasts daily/weekly cycles and pre-scales.
- **Health checks:** EC2 (status checks) or ELB (application health) — use ELB for web tiers.
- **Lifecycle hooks:** Pause on launch/terminate (e.g. warm caches, drain connections, ship logs).
- **Warm pools:** Pre-initialized stopped instances to cut scale-out time for slow-booting apps.
- **Instance refresh:** Rolling replacement to roll out a new AMI/launch template, with checkpoints and auto rollback.
- **Mixed instances policy:** Combine On-Demand base + Spot across multiple types.
- **Cooldown / instance warmup:** Prevents thrashing.

**Uses:** Stateless web/API fleets, worker fleets scaling on SQS backlog, EKS/ECS capacity providers.

### Interview Questions

**Q1. Your app takes 8 minutes to boot. How do you make scaling responsive?** ⭐⭐
Slow boot means new servers arrive too late for a spike — so make boot faster and scale **earlier**.

- **Bake an AMI** (EC2 Image Builder/Packer) with everything pre-installed, instead of installing at boot.
- **Warm pools:** keep pre-initialized instances stopped/hibernated, ready to start quickly.
- **Predictive scaling** for regular daily patterns; **scheduled scaling** before known events.
- Scale on a **leading indicator** (request count, queue depth) instead of CPU, and keep more **headroom** (lower target utilization).
- Long term: **containerize** to cut startup time.

**Q2. How do you scale a worker fleet that consumes from SQS?** ⭐⭐⭐
Don't scale on queue length alone — 10,000 messages is fine for 50 workers but terrible for 2.

- Scale on **backlog per instance** = visible messages ÷ running instances, using **target tracking**.
- **Target** = acceptable delay ÷ time per message (e.g. 600 s ÷ 0.1 s = **6,000 messages per instance**).
- Publish it as a custom metric (Lambda or **CloudWatch metric math**).
- Use **scale-in protection** so an instance isn't terminated while processing a message.

**Q3. Why use ELB health checks instead of EC2 health checks?** ⭐⭐
**EC2 health checks** only see whether the **machine** is alive; **ELB health checks** see whether the **app** responds.

- If the app crashes or hangs, EC2 still says "OK" and the broken instance keeps receiving traffic.
- With **ELB health checks**, the ASG **replaces** instances that fail the app's health endpoint.
- Keep the endpoint **meaningful but shallow** — don't fail it when a downstream dependency is down, or every instance gets replaced at once (**cascading failure**).

**Q4. How do you deploy a new AMI with zero downtime using ASG?** ⭐⭐
Replace servers gradually or switch to a fresh set — never update them in place.

- **Instance Refresh:** rolling replacement with `MinHealthyPercentage` (e.g. 90%), **checkpoints**, skip matching, and **auto-rollback on CloudWatch alarms** — simple and cheap.
- **Blue/green:** a new ASG with the new AMI; shift traffic with **weighted target groups** on the ALB, then delete the old one — **instant rollback**, costs more during the switch.
- **CodeDeploy blue/green** automates this for EC2.

**Q5. What's the difference between target tracking and step scaling, and which do you prefer?** ⭐⭐

- **Target tracking** = a **thermostat**: you set "keep CPU at 50%" and AWS creates the alarms and adjusts capacity proportionally — scales out fast, in carefully.
- **Step scaling** = you write the rules yourself ("if CPU > 70%, add 2; if > 90%, add 5") — for special, non-linear cases.
- **Prefer target tracking.** With several policies, the ASG **scales out if any policy says so** and **scales in only if all agree**. Add step scaling only for edge cases.

**Q6. How does ASG ensure AZ balance and what happens during an AZ outage?** ⭐⭐
The ASG spreads instances **evenly across AZs**.

- **AZ fails** → health checks fail → the ASG launches replacements in the **healthy AZs**.
- **AZ recovers** → the ASG **rebalances** (launches new before terminating old).
- Don't count on scaling during an outage (capacity may be scarce): use **static stability** — run enough so **N-1 AZs carry full load** (e.g. 3 AZs at ≤ 66% utilization).

---

## 3. AWS Lambda ⭐⭐⭐

> **In simple words:** Lambda **runs your function only when something happens** (an API call, a file upload, a message) and you pay only for those milliseconds — no servers to manage, like a taxi instead of owning a car.

**What it is:** Serverless, event-driven compute. You upload a function; AWS runs it on demand in isolated Firecracker micro-VMs, scales automatically, and bills per request + GB-second (1 ms granularity).

**Purpose:** Run code without managing servers, scale to zero, pay only for execution — ideal for event-driven glue, APIs with variable traffic, and async processing.

**Key concepts & limits**

*1. How a function runs: the execution environment lifecycle*

- Each request runs inside an **execution environment**: a Firecracker micro-VM with your runtime (e.g. Node.js), your code and any layers. One environment handles **one request at a time**; 50 concurrent requests need 50 environments.
- **Init phase:** download code, start the runtime, run code **outside the handler** (imports, SDK clients, DB connections, config loading). Limited to 10 s for on-demand functions. Since Aug 2025 the init phase is billed like the rest of the invocation.
- **Invoke phase:** runs your `handler(event, context)` for each request; billed per ms of duration.
- **Freeze / thaw:** after the handler returns, the environment is **frozen** (no CPU, timers and background work stop). The next request may **thaw and reuse** it — a *warm start* — so anything created outside the handler is reused (connections, caches, `/tmp` files).
- **Shutdown:** idle environments are discarded after minutes to hours (not guaranteed). Never rely on in-memory or `/tmp` state surviving — treat every invocation as possibly the first.

*2. Cold starts*

- A **cold start** = a request that needs a new environment (first request, scale-up, after a deploy, after idle). It adds the init phase to latency: typically ~100–500 ms for Node.js/Python, 1–several seconds for Java/.NET with heavy frameworks.
- Only a small share of requests in steady traffic are cold, but they hit **p99 latency** and bursty traffic.
- **Measure:** `Init Duration` in the `REPORT` log line (only present on cold starts).
- **Reduce:**
    - Smaller packages: bundle and tree-shake (esbuild), import only the SDK clients you use (`@aws-sdk/client-dynamodb`, not the whole SDK), lazy-load rarely used modules.
    - Initialize clients **outside** the handler so warm invocations reuse them.
    - More memory = more CPU = faster init.
    - **SnapStart** (Java, Python, .NET): Lambda snapshots the initialized environment at publish time and restores from it — watch for uniqueness (random seeds, unique IDs) and stale connections after restore.
    - **Provisioned concurrency** for latency-critical paths (see below).
- VPC cold starts are no longer a big factor: since 2019 Lambda uses shared **Hyperplane ENIs** created when the function is configured, not per invocation.

*3. Resources: memory, CPU, timeout, storage*

- **Memory:** 128 MB – 10,240 MB in 1 MB steps. It's the **only performance knob**: CPU and network bandwidth scale with memory (~1,769 MB = 1 full vCPU, up to 6 vCPUs at 10 GB).
- Raising memory often makes a function **cheaper**, not dearer: cost = memory × duration, so if doubling memory halves duration, cost stays the same and latency drops. Tune with **AWS Lambda Power Tuning** (a Step Functions tool that tries different memory sizes).
- **Timeout:** default 3 s, max **15 min (900 s)**. Set it close to real need — a long timeout on a hung call keeps billing and holds concurrency. API Gateway in front times out at 29 s by default anyway.
- **`/tmp` ephemeral storage:** 512 MB default, up to 10 GB. Per environment, survives warm starts, never shared across environments. For lasting or shared files use S3 or EFS (Lambda can mount EFS).
- **Architecture:** `x86_64` or `arm64` (**Graviton**) — arm64 is ~20% cheaper per GB-second with similar or better performance; a near-free win for Node.js/Python if native dependencies support arm.

*4. Payload and package limits*

- **Request/response payload:** 6 MB for synchronous calls; 1 MB for asynchronous events (raised from 256 KB in 2025). Larger files → upload/download directly to S3 with **presigned URLs** and pass only the S3 key.
- **Response streaming** (Function URLs and API Gateway, Node.js natively): send the response in chunks — larger responses and faster time-to-first-byte, useful for LLM token streaming and big downloads.
- **Deployment package:** 50 MB zipped (direct upload), **250 MB unzipped** including layers; **container images up to 10 GB** (when you need big dependencies like ML libraries).
- **Layers:** up to 5 per function; share libraries, runtimes or extensions across functions, versioned independently. They count toward the 250 MB limit.
- **Environment variables:** 4 KB total. Put secrets in Secrets Manager / SSM Parameter Store (cache them with the Parameters & Secrets extension or Powertools) — not in plain env vars.

*5. Invocation models (how a function gets called)*

- **Synchronous** — API Gateway, ALB, Function URLs, Cognito triggers, SDK `Invoke` with `RequestResponse`:
    - The caller waits for the result. **Lambda doesn't retry** — the caller gets the error and decides (API Gateway returns 502/500 to the client).
- **Asynchronous** — S3 events, SNS, EventBridge, SDK `Invoke` with `Event`:
    - Lambda puts the event in an **internal queue** and returns `202` immediately.
    - On error it **retries 2 times** by default (configurable 0–2), with backoff; events can wait up to 6 hours (*maximum event age*).
    - After retries fail, send the event to an **on-failure destination** (SQS, SNS, EventBridge, another Lambda, S3) or a DLQ — destinations are preferred because they include error details. **On-success destinations** let you chain without code.
- **Event source mapping (poll-based)** — SQS, Kinesis, DynamoDB Streams, MSK / self-managed Kafka, Amazon MQ, DocumentDB:
    - Lambda runs **pollers** that read the source and invoke your function with **batches** (batch size + batching window).
    - **SQS:** a failed batch becomes visible again after the visibility timeout; use `ReportBatchItemFailures` to retry only failed messages; the DLQ is configured on the queue; `MaximumConcurrency` caps how many functions consume at once.
    - **Kinesis / DynamoDB Streams:** ordered per shard; a failing batch **blocks the shard** until it succeeds or expires — use *bisect batch on error*, *maximum retry attempts*, and an on-failure destination; `ParallelizationFactor` (up to 10) processes a shard with multiple invocations; watch `IteratorAge`.
    - Filtering: **event filtering** on the mapping drops events you don't care about before invoking (and before billing).
- **Idempotency:** async and poll-based sources are **at-least-once**, so the same event can arrive twice — make handlers idempotent (Powertools idempotency utility with DynamoDB).

*6. Concurrency and scaling*

- **Concurrency** = number of requests being handled at the same moment ≈ requests per second × average duration in seconds (e.g. 200 RPS × 0.5 s = 100).
- **Account limit:** 1,000 concurrent executions per Region by default (soft — request an increase; new accounts may start lower).
- **Scaling rate:** each function can add **1,000 execution environments every 10 seconds**, independent of other functions. Beyond the limit, requests are **throttled**: sync callers get `429 TooManyRequestsException`; async and poll-based sources retry automatically.
- **Reserved concurrency:** guarantees a function N concurrency **and** caps it at N; free. Use it to protect a downstream (DB, third-party API) or to stop a noisy function from starving others. Setting it to 0 disables the function (an emergency stop).
- **Provisioned concurrency:** keeps N environments **initialized and warm** → no cold starts for those N; you pay for them while they exist. Configure on a version/alias; scale it on a schedule or with Application Auto Scaling (e.g. raise before business hours).

*7. Versions, aliases and deployment*

- **`$LATEST`** is the editable code; **publishing** creates an immutable, numbered **version** (code + config snapshot).
- **Aliases** (`prod`, `staging`) point to a version — callers use the alias ARN, so deploying = moving the alias.
- **Weighted aliases** split traffic between two versions (e.g. 90/10) → **canary and linear deployments** with **CodeDeploy**, which shifts traffic gradually and rolls back automatically on CloudWatch alarms. SAM sets this up with `DeploymentPreference`.
- Infrastructure as code: **SAM**, **CDK**, Serverless Framework or Terraform — never click-ops for production functions.

*8. Permissions and networking*

- **Execution role** (IAM role the function **assumes**): what the function can call — e.g. `dynamodb:PutItem` on one table. Keep it least-privilege, one role per function.
- **Resource-based policy:** who can **invoke** the function — e.g. API Gateway, S3, SNS or another account.
- **VPC access:** attach the function to private subnets to reach RDS, ElastiCache or internal services. It then has **no internet access** unless the subnets route through a **NAT gateway**; reach AWS services privately via **VPC endpoints** (gateway endpoints for S3/DynamoDB are free). Don't put a function in a VPC unless it needs private resources.

*9. Pricing*

- **Requests:** ~$0.20 per million. **Duration:** ~$0.0000166667 per GB-second on x86 (less on arm64), billed per 1 ms.
- Free tier: 1M requests + 400,000 GB-seconds per month.
- Extra costs: provisioned concurrency, ephemeral storage above 512 MB, data transfer, and the services around it (API Gateway, NAT gateway, CloudWatch Logs — logs are often a surprising share of the bill).
- Lambda is cheap for **spiky or low-volume** traffic; at **sustained high utilization** containers (Fargate/ECS on EC2) or Lambda Managed Instances usually cost less.

*10. Related features*

- **Function URLs:** a built-in HTTPS endpoint for one function — auth `AWS_IAM` or `NONE`, CORS, response streaming. No throttling, usage plans, WAF or custom domains on their own (put CloudFront in front); good for webhooks and simple internal endpoints.
- **Lambda@Edge vs CloudFront Functions:** both run code at CloudFront. *CloudFront Functions* — JavaScript only, sub-millisecond, viewer request/response only, very cheap: header rewrites, redirects, simple auth checks. *Lambda@Edge* — Node.js/Python, up to 5 s (viewer) / 30 s (origin), network and body access: auth with external calls, dynamic origin selection, image transforms.
- **Extensions:** processes running alongside the function (via layers) for monitoring, secrets caching and telemetry — e.g. Datadog, the Parameters & Secrets extension, CloudWatch Lambda Insights.
- **Recursive loop detection:** Lambda detects and stops infinite loops (e.g. a function writing to the SQS queue or SNS topic that triggers it) after about 16 iterations.
- **Lambda Managed Instances** (2025): run functions on EC2 instances you choose (still managed by Lambda) — one environment can handle many requests at once, EC2-style pricing; for steady, high-volume workloads.
- **Durable functions** (2025): write long-running, multi-step workflows in normal code; Lambda **checkpoints** progress and replays after waits or failures, so a workflow can pause for human approval or wait for days without paying for idle time — a code-first alternative to Step Functions.

**Uses:** REST/GraphQL backends, S3 file processing, stream processing, cron jobs (EventBridge Scheduler), webhooks, glue between services, chatbot/tool backends for AI agents.

### Interview Questions

**Q1. What causes cold starts and how do you reduce them?** ⭐⭐⭐
A **cold start** = the first request to a new Lambda instance has to wait for it to be set up: create the micro-VM, download your code, start the runtime, run your **init code**.

- **Worst for:** big packages, **Java/.NET**, heavy startup (SDK clients, frameworks).
- **Fixes:**
    - Smaller packages (**tree-shake**, lazy-load).
    - **Create clients outside the handler** so warm requests reuse them.
    - **SnapStart** (Java/Python/.NET) — starts from a saved snapshot.
    - **Provisioned Concurrency** for latency-critical paths (pre-warmed instances).
    - Faster runtimes (Node, Python, Go, Rust), **more memory = more CPU = faster init**.
- **Measure:** `Init Duration` in the `REPORT` log line.

**Q2. Reserved vs Provisioned concurrency?** ⭐⭐⭐

- **Reserved concurrency** = a **reserved and capped** number of parallel runs for one function. **Free.** Guarantees capacity and protects downstream systems (e.g. "never more than 50 at once" to protect the DB). Setting it to **0 disables** the function.
- **Provisioned concurrency** = N instances kept **pre-warmed** → **no cold starts**. **Costs money** even when idle.
- They're often **used together**.

**Q3. How do you handle failures and retries for Lambda consuming from SQS?** ⭐⭐⭐
Lambda reads SQS in **batches**; if the function throws, the **whole batch** comes back after the visibility timeout → duplicates.

- **Visibility timeout ≥ 6× the function timeout.**
- Enable **`ReportBatchItemFailures`** (**partial batch response**) — return only the failed message IDs, so good ones aren't retried.
- **DLQ** on the SQS queue with `maxReceiveCount` (**redrive policy**) for poison messages.
- Make processing **idempotent** (e.g. Powertools idempotency with DynamoDB) — duplicates will happen.
- **`MaximumConcurrency`** on the event source mapping to protect downstream systems.

**Q4. Lambda vs containers (ECS/Fargate) — how do you decide?** ⭐⭐⭐
**Lambda** for short, spiky, event-driven work; **containers** for long-running or steady, heavy work.

- **Lambda:** events and spiky/low traffic, tasks **< 15 minutes**, **zero ops**, **scale to zero**.
- **Containers (ECS/Fargate):** long-running processes, **steady high traffic** (Lambda gets expensive), **WebSockets/long connections**, big memory or **GPU**, slow-starting frameworks, portability.
- Many systems **mix both**: containers for the core API, Lambda for async glue.

**Q5. How do you connect Lambda to RDS without exhausting connections?** ⭐⭐⭐
Each Lambda instance opens **its own DB connection**, so 1,000 parallel runs can mean 1,000 connections → database overloaded.

- **RDS Proxy:** a shared **connection pool** in front of the DB — also faster **failover** and **IAM auth**.
- **Create the connection outside the handler** so warm invocations reuse it (pool size 1).
- **Cap concurrency** with **reserved concurrency**.
- Or avoid connections: **Aurora Data API** (HTTP-based) or **DynamoDB**.

**Q6. What are Lambda's main limits that influence architecture?** ⭐⭐
Know the limits and the **workaround** for each:

- **15-minute timeout** → split with **Step Functions**, or use Fargate / durable functions.
- **6 MB synchronous payload** → upload/download via **S3 presigned URLs**.
- **10 GB memory**; **250 MB unzipped package** (10 GB with **container images**).
- **Concurrency:** 1,000 per region by default (raise it); each function scales by **1,000 environments every 10 seconds**.
- **Ephemeral environment:** no guaranteed local state — keep state in S3/DynamoDB.

**Q7. How do you observe and debug Lambda in production?** ⭐⭐
Use the three signals — **logs, metrics, traces** — and alarm on early warnings.

- **Logs:** structured JSON in CloudWatch Logs with **correlation IDs** (Powertools Logger).
- **Metrics:** `Errors`, `Throttles`, `Duration`, `ConcurrentExecutions`, `IteratorAge` (streams); custom metrics via **Embedded Metric Format**.
- **Traces:** **X-Ray / OpenTelemetry** across services.
- **Lambda Insights** for memory/CPU, **Application Signals** for SLOs.
- **Alarm on throttles and iterator age** — early signs of backpressure.

**Q8. You have an Express (Node.js) API running on a server. What must change to deploy it on Lambda?** ⭐⭐⭐
The business logic (routes, validation, services) stays the same; the **edges** change, because Lambda runs short-lived, stateless instances that can be frozen between requests and discarded at any time.

*Three ways to run it:*

1. **Wrap Express with `serverless-http`** (smallest change): export the app from `app.js`, keep `local.js` with `app.listen()` for local runs, and add a Lambda entry point. Route everything with an API Gateway `/{proxy+}` route.

    ```js
    // lambda.js  (handler = lambda.handler)
    const serverless = require('serverless-http');
    module.exports.handler = serverless(require('./app'));
    ```

2. **AWS Lambda Web Adapter** (no code change): add the adapter layer (or one line in a Dockerfile); the app keeps calling `app.listen(PORT)` and the adapter forwards each Lambda event to it as an HTTP request.
3. **Native handlers** (rewrite): `export const handler = async (event) => ({ statusCode: 200, body: JSON.stringify(data) })`, one per route or one with its own routing. Fastest cold starts and smallest bundle; worth it only for new or performance-critical code.

*What must change whichever way you choose:*

| On a server you can… | On Lambda | Do instead |
|---|---|---|
| Keep state in memory (`let todos = []`) | Each instance has its own memory and is discarded → data lost or inconsistent | **DynamoDB** (no connection pool), or SQL via RDS Proxy |
| Open a DB pool at startup | Up to 1,000 concurrent instances each open connections → DB exhausted | Create clients **outside the handler** (reused while warm); RDS Proxy for SQL |
| Write files to local disk | Only `/tmp` is writable, and it's temporary | **S3** with presigned uploads (6 MB sync request limit) |
| Run `setInterval` / in-process cron | Instance is frozen between requests → timers don't run | **EventBridge Scheduler** invoking a function |
| Do work after sending the response | Instance can freeze right after the response | `await` everything before returning, or push to **SQS** |
| Hold WebSockets / long requests | API Gateway's 29 s default timeout, no persistent connections | API Gateway WebSocket API, or return `202` and process async |
| Keep sessions in memory / sticky sessions | No shared memory between instances | Stateless **JWT** (Cognito / JWT authorizer), or sessions in DynamoDB/Redis |
| Read config from a `.env` file | No `.env` file on Lambda | Lambda environment variables; Secrets Manager / SSM for secrets |

*Example — a todo API:* `Client → API Gateway (HTTP API, JWT authorizer) → Lambda (Express + serverless-http) → DynamoDB (PK userId, SK todoId)`, defined and deployed with **SAM**, the Serverless Framework, or **CDK**.

*Trade-off to mention:* one Express app behind `/{proxy+}` (a "Lambdalith") is the fastest migration and keeps cold starts shared across routes; splitting into one function per route gives finer-grained scaling, IAM permissions and metrics, at the cost of more to deploy and manage.

**Q9. How do you handle multiple routes (list, get, create, update, delete) in a single Lambda?** ⭐⭐
Point every API Gateway route at the same function (or one catch-all `ANY /{proxy+}` route) and **route inside the function**. With HTTP API (payload 2.0) the event carries `routeKey` (e.g. `"PUT /todos/{id}"`, already matched by API Gateway), `requestContext.http.method`, `rawPath`, `pathParameters`, `queryStringParameters` and `body` (a string to `JSON.parse`).

*Native route table (no framework):*

```js
const routes = {
  'GET /todos':         listTodos,
  'GET /todos/{id}':    getTodo,
  'POST /todos':        createTodo,
  'PUT /todos/{id}':    updateTodo,
  'DELETE /todos/{id}': deleteTodo,
};

export const handler = async (event) => {
  const route = routes[event.routeKey];
  if (!route) return { statusCode: 404, body: JSON.stringify({ message: 'Not found' }) };
  try {
    return await route({
      userId: event.requestContext.authorizer?.jwt?.claims?.sub, // from the JWT authorizer
      id: event.pathParameters?.id,
      query: event.queryStringParameters ?? {},
      body: event.body ? JSON.parse(event.body) : {},
    });
  } catch (err) {
    console.error(err);
    return { statusCode: 500, body: JSON.stringify({ message: 'Internal error' }) };
  }
};
```

Each handler returns `{ statusCode, headers, body }`. Adding an endpoint = adding one entry to the table.

*Or use a router:* Express + `serverless-http` (`app.get('/todos/:id', ...)`), or lighter Lambda-friendly routers such as **Hono** (`hono/aws-lambda`) or **Middy** with `@middy/http-router`.

*One function for all routes vs one per route:*

| | One Lambda, many routes | One Lambda per route |
|---|---|---|
| Cold starts | Fewer — every route warms the same instances | Each function has its own cold starts |
| Deploy | One function to build and deploy | Many functions and configs |
| IAM | One role needs every permission (read **and** delete) | Least privilege per route (`GET` → read-only) |
| Scaling | One concurrency setting for all routes | Separate per route |
| Monitoring | Metrics are mixed; need per-route logs | Per-route metrics for free |
| Package size | Grows with every route | Each stays small |

*Rule of thumb:* **one Lambda per resource** (all `/todos` routes together) for CRUD services; split out a route when it needs different memory/timeout, separate scaling, or tighter permissions (e.g. a heavy export endpoint or an admin-only delete).

**Q10. How do you deploy a Docker container image to Lambda?** ⭐⭐
Lambda supports **OCI/Docker container images up to 10 GB**, pulled from **Amazon ECR**. Lambda doesn't run Docker — it unpacks the image into its usual Firecracker micro-VM, so the function still behaves like any Lambda (invoked per request, auto-scaled, frozen between requests, 15-minute max). The image just replaces the 250 MB zip as the packaging format.

*Flow:* `Dockerfile → docker build → push to ECR → Lambda function (package type: Image)`

1. **Dockerfile from an AWS base image** (includes the runtime and the Runtime Interface Client):

    ```dockerfile
    FROM public.ecr.aws/lambda/nodejs:22
    COPY package*.json ${LAMBDA_TASK_ROOT}/
    RUN npm ci --omit=dev
    COPY src/ ${LAMBDA_TASK_ROOT}/
    CMD ["index.handler"]
    ```

2. **Test locally** with the Runtime Interface Emulator built into AWS base images:

    ```bash
    docker build --platform linux/arm64 --provenance=false -t todo-api .
    docker run -p 9000:8080 todo-api
    curl -X POST http://localhost:9000/2015-03-31/functions/function/invocations -d '{}'
    ```

3. **Push to ECR:** `aws ecr create-repository`, `docker login` with `aws ecr get-login-password`, then `docker tag` and `docker push` to `<account-id>.dkr.ecr.<region>.amazonaws.com/todo-api`.
4. **Create the function:** `aws lambda create-function --package-type Image --code ImageUri=<ecr-uri> --role <role-arn> --architectures arm64`. To redeploy: push, then `aws lambda update-function-code --image-uri <ecr-uri>`. With **SAM**: `PackageType: Image` plus `Metadata: { Dockerfile, DockerContext }`, then `sam build && sam deploy`.

*Existing Express app:* use a normal Node image and add the **Lambda Web Adapter** (`COPY --from=public.ecr.aws/awsguru/aws-lambda-adapter:<version> /lambda-adapter /opt/extensions/lambda-adapter`); the app keeps calling `app.listen(PORT)`. With any other non-AWS base image, install the **Runtime Interface Client** (`aws-lambda-ric` for Node.js).

*Gotchas:*

| Gotcha | Fix |
|---|---|
| `docker buildx` adds provenance attestations → Lambda rejects the image | Build with `--provenance=false` |
| Image built for the wrong CPU (arm64 on an Apple Silicon Mac, function is x86) | `--platform` must match the function's `--architectures` |
| Image must be in **ECR**, not Docker Hub | Private ECR repo in the same Region |
| Filesystem is **read-only** except `/tmp` | Write temporary files only to `/tmp` |
| **Layers don't work** with image functions | Put dependencies in the image |
| Pushing a new `:latest` doesn't update the function | Run `update-function-code`; Lambda locks to the image digest at deploy time |
| It's still Lambda: 15-min max, one request per environment, no privileged mode or Docker-in-Docker | Long-running servers → ECS/Fargate |

*Zip or image?* **Image** when dependencies exceed 250 MB (PyTorch, pandas, `ffmpeg`, headless Chrome), when you need OS packages or native binaries, or when CI is already built around Docker/ECR. **Zip** for small Node.js/Python functions — simpler deploys, layers, and **automatic runtime patching** (with images you must rebuild to pick up base-image security patches). Cold starts are usually similar: Lambda caches the image and loads only the parts it needs, though a very large image can be slower on its first cold start.

---

## 4. ECS, Fargate & ECR ⭐⭐

> **In simple words:** ECS runs your **Docker containers for you** and keeps the right number running. **Fargate** means you don't even manage the servers underneath, and **ECR** is the private storage shelf for your container images.

**What they are:**

- **ECS (Elastic Container Service):** AWS-native container orchestrator — simpler than Kubernetes, deeply integrated with IAM, ALB, CloudWatch.
- **Fargate:** Serverless compute engine for containers (ECS and EKS) — no EC2 nodes to manage; you pay per vCPU/GB-second per task.
- **ECR (Elastic Container Registry):** Private (and public) OCI image registry with image scanning, lifecycle policies, replication and pull-through cache.

**Key concepts**

- **Task definition:** Blueprint (images, CPU/memory, ports, env vars, secrets, IAM roles, log config).
- **Task:** Running instance of a task definition. **Service:** Keeps N tasks running, integrates with ALB/NLB, handles rolling or blue/green deploys.
- **Launch types / capacity providers:** EC2 (you manage instances, cheaper at scale, GPUs, daemon tasks) vs Fargate / Fargate Spot. **ECS Managed Instances** (2025) — AWS manages the EC2 fleet for you.
- **IAM:** *Task execution role* (ECS agent pulls image, writes logs, fetches secrets) vs *Task role* (app's own AWS permissions).
- **Networking:** `awsvpc` mode gives each task its own ENI & security group.
- **Service Connect / Cloud Map:** Service discovery and service-to-service mesh features.
- **Deployments:** Rolling (min healthy %/max %), circuit breaker with auto rollback, **native blue/green** (added 2025) or CodeDeploy blue/green.

**Uses:** Microservices, APIs, background workers, batch jobs (ECS scheduled tasks), migrating Docker Compose apps.

**Terms**

| Term | Short description |
|---|---|
| **OCI image** | A container image in the **Open Container Initiative** standard format — the vendor-neutral spec Docker images follow. Any OCI-compliant tool can build, store or run it (Docker, Podman, containerd, ECR, Lambda). "Docker image" and "OCI image" are effectively the same thing today. |
| **Pull-through cache** | An **ECR** feature that caches images from an upstream registry (Docker Hub, ECR Public, Quay, GitHub Container Registry, Kubernetes registry) in your private ECR. First pull fetches and stores the image; later pulls come from your ECR — avoids Docker Hub rate limits, speeds up pulls, enables scanning, keeps traffic inside AWS (saves NAT cost). |

### Interview Questions

**Q1. ECS vs EKS — when would you choose each?** ⭐⭐⭐
Pick based on your **team's skills and needs**, not hype.

- **ECS:** simpler, **no control-plane fee**, tight AWS integration, easy to learn — great when you want containers without Kubernetes complexity.
- **EKS:** the **Kubernetes standard API**, **portability** (multi-cloud/on-prem), huge ecosystem (Helm, Argo CD, operators, KEDA, Karpenter, service meshes) — when the org already knows Kubernetes or needs **CRDs/operators**.
- **Cost:** EKS adds a per-cluster hourly fee plus more ops work.

**Q2. Task execution role vs task role?** ⭐⭐
Two roles for two different "people":

- **Execution role** = used by the **ECS/Fargate platform** before your app starts: **pull the image from ECR**, **send logs to CloudWatch**, **fetch secrets** to inject as env vars.
- **Task role** = used by **your application code** to call AWS (S3, DynamoDB…).
- Keep them separate for **least privilege** — your app shouldn't be able to read every secret the platform can.

**Q3. Fargate vs EC2 launch type?** ⭐⭐⭐

- **Fargate** = AWS manages the servers: **no patching**, each task isolated, pay for exactly what each task requests. But higher per-unit cost, **no GPU** on ECS, no privileged containers or daemons.
- **EC2 launch type** = you manage the servers: **cheaper at steady high usage** (with Savings Plans/Spot), **GPUs**, custom AMIs, daemon tasks, **bin-packing**.
- **Common pattern:** Fargate for most services, EC2 **capacity providers** for GPU or large steady workloads, **Fargate Spot** for interruptible tasks.

**Q4. How do you do zero-downtime deployments on ECS?** ⭐⭐
Start new tasks before stopping old ones, and roll back automatically if they're unhealthy.

- **Rolling update** with `minimumHealthyPercent=100` and `maximumPercent=200`.
- **ALB health checks** + `healthCheckGracePeriodSeconds` for slow starters.
- **Deployment circuit breaker** with automatic rollback.
- **Connection draining** (target group deregistration delay) and graceful **SIGTERM** handling (`stopTimeout`).
- Safer still: **blue/green** with a test listener and **canary/linear traffic shifting**, rolling back on **CloudWatch alarms**.

**Q5. How do you secure and optimize container images in ECR?** ⭐
Scan them, lock them, keep them small and signed.

- **Enhanced scanning** (Amazon Inspector) for OS and language **CVEs**.
- **Immutable tags** so nobody overwrites a released image.
- **Lifecycle policies** to delete old images (cost).
- **Cross-region replication** for DR and faster pulls; **pull-through cache** for Docker Hub/public images (avoids rate limits).
- **Image signing** (AWS Signer/Notation or cosign) and verify before running.
- **Minimal/distroless** base images, **multi-stage builds**, **KMS** encryption.

**Q6. How do ECS tasks get secrets securely?** ⭐⭐
Never bake secrets into images or plain env vars.

- In the task definition's **`secrets`** field, reference a **Secrets Manager** or **SSM Parameter Store** ARN.
- The **execution role** fetches them at task start and injects them as env vars.
- For **rotation without restarts**, the app reads from Secrets Manager at runtime with **caching** (secrets caching library/extension).

---

## 5. EKS (Elastic Kubernetes Service) ⭐⭐

> **In simple words:** EKS is **Kubernetes managed by AWS**: AWS runs the "brain" of the cluster (control plane) across 3 AZs; you run your containers on worker nodes (or let **Auto Mode** manage those too).

**What it is:** Managed Kubernetes — AWS runs and scales the control plane (API server, etcd) across 3 AZs; you run workloads on managed node groups, self-managed nodes, Fargate, or **EKS Auto Mode**.

**Purpose:** Run standard Kubernetes on AWS with AWS integrations (IAM, VPC networking, ELB, EBS/EFS).

**Key concepts**

- **Data plane options:**
    - *Managed node groups* — AWS manages ASG lifecycle/updates of EC2 nodes.
    - *Karpenter* — open-source, fast, just-in-time node provisioner; picks optimal instance types per pending pod requirements, consolidates underutilized nodes, handles Spot.
    - *Fargate* — pod-per-microVM, no nodes (no DaemonSets, no GPUs).
    - *EKS Auto Mode* (Dec 2024) — AWS manages nodes, Karpenter-based autoscaling, networking, storage, load balancing add-ons, and OS patching.
- **Networking:** *Amazon VPC CNI* gives pods real VPC IPs (watch IP exhaustion → prefix delegation, secondary CIDRs, IPv6).
- **IAM for pods:** **IRSA** (IAM Roles for Service Accounts via OIDC) and the newer, simpler **EKS Pod Identity**.
- **Access:** EKS **access entries** (API-based) replace the `aws-auth` ConfigMap.
- **Load balancing:** AWS Load Balancer Controller (Ingress → ALB, Service → NLB), Gateway API support.
- **Add-ons:** CoreDNS, kube-proxy, VPC CNI, EBS CSI, EFS CSI, ADOT, GuardDuty agent.
- **Upgrades:** One minor version at a time; standard support ~14 months, then paid extended support.

**Uses:** Large microservice platforms, internal developer platforms, ML/LLM inference on GPUs (vLLM, KServe), batch with Kueue/Volcano, hybrid via EKS Anywhere/Hybrid Nodes.

**Terms**

| Term | Short description |
|---|---|
| **Karpenter** | Open-source Kubernetes **node autoscaler** (created by AWS, mainly used on EKS). When pods can't be scheduled, it launches right-sized EC2 instances directly within seconds, choosing from many instance types (including Spot), and removes or replaces underused nodes to cut cost. Faster and more flexible than Cluster Autoscaler, which only scales pre-defined node groups. |
| **Kueue** | Kubernetes-native **job queueing** system (a Kubernetes SIG project). Decides **when** batch/ML/AI jobs may start, based on quotas, priorities and fair sharing between teams — holds jobs in a queue until capacity is free, then lets them run. |
| **Volcano** | CNCF **batch scheduler** for Kubernetes, built for AI/ML, big data and HPC. Adds **gang scheduling** (all pods of a job start together or none do — needed for distributed training), queues, fair share and GPU-aware placement. |
| **OIDC** | **OpenID Connect** — an identity layer on top of OAuth 2.0 that proves **who a user or workload is** with a signed JWT (*ID token*) from a trusted identity provider (Cognito, Okta, Google, GitHub). On AWS: sign-in (Cognito, IAM Identity Center), **IRSA** (EKS pods assume IAM roles via the cluster's OIDC provider), and **keyless CI/CD** (GitHub Actions assumes an IAM role via OIDC — no stored access keys). |

### Interview Questions

**Q1. IRSA vs EKS Pod Identity?** ⭐⭐
Both let **pods get their own IAM role** instead of using the node's credentials. Pod Identity is the newer, simpler one.

- **IRSA:** register the cluster's **OIDC provider** in IAM; annotate a service account with a role ARN; the SDK swaps the pod's token via `AssumeRoleWithWebIdentity`. The trust policy is **per cluster** — painful with many clusters.
- **EKS Pod Identity:** install the **Pod Identity Agent** add-on and create an **association** (namespace + service account → role) via the EKS API. The role trusts `pods.eks.amazonaws.com`, so the **same role works across clusters** without editing trust policies; supports **session tags for ABAC**.
- **Prefer Pod Identity** for new setups.

**Q2. Why Karpenter over Cluster Autoscaler?** ⭐⭐
Karpenter is **faster, smarter and cheaper**.

- **Cluster Autoscaler** scales **pre-defined node groups (ASGs)** — fixed instance types, slower, limited bin-packing.
- **Karpenter** looks at **pending pods** and launches the **best-fit instance directly**, in seconds, from many types/sizes/architectures, **Spot or On-Demand**.
- It **consolidates** — replaces or removes underused nodes to cut cost — and handles **Spot interruptions** and node **drift/expiry** for patching.
- **Trade-off:** tune **disruption budgets** and use **PDBs** / `do-not-disrupt` so consolidation doesn't churn critical pods.

**Q3. Pods are stuck in `Pending` with "insufficient IPs" — what's happening?** ⭐
On EKS each pod gets a **real VPC IP address**, so you can run out of IPs.

- **Why:** each instance type has an **ENI/IP limit**, and subnets can be exhausted.
- **Fixes:**
    - **Prefix delegation** — each ENI slot gets a /28 block → many more pods per node.
    - **Secondary CIDR** (e.g. `100.64.0.0/10`) with **custom networking** for pods.
    - Bigger subnets, or **IPv6** clusters.
    - Make sure **`max-pods`** matches.

**Q4. How do you perform an EKS version upgrade safely?** ⭐
Upgrade **one minor version at a time**, test first, and keep workloads protected.

1. Check **deprecated/removed APIs** (`kubent`, `pluto`, **EKS upgrade insights**).
2. Upgrade **non-prod first**.
3. Upgrade the **control plane**.
4. Upgrade **add-ons** (VPC CNI, CoreDNS, kube-proxy).
5. **Roll the nodes** (managed node groups, or Karpenter **drift** replaces them); **PDBs** keep apps available.
- Alternative for big changes: **blue/green clusters** — build a new cluster and shift traffic.
- Upgrade regularly to avoid **extended support fees**.

**Q5. How do you expose services on EKS?** ⭐⭐
Install the **AWS Load Balancer Controller** — it creates AWS load balancers from Kubernetes objects.

- `Service type: LoadBalancer` → **NLB** (Layer 4).
- `Ingress` → **ALB** (Layer 7 path/host routing, **WAF**, Cognito/OIDC auth); **Gateway API** supported too.
- **IP target mode** sends traffic straight to pod IPs (skips a hop).
- Share one ALB across Ingresses with **`group.name`** (saves money).
- **ExternalDNS** for Route 53 records, **ACM/cert-manager** for TLS.

**Q6. How do you secure an EKS cluster?** ⭐⭐
Lock down **access**, **workloads**, **network**, **secrets** and **monitoring**.

- **Access:** private API endpoint (or restricted CIDRs), **access entries + least-privilege RBAC**.
- **Workloads:** **Pod Identity** per workload; **Pod Security Standards (restricted)** or Kyverno/OPA Gatekeeper.
- **Network:** **NetworkPolicies** (VPC CNI network policy or Cilium); **IMDSv2 hop limit 1** so pods can't steal node credentials.
- **Secrets:** **KMS envelope encryption**; External Secrets Operator / Secrets Store CSI with Secrets Manager.
- **Supply chain:** ECR scanning and **image signature verification**.
- **Detection:** **GuardDuty EKS Runtime Monitoring**, control-plane **audit logs**; **Bottlerocket** nodes.

**Q7. What is EKS Auto Mode and when would you use it?**
**Auto Mode** = AWS manages the **worker nodes** too, not just the control plane.

- Provisions EC2 nodes (**Bottlerocket**) using built-in **Karpenter**.
- Manages **core add-ons** (VPC CNI, CoreDNS, kube-proxy, EBS CSI, load balancer controller).
- **Patches and rotates nodes** (max ~21-day lifetime) and scales to fit pods.
- **Use it** when you want Kubernetes APIs without running the data plane.
- **Trade-offs:** extra **management fee per instance**, less low-level customization (no SSH, limited AMI changes).

---

## 6. App Runner & Elastic Beanstalk

> **In simple words:** App Runner and Elastic Beanstalk are **"just give me your code and I'll run it" services** — the quickest way to get a web app online without designing servers, load balancers and scaling yourself.

**What they are:**

- **App Runner:** Fully managed service that builds and runs containerized web apps/APIs from source or an image — handles TLS, load balancing, autoscaling (incl. based on concurrent requests), and deployments. Minimal config.
- **Elastic Beanstalk:** Older PaaS that provisions EC2, ASG, ELB, and monitoring from your code (Java, .NET, Node, Python, PHP, Ruby, Go, Docker). You keep access to the underlying resources.

**Purpose:** Fastest path from code to running web app without designing infrastructure.

**Uses:** Internal tools, prototypes, small/medium web APIs, lift-and-shift of traditional web apps (Beanstalk).

### Interview Questions

**Q1. When would you pick App Runner over ECS Fargate?** ⭐

- **App Runner:** when you want a **Heroku-like** experience — one HTTP service, **automatic TLS/domain**, **request-based autoscaling**, no VPC/ALB/task definitions to configure.
- **ECS Fargate:** when you need **control** — sidecars, custom networking, non-HTTP workloads, background workers, service mesh, complex deployments.
- Note: AWS has signaled **reduced investment in App Runner** for new customers — check current status; ECS-based options are the suggested direction.

**Q2. What deployment policies does Elastic Beanstalk support?**
From fastest/riskiest to safest:

- **All at once:** fast, but **downtime**.
- **Rolling:** in batches — reduced capacity during deploy.
- **Rolling with additional batch:** adds a batch first — **keeps full capacity**.
- **Immutable:** new instances in a **new ASG**, swapped in when healthy — safest in-place option.
- **Traffic splitting:** **canary**.
- **Blue/green:** a separate environment plus **CNAME swap**.

**Q3. What are the limitations of Beanstalk for a senior-level production platform?**
Fine for simple monoliths, weak as a modern platform:

- **Poor IaC fit** — `.ebextensions` config is clunky compared to CDK/Terraform.
- **Slower deployments**, **platform version lock-in**.
- Hard to do **microservices / service mesh**; little community momentum.
- For new platforms prefer **ECS/EKS with IaC**.

**Q4. How does App Runner connect to private resources like RDS?**
Through a **VPC connector**.

- **Outbound** traffic from App Runner goes into chosen **VPC subnets and security groups**, so it can reach private RDS/ElastiCache.
- **Inbound** can be made private with a **VPC interface endpoint**.

**Q5. How does Elastic Beanstalk blue/green deployment work and what's the catch?**

- **How:** clone the environment (**green**), deploy the new version there, test, then **swap CNAMEs** so DNS points to green.
- **Catch 1:** **DNS TTL/caching** — some clients keep hitting the old environment for a while.
- **Catch 2:** if **RDS is created inside** the Beanstalk environment, it's tied to that environment's lifecycle → **always create RDS separately** and pass connection details in.

---

## 7. VPC (Virtual Private Cloud) ⭐⭐⭐

> **In simple words:** A VPC is **your own private, fenced-off network inside AWS** — like a gated housing society with its own address range, internal roads (subnets, routes), and guards at the gates (security groups, NACLs).

**What it is:** A logically isolated virtual network in an AWS region where you define IP ranges (CIDR), subnets, routing, gateways and firewalls.

**Purpose:** Network isolation and control over how resources communicate with each other, the internet, and on-prem.

**Key concepts**

- **CIDR:** e.g. `10.0.0.0/16` (65,536 IPs). AWS reserves 5 IPs per subnet (first 4 + last). Plan non-overlapping CIDRs across VPCs/on-prem (essential for peering/TGW later).
- **Subnets:** AZ-scoped. *Public* = route `0.0.0.0/0 → Internet Gateway`. *Private* = route to NAT Gateway for outbound only. *Isolated* = no internet route (DBs).
- **Internet Gateway (IGW):** Horizontally scaled, HA gateway for public internet; performs 1:1 NAT for public IPs.
- **NAT Gateway:** Managed outbound-only internet for private subnets; AZ-scoped (deploy one per AZ for HA); charged per hour + per GB (a frequent cost surprise). *Regional NAT Gateway* mode (2025) can span AZs automatically.
- **Egress-only IGW:** Outbound-only for IPv6.
- **Route tables:** Longest prefix match wins.
- **Security Groups vs NACLs:**

| | Security Group | NACL |
|---|---|---|
| Level | ENI/instance | Subnet |
| State | **Stateful** (return traffic auto-allowed) | **Stateless** (must allow return/ephemeral ports) |
| Rules | Allow only | Allow and Deny |
| Evaluation | All rules evaluated | Numbered order, first match wins |
| Reference | Can reference other SGs | CIDRs only |

- **VPC Flow Logs:** Capture IP traffic metadata (to CloudWatch/S3) for troubleshooting and security.
- **Elastic IP:** Static public IPv4 (all public IPv4 addresses are now billed hourly since 2024).

**Uses:** Every production workload — 3-tier architecture (public ALB, private app, isolated DB subnets across 3 AZs).

### Interview Questions

**Q1. Design a VPC for a highly available 3-tier web app.** ⭐⭐⭐
Three layers, three AZs, each layer only talks to the one next to it.

- **VPC `/16`** across **3 AZs**. In each AZ:
    - **Public subnet:** ALB, NAT Gateway.
    - **Private app subnet:** EC2/ECS/EKS.
    - **Isolated data subnet:** RDS/ElastiCache — **no internet route**.
- **One NAT Gateway per AZ** with per-AZ route tables (no cross-AZ dependency).
- **Chained security groups:** ALB-SG allows 443 from the internet → App-SG allows the app port **only from ALB-SG** → DB-SG allows 5432 **only from App-SG**.
- **VPC endpoints:** gateway for S3/DynamoDB, interface for ECR/Secrets Manager/STS/CloudWatch — private and cheaper than NAT.
- **Flow Logs** on; leave **CIDR room** for growth and EKS pods.

**Q2. Security Group vs NACL — which do you use when?** ⭐⭐⭐

- **Security Group** = a guard at **each instance's door** — **stateful** (return traffic allowed automatically), **allow-only**, and can reference **other SGs** (rules survive IP changes). **Your main control.**
- **NACL** = a gate for the **whole subnet** — **stateless**, supports explicit **deny** (block a bad IP range). A coarse extra guardrail.
- Classic outage: forgetting that NACLs need **return (ephemeral) ports 1024–65535** opened.

**Q3. Private instances need to download packages but must not be reachable from the internet. How?** ⭐⭐⭐
Use a **NAT Gateway** — it lets traffic **go out** but nothing can **come in** first.

- Route `0.0.0.0/0` from the private subnet to a **NAT Gateway** in a public subnet.
- For AWS services, use **VPC endpoints** instead (private and no NAT cost).
- For tighter control, send egress through **AWS Network Firewall** or a proxy with a **domain allow-list**.

**Q4. Our NAT Gateway bill is huge. How do you reduce it?** ⭐⭐
First find **what** is going through NAT, then send it another way.

- **Find top talkers:** VPC Flow Logs, Cost Explorer (`NatGateway-Bytes`). Usual suspects: **ECR image pulls, S3 traffic, CloudWatch logs**.
- **Fixes:**
    - **S3/DynamoDB gateway endpoints** — **free**.
    - **Interface endpoints** for ECR, logs, STS (cheaper per GB at high volume).
    - **ECR pull-through cache**.
    - Keep traffic **in the same AZ** (cross-AZ to NAT adds charges).
    - IPv6 → **egress-only internet gateway** (no NAT).

**Q5. Two VPCs can't communicate after peering. What do you check?** ⭐⭐
Peering needs work on **both sides**:

1. Peering connection **accepted**?
2. **Route tables on both sides** point the other VPC's CIDR to the `pcx-` connection?
3. **SGs/NACLs** allow the traffic?
4. **No overlapping CIDRs**?
5. Remember peering is **not transitive** — A→B→C doesn't work, nor using B's IGW/NAT/VPN.
6. **DNS resolution** option enabled if you use private hostnames?

**Q6. How do you troubleshoot connectivity in a VPC?** ⭐⭐

- **VPC Reachability Analyzer:** checks the path from source to destination and **tells you which component blocks it**.
- **VPC Flow Logs:** ACCEPT/REJECT records — a **REJECT on return traffic** usually points to a **NACL**.
- **Network Access Analyzer:** finds **unintended access paths**.
- Classic tools (`curl`, `dig`, `nc`) run from inside via **SSM Session Manager**.

---

## 8. VPC Connectivity: Peering, Transit Gateway, PrivateLink, Endpoints ⭐⭐

> **In simple words:** These are the **ways to connect networks**: **peering** = a direct cable between two VPCs, **Transit Gateway** = a central hub for many VPCs, **PrivateLink** = sharing just one service privately, **endpoints** = private doors to AWS services without the internet.

**What they are:**

- **VPC Peering:** 1:1 private connection between two VPCs (same/different accounts/regions). Non-transitive, no overlapping CIDRs, no bandwidth bottleneck, no hourly charge.
- **Transit Gateway (TGW):** Regional hub router connecting thousands of VPCs, VPNs, and Direct Connect. Supports route tables for segmentation, inter-region peering, multicast. Charged per attachment hour + per GB.
- **AWS PrivateLink:** Expose a service (behind an NLB) to other VPCs/accounts via **interface endpoints** — consumers see a private ENI in their own subnet. One-directional, works with overlapping CIDRs, no routing between networks.
- **VPC Endpoints:**
    - *Gateway endpoints* — S3 and DynamoDB only; route table entry; free.
    - *Interface endpoints* — PrivateLink ENIs for most AWS services (and SaaS); per-hour + per-GB charge; supports endpoint policies & private DNS.
- **VPC Lattice:** Application-layer service networking across VPCs/accounts (service discovery, auth policies, routing) without managing network connectivity.
- **Cloud WAN:** Global managed WAN using policy-defined segments across regions.

### Interview Questions

**Q1. You have 50 VPCs that need to communicate. Peering or Transit Gateway?** ⭐⭐⭐
**Transit Gateway** — peering 50 VPCs in a full mesh needs **1,225 connections**.

- TGW is a **hub**: each VPC attaches **once**.
- **Segment with TGW route tables** (prod can't reach dev; everyone reaches shared services).
- **Trade-offs:** per-GB processing cost and a small latency hop — add direct **peering** alongside for a few very high-bandwidth VPC pairs.

**Q2. When would you use PrivateLink instead of peering/TGW?** ⭐⭐
When you want to share **one service, not a whole network**.

- Examples: a **SaaS** provider serving customers, a platform team exposing an internal API to many accounts, or when **CIDRs overlap**.
- Consumers reach **only that endpoint** (least privilege); the provider never sees their network.
- Needs an **NLB** (or ALB behind an NLB / VPC Lattice) on the provider side.

**Q3. Gateway endpoint vs interface endpoint for S3?** ⭐⭐⭐

- **Gateway endpoint:** **free**, works by adding a route — but only from **inside the VPC** (not from on-prem or peered VPCs).
- **Interface endpoint:** **costs** per hour/GB, but has **private IPs** reachable from **on-prem (DX/VPN)** and peered VPCs.
- **Rule:** gateway for in-VPC workloads, interface when hybrid/on-prem needs a private path.
- Lock it down with **endpoint policies** + bucket policies using **`aws:sourceVpce`** (stops data exfiltration).

**Q4. How do you design centralized egress and inspection for a multi-account org?** ⭐
One **central exit door** with a security checkpoint for all accounts.

- **Hub-and-spoke with Transit Gateway:** spoke VPCs have **no IGW/NAT**; their default route goes to TGW → an **egress/inspection VPC**.
- That VPC holds **AWS Network Firewall** (or **GWLB** + third-party appliances) and the NAT Gateways.
- Turn on **TGW appliance mode** so traffic returns the same way (symmetric flows).
- **Central interface endpoints** in a shared-services VPC, with **Route 53 Resolver / private hosted zones** shared via **RAM**.
- **Trade-off:** less duplication of NAT/endpoints, but extra **TGW data-processing** charges.

**Q5. What is VPC Lattice and when is it a better choice?**
**VPC Lattice** = a managed way for **services to call each other across VPCs and accounts** without wiring networks together.

- Define **services** and a **service network**; any associated VPC/account calls services by **DNS name**.
- **IAM-based auth policies**, weighted routing, built-in observability.
- **No peering/TGW**, and **overlapping CIDRs don't matter**.
- Good for microservices across many accounts (EC2, ECS, EKS, Lambda) — a simpler alternative to a **service mesh** for cross-VPC traffic.

---

## 9. Elastic Load Balancing (ALB, NLB, GWLB) ⭐⭐⭐

> **In simple words:** A load balancer is a **receptionist that spreads visitors across several servers** and stops sending people to any server that looks unwell (health checks).

**What it is:** Managed load balancers that distribute traffic across targets (EC2, IPs, containers, Lambda) in multiple AZs with health checks.

| | ALB | NLB | GWLB |
|---|---|---|---|
| Layer | 7 (HTTP/HTTPS, gRPC, WebSocket) | 4 (TCP/UDP/TLS) | 3 (IP packets, GENEVE) |
| Routing | Host/path/header/query/method rules, weighted target groups | Port-based | To virtual appliances |
| Static IP | No (use Global Accelerator) | Yes, one EIP per AZ | — |
| Performance | Good, scales gradually | Millions of RPS, ultra-low latency | — |
| Features | WAF, OIDC/Cognito auth, Lambda targets, sticky sessions, mTLS | Preserves client IP, TLS passthrough/termination, PrivateLink | Firewalls, IDS/IPS inline |

**Key concepts:** Listeners, rules, target groups, health checks, cross-zone load balancing (ALB on by default; NLB off by default), deregistration delay (connection draining), sticky sessions (duration-based or app cookie), slow start, ALB **mTLS** (2023), **TLS via ACM** certificates, SNI for multiple certs.

### Interview Questions

**Q1. ALB vs NLB — how do you choose?** ⭐⭐⭐
**ALB for web/HTTP traffic, NLB for everything else or when you need speed and static IPs.**

- **ALB (Layer 7):** understands HTTP — **path/host routing**, **WAF**, login offload (**Cognito/OIDC**), **gRPC**, header-based canaries, Lambda targets.
- **NLB (Layer 4):** TCP/UDP (gaming, IoT, MQTT, databases), **extreme throughput / low latency**, **static IPs** (for client allow-lists), **preserves source IP**, and fronts **PrivateLink** services.
- Sometimes both: **NLB (static IP) → ALB**.

**Q2. How would you implement canary releases with an ALB?** ⭐⭐
Send a small slice of traffic to the new version and increase it slowly.

- **Weighted target groups** on a listener rule: e.g. **95% → `v1-tg`, 5% → `v2-tg`**.
- Watch **CloudWatch** (5xx errors, latency); increase the weight step by step; **rollback = set weight to 0**.
- **Target group stickiness** if users must stay on one version.
- Automate with **CodeDeploy** (ECS blue/green) or **Argo Rollouts** (EKS), with **alarm-based rollback**.

**Q3. Users get logged out randomly behind an ALB. Why?** ⭐⭐
The login session is stored **in one server's memory**, but the ALB sends the next request to a **different server** that doesn't know the user.

- **Quick fix:** **sticky sessions**.
- **Proper fix:** make the app **stateless** — store sessions in **ElastiCache/DynamoDB** or use **JWTs** — so scaling, deploys and failures don't log users out.

**Q4. What is cross-zone load balancing and why does it matter?** ⭐
It decides whether each AZ's load balancer node can send traffic to servers in **other** AZs.

- **On:** traffic spreads **evenly across all targets** in all AZs.
- **Off:** each AZ only uses its own targets — uneven if AZs have different numbers of servers.
- **ALB:** always on, free. **NLB/GWLB:** off by default; turning it on adds **inter-AZ data charges**.
- Sometimes turned off on purpose for **AZ isolation / static stability**.

**Q5. How does connection draining work, and why do clients see 502s during deploys?** ⭐⭐

- **Draining:** a deregistered target gets **no new requests** but finishes in-flight ones during the **deregistration delay** (default 300 s).
- **Why 502s during deploys:**
    - The app is **killed before draining finishes** (container stop timeout shorter than the delay).
    - The app's **keep-alive timeout is shorter than the ALB idle timeout** (60 s), so the app closes connections the ALB still reuses → set app keep-alive **greater than** the ALB idle timeout.
    - **Health check grace period** too short.

**Q6. Why can't you give an ALB a static IP, and how do you work around it?** ⭐
ALB nodes scale and **change IPs**, so you always use its **DNS name**.

- **Workarounds:** put **Global Accelerator** in front (**2 static anycast IPs**), or an **NLB with Elastic IPs** forwarding to the ALB (ALB-type target group).

---

## 10. Route 53 ⭐⭐

> **In simple words:** Route 53 is AWS's **phone book for the internet (DNS)**: it turns names like `shop.com` into server addresses, and can send users to the nearest or healthy region.

**What it is:** Highly available (100% SLA) managed DNS service + domain registration + health checking.

**Key concepts**

- **Hosted zones:** Public (internet) and private (associated with VPCs).
- **Records:** A, AAAA, CNAME, MX, TXT, NS, SOA, CAA, and **Alias** (AWS extension — points to AWS resources like ALB, CloudFront, S3 website; works at zone apex; free queries).
- **Routing policies:** Simple, **Weighted**, **Latency-based**, **Failover** (active-passive), **Geolocation**, **Geoproximity** (with bias, via Traffic Flow), **Multivalue answer**, **IP-based** (CIDR).
- **Health checks:** Endpoint checks, calculated (combine children), CloudWatch alarm-based.
- **Route 53 Resolver:** Inbound/outbound endpoints for hybrid DNS (on-prem ↔ VPC), Resolver rules, DNS Firewall.
- **Application Recovery Controller (ARC):** Routing controls and readiness checks for reliable regional failover; **zonal shift** to move traffic away from an impaired AZ.
- **TTL** controls caching and failover speed.

### Interview Questions

**Q1. CNAME vs Alias record?** ⭐⭐⭐

- **CNAME:** points a name to **another name**. **Not allowed at the root** (`example.com`), and queries are charged.
- **Alias:** Route 53's special record pointing to **AWS resources** (ALB, CloudFront, API Gateway, S3 website). **Works at the root**, **free** for AWS targets, and **follows IP changes automatically**.
- **Rule:** use **Alias** for AWS resources.

**Q2. How would you implement active-passive multi-region failover?** ⭐⭐
Send everyone to the primary region; if it's unhealthy, DNS sends them to the standby.

- **Failover routing:** primary record → us-east-1 ALB **with a health check**; secondary → us-west-2 ALB.
- **Low TTL** (e.g. 60 s); health checks hit a **deep endpoint** that reflects real health.
- The **data must already be replicated** (**Aurora Global Database**, **DynamoDB Global Tables**).
- For deliberate, reliable switching, use **Route 53 ARC routing controls** (data-plane, highly available) instead of relying on control-plane changes during an outage.

**Q3. Latency-based vs geolocation routing?** ⭐⭐

- **Latency-based:** send users to the region with the **lowest network latency** — for **performance**.
- **Geolocation:** send users by **country/continent** — for **compliance, data residency, localization, licensing**. Needs a **default record** for unmatched locations.

**Q4. Why might failover not happen quickly even though the health check failed?** ⭐
Because DNS answers are **cached** in many places.

- Resolvers/clients cache **beyond the TTL** (some ignore it), or the **TTL is long**.
- **Health check timing** (default 30 s × 3 failures).
- **JVM DNS caching** (`networkaddress.cache.ttl`) or **connection pools** keeping old connections.
- **Fix:** short TTLs, **fast health checks (10 s)**, clients that re-resolve, and **Global Accelerator** (anycast IP failover that doesn't depend on DNS caching).

**Q5. How do you resolve on-prem hostnames from a VPC and vice versa?**
Use **Route 53 Resolver endpoints** — DNS doors in both directions.

- **VPC → on-prem:** **outbound endpoint** + **forwarding rules** (e.g. `corp.example.com` → on-prem DNS servers).
- **On-prem → VPC:** **inbound endpoint** gives IPs that on-prem DNS forwards to, to resolve **private hosted zones**.
- Share resolver rules across accounts with **RAM**.

---

## 11. CloudFront ⭐⭐

> **In simple words:** CloudFront is a **worldwide network of local copies (a CDN)**: it keeps your website's files close to users so pages load fast, like local shops stocking popular items instead of everyone visiting the factory.

**What it is:** AWS's global CDN with 600+ points of presence — caches content at edge locations close to users, and accelerates dynamic content over the AWS backbone.

**Key concepts**

- **Origins:** S3, ALB, EC2, API Gateway, any HTTP server, MediaPackage; origin groups for failover.
- **Cache behaviors:** Path patterns with separate cache/origin request policies.
- **Cache key & TTLs:** Cache policies define which headers/cookies/query strings are part of the cache key — fewer = higher hit ratio.
- **Origin Access Control (OAC):** Lets CloudFront access a private S3 bucket (replaces legacy OAI) — bucket not public.
- **Signed URLs / Signed Cookies:** Restrict access to paid/private content.
- **Edge compute:** *CloudFront Functions* (JS, sub-ms, viewer request/response — headers, redirects, URL rewrites) vs *Lambda@Edge* (Node/Python, more power, network access, origin events).
- **Origin Shield:** Additional regional caching layer to reduce origin load.
- **Security:** AWS WAF, Shield Standard included, field-level encryption, geo-restriction, TLS via ACM (certificate must be in us-east-1).
- **Invalidations:** Purge cached objects (prefer versioned file names).
- **VPC origins:** Serve from private ALB/EC2 without exposing them publicly.

### Interview Questions

**Q1. How do you serve a static SPA securely from S3 with CloudFront?** ⭐⭐⭐
Keep the bucket **private** and let only CloudFront read it.

- **Private S3 bucket** (Block Public Access on) + CloudFront with **OAC (Origin Access Control)**; bucket policy allows only that distribution (`AWS:SourceArn`).
- **ACM certificate in us-east-1**, redirect HTTP → **HTTPS**, default root object `index.html`.
- **SPA routing:** map 403/404 errors → `/index.html` with status 200.
- **Caching:** long TTLs for **hashed assets**, short/no-cache for `index.html`.
- **Security headers** (response headers policy) and **WAF**.

**Q2. Cache hit ratio is low. How do you improve it?** ⭐⭐
Make more requests look "the same" to the cache, and keep things cached longer.

- **Shrink the cache key:** forward only the headers/cookies/query strings that really change the response (use an **origin request policy** for values the origin needs but that shouldn't split the cache).
- **Normalize** query strings/headers with **CloudFront Functions**.
- **Longer TTLs + versioned filenames**, compression.
- **Origin Shield** (an extra central cache layer).
- Stop the origin sending `Cache-Control: no-cache` unless really needed.

**Q3. CloudFront Functions vs Lambda@Edge?** ⭐⭐

- **CloudFront Functions:** tiny JavaScript at **every edge location**, **sub-millisecond**, very cheap, **viewer events only**, no network calls — for **redirects, header changes, URL rewrites, simple token checks** (with KeyValueStore).
- **Lambda@Edge:** runs at **regional edge caches**, supports **origin** events, **network calls**, longer runtime — for **dynamic origin selection, image resizing, complex auth**.
- **Rule:** start with CloudFront Functions; use Lambda@Edge only when you need more power.

**Q4. How do you prevent users from bypassing CloudFront and hitting the origin directly?** ⭐⭐

- **S3 origin:** **OAC + bucket policy** — only CloudFront can read.
- **ALB origin:**
    - **VPC origins** — the ALB stays **private**, reachable only by CloudFront; or
    - Restrict the ALB security group to the **CloudFront managed prefix list** **and** require a **secret custom header** added by CloudFront, checked by an ALB rule or **WAF**.

**Q5. How do you deploy a new frontend version without serving stale files?** ⭐⭐

- Give JS/CSS **content-hashed filenames** (`app.3f9c2.js`) with **long TTLs** — a new version is a new file, so it's never stale.
- Give `index.html` a **short TTL or `no-cache`**.
- Then only **invalidate `/index.html`**, not `/*` on every deploy (invalidations take time and cost money beyond the free tier).

---

## 12. Direct Connect, Site-to-Site VPN, Global Accelerator ⭐

> **In simple words:** These connect **your office/data center to AWS**: **Direct Connect** = a private dedicated cable, **Site-to-Site VPN** = an encrypted tunnel over the internet, **Global Accelerator** = a fast lane on AWS's private network with fixed IP addresses.

**What they are:**

- **Site-to-Site VPN:** IPsec tunnels over the internet between on-prem (customer gateway) and AWS (virtual private gateway or TGW). Two tunnels for redundancy; ~1.25 Gbps per tunnel; quick to set up.
- **Direct Connect (DX):** Dedicated private fiber connection from on-prem/colo to AWS (1/10/100/400 Gbps dedicated or hosted). Consistent latency, lower data-transfer-out cost, not encrypted by default (use MACsec or VPN over DX). Takes weeks to provision. **DX Gateway** connects to multiple regions/VPCs.
- **Global Accelerator:** Two static anycast IPs that route user traffic onto the AWS global backbone at the nearest edge, then to regional endpoints (ALB, NLB, EC2, EIP). Fast failover (seconds), not DNS-dependent; works for TCP/UDP. No caching (unlike CloudFront).

### Interview Questions

**Q1. Direct Connect vs VPN — when to use which?** ⭐⭐

- **VPN:** **quick and cheap**, encrypted, but **internet latency varies** and throughput is limited — for small offices, PoCs, and **backup**.
- **Direct Connect (DX):** **consistent latency**, **high bandwidth**, **cheaper data transfer** at volume — for hybrid production, big migrations, latency-sensitive apps.
- **Common pattern:** **DX primary + VPN backup**.

**Q2. How do you make Direct Connect highly available?** ⭐
Never rely on a single cable or location.

- **Maximum resiliency:** **2 DX locations × 2 connections** each (4 connections on separate devices).
- **Minimum:** 2 connections at **different DX locations**, or **DX + Site-to-Site VPN** as failover, with **BGP** preferring DX.
- **BFD** for fast failure detection.

**Q3. Is Direct Connect encrypted? How do you encrypt it?** ⭐
**No** — DX is **private but not encrypted**.

- **MACsec:** Layer 2 encryption on supported dedicated connections (10/100/400G).
- Or run an **IPsec VPN over DX** (public/transit VIF).
- Plus **TLS** at the application level.

**Q4. Global Accelerator vs CloudFront?** ⭐

- **CloudFront:** **caches HTTP(S)** content at the edge — for websites, static and cacheable dynamic content.
- **Global Accelerator:** **no caching** — speeds up **any TCP/UDP** traffic over the AWS backbone, gives **2 static anycast IPs**, and **fails over between regions in under a minute** — for gaming, VoIP, IoT, non-HTTP APIs, or clients needing fixed IPs.

**Q5. What are DX virtual interfaces (VIFs)?**
**VIFs** = logical connections running over the physical DX cable.

- **Private VIF:** reach a **VPC** (via VGW or DX Gateway).
- **Transit VIF:** reach a **Transit Gateway** via DX Gateway (many VPCs/regions).
- **Public VIF:** reach **AWS public endpoints** (S3, DynamoDB public IPs) over DX.

---

## 13. S3 (Simple Storage Service) ⭐⭐⭐

> **In simple words:** S3 is **unlimited, extremely durable file storage you reach over the internet/API** — like a Google Drive for applications, where every file (object) sits in a bucket and has its own address.

**What it is:** Object storage with 11 nines (99.999999999%) durability, virtually unlimited capacity, accessed via HTTP API. Objects (up to 5 TB historically; raised to 50 TB in late 2025) live in buckets with keys.

**Purpose:** Durable, cheap storage for files, backups, data lakes, static websites, logs, ML datasets, and increasingly as the foundation for analytics (Iceberg tables) and AI (vector storage).

**Key concepts**

- **Consistency:** Strong read-after-write consistency for all operations (since Dec 2020).
- **Storage classes:** Standard → Intelligent-Tiering (auto-moves between tiers, no retrieval fees) → Standard-IA / One Zone-IA (infrequent, retrieval fee, 30-day min) → Glacier Instant Retrieval (ms access) → Glacier Flexible Retrieval (minutes–hours) → Glacier Deep Archive (12–48 h, cheapest). **S3 Express One Zone** — single-AZ, single-digit ms latency directory buckets for high-performance workloads.
- **Lifecycle policies:** Transition/expire objects and old versions, abort incomplete multipart uploads.
- **Versioning**, **MFA Delete**, **Object Lock** (WORM — Governance/Compliance mode, legal hold).
- **Replication:** CRR (cross-region) / SRR (same-region); requires versioning; Replication Time Control (15-min SLA); batch replication for existing objects.
- **Encryption:** SSE-S3 (default), SSE-KMS (audit + key control; use S3 Bucket Keys to cut KMS costs), DSSE-KMS, SSE-C (customer-provided key), client-side.
- **Access control:** IAM policies, bucket policies, **Block Public Access**, Access Points, ACLs (disabled by default — "bucket owner enforced").
- **Performance:** ≥3,500 PUT/COPY/POST/DELETE and 5,500 GET/HEAD per second **per prefix**; multipart upload (recommended >100 MB, required >5 GB), byte-range fetches, Transfer Acceleration.
- **Presigned URLs:** Time-limited access to upload/download without AWS credentials.
- **Event notifications:** To SNS, SQS, Lambda, or EventBridge.
- **Newer:** **S3 Tables** (managed Apache Iceberg tables with automatic compaction), **S3 Metadata** (queryable object metadata), **S3 Vectors** (native vector storage and similarity search at low cost — usable as a Bedrock Knowledge Base vector store).

**Uses:** Static website hosting, data lakes, backups/DR, media storage, log archives, ML training data, RAG document stores, vector indexes.

### Interview Questions

**Q1. How would you let users upload large files directly to S3 from a browser securely?** ⭐⭐⭐
Let the browser upload **straight to S3** with a short-lived permission slip.

- The backend checks the user, then creates a **presigned URL** (PUT, or presigned POST with conditions like **content-type and max size**), **expiring in minutes**, limited to a key prefix (`uploads/{userId}/...`).
- **Large files:** **multipart upload** with a presigned URL per part, uploaded in parallel.
- No traffic through your servers; **never give the client IAM credentials**.
- **CORS** on the bucket; an **S3 event → Lambda/EventBridge** validates, virus-scans or makes thumbnails.

**Q2. How do you choose a storage class and reduce S3 costs?** ⭐⭐⭐
Measure first, then move data to cheaper tiers automatically and delete junk.

- **Analyze:** **S3 Storage Lens**, Storage Class Analysis.
- **Unknown access patterns** → **Intelligent-Tiering** (watch the monitoring fee for many tiny objects; objects < 128 KB aren't tiered).
- **Lifecycle rules:** e.g. logs → **Standard-IA at 30 days → Glacier at 90 → delete at 365**.
- **Clean up:** expire **old versions**, **abort incomplete multipart uploads**, compress/merge small objects.
- **Gateway endpoints** to avoid NAT charges.

**Q3. How do you protect S3 data against accidental deletion or ransomware?** ⭐⭐⭐
Make deletion **hard, recoverable and noticed**.

- **Versioning** (+ **MFA Delete**) — deleted/overwritten files can be restored.
- **Object Lock (Compliance mode)** — truly immutable backups, even admins can't delete.
- **Replicate to another account and region** with separate credentials; **AWS Backup** with **vault lock**.
- **Least-privilege** policies denying `s3:DeleteObject*`; **SCPs** that stop anyone disabling versioning or Block Public Access.
- **Detect:** **CloudTrail data events** + **GuardDuty S3 Protection**.

**Q4. A bucket is getting 503 Slow Down errors. Why and how do you fix it?** ⭐⭐
You're sending **too many requests to one prefix** (or S3 is still scaling up for a sudden spike).

- **Limits:** about **3,500 writes and 5,500 reads per second per prefix**.
- **Fixes:**
    - **Spread keys across more prefixes** (hash or shard prefixes).
    - **Exponential backoff with jitter** (SDKs do this).
    - **Ramp traffic up gradually**; cache hot objects with **CloudFront**.
    - **S3 Express One Zone** for very high request rates.

**Q5. SSE-S3 vs SSE-KMS vs SSE-C?** ⭐⭐⭐
Who manages the encryption key?

- **SSE-S3:** **AWS manages everything** — default, zero effort.
- **SSE-KMS:** keys in **KMS** — **key policy control**, **separation of duties** (reader needs S3 **and** `kms:Decrypt`), **CloudTrail audit** of key use, rotation. Adds KMS cost/throttling → use **S3 Bucket Keys**.
- **SSE-C:** **you send the key** with every request; AWS doesn't store it — you manage it.
- **Regulated data** → **SSE-KMS with a customer-managed key**.

**Q6. How do you make a bucket accessible only from a specific VPC?** ⭐⭐

- **Bucket policy:** **Deny** unless `aws:SourceVpce` equals your **VPC endpoint ID** (or `aws:SourceVpc`).
- **Gateway endpoint policy** limiting which buckets can be reached — stops **data exfiltration** to an attacker's bucket.
- **Careful:** a blanket deny can lock out admins and the console — add exceptions for **break-glass roles**.

**Q7. What is S3 Vectors and why does it matter for GenAI?**
**S3 Vectors** = S3 can now store **embeddings** and search them by similarity, natively.

- **Vector buckets and vector indexes**: store embeddings + metadata, run **similarity queries** via API.
- **Sub-second** latency at **much lower cost** than an in-memory vector database.
- Works as a **vector store for Bedrock Knowledge Bases**; can be tiered with **OpenSearch** for hot, low-latency queries.
- Best for **large, rarely queried RAG** collections where cost matters more than millisecond latency.

---

## 14. EBS, EFS, FSx ⭐⭐

> **In simple words:** Three kinds of disks: **EBS** = a hard drive plugged into one server, **EFS** = a shared network folder many servers can open at once, **FSx** = specialist file systems (Windows, Lustre for supercomputing, NetApp, OpenZFS).

**What they are:**

- **EBS (Elastic Block Store):** Network-attached block volumes for a single EC2 instance (Multi-Attach for io1/io2 in same AZ). AZ-scoped. Types: **gp3** (general SSD — baseline 3,000 IOPS/125 MB/s, independently provisionable IOPS & throughput, ~20% cheaper than gp2), **io2 Block Express** (up to 256k IOPS, 99.999% durability, databases), **st1** (throughput HDD — big data/logs), **sc1** (cold HDD). Snapshots are incremental and stored in S3; can be copied cross-region; Fast Snapshot Restore avoids lazy-loading latency.
- **EFS (Elastic File System):** Managed NFS file system, multi-AZ, shared across thousands of instances/containers/Lambda, grows automatically. Performance modes and throughput modes (Elastic throughput recommended). Storage classes Standard/IA/Archive with lifecycle.
- **FSx:** Managed third-party file systems: **FSx for Windows File Server** (SMB, AD), **FSx for Lustre** (HPC/ML, S3-linked, hundreds of GB/s), **FSx for NetApp ONTAP** (multi-protocol, snapshots, dedupe), **FSx for OpenZFS**.

### Interview Questions

**Q1. EBS vs EFS vs S3 — how do you choose?** ⭐⭐⭐
Choose by **how the data is accessed** and **who shares it**.

- **EBS (block):** a disk for **one instance** — OS disks, **databases** needing fast random I/O.
- **EFS (file):** a **shared POSIX file system** for many instances across AZs — CMS uploads, shared config, home directories, ML notebooks, Lambda needing files.
- **S3 (object):** files via **API** — unlimited, cheapest, super durable; **not a real mountable file system** (Mountpoint for S3 suits read-heavy, sequential access).

**Q2. Why migrate gp2 to gp3?** ⭐
**Cheaper and you stop paying for disk space you don't need.**

- **gp2:** speed (IOPS) grows with size (**3 IOPS per GB**), so people buy big disks just for speed.
- **gp3:** **IOPS and throughput are set separately from size**, **3,000 IOPS baseline** at any size, about **20% cheaper per GB**.
- Migration is **online** with **Elastic Volumes** — no downtime.

**Q3. How do you back up EBS volumes consistently and do cross-region DR?** ⭐

- **Schedule snapshots** with **AWS Backup** or **Data Lifecycle Manager** (incremental).
- **Consistency:** freeze the file system, use **multi-volume crash-consistent snapshots**, or **VSS** on Windows.
- **DR:** **copy snapshots to another region/account** (Backup copy rules), re-encrypted with the destination **KMS** key.
- Restored volumes load blocks **lazily from S3** (slow at first) → use **Fast Snapshot Restore** or pre-warm for performance-critical restores.

**Q4. When would you choose FSx for Lustre?**
For **HPC and ML training** that need very high throughput — e.g. hundreds of GPU nodes reading the same training data.

- It **links to an S3 bucket**: loads objects on demand and writes results back.
- So **S3 stays the durable data lake**, and **Lustre is the fast scratch layer**.

**Q5. EFS performance is slow for many small files. What can you do?**
EFS is a network file system — **each small file has network and metadata overhead**.

- Use **Elastic throughput** mode.
- **Parallelize** I/O across threads/clients; use bigger I/O sizes.
- **Cache locally**; avoid metadata-heavy work on EFS (huge `ls`, `npm install`).
- For low-latency small-file workloads: **FSx for NetApp ONTAP / OpenZFS**.
- Or **bundle small files** into archives in S3.

---

## 15. RDS & Aurora (incl. Aurora DSQL, RDS Proxy) ⭐⭐⭐

> **In simple words:** RDS is a **normal SQL database (PostgreSQL, MySQL, etc.) that AWS runs for you** — backups, patching and failover included. **Aurora** is AWS's faster, more resilient version, and **RDS Proxy** is a shared pool of database connections.

**What they are:**

- **RDS:** Managed relational databases — PostgreSQL, MySQL, MariaDB, Oracle, SQL Server, Db2. AWS handles provisioning, patching, backups, failover.
- **Aurora:** AWS-built MySQL/PostgreSQL-compatible engine with a distributed storage layer: data replicated **6 ways across 3 AZs**, auto-grows to 128 TB (256 TB on newer versions), up to 15 low-lag read replicas sharing storage, fast failover (~30 s or less).
- **Aurora Serverless v2:** Scales capacity in fine-grained ACUs in seconds; can scale to zero (auto-pause, 2024).
- **Aurora Global Database:** Storage-level cross-region replication (<1 s typical lag), up to 5+ secondary regions, managed switchover/failover (RPO ~1 s, RTO ~1 min).
- **Aurora DSQL (GA 2025):** Serverless, distributed SQL (PostgreSQL-compatible) with **active-active multi-region** strong consistency, optimistic concurrency control, virtually unlimited scale, no instances to manage.
- **RDS Proxy:** Managed connection pooler — reduces connection storms (Lambda), speeds failover by up to 66%, enforces IAM auth.
- **Aurora Limitless Database:** Horizontal write scaling via sharding (PostgreSQL).

**Key concepts:** Multi-AZ (synchronous standby, HA) vs Read Replicas (asynchronous, read scaling), automated backups + PITR (up to 35 days), manual snapshots, Blue/Green Deployments for upgrades, Performance Insights / Database Insights, parameter groups, IAM DB authentication, encryption at rest (must be enabled at creation).

### Interview Questions

**Q1. Multi-AZ vs Read Replicas?** ⭐⭐⭐

- **Multi-AZ = availability.** A **standby copy** in another AZ, updated **synchronously**; **automatic failover** (the DNS endpoint flips) on failure, patching or AZ outage. The classic standby **isn't readable** (Multi-AZ *DB cluster* deployments have 2 readable standbys).
- **Read replicas = read scaling.** Updated **asynchronously** (**replica lag**), **readable**, can be **cross-region**, and can be **promoted manually** for DR.
- **Aurora** combines both: any replica serves reads **and** can be promoted on failover.

**Q2. Why is Aurora faster/more resilient than standard RDS?** ⭐⭐⭐
Aurora **separates compute from a smart shared storage layer**.

- The writer sends only **redo log records** to storage, not whole pages — less I/O.
- Data is stored **6 times across 3 AZs**: writes need **4 of 6**, reads **3 of 6** — survives losing **a whole AZ**.
- **Replicas share the same storage**, so **replica lag is usually < 100 ms** and failover needs no data copy.
- **Crash recovery is near-instant** — storage applies redo continuously.

**Q3. How do you scale a relational database on AWS?** ⭐⭐⭐
Go step by step, cheapest fix first:

- **Find the bottleneck first** with **Performance Insights** (top waits, slow queries).
- **Vertical:** bigger instance — quick but limited.
- **Reads:** **read replicas + reader endpoint**, **caching** (ElastiCache), **CQRS** read models.
- **Connections:** **RDS Proxy** / PgBouncer.
- **Writes:** fix queries and indexes, **partition** tables, batch writes, move hot workloads to **DynamoDB**, split by service, **sharding** (application-level or **Aurora Limitless**), or **Aurora DSQL** for distributed writes.

**Q4. How do you upgrade a major PostgreSQL version with minimal downtime?** ⭐
Use **RDS Blue/Green Deployments**.

- It creates a **green copy** kept in sync with **logical replication**; you upgrade and test green.
- **Switchover** usually takes **under a minute**, with guardrails that block it if replication isn't healthy.
- Test extensions and queries in staging first; take a **snapshot**.
- **Alternative:** **AWS DMS** or native logical replication to a new cluster, then cut over in the app.

**Q5. What is RDS Proxy and when is it needed?** ⭐⭐
A **managed connection pool** in front of RDS/Aurora.

- **Needed when** many short-lived clients (**Lambda**, autoscaling containers) open connections → "too many connections" and memory pressure.
- **Multiplexes** many client connections over **fewer DB connections**.
- **Holds connections during failover** (less impact) and supports **IAM auth** + Secrets Manager.
- **Caveat — "pinning":** session state (temp tables, `SET` statements, some prepared statements) ties a client to one connection and reduces sharing.

**Q6. How do you design for multi-region with relational data?** ⭐⭐
Choose by **RPO/RTO**, **where writes happen**, and **consistency needs**:

- **Aurora Global Database:** **one writer region**, **sub-second replication**, fast local reads elsewhere; **write forwarding** for occasional remote writes; managed failover (**RPO ~1 s**).
- **Aurora DSQL:** **active-active writes** in several regions with **strong consistency** — but a subset of PostgreSQL features and **optimistic concurrency** (retry on conflict).
- **Partition by region:** each user "lives" in one region.

**Q7. RDS storage is filling up — what do you do?** ⭐

- Turn on **storage autoscaling** (with a maximum).
- **Find the cause:** table **bloat** from dead tuples (tune **autovacuum**), big logs/temp files, ever-growing audit tables.
- **Archive cold data** to S3 (export, drop old partitions).
- **Alarm** on `FreeStorageSpace`.
- Note: RDS storage **can't shrink in place** — shrinking needs a migration.

---

## 16. DynamoDB ⭐⭐⭐

> **In simple words:** DynamoDB is a **super-fast, serverless key-value database**: you look items up by key and get answers in milliseconds at any scale — but you must **design the keys around your queries** up front.

**What it is:** Fully managed, serverless key-value and document NoSQL database delivering single-digit millisecond latency at any scale. Multi-AZ by default.

**Purpose:** High-scale, predictable-latency workloads with known access patterns: user profiles, sessions, carts, gaming state, IoT, metadata, idempotency keys, leaderboards.

**Key concepts**

- **Primary key:** *Partition key* (hash) or *Partition key + Sort key* (composite). Items up to **400 KB**.
- **Partitions:** Data distributed by hash of partition key; each partition supports ~**3,000 RCU / 1,000 WCU** and ~10 GB. **Adaptive capacity** shifts throughput to hot partitions, but a single hot key is still limited.
- **Capacity modes:** *On-demand* (pay per request, instant scaling — default recommendation now, prices cut ~50% in late 2024) vs *Provisioned* (with auto scaling, cheaper for steady traffic, reserved capacity).
- **Read consistency:** Eventually consistent (default, half cost) vs strongly consistent (not on GSIs).
- **Indexes:** **GSI** — different partition/sort key, own capacity, eventually consistent, can add anytime (limit 20). **LSI** — same partition key, different sort key, strongly consistent reads possible, must be created at table creation, imposes 10 GB per partition-key-value limit (limit 5).
- **Query vs Scan:** Query uses keys (efficient); Scan reads the whole table (expensive).
- **DynamoDB Streams:** Ordered change log (24 h) → Lambda/Kinesis for event-driven patterns. Kinesis Data Streams integration as an alternative.
- **TTL:** Automatic deletion of expired items (free, within ~48 h).
- **Transactions:** `TransactWriteItems`/`TransactGetItems` — ACID across up to 100 items, 2× cost.
- **Conditional writes & optimistic locking** (version attribute).
- **Global Tables:** Multi-region, multi-active replication (last-writer-wins); **multi-region strong consistency** option (2025).
- **DAX:** In-memory write-through cache, microsecond reads.
- **Backups:** PITR (35 days), on-demand backups, export to S3, zero-ETL to OpenSearch/Redshift.

### Interview Questions

**Q1. How do you design a DynamoDB data model?** ⭐⭐⭐
**Start from the questions the app will ask, not from the entities.**

- **List every access pattern** (query, frequency, latency), then design **primary keys and GSIs** so each one is a `Query` or `GetItem` — **no scans**.
- **Single-table design:** generic keys like `PK = USER#123`, `SK = ORDER#2025-01-01#456`, so related items sit together (**item collections**) and come back in **one query**.
- **GSIs** for other access patterns (`GSI1PK = STATUS#PENDING`); **sparse indexes** for filtering; **composite sort keys** with `begins_with` for hierarchies.
- **Trade-off:** single-table is efficient but harder to change and read; multiple tables are fine for simple or analytics-heavy cases.

**Q2. What is a hot partition and how do you avoid it?** ⭐⭐⭐
Too much traffic on **one partition key** gets **throttled**, even though the table has spare capacity.

- **Causes:** keys like `status=active`, today's date, or a celebrity user.
- **Avoid:**
    - **High-cardinality partition keys** (many distinct values).
    - **Write sharding:** add a suffix (`DATE#2025-01-01#7`) to spread writes; read with **scatter-gather**.
    - **Cache hot reads** with **DAX/ElastiCache**.
- **Find hot keys** with **CloudWatch Contributor Insights**.

**Q3. GSI vs LSI?** ⭐⭐⭐

- **GSI (Global Secondary Index):** **any attributes** as keys, **add anytime**, **own throughput**, **eventually consistent only**.
- **LSI (Local Secondary Index):** **same partition key, different sort key**, **only at table creation**, supports **strongly consistent reads**, shares table throughput, **10 GB limit** per partition key.
- **In practice use GSIs** (~95% of cases); LSI only when you need strong consistency on another sort order.
- Note: a throttled GSI can **slow writes to the base table**.

**Q4. On-demand vs provisioned capacity?** ⭐⭐

- **On-demand:** **no capacity planning**, scales instantly, **pay per request** — new, spiky, unpredictable workloads and dev/test.
- **Provisioned + auto scaling:** **cheaper for steady, predictable** traffic (more with **reserved capacity**), but auto scaling reacts in **minutes**, so sudden spikes get **throttled**.
- You can switch modes (limited times per day).

**Q5. How do you implement idempotency or prevent double-processing using DynamoDB?** ⭐⭐
Use a **conditional write** — "only save this if it doesn't exist yet".

- `PutItem` with **`ConditionExpression: attribute_not_exists(PK)`** on an **idempotency key** (request ID / message ID).
- If the condition fails → **already processed**: return the stored result.
- Add a **TTL** to clean old keys.
- For updates, **optimistic locking** with a `version` attribute (`version = :expected`).
- **Powertools for Lambda** implements this pattern.

**Q6. How do you handle analytics or ad-hoc queries on DynamoDB data?** ⭐
DynamoDB isn't built for ad-hoc queries or aggregations — **copy the data somewhere that is**.

- **Export to S3** (uses PITR, no read capacity used) → query with **Athena**.
- **Zero-ETL integration** to **Redshift** or **OpenSearch**.
- **DynamoDB Streams** → Lambda/Firehose → data lake.
- **Pre-aggregated counters** with atomic `UpdateItem ADD`.

**Q7. How does DynamoDB Global Tables handle conflicts?** ⭐

- **Default mode (eventual consistency):** every region accepts writes and replicates asynchronously (usually < 1 s); conflicts use **last-writer-wins** by timestamp — two regions updating the same item at once can **lose one write**.
- **Mitigate:** give each entity a **home region** for writes.
- Or **multi-region strong consistency (MRSC):** **RPO = 0** and strongly consistent reads, at **higher write latency** (needs 3 regions/a witness).

---

## 17. ElastiCache & MemoryDB (Redis / Valkey) ⭐⭐

> **In simple words:** ElastiCache is a **super-fast in-memory cache (Redis/Valkey)** that keeps hot data close so the database isn't asked the same thing again and again. **MemoryDB** is the durable version you can use as a primary database.

**What they are:**

- **ElastiCache:** Managed in-memory cache — **Valkey** (open-source Redis fork, AWS-recommended, cheaper), **Redis OSS**, **Memcached**. Provisioned clusters or **ElastiCache Serverless**.
- **MemoryDB:** Redis/Valkey-compatible **durable** in-memory **primary database** using a multi-AZ transactional log — microsecond reads, single-digit ms writes. Also supports **vector search**.

**Key concepts:** Cluster mode (sharding across up to 500 shards), replicas & Multi-AZ auto-failover, eviction policies (`allkeys-lru`, `volatile-ttl`...), data structures (strings, hashes, sorted sets, streams, HyperLogLog, geo), Pub/Sub, persistence (RDB/AOF — not durable in ElastiCache), Global Datastore (cross-region replication).

**Caching strategies:**

- **Cache-aside (lazy loading):** App reads cache → on miss reads DB → populates cache. Simple; first request slow; possible stale data.
- **Write-through:** Write to cache and DB together. Fresh cache; writes slower; caches unread data.
- **Write-behind:** Write to cache, asynchronously flush to DB. Fast; risk of loss.
- **TTL + jitter** for all strategies.

### Interview Questions

**Q1. Explain cache-aside vs write-through. Which do you use?** ⭐⭐⭐

- **Cache-aside (lazy loading):** the app checks the cache; on a miss, reads the DB and stores the result. Caches **only what's read**, survives cache failure (falls back to DB) — but first reads are slower and data can be **stale** until TTL/invalidation.
- **Write-through:** every write also updates the cache — always fresh, but caches **data nobody reads** and slows writes.
- **Usual production answer:** **cache-aside with TTL**, and on writes **delete (invalidate) the key** rather than update it — avoids **race conditions** where an older value overwrites newer data.

**Q2. What is a cache stampede (thundering herd) and how do you prevent it?** ⭐⭐⭐
When a **popular key expires**, thousands of requests miss at once and **hammer the database**.

- **Request coalescing / locking:** only **one** request rebuilds the value (`SET key:lock NX PX`).
- **TTL jitter:** randomize expiry so keys don't expire together.
- **Probabilistic early refresh:** refresh **before** expiry.
- **Serve stale while revalidating**; **pre-warm** hot keys.

**Q3. ElastiCache vs MemoryDB vs DAX?** ⭐

- **ElastiCache:** a **cache** in front of any data store — losing data is acceptable.
- **MemoryDB:** Redis/Valkey as the **primary database** with **durability** (Multi-AZ transaction log) — leaderboards, sessions, real-time state you can't lose.
- **DAX:** a cache **built only for DynamoDB** — same API, **microsecond reads**, almost no code changes.

**Q4. Why has AWS been promoting Valkey?**

- **Redis changed its license in 2024**, so the Linux Foundation forked it as **Valkey** (open source, BSD).
- On AWS, **Valkey is ~20–33% cheaper**, **API-compatible**, and faster (multi-threaded I/O).
- Moving from Redis OSS is usually an **in-place engine upgrade with no downtime**.

**Q5. How do you implement a distributed rate limiter with Redis/Valkey?** ⭐⭐
Count each user's requests in Redis with **atomic** operations.

- **Sliding window:** a **sorted set** per user with timestamps — `ZADD`, `ZREMRANGEBYSCORE` (drop old), `ZCARD` (count) — inside a **Lua script** or `MULTI` so it's atomic.
- **Fixed window:** simpler `INCR` + `EXPIRE`. **Token bucket** is another common algorithm.
- **Cluster hash tags** keep a user's keys on one shard.
- Decide **fail-open vs fail-closed** if Redis is down.
- At the edge, **API Gateway usage plans** or **WAF rate-based rules** are alternatives.

---

## 18. Purpose-built Data Services: Redshift, Athena, OpenSearch, Neptune, DocumentDB ⭐

> **In simple words:** Specialist databases for specific jobs: **Redshift** = data warehouse for big reports, **Athena** = SQL directly on files in S3, **OpenSearch** = search engine (and vector search), **Neptune** = graph database for relationships, **DocumentDB** = MongoDB-compatible document store.

**What they are:**

- **Redshift:** Columnar, MPP **data warehouse** for analytics (OLAP). Provisioned RA3 (compute/storage separation) or **Redshift Serverless**. Spectrum queries S3; zero-ETL integrations from Aurora/RDS/DynamoDB; data sharing across clusters.
- **Athena:** Serverless **SQL on S3** (Trino/Presto engine), pay per TB scanned. Works with Glue Data Catalog, Iceberg tables. Optimize with Parquet/ORC, partitioning, compression.
- **OpenSearch Service:** Managed OpenSearch (Elasticsearch fork) — full-text search, log analytics, observability, and **vector search** (k-NN for RAG). Provisioned or Serverless collections.
- **Neptune:** Managed **graph database** (property graph with Gremlin/openCypher, RDF/SPARQL). Neptune Analytics for graph algorithms and GraphRAG.
- **DocumentDB:** MongoDB-compatible document database (Aurora-like storage).
- Others worth knowing: **Keyspaces** (Cassandra), **Timestream** (time series, incl. InfluxDB), **QLDB** (deprecated), **Glue** (ETL, catalog), **EMR** (Spark/Hadoop), **Lake Formation** (data lake permissions), **SageMaker Lakehouse/Unified Studio**.

### Interview Questions

**Q1. Athena vs Redshift — when to use which?** ⭐⭐

- **Athena:** **occasional, ad-hoc SQL on S3** — no servers, **pay per data scanned**; great for logs and exploration.
- **Redshift:** **frequent, complex, many-user BI queries** with predictable speed, big joins, materialized views, workload management.
- **Often both:** S3 data lake (**Iceberg**) + Athena for exploration, Redshift for curated dashboards, **Redshift Spectrum** to query the lake from Redshift.

**Q2. How do you reduce Athena cost and improve performance?** ⭐
Athena charges by **data scanned** — so scan less.

- **Columnar formats (Parquet/ORC)** with compression → reads only needed columns.
- **Partition** by common filters (date, region); use **partition projection**.
- **Avoid tiny files** — compact to 128 MB–1 GB; **Iceberg** tables help (compaction, time travel).
- `SELECT` only the columns you need.
- **Workgroups** with per-query **scan limits**.

**Q3. When is OpenSearch the right choice for vector search vs alternatives?** ⭐

- **OpenSearch:** when you need **hybrid search** (BM25 keyword + vector), **filters, aggregations**, low latency at scale — common for production **RAG** and semantic search.
- **Alternatives:**
    - **pgvector** on Aurora/RDS — data already relational, moderate scale, transactional consistency.
    - **S3 Vectors** — cheapest for large collections when higher latency is fine.
    - **MemoryDB** — ultra-low latency.
    - **Neptune Analytics** — **GraphRAG**.

**Q4. When would you use a graph database like Neptune?** ⭐
When **relationships are the main thing** and queries hop through many connections.

- **Use cases:** social networks, **fraud-ring detection**, recommendations, **knowledge graphs**, identity/access graphs, network topology.
- In SQL, multi-hop queries need **recursive joins** that get slow quickly; graph databases follow links directly (**index-free adjacency**).

**Q5. What is zero-ETL and why does it matter?**
**Zero-ETL** = AWS copies your operational data into analytics stores **automatically, in near real time**, with no pipelines to build.

- From **Aurora, RDS, DynamoDB** → **Redshift, OpenSearch, SageMaker Lakehouse**.
- No Glue/DMS jobs to maintain; fresher analytics.
- Good answer to: "How do you run analytics on transactional data **without hurting the OLTP database**?"

---

## 19. SQS (Simple Queue Service) ⭐⭐⭐

> **In simple words:** SQS is a **waiting line (queue) between two services**: one side drops messages in, the other picks them up when it's ready — so a slow or busy service never blocks the fast one, and nothing is lost in a traffic spike.

**What it is:** Fully managed message queue for decoupling producers and consumers. Pull-based, virtually unlimited throughput (Standard).

**Key concepts**

- **Standard queue:** Nearly unlimited TPS, **at-least-once** delivery, best-effort ordering → consumers must be idempotent.
- **FIFO queue:** Exactly-once processing (5-minute deduplication window via dedup ID or content-based), strict ordering per **message group ID**; 300 TPS per API (3,000 with batching), high-throughput mode up to tens of thousands TPS.
- **Visibility timeout:** After a consumer receives a message, it's hidden (default 30 s, max 12 h). If not deleted in time → visible again (reprocessed). Extend with `ChangeMessageVisibility` for long tasks.
- **Dead-letter queue (DLQ):** After `maxReceiveCount` failures, message moves to DLQ; **DLQ redrive** sends back to source.
- **Long polling:** `WaitTimeSeconds` up to 20 s — fewer empty responses, lower cost.
- **Delay queues / message timers:** Up to 15 min.
- **Retention:** 1 min–14 days (default 4 days). **Message size:** up to 1 MiB (raised from 256 KB in 2025); larger payloads → S3 with the Extended Client Library (claim-check pattern).
- **Fair queues** (2025): mitigates noisy-neighbor tenants in multi-tenant Standard queues.

**Uses:** Decoupling microservices, buffering spikes (load leveling), background jobs, fan-out (with SNS), order processing (FIFO).

### Interview Questions

**Q1. Standard vs FIFO — how do you choose?** ⭐⭐⭐

- **Standard queue:** **almost unlimited throughput**, **at-least-once** delivery, **best-effort order** — the default when order doesn't matter and consumers are **idempotent**.
- **FIFO queue:** **strict order per group** — e.g. all events for one bank account must apply in order. Set **message group ID = entity ID** so different entities still run in parallel.
- **FIFO trade-offs:** lower throughput, and **head-of-line blocking** — one failing message blocks its group until it succeeds or goes to the DLQ.

**Q2. How do you guarantee a message isn't processed twice?** ⭐⭐⭐
With a Standard queue you **can't guarantee it** — so make processing safe to repeat.

- **Idempotent consumers:** record processed message IDs / business keys with a **DynamoDB conditional write**; skip if already done.
- Prefer **naturally idempotent** operations (**upsert**, `SET total = 50` instead of `INCREMENT by 10`).
- **FIFO deduplication** only removes **producer-side** duplicates **within 5 minutes** — a consumer retry after the visibility timeout can still repeat side effects.

**Q3. What happens if processing takes longer than the visibility timeout?** ⭐⭐⭐
The message **becomes visible again** and **another consumer takes it** → duplicate processing, maybe an endless loop.

- Set **visibility timeout > max processing time** (for Lambda: **≥ 6× the function timeout**).
- For long tasks, **extend it while working** (**heartbeat** with `ChangeMessageVisibility`).
- Or split the work into smaller steps.

**Q4. How do you handle poison messages?** ⭐⭐⭐
A **poison message** always fails — don't let it retry forever.

- **Redrive policy:** after `maxReceiveCount` failures (e.g. 3–5) it moves to a **Dead-Letter Queue (DLQ)**.
- **Alarm** on DLQ depth (`ApproximateNumberOfMessagesVisible > 0`).
- Fix the bug, then use **DLQ redrive** to send messages back.
- FIFO queues need a **FIFO DLQ**; with Lambda use **partial batch responses** so one bad message doesn't fail the batch.

**Q5. SQS vs SNS vs EventBridge vs Kinesis?** ⭐⭐⭐

- **SQS = a queue:** each message is handled by **one consumer**, then deleted — buffering, retries, decoupling.
- **SNS = a loudspeaker (pub/sub):** **pushes** one message to **many subscribers** (SQS, Lambda, HTTP, email/SMS) — high throughput, simple filtering.
- **EventBridge = a smart event router:** rules match on **event content**, schema registry, **SaaS integrations**, **archive/replay**, cross-account — for **event-driven architectures** between domains.
- **Kinesis = a replayable stream:** **ordered** records that **many consumers read independently** at their own position — analytics, real-time processing.
- **Common combo:** SNS/EventBridge → several SQS queues (**fan-out with buffering**).

**Q6. How do you send messages larger than the limit?** ⭐
Use the **claim-check pattern**: put the big payload in **S3** and send only a **pointer** (bucket/key) in the message.

- The **SQS Extended Client Library** does this automatically.
- Or **compress** the payload.
- Give consumers S3 permissions; use **lifecycle rules** to clean up old payloads.

---

## 20. SNS (Simple Notification Service) ⭐⭐

> **In simple words:** SNS is a **loudspeaker (publish/subscribe)**: you send one message to a topic and SNS **pushes a copy to every subscriber** — queues, functions, web hooks, email or SMS.

**What it is:** Fully managed pub/sub messaging. Publishers send to a **topic**; SNS pushes to all subscribers.

**Key concepts**

- **Subscribers:** SQS, Lambda, HTTP/S endpoints, Firehose, email, SMS, mobile push.
- **Standard topics:** At-least-once, best-effort ordering, very high throughput. **FIFO topics:** ordering + dedupe, only SQS FIFO subscribers.
- **Message filtering:** Subscription filter policies on message attributes or body — subscribers receive only relevant messages.
- **Delivery retries & DLQ** per subscription; raw message delivery.
- **Message archiving & replay** for FIFO topics.

**Uses:** Fan-out pattern (one event → many services), alerts/notifications (CloudWatch alarms → SNS → PagerDuty/Slack), mobile push, SMS OTP.

### Interview Questions

**Q1. Explain the SNS + SQS fan-out pattern and why it's used.** ⭐⭐⭐
**Publish once, deliver to many queues** — each service gets its own copy and works at its own pace.

- The producer publishes to an **SNS topic**; several **SQS queues subscribe** (billing, shipping, analytics).
- Each consumer has **durable buffering, its own retries and DLQ**; a slow or broken consumer **doesn't affect the others**.
- **New consumer = new subscription** — no producer change.
- **Filter policies** so each queue receives only relevant events.

**Q2. How do you ensure SNS can deliver to an encrypted SQS queue?** ⭐
Both the **key** and the **queue** must trust SNS.

- **KMS key policy** (customer-managed key) allows `sns.amazonaws.com` to `kms:GenerateDataKey` and `kms:Decrypt`.
- **SQS queue policy** allows `sqs:SendMessage` from the topic ARN (**`aws:SourceArn`** condition).
- The AWS-managed **`aws/sqs` key won't work** — you can't edit its policy.

**Q3. What happens when an HTTP subscriber is down?** ⭐

- SNS **retries** following the **delivery policy** (immediate retries, then backoff — for HTTP up to ~23 days depending on policy).
- After retries run out, the message is **dropped** unless a **subscription DLQ** (SQS) is configured.
- **For critical delivery:** subscribe an **SQS queue** (durable) and let a consumer call the HTTP service.

**Q4. SNS vs EventBridge for pub/sub?** ⭐⭐

- **SNS:** **higher throughput, lower latency, simpler, cheaper at scale**; delivers to mobile/SMS/email — for **high-volume simple fan-out**.
- **EventBridge:** **rich filtering on any JSON field**, AWS and **SaaS sources**, **schema registry**, **archive & replay**, cross-account/region buses, **API destinations**, input transformation — for **domain events and integrations**.

**Q5. How do you guarantee ordering with SNS?** ⭐
Use an **SNS FIFO topic** with **message group IDs**, subscribed by **SQS FIFO queues**.

- Order is guaranteed **per message group**.
- Throughput is **lower** than standard topics.

---

## 21. EventBridge ⭐⭐

> **In simple words:** EventBridge is a **smart post office for events**: services announce "something happened" (e.g. *OrderPlaced*), and rules decide **who should receive it** based on what's inside — without services knowing about each other.

**What it is:** Serverless event bus for building event-driven applications — routes events from AWS services, your apps, and SaaS partners to targets based on rules.

**Key concepts**

- **Event buses:** Default (AWS service events), custom, partner (SaaS like Datadog, Zendesk, Stripe via partner sources).
- **Rules:** Event pattern matching (content-based filtering) → up to 5 targets per rule (Lambda, SQS, SNS, Step Functions, Kinesis, API destinations, another bus...).
- **Input transformation:** Reshape event before delivering.
- **Archive & replay:** Store events and replay for recovery/testing.
- **Schema registry & discovery:** Auto-generate code bindings.
- **EventBridge Pipes:** Point-to-point integration: source (SQS, Kinesis, DynamoDB Streams, MSK) → filter → enrich (Lambda/API) → target. Reduces glue code.
- **EventBridge Scheduler:** Serverless cron/one-time schedules at massive scale (millions of schedules), time zones, retries, flexible windows. Replaces CloudWatch Events scheduled rules.
- **Cross-account/cross-region** event routing; DLQs and retry policies per target.

**Uses:** Event-driven microservices, reacting to AWS changes (EC2 state change, GuardDuty findings → remediation), SaaS integrations, scheduled jobs, decoupling domains.

### Interview Questions

**Q1. Design an event-driven order system using EventBridge.** ⭐⭐
The order service **announces** one event; **rules** route it to every service that cares.

- Publish **`OrderPlaced`** to a **custom event bus** with a clear schema (`source: com.shop.orders`, `detail-type: OrderPlaced`).
- **Rules route to:** Payment (**via SQS** for buffering), Inventory (**Step Functions** workflow), Notifications (Lambda), Analytics (**Firehose → S3**).
- Each target has its own **retry policy and DLQ**; **archive** enabled for **replay**.
- Consumers are **idempotent** (dedupe on event `id`); **versioned schemas** with only additive changes.

**Q2. EventBridge Pipes vs a Lambda that reads from SQS and calls a service?** ⭐
**Pipes = glue without code.**

- Pipes handles **polling, batching, filtering** (you pay only for filtered events), an optional **enrichment** step, and delivery to the target.
- Less code, fewer failure points than a custom "read SQS → call service" Lambda.
- Use a **Lambda** only when you need real business logic.

**Q3. How do you guarantee events aren't lost with EventBridge?** ⭐

- **Producer side:** once `PutEvents` succeeds the event is durable — but **check `FailedEntryCount`** in the response and retry failed entries.
- **Target side:** set a **retry policy** (up to 24 h / 185 attempts) and a **DLQ per target**.
- **Archive** events for **replay**.
- For "save to DB **and** publish" atomically, use the **transactional outbox pattern** (write the event to an outbox table in the same transaction, then publish via DynamoDB Streams/CDC + Pipes).

**Q4. EventBridge Scheduler vs cron on EC2 or CloudWatch Events?** ⭐
**EventBridge Scheduler** is serverless and reliable; cron on one EC2 box is a **single point of failure**.

- **Millions** of one-time or recurring schedules, **time zones and DST**, flexible time windows.
- **Retries + DLQ**, and calls **270+ AWS services** directly.
- Great for **per-user reminders, delayed tasks, scheduled jobs**.

**Q5. What's the latency and throughput profile, and when wouldn't you use EventBridge?**

- **Latency:** typically **low hundreds of milliseconds**.
- **Throughput:** limited by **`PutEvents` quotas** (soft limits, tens of thousands per second in big regions).
- **Don't use it for:** ultra-low-latency, very high-volume **streaming** (use **Kinesis/MSK**) or **ordered processing** (no ordering guarantee — use **SQS FIFO / Kinesis**).

---

## 22. Kinesis & MSK ⭐⭐

> **In simple words:** Kinesis and MSK are **real-time data streams**: an ordered, replayable log of events (clicks, IoT readings) that many consumers can read at the same time. **MSK** is managed **Apache Kafka**; **Kinesis** is AWS's simpler native version.

**What they are:**

- **Kinesis Data Streams (KDS):** Real-time data streaming with **shards** (provisioned) or on-demand mode. Each shard: 1 MB/s or 1,000 records/s in, 2 MB/s out (shared) or 2 MB/s per consumer with **Enhanced Fan-Out**. Ordering per partition key within a shard. Retention 24 h default up to 365 days — **replayable**.
- **Amazon Data Firehose:** Fully managed delivery to S3, Redshift, OpenSearch, Splunk, HTTP, Iceberg tables — with buffering, batching, compression, format conversion (Parquet), Lambda transforms. Near-real-time (buffer intervals).
- **Managed Service for Apache Flink:** Stateful stream processing (windows, joins, aggregations).
- **MSK (Managed Streaming for Apache Kafka):** Managed Kafka clusters (provisioned, **Express brokers**, or **MSK Serverless**), MSK Connect for Kafka Connect.

### Interview Questions

**Q1. Kinesis Data Streams vs SQS?** ⭐⭐⭐

- **Kinesis = a recorded TV channel:** records stay for the retention period; **many consumers** read the **same records** independently, **in order per shard**, and can **replay**.
- **SQS = a to-do list:** each message is done by **one worker** and then **deleted**; no replay; easy per-message retries.
- **Kinesis** for **event streams / telemetry / clickstreams**; **SQS** for **task queues**.

**Q2. Kinesis vs MSK?** ⭐⭐

- **Kinesis:** **AWS-native and simpler**, IAM-integrated, pay per shard/throughput — choose for **simplicity**.
- **MSK:** the **Kafka API** — reuse existing Kafka apps and the ecosystem (**Kafka Connect, Kafka Streams, Schema Registry**), more control, cheaper per GB at large scale, long/unlimited retention with **tiered storage** — choose for **Kafka compatibility or portability**. More to tune (partitions, broker sizing).

**Q3. You see `ProvisionedThroughputExceededException` on Kinesis. What do you do?** ⭐
You're writing **too fast to one shard (hot shard)** or the stream as a whole is full.

- Use a **higher-cardinality partition key** (or random, if you don't need per-key order).
- **Reshard** — split hot shards — or switch to **on-demand** mode.
- **Batch/aggregate** writes (KPL), retry with **backoff**.
- For many readers, use **Enhanced Fan-Out**.

**Q4. How do you handle failures in Lambda processing a Kinesis stream?** ⭐
A failed batch **blocks the whole shard** — Lambda keeps retrying, and **`IteratorAge`** (how far behind you are) grows.

- **`BisectBatchOnFunctionError`:** split the batch to isolate the bad record.
- **`MaximumRetryAttempts`** and **`MaximumRecordAgeInSeconds`** to stop retrying forever.
- **On-failure destination** (SQS/SNS) for bad records; **`ReportBatchItemFailures`**.
- **Parallelization factor** (up to 10 batches per shard) for throughput while keeping per-key order.
- **Alarm on `IteratorAge`**.

**Q5. How would you build a real-time clickstream analytics pipeline?** ⭐⭐
**Collect → stream → process in two paths (real-time and historical).**

- **Clients → API Gateway/ALB → Kinesis Data Streams** (partition key = `sessionId`).
- **Real-time path:** **Managed Service for Apache Flink** computes live aggregates (sessions per minute, anomalies) → DynamoDB/OpenSearch dashboards.
- **Historical path:** **Firehose → S3** in **Parquet**, partitioned by date (**Iceberg**) → **Athena/Redshift**.
- Kinesis **retention** lets you **replay** after a bug.

---

## 23. Step Functions ⭐⭐

> **In simple words:** Step Functions is a **flowchart that runs itself**: you draw the steps of a process (do A, then B; if it fails, undo A), and AWS runs them in order, with retries, waits and parallel branches, showing exactly where each run is.

**What it is:** Serverless workflow orchestration using state machines defined in **Amazon States Language (ASL)** (JSON), with a visual designer (Workflow Studio).

**Key concepts**

- **Standard workflows:** Up to 1 year, **exactly-once** execution, full execution history, priced per state transition. For long-running, auditable business processes.
- **Express workflows:** Up to 5 minutes, high volume (100k+/s), **at-least-once** (async) / at-most-once (sync), priced per execution & duration. For high-throughput event processing.
- **States:** Task, Choice, Parallel, **Map** (incl. **Distributed Map** — process millions of S3 objects with up to 10,000 parallel child executions), Wait, Pass, Succeed, Fail.
- **Integrations:** 200+ AWS services via **SDK integrations** (call any AWS API without Lambda). Patterns: Request-Response, **Run a Job (`.sync`)**, **Wait for callback (`.waitForTaskToken`)** — human approvals or external systems.
- **Error handling:** `Retry` (with backoff, jitter) and `Catch` per state.
- **JSONata & variables** (2024) simplify data transformation.
- Bedrock integration — invoke models directly as workflow steps.

**Uses:** Order processing, ETL orchestration, ML pipelines, human approval flows, **Saga pattern** for distributed transactions, batch processing, GenAI prompt chaining.

### Interview Questions

**Q1. Standard vs Express workflows?** ⭐⭐⭐

- **Standard:** **long-running (up to 1 year)**, **exactly-once** steps, visual history for 90 days, **priced per state transition** — for **business processes, approvals, ETL**.
- **Express:** **short (≤ 5 minutes)**, **very high volume**, cheaper at scale, **at-least-once** (make steps idempotent), logs to CloudWatch — for **IoT ingestion, streaming transforms, fast service orchestration**.
- You can **nest Express inside Standard**.

**Q2. How do you implement the Saga pattern with Step Functions?** ⭐⭐
**Saga = a chain of steps where each step has an "undo".**

- Each local transaction is a **Task**: ReserveInventory → ChargePayment → CreateShipment.
- **`Catch`** blocks: if ChargePayment fails, run **compensating tasks in reverse** (ReleaseInventory), then a Fail state.
- Every step and every compensation must be **idempotent**.
- Step Functions shows **which step failed** and **retries with backoff** — clearer than event choreography for complex flows.

**Q3. How do you implement a human approval step?** ⭐
Use the **callback pattern (`.waitForTaskToken`)** — the workflow **pauses until someone answers**.

- A task sends a **task token** (e.g. email via SNS/SES, or a Slack message with Approve/Reject links → API Gateway → Lambda).
- The workflow waits (up to **a year** for Standard).
- The approver's action calls **`SendTaskSuccess` / `SendTaskFailure`** with the token.
- Set **`TimeoutSeconds` / `HeartbeatSeconds`** so it never waits forever.

**Q4. Orchestration (Step Functions) vs choreography (EventBridge)?** ⭐⭐

- **Orchestration** = a **conductor** tells each service what to do: flow is **explicit**, easy to see and debug — best for complex transactions with **compensation**.
- **Choreography** = services **react to events** on their own: **loose coupling**, easy to add consumers — but the overall flow is **implicit** and harder to trace.
- **Common hybrid:** **choreography between bounded contexts** (domain events), **orchestration inside** one.

**Q5. How would you process 10 million files in S3 using Step Functions?** ⭐
Use the **Distributed Map** state.

- Read the list from an **S3 prefix, S3 inventory or a CSV manifest**.
- **Batch items** (`ItemBatcher`) and run up to **10,000 parallel child workflows** (Express) calling Lambda/ECS.
- **`ToleratedFailurePercentage`** so a few bad files don't fail everything; results go to S3 (**`ResultWriter`**).
- **Limit concurrency** to protect downstream services.

---

## 24. API Gateway ⭐⭐⭐

> **In simple words:** API Gateway is the **front door for your APIs**: it receives HTTP requests, checks who's calling, limits how fast they can call, and forwards them to Lambda or your services.

**What it is:** Fully managed service to create, publish, secure, and monitor APIs at any scale.

**API types**
| | REST API | HTTP API | WebSocket API |
|---|---|---|---|
| Features | Full: usage plans/API keys, request validation, transformations (VTL), caching, WAF, private APIs, edge-optimized | Lean: JWT/OIDC authorizers, Lambda & HTTP proxies, CORS, private integrations via VPC Link | Persistent bidirectional connections, routes by message, `@connections` callback API |
| Cost/latency | Higher | ~70% cheaper, lower latency | Per message + connection minutes |

**Key concepts**

- **Endpoint types:** Edge-optimized, Regional, Private (via VPC interface endpoint).
- **Integrations:** Lambda proxy, HTTP, AWS service (direct to SQS/DynamoDB/Step Functions without Lambda), mock, **VPC Link** to NLB/ALB/Cloud Map.
- **Auth:** IAM (SigV4), Cognito user pools, Lambda authorizers (token/request, with caching), JWT authorizers (HTTP API), mTLS, resource policies.
- **Throttling:** Account-level (10,000 RPS steady, 5,000 burst, soft), stage/method throttling, **usage plans** with API keys for per-client quotas.
- **Limits:** 29 s default integration timeout (can be increased for Regional/Private REST APIs), 10 MB payload.
- **Stages & stage variables**, canary releases, custom domains, caching (REST), CloudWatch & X-Ray, access logging.

### Interview Questions

**Q1. REST API vs HTTP API — which would you choose?** ⭐⭐⭐
**Default to HTTP API** (cheaper, faster); pick **REST API** when you need its extra features.

- **HTTP API:** simple Lambda/HTTP proxies with **JWT auth** — **lower cost and latency**.
- **REST API:** **usage plans / API keys** (partner or paid APIs), **request validation and transformation**, **response caching**, **WAF**, **private APIs**, edge-optimized endpoints, direct AWS service integrations with **mapping templates**.

**Q2. How do you protect a backend from being overwhelmed through API Gateway?** ⭐⭐⭐
**Layers of protection**, from the edge to the backend:

- **Throttling:** account and **stage/method rate + burst limits**.
- **Usage plans** with quotas per API key/client.
- **WAF rate-based rules** (per IP).
- **Request validation** to reject bad requests early; **caching** (REST).
- **Lambda reserved concurrency** to cap the backend.
- **Async for spiky writes:** API Gateway → **SQS** directly, return **202**.
- Return **429** with `Retry-After`; clients **back off**.

**Q3. How would you handle requests that take longer than 29 seconds?** ⭐⭐
Don't make the client wait — **accept now, finish later (asynchronous)**.

- Accept the request, put the work on **SQS / Step Functions**, return **`202 Accepted`** with a **job ID**.
- The client **polls a status endpoint** or gets a **callback** (WebSocket, webhook, AppSync subscription).
- A **timeout increase** is possible for REST regional/private APIs, but long-held connections are fragile.
- For **LLM answers**, use **response streaming** or WebSockets.

**Q4. Lambda authorizer vs Cognito authorizer vs JWT authorizer?** ⭐⭐

- **Cognito authorizer (REST API):** checks **Cognito user pool** tokens — **no code**.
- **JWT authorizer (HTTP API):** checks **any OIDC JWT** (Cognito, Auth0, Okta) — issuer, audience, scopes — **no code**.
- **Lambda authorizer:** **custom logic** (opaque tokens, API keys from a DB, multi-tenant checks); returns an **IAM policy**; **cache the result** by token to save latency and cost.
- For **fine-grained authorization**, add **Verified Permissions**.

**Q5. How do you expose a private service in a VPC through API Gateway?** ⭐

- **HTTP API:** **VPC Link** to an ALB, NLB or Cloud Map service.
- **REST API:** **VPC Link** to an **NLB** (ALB now supported directly too).
- **API reachable only inside the VPC:** a **Private REST API** with an `execute-api` **interface endpoint** and a resource policy checking **`aws:SourceVpce`**.

**Q6. How do you version APIs and do canary deployments?** ⭐

- **Versioning:** **path-based** (`/v1`, `/v2`) or separate **stages / custom domain base-path mappings**; never break an existing version in place.
- **Canary:** REST API **stage canary settings** send a percentage of traffic to the new deployment — watch metrics, then **promote or roll back**.
- **Lambda aliases with weighted routing** add another canary layer.

---

## 25. AppSync

> **In simple words:** AppSync is a **managed GraphQL API**: the client asks for exactly the data it wants in one request, and can also **get live updates** (chat messages, scores) pushed to it in real time.

**What it is:** Managed **GraphQL** (and Pub/Sub **Events** API) service with real-time subscriptions over WebSockets, offline sync, and resolvers connecting to DynamoDB, Lambda, RDS (Data API), OpenSearch, HTTP, EventBridge, and Bedrock.

**Key concepts:** Schema, resolvers (JavaScript `APPSYNC_JS` or VTL), pipeline resolvers, auth modes (API key, Cognito, IAM, OIDC, Lambda — multiple per API), caching, subscriptions, **merged APIs** (federate multiple teams' schemas), **AppSync Events** (serverless WebSocket pub/sub channels).

**Uses:** Mobile/web apps needing flexible queries and real-time updates (chat, live dashboards), BFF (backend-for-frontend) aggregating microservices, streaming AI responses to clients.

### Interview Questions

**Q1. When would you use AppSync instead of API Gateway REST?** ⭐

- **AppSync (GraphQL):** clients pick **exactly the fields they need** (no over/under-fetching), combine **several backends in one request**, get **real-time subscriptions** without managing WebSockets, and **offline sync** for mobile (Amplify).
- **API Gateway REST:** simpler for **resource-oriented, cache-friendly public APIs**.

**Q2. How do real-time subscriptions work in AppSync?**
Clients keep a **managed WebSocket** open and say "tell me when X happens".

- A **subscription** field is tied to a **mutation** (`@aws_subscribe(mutations: ["createMessage"])`).
- When the mutation runs, AppSync **pushes** the result to subscribers, with **server-side (enhanced) filters**.
- AppSync handles **connection scaling, auth and fan-out**.
- To publish from backends without a mutation: **AppSync Events** or a **NONE-datasource** mutation.

**Q3. How do you prevent the N+1 problem in GraphQL resolvers on AppSync?**
**N+1** = one query for a list, then one extra query **per item** for nested data — slow and costly.

- **Batch resolvers:** Lambda **`BatchInvoke`** or DynamoDB **`BatchGetItem`** — fetch all related items in one call.
- **Pipeline resolvers** that load related data **in bulk**; **caching**.
- Model data so common nested queries hit **one DynamoDB item collection**.

**Q4. How do you secure an AppSync API with multiple client types?**
Use **multiple auth modes** — each client type authenticates its own way.

- **Cognito** for end users, **IAM** for backend services, **API key** for public read-only (with expiry), **Lambda** auth for custom tokens.
- **Field-level directives** (`@aws_cognito_user_pools(cognito_groups: ["admin"])`, `@aws_iam`).
- Check **ownership** in resolvers using `ctx.identity`.
- **WAF** for rate limiting.

**Q5. What are AppSync Merged APIs?**
**Merged APIs** combine several teams' GraphQL APIs into **one endpoint** for clients — like **schema federation**.

- Teams **own and deploy independently**; clients see **one unified graph**.

---

## 26. IAM (Identity and Access Management) ⭐⭐⭐

> **In simple words:** IAM is AWS's **security desk**: it decides **who** you are (authentication) and **what you're allowed to do, on which resources** (authorization). By default everything is **denied** until a policy allows it.

**What it is:** Global service controlling **who** (authentication) can do **what** on **which resources** under **which conditions** (authorization) in AWS.

**Key concepts**

- **Principals:** Root user (lock away, MFA, no access keys), IAM users (avoid for humans — use Identity Center), **roles** (temporary credentials via STS — preferred for everything), federated identities, AWS services.
- **Policies (JSON):** `Effect`, `Action`, `Resource`, `Condition`, `Principal` (resource-based only).
    - *Identity-based* (attached to user/group/role) — managed (AWS/customer) or inline.
    - *Resource-based* (S3 bucket policy, KMS key policy, SQS/SNS policy, Lambda resource policy, role **trust policy**).
    - *Permission boundaries* — max permissions an identity can have (delegated admin).
    - *SCPs / RCPs* (Organizations) — account-level guardrails.
    - *Session policies* — further restrict an assumed-role session.
- **Policy evaluation logic:** Default implicit deny → **explicit Deny anywhere wins** → must be allowed by SCP **and** RCP **and** permission boundary **and** session policy **and** (identity policy **or** resource policy, for same-account).
    - Cross-account: need allow on **both** sides (identity policy in caller account AND resource policy/trust in target account).
- **STS:** `AssumeRole`, `AssumeRoleWithWebIdentity` (OIDC — EKS IRSA, GitHub Actions), `AssumeRoleWithSAML`, `GetSessionToken`. `ExternalId` prevents confused-deputy in third-party access.
- **Conditions:** `aws:PrincipalOrgID`, `aws:SourceIp`, `aws:SourceVpce`, `aws:RequestedRegion`, `aws:MultiFactorAuthPresent`, `aws:PrincipalTag`/`aws:ResourceTag` (**ABAC**), `aws:SourceArn`/`aws:SourceAccount` (confused deputy protection for services).
- **Tools:** IAM Access Analyzer (external access findings, unused access, policy validation, policy generation from CloudTrail), credential reports, last-accessed data, IAM Roles Anywhere (for on-prem workloads with X.509 certs).

**Terms**

| Term | Short description |
|---|---|
| **ARN** | **Amazon Resource Name** — the unique ID of any AWS resource, used in IAM policies and API calls. Format: `arn:partition:service:region:account-id:resource`, e.g. `arn:aws:s3:::my-bucket` or `arn:aws:lambda:us-east-1:123456789012:function:todo-api`. |

### Interview Questions

**Q1. Walk through IAM policy evaluation logic.** ⭐⭐⭐
Think: **"denied by default; one explicit Deny wins; every guardrail must allow."**

1. **Implicit deny** to start with.
2. Any **explicit Deny** in any policy → **denied**.
3. **Organizations SCPs** (and **RCPs** for resources) must allow.
4. **Resource-based policy** — in the same account, its allow alone can grant access.
5. **Identity-based policy** must allow.
6. **Permission boundary** must allow (if set).
7. **Session policy** must allow (if used).
- **Effective permission** = guardrails **intersected**, identity + resource grants **combined** (same account). **Cross-account** needs an allow **on both sides**.

**Q2. How does cross-account access work?** ⭐⭐⭐
**Preferred: role assumption** — account A's app "puts on" a role in account B.

- **Account B:** creates a role with a **trust policy** allowing `arn:aws:iam::A:role/App` (optionally `ExternalId`, `aws:PrincipalOrgID`, MFA conditions).
- **Account A:** the app's role is allowed **`sts:AssumeRole`** on that role ARN.
- The app calls **STS** and gets **temporary credentials**.
- **Alternative:** a **resource-based policy** (e.g. S3 bucket policy granting account A) — the caller keeps its own identity, but both sides still need an allow.

**Q3. What is a permission boundary and when do you use it?** ⭐⭐
A **permission boundary** = the **maximum** permissions a user/role can ever have, no matter what policies are attached.

- **Use it to delegate safely:** developers can create roles for their Lambdas **only if** they attach the `DevBoundary` (enforced with the **`iam:PermissionsBoundary`** condition).
- Prevents **privilege escalation** to admin.

**Q4. What is ABAC and why use it over RBAC?** ⭐
**ABAC** = access based on **tags (attributes)** instead of a list of roles.

- Example: allow `ec2:StopInstances` when **`aws:ResourceTag/team == ${aws:PrincipalTag/team}`**.
- **Scales better than RBAC:** new projects need **correct tags**, not new policies.
- **Catch:** tags become security controls → govern them (**tag policies**, SCPs blocking tag changes).

**Q5. What is the confused deputy problem?** ⭐
A trusted service with power over many customers is **tricked into using that power on your resources for someone else**.

- **Third-party roles:** require a unique **`sts:ExternalId`** per customer in the trust policy.
- **AWS service principals:** add **`aws:SourceArn` / `aws:SourceAccount`** conditions (e.g. allow `sns.amazonaws.com` only from your topic ARN).

**Q6. How do you implement least privilege in practice?** ⭐⭐⭐
Start broad only to begin, then **shrink to what's actually used** — and keep checking.

- **One role per workload**, never shared.
- AWS managed policies only to bootstrap; then **generate policies from CloudTrail activity** with **IAM Access Analyzer**.
- Use **last-accessed** data to remove unused permissions.
- Scope **`Resource` ARNs** and add **conditions**.
- Guardrails: **permission boundaries** and **SCPs**.
- **Access Analyzer policy checks in CI** — fail PRs adding `*:*` or public access; continuous **unused-access findings**.

**Q7. How should CI/CD (e.g. GitHub Actions) authenticate to AWS?** ⭐⭐
**OIDC federation — no long-lived access keys.**

- Create an **IAM OIDC provider** for `token.actions.githubusercontent.com`.
- The role's **trust policy** restricts **`sub`** to a specific repo/branch/environment (`repo:org/app:ref:refs/heads/main`) and **`aud`** to `sts.amazonaws.com`.
- The workflow uses `aws-actions/configure-aws-credentials` to get **short-lived STS credentials**.
- **Separate least-privilege roles per environment**.

---

## 27. AWS Organizations, SCPs, RCPs, Control Tower ⭐⭐

> **In simple words:** AWS Organizations lets you **manage many AWS accounts like one company**: group them into folders (OUs), set rules no account can break (**SCPs/RCPs**), and pay one bill. **Control Tower** sets all of this up for you with best practices.

**What they are:**

- **AWS Organizations:** Centrally manage multiple accounts — **Organizational Units (OUs)**, consolidated billing (volume discounts, shared RIs/SPs), policies.
- **SCPs (Service Control Policies):** Guardrails limiting the **maximum** permissions for principals in member accounts (do not grant; don't affect the management account; affect root user of member accounts).
- **RCPs (Resource Control Policies, Nov 2024):** Guardrails on **resources** (S3, STS, KMS, SQS, Secrets Manager...) — e.g. ensure no resource in the org can be accessed by identities outside the org (data perimeter).
- **Other policy types:** Tag policies, backup policies, AI services opt-out policies, declarative policies (enforce EC2 settings like IMDSv2, block public AMIs).
- **Control Tower:** Automates a well-architected **landing zone**: creates Log Archive and Audit accounts, centralized CloudTrail/Config, IAM Identity Center, preventive (SCP/RCP), detective (Config) and proactive (CloudFormation hooks) **controls**, and **Account Factory** (incl. AFT — Account Factory for Terraform).
- **Delegated administrator:** Run security services (GuardDuty, Security Hub) from a security account, not management account.

### Interview Questions

**Q1. Why use multiple AWS accounts?** ⭐⭐⭐
An account is the **strongest wall** AWS has.

- **Blast radius:** a breach or mistake stays in one account.
- Separate **service quotas** and clear **cost allocation**.
- **Environment separation** (prod vs dev) and **team autonomy**.
- **Compliance scoping** (e.g. PCI workloads in dedicated accounts).
- **Organizations + Control Tower** make many accounts easy to manage.

**Q2. Describe a typical multi-account OU structure.** ⭐⭐

- **Root** →
    - **Security OU:** Log Archive, Audit/Security Tooling accounts.
    - **Infrastructure OU:** Networking/Transit, Shared Services (CI/CD, DNS, artifact registries).
    - **Workloads OU:** sub-OUs **Prod / Non-Prod**, accounts per team/app/env.
    - **Sandbox OU:** experiments, with budgets and strict SCPs.
    - **Suspended OU:** deny-all for accounts being closed.
    - **Policy Staging OU:** test SCPs before rollout.
- The **management account** is only for **billing and org admin** — no workloads.

**Q3. Give examples of useful SCPs.** ⭐⭐
SCPs are **"never allowed" rules for whole accounts**:

- **Deny leaving the organization.**
- **Deny disabling security services** (CloudTrail, GuardDuty, Config, Security Hub).
- **Region restriction** — deny all but approved regions (exempt global services).
- Deny creating **IAM users / access keys**; **require IMDSv2**; deny **root user** actions.
- Protect **baseline security roles**; deny **unencrypted** S3 uploads/EBS volumes.
- Always **Deny with exceptions for break-glass roles**, and **test in a staging OU** first.

**Q4. SCP vs RCP vs IAM policy?** ⭐

- **IAM policy:** **grants** permissions to an identity.
- **SCP:** **limits** what identities **in your accounts** can do (**principal-side guardrail**).
- **RCP:** **limits** what can be done **to your resources**, **whoever** calls (**resource-side guardrail**) — e.g. "our S3 buckets can only be accessed by principals in our org" — which SCPs can't enforce against outsiders.
- Together they build a **data perimeter** (identity, resource, network).

**Q5. What does Control Tower give you beyond Organizations?** ⭐
**Control Tower** = a **ready-made, well-governed landing zone**, set up automatically.

- Creates **Log Archive and Audit accounts**, **org-wide CloudTrail**, **Config aggregation**.
- A library of **managed controls (guardrails)** with compliance dashboards.
- **Account Factory** — new accounts with consistent baseline networking and guardrails.
- **Drift detection** and **Identity Center** integration.
- Customize with **CfCT** or **AFT** (Account Factory for Terraform).

---

## 28. IAM Identity Center & Cognito ⭐⭐

> **In simple words:** Two kinds of login: **IAM Identity Center** = how **your employees** sign in to AWS accounts (single sign-on with the company directory); **Cognito** = how **your app's customers** sign up and log in.

**What they are:**

- **IAM Identity Center (successor to AWS SSO):** Workforce identity — single sign-on for **employees** to multiple AWS accounts and business apps. Connects to an external IdP (Okta, Entra ID, Google) via SAML + SCIM provisioning or uses its own directory. **Permission sets** define roles provisioned into accounts. Provides short-lived CLI credentials (`aws sso login`). Trusted identity propagation for analytics/AI services (e.g. Q Business).
- **Amazon Cognito:** Customer identity (CIAM) for **your app's end users**.
    - *User Pools:* user directory + authentication (sign-up/sign-in, MFA, social/SAML/OIDC federation, hosted UI/managed login, passwordless/passkeys), issues **JWTs** (ID, access, refresh tokens). Lambda triggers for customization.
    - *Identity Pools (Federated Identities):* exchange tokens (from User Pools, social, SAML) for **temporary AWS credentials** to call AWS services directly (e.g. upload to S3 from mobile app), including guest access.

### Interview Questions

**Q1. Identity Center vs Cognito?** ⭐⭐

- **Identity Center:** the **workforce** (employees, contractors) accessing **AWS accounts, console, CLI** and internal apps — connected to the **corporate IdP**.
- **Cognito:** **customers / end users of your app** — sign-up, social login, app tokens, **millions of users**.
- Don't use Cognito for engineers' AWS access, or Identity Center for customers.

**Q2. Cognito User Pools vs Identity Pools?** ⭐⭐⭐

- **User Pools = "who are you?" (authentication):** users sign in and get **JWTs** that your backend or API Gateway checks.
- **Identity Pools = "which AWS resources can you touch?" (authorization):** exchange a token for **temporary IAM credentials** mapped to roles.
- **Together:** sign in with the User Pool → exchange the ID token at the Identity Pool → get **scoped AWS credentials** (e.g. only S3 prefix `${cognito-identity.amazonaws.com:sub}/*`).

**Q3. How do you implement multi-tenant authorization with Cognito?** ⭐
Put the **tenant ID in the token**, then **enforce it everywhere**.

- **Tenant in tokens:** custom attribute or group, injected with a **pre-token-generation Lambda** trigger.
- **Pool design:** **one user pool with tenant claims** (simplest, scalable) or **a pool per tenant** (stronger isolation, more ops).
- **Enforce at the API:** the authorizer validates `tenant_id`.
- **Enforce at the data layer:** DynamoDB partition key prefix + IAM **`dynamodb:LeadingKeys`**, or Postgres **row-level security (RLS)**.
- **Verified Permissions** for fine-grained rules.

**Q4. How do you securely give engineers access to production accounts?** ⭐

- **Identity Center + corporate IdP + MFA**; groups synced via **SCIM** mapped to **permission sets** (ReadOnly, Developer, Admin) per account.
- **Production write access just-in-time:** temporary elevation **with approval** (e.g. the TEAM solution or a third-party tool), short sessions.
- **CloudTrail logging**; **break-glass accounts** that alert when used.
- **No IAM users or long-lived keys.**

**Q5. How do you validate a Cognito JWT in a backend service?** ⭐

1. Fetch the **JWKS** (public keys) from `https://cognito-idp.{region}.amazonaws.com/{userPoolId}/.well-known/jwks.json` and **cache** it.
2. **Verify the signature** (RS256) using the key matching the token's `kid`.
3. **Validate claims:** `iss` (your user pool), `exp`, `token_use` (`access` vs `id`), `client_id`/`aud`, required **scopes/groups**.
- Use a library such as **`aws-jwt-verify`**; prefer **access tokens** for API authorization.

---

## 29. KMS, Secrets Manager, SSM Parameter Store ⭐⭐

> **In simple words:** Three safes: **KMS** = holds the **master encryption keys** (they never leave it), **Secrets Manager** = stores passwords and API keys and **rotates them automatically**, **Parameter Store** = cheap storage for configuration values.

**What they are:**

- **KMS (Key Management Service):** Create and control cryptographic keys (FIPS 140-3 validated HSMs). Integrated with almost every AWS service for encryption at rest.
    - Key types: **AWS owned**, **AWS managed** (`aws/s3`, can't edit policy), **customer managed (CMK)** — full control of key policy, rotation, grants. Symmetric (default) and asymmetric/HMAC keys. Multi-Region keys. External key store (XKS) / CloudHSM custom key store.
    - **Envelope encryption:** KMS generates a **data key** (`GenerateDataKey`) → plaintext data key encrypts data locally → encrypted data key stored alongside data → to decrypt, KMS decrypts the data key. Keeps large data out of KMS (4 KB limit on direct `Encrypt`), reduces latency/cost.
    - Key policies (resource policy — required), grants (temporary delegations), automatic rotation (yearly or custom 90 days–7 years; old material retained).
- **Secrets Manager:** Store, retrieve, and **automatically rotate** secrets (DB credentials, API keys) with Lambda rotation functions (built-in for RDS/Aurora/Redshift/DocumentDB); cross-region replication; resource policies; ~$0.40/secret/month.
- **SSM Parameter Store:** Hierarchical config and secrets storage (`/app/prod/db/url`). Standard (free, 4 KB) and Advanced tiers (8 KB, policies like expiry). `SecureString` encrypted with KMS. No native rotation.

### Interview Questions

**Q1. Explain envelope encryption and why it's used.** ⭐⭐⭐
**Lock the data with a small key, then lock that key with the master key in KMS.**

- KMS can't encrypt big data directly (**4 KB limit**) and you don't want to send all data over the network.
- **`GenerateDataKey`** returns a **plaintext data key** + the same key **encrypted by the KMS key**.
- Encrypt the data **locally** (AES-256-GCM), **throw away the plaintext key**, store the **encrypted data key next to the data**.
- To read: **`Decrypt`** the data key with KMS, then decrypt the data locally.
- **Benefits:** fast, any data size, the **master key never leaves KMS's HSMs**, and disabling/rotating the KMS key controls access to everything.

**Q2. Secrets Manager vs Parameter Store?** ⭐⭐⭐

- **Secrets Manager:** built for **credentials** — **automatic rotation**, **cross-region replication**, cross-account sharing via resource policy, up to 64 KB. **Costs per secret** + API calls.
- **Parameter Store:** **free standard tier**, great for **configuration** and non-rotating secrets, hierarchical paths. **No rotation**, lower default throughput.
- **Common setup:** Parameter Store for **config**, Secrets Manager for **DB passwords/API keys** that need rotation.

**Q3. How does Secrets Manager rotate an RDS password without downtime?** ⭐
A **rotation Lambda** runs 4 steps:

1. **`createSecret`:** generate a new password, store it as **`AWSPENDING`**.
2. **`setSecret`:** update the password in the database.
3. **`testSecret`:** log in with the pending password.
4. **`finishSecret`:** move the **`AWSCURRENT`** label to the new version.
- **Zero downtime:** the **alternating users** strategy — two DB users; rotation changes the inactive one, so apps using the old credentials keep working.
- Apps use a **cached client** and **re-fetch on auth failure**.

**Q4. A Lambda gets AccessDenied on KMS Decrypt although its IAM role allows `kms:Decrypt`. Why?** ⭐
For KMS, the **key policy is the boss** — IAM permissions only count if the key policy lets them.

- The key policy must **delegate to the account** (`"Principal": {"AWS": "arn:aws:iam::ACCOUNT:root"}`).
- **Other causes:** cross-account key not allowing the external role, **encryption context** mismatch, **wrong region** (keys are regional unless multi-region), an **SCP or VPC endpoint policy** denying, or a **`kms:ViaService`** condition limiting use to one service.

**Q5. How do you handle KMS throttling at high volume?**
KMS has **per-region request limits** — **call it less**.

- **Data key caching** (AWS Encryption SDK).
- **S3 Bucket Keys** — up to **99% fewer** S3→KMS calls.
- Batch operations; request **quota increases**; **retry with backoff**.

**Q6. What happens when you delete a KMS key?**

- Deletion has a **mandatory waiting period (7–30 days)** — the key is disabled and **you can cancel**.
- After deletion, **all data encrypted with it is gone forever**.
- **Best practice:** **disable first** and watch **CloudTrail** for anything still using it; restrict **`kms:ScheduleKeyDeletion`** with an **SCP**.

---

## 30. Security Services: WAF, Shield, GuardDuty, Inspector, Security Hub, Macie, CloudTrail, Config ⭐⭐

> **In simple words:** AWS's **security team toolbox**: **WAF/Shield** = block bad web traffic and DDoS, **GuardDuty** = detect attacks, **Inspector** = find vulnerabilities, **Macie** = find sensitive data, **Security Hub** = one dashboard for all findings, **CloudTrail** = who did what, **Config** = what changed.

**What they are:**
| Service | Purpose |
|---|---|
| **AWS WAF** | Layer 7 web application firewall for CloudFront, ALB, API Gateway, AppSync, Cognito — managed rule groups (OWASP core, known bad inputs, SQLi, IP reputation, **Bot Control**, **Account Takeover/Fraud Prevention**), rate-based rules, geo-match, custom rules, CAPTCHA/challenge |
| **Shield** | DDoS protection. *Standard* (free, L3/L4, automatic). *Advanced* (paid: L7 detection with WAF, 24/7 Shield Response Team, cost protection for scaling during attacks, health-based detection) |
| **GuardDuty** | Managed **threat detection** using ML/threat intel on CloudTrail, VPC Flow Logs, DNS logs, plus protection plans for S3, EKS audit logs, **runtime monitoring** (EKS/ECS/EC2), Lambda, RDS login activity, malware scanning (EBS, S3); **Extended Threat Detection** correlates multi-stage attacks |
| **Inspector** | Automated **vulnerability scanning** of EC2, ECR images, Lambda functions (CVEs, network reachability, code vulnerabilities), SBOM export, CIS benchmarks |
| **Security Hub** | Central **posture management** — aggregates findings (GuardDuty, Inspector, Macie, Config, third party) in ASFF/OCSF format, runs security standards (AWS Foundational Best Practices, CIS, PCI DSS, NIST), cross-account/region aggregation, automation rules. Newer version (2025) adds risk correlation/exposure analysis |
| **Macie** | Discover and classify **sensitive data (PII)** in S3 using ML and pattern matching |
| **CloudTrail** | **Audit log of API calls** (who did what, when, from where). Management events (default 90-day event history), data events (S3 object/Lambda invoke — extra cost), Insights (unusual activity), org trails, CloudTrail Lake (SQL queries) |
| **AWS Config** | **Resource configuration history** and compliance evaluation with Config rules (managed/custom), conformance packs, auto-remediation via SSM Automation, aggregators |
| **Detective** | Investigate root cause of findings using graph analysis |
| **Network Firewall** | Managed stateful network firewall/IPS for VPC traffic (Suricata rules, domain filtering) |
| **Firewall Manager** | Centrally manage WAF/Shield/SG/Network Firewall policies across accounts |

### Interview Questions

**Q1. CloudTrail vs Config vs CloudWatch?** ⭐⭐⭐

- **CloudTrail = "who did what?"** — every API call: who, when, from where, with which parameters.
- **Config = "what did it look like, and is it compliant?"** — configuration history and **rules** (e.g. "is this bucket public?").
- **CloudWatch = "how is it performing?"** — metrics, logs, alarms.
- **Incident example:** Config shows the security group changed at 10:02, CloudTrail shows **which role** changed it, CloudWatch shows the **error spike** after.

**Q2. How do you protect a public web app from DDoS and common attacks?** ⭐⭐
**Stop attacks at the edge, before they reach your servers.**

- **CloudFront** in front (absorbs L3/L4 attacks with **Shield Standard**, caches).
- **AWS WAF:** **managed rules** (core rule set, SQL injection, known bad inputs, IP reputation), **rate-based rules**, **Bot Control**, geo-blocking.
- **Route 53** for resilient DNS; **origin locked to CloudFront only**.
- **Auto Scaling** behind the ALB; no public EC2 instances.
- **Shield Advanced** for critical apps (L7 auto-mitigation, **Shield Response Team**, cost protection).

**Q3. GuardDuty vs Inspector vs Macie vs Security Hub?** ⭐⭐

- **GuardDuty = burglar alarm:** detects **active threats** (stolen credentials, crypto-mining, port scans, command-and-control traffic).
- **Inspector = vulnerability scanner:** **CVEs** in packages/images, network exposure.
- **Macie = sensitive-data finder:** PII and secrets in **S3**.
- **Security Hub = central dashboard:** collects all findings, **compliance standards**, prioritization, automation.
- Enable all **org-wide** with a **delegated admin** security account; route high-severity findings via **EventBridge** to Slack/PagerDuty/auto-remediation.

**Q4. GuardDuty reports an EC2 instance communicating with a known crypto-mining domain. What's your response?** ⭐
Follow incident response: **contain → preserve evidence → investigate → recover → learn**.

- **Contain:** swap to a **quarantine security group** (no traffic), **revoke the role's sessions** (deny policy with `aws:TokenIssueTime`), remove it from the ASG/target group.
- **Preserve evidence:** **EBS snapshot**, memory capture if possible, tag the instance.
- **Investigate:** **CloudTrail** (what did the role do?), **Detective**, **VPC Flow Logs**, how it was compromised (Inspector CVE? leaked key?).
- **Recover:** rebuild from a **known-good AMI**, patch, **rotate credentials**.
- **Afterwards:** automate this runbook (EventBridge → Step Functions / SSM Automation).

**Q5. How do you make CloudTrail logs tamper-proof?** ⭐

- **Organization trail** — all accounts and regions — delivered to a bucket in a separate **Log Archive account**.
- **Log file validation** (SHA-256 digest files) proves nothing was altered.
- **SSE-KMS**, **S3 Object Lock (compliance mode)**, versioning, bucket policy **denying deletes**.
- **SCP** denying `cloudtrail:StopLogging` / `DeleteTrail`.
- **CloudTrail Lake** or replication for analysis.

**Q6. How do you automatically remediate non-compliant resources?** ⭐
**Prevent first, detect and fix automatically second.**

- **Preventive:** **SCPs/RCPs**, **declarative policies**, account-level **S3 Block Public Access**, **CloudFormation Guard/Hooks**.
- **Detective + auto-remediation:** an **AWS Config rule** (e.g. `s3-bucket-public-read-prohibited`) → **SSM Automation** remediation; or **Security Hub findings → EventBridge → Lambda/Step Functions**.

---

## 31. Verified Permissions & Verified Access

> **In simple words:** **Verified Permissions** = a central rulebook that answers "**is this user allowed to do this, on this item?**" for your own app. **Verified Access** = **VPN-less, zero-trust access** to internal apps, checking identity and device on every request.

**What they are:**

- **Amazon Verified Permissions (AVP):** Managed fine-grained **authorization** service for *your applications*, using the open-source **Cedar** policy language (RBAC + ABAC + ReBAC). Your app calls `IsAuthorized(principal, action, resource, context)`; policies are managed centrally, versioned and analyzable.
- **AWS Verified Access:** **Zero-trust** access to corporate applications (HTTP and, now, non-HTTP like SSH/RDP/databases) **without a VPN** — every request is evaluated against identity (IdP) and device posture (CrowdStrike, Jamf, etc.) policies written in Cedar.

### Interview Questions

**Q1. Why externalize authorization to Verified Permissions instead of coding it?**
Because permission checks **scattered in code** are hard to audit, change and keep consistent.

- Code like `if user.role == 'admin' || user.id == doc.ownerId` ends up duplicated across services.
- **AVP centralizes policies** written in **Cedar**, separate from deployments — change rules without redeploying.
- **Automated reasoning** can prove a change doesn't grant unintended access; full **audit logs**; **multi-tenant policy stores**.
- **Trade-off:** a network call per decision → use **batch authorization** and **caching**.

**Q2. What does a Cedar policy look like?**
A Cedar policy reads like a sentence: **who** (principal), **can do what** (action), **on what** (resource), **when** (condition).

```
permit (
  principal in Group::"editors",
  action in [Action::"view", Action::"edit"],
  resource in Folder::"project-x"
) when { resource.classification != "secret" };
```

- **Default deny**, and a **`forbid` always beats `permit`** (like IAM's explicit deny).
- **Entities and hierarchy** (user in group, document in folder) are sent with the request or come from tokens.

**Q3. How does Verified Access differ from a VPN?**

- **VPN:** once connected, you're **on the network** — an attacker can **move sideways** to other systems.
- **Verified Access:** checks **every request** using **identity + device posture + context**, gives access to **specific apps only**, **logs every decision**, and needs **no VPN client** for HTTP apps.
- It's **zero trust**: never trust the network, always verify.

**Q4. How would you implement authorization for a multi-tenant SaaS on AWS?** ⭐
**Tenant ID in the token, checked in the policy, and enforced again at the data layer.**

- **Authenticate** via Cognito/IdP with **tenant claims**.
- A **Lambda authorizer** or middleware asks **AVP** with principal (user, tenant, roles), action and resource (with its tenant).
- **Cedar policy** enforces `resource.tenantId == principal.tenantId` plus role permissions.
- **Defense in depth:** DynamoDB **leading-keys conditions** via tenant-scoped IAM sessions, or Postgres **RLS**.

**Q5. How do you test and safely change authorization policies?**
Treat policies **like code**.

- Keep **Cedar policies in Git**.
- **Unit-test** them with the Cedar CLI/SDK against sample requests.
- **Validate against a schema**; use Cedar's **analysis tools** to prove "no new permits for X".
- Deploy via **IaC** to a **staging policy store** first.

---

## 32. CloudWatch ⭐⭐

> **In simple words:** CloudWatch is AWS's **health monitor**: it collects **metrics** (numbers like CPU or error rate), **logs**, and raises **alarms** when something looks wrong.

**What it is:** AWS's native monitoring and observability service: metrics, logs, alarms, dashboards, events, application monitoring.

**Key concepts**

- **Metrics:** Namespaces/dimensions; standard (1-min, many services 5-min basic for EC2) vs detailed; **custom metrics** (PutMetricData or **Embedded Metric Format** from logs); high resolution (1 s). Metric math, anomaly detection, Metrics Insights (SQL).
- **Alarms:** Threshold or anomaly-based; states OK/ALARM/INSUFFICIENT_DATA; `M out of N` datapoints; **composite alarms** to reduce noise; actions to SNS, ASG, EC2, SSM, Lambda.
- **Logs:** Log groups/streams, retention policies (default *never expire* — set it!), **Logs Insights** query language, metric filters, subscription filters (to Lambda/Kinesis/Firehose/OpenSearch), Live Tail, data protection (PII masking), Infrequent Access log class, centralized cross-account logging.
- **Application observability:** **Application Signals** (auto-instrumented SLOs, service maps via OpenTelemetry), **Synthetics** canaries, **RUM** (real user monitoring), **Container Insights**, **Lambda Insights**, **Database Insights**, Internet Monitor, Network Monitor.
- **Cross-account observability** (monitoring account linking source accounts).
- **CloudWatch Investigations** (AI-assisted, formerly Q operational investigations) — generates hypotheses for root cause using telemetry.

### Interview Questions

**Q1. How do you design alerting that isn't noisy?** ⭐⭐
**Page only for what users feel, and only when a human must act.**

- Alert on **symptoms** (error rate, **latency SLO burn rate**, availability), not every cause (CPU 80%).
- **Multi-window burn-rate** alarms; **M-of-N datapoints** to avoid flapping.
- **Composite alarms** (e.g. page only if error rate is high **and** traffic isn't near zero).
- **Anomaly detection** for seasonal metrics.
- **Page vs ticket** by severity; every page has a **runbook**; delete alarms nobody acts on.

**Q2. How do you publish custom application metrics efficiently?** ⭐⭐
Use **Embedded Metric Format (EMF)**: write a structured JSON log line, and CloudWatch **turns it into metrics automatically**.

- No synchronous `PutMetricData` calls → **no latency impact**.
- High-cardinality details stay in the **logs**.
- **Powertools Metrics** does this for you.
- Watch **dimension cardinality** — every unique combination is a **separate billed metric**.
- Prometheus-style workloads → **Amazon Managed Prometheus**.

**Q3. How do you reduce CloudWatch Logs costs?** ⭐

- Set a **retention period** on every log group (default is forever).
- **Log less:** log levels per environment, **sample debug logs**, don't log large payloads.
- **Infrequent Access** log class for rarely queried logs.
- **Export old logs to S3** (cheaper; query with Athena).
- Use **metric filters / EMF** instead of repeatedly querying logs.

**Q4. Write a Logs Insights query to find the top 10 slowest API endpoints.**
Filter lines that have a duration, compute stats **per path**, sort by the slowest **p99**:

```
fields @timestamp, path, duration
| filter ispresent(duration)
| stats avg(duration) as avgMs, pct(duration, 99) as p99, count(*) as calls by path
| sort p99 desc
| limit 10
```

- **Structured JSON logs** make fields like `path` and `duration` discovered automatically.

**Q5. How would you monitor a microservices system end-to-end?** ⭐⭐
Use the **three pillars** — **metrics, logs, traces** — linked by a **trace ID**.

- **Metrics:** **RED** (rate, errors, duration) per service; **USE** for resources.
- **Logs:** structured, with **trace/correlation IDs**.
- **Traces:** **OpenTelemetry (ADOT) → X-Ray / Application Signals**.
- **SLOs per user journey** (Application Signals), **Synthetics canaries** for critical flows, **RUM** for the frontend.
- **Cross-account observability** into a central monitoring account; dashboards per service and per business KPI.

---

## 33. X-Ray, ADOT, Managed Prometheus & Grafana ⭐

> **In simple words:** Tools to **follow a request through many services**: **X-Ray** shows the path and timings (tracing), **ADOT** is AWS's OpenTelemetry collector, and **Managed Prometheus + Grafana** store and chart metrics the open-source way.

**What they are:**

- **AWS X-Ray:** Distributed tracing — traces, segments/subsegments, service map, sampling rules, annotations (indexed) vs metadata. Now accepts **OpenTelemetry** natively (OTLP endpoint) and is integrated into CloudWatch (Transaction Search, Application Signals). The X-Ray SDKs/daemon are moving to maintenance in favor of OpenTelemetry.
- **ADOT (AWS Distro for OpenTelemetry):** AWS-supported OTel distribution (collector + SDKs/auto-instrumentation) to send traces/metrics/logs to X-Ray, CloudWatch, Managed Prometheus, or third parties.
- **Amazon Managed Service for Prometheus (AMP):** Serverless, Prometheus-compatible metrics storage & PromQL queries; scrape with ADOT/agentless collectors on EKS.
- **Amazon Managed Grafana (AMG):** Managed Grafana workspaces with IAM Identity Center auth, data sources for CloudWatch, AMP, X-Ray, OpenSearch, Athena, etc.

### Interview Questions

**Q1. What is distributed tracing and how does context propagate?** ⭐⭐
**Tracing = following one request's journey** through every service it touches.

- A **trace** is the whole journey; each step is a **span** with timing and details.
- **Context** (trace ID, parent span ID, sampling decision) is passed in **headers** — W3C **`traceparent`** (OpenTelemetry) or **`X-Amzn-Trace-Id`** — and in **message attributes** (SQS, EventBridge).
- So you can see **which service** in the chain caused the slowness or error.

**Q2. Why standardize on OpenTelemetry instead of vendor SDKs?** ⭐
**Instrument once, send anywhere.**

- **Vendor-neutral:** switch or add backends (X-Ray, Datadog, Honeycomb, Grafana Tempo) by changing **collector config**, not code.
- Broad **auto-instrumentation**; **one standard** for traces, metrics and logs.
- **AWS is converging on OTel** (the X-Ray SDK is in maintenance).
- The **Collector** can batch, **tail-sample** and **scrub PII**.

**Q3. How do you choose sampling rates?** ⭐

- **Head sampling** (decide at the start): cheap, but can **miss rare errors** — e.g. a small reservoir per second + 5% for busy endpoints, **100% for low-volume critical** ones.
- **Tail sampling** (decide at the end, in the OTel Collector): **keep all errors and slow traces**, sample the rest — better signal, more infrastructure.
- **Never sample metrics**, so SLOs stay accurate.

**Q4. When would you use AMP + AMG instead of CloudWatch?**

- **AMP + AMG:** when you run **Kubernetes with the Prometheus ecosystem** (kube-state-metrics, exporters, existing **PromQL** dashboards and alert rules), need **high-cardinality metrics cheaply**, or want **portability**.
- **CloudWatch:** native AWS service metrics and **simplicity**.
- **Grafana (AMG)** can show both together.

**Q5. How do you correlate logs, metrics and traces during an incident?** ⭐
Make every signal carry the **same IDs and labels**.

- Put the **trace ID and span ID in every log line** (OTel log correlation).
- **Exemplars** link a metric spike to example traces.
- **Consistent attributes** (`service.name`, `deployment.environment`).
- **CloudWatch:** Application Signals / Transaction Search links traces ↔ logs. **Grafana:** data links between AMP, X-Ray/Tempo and logs.

---

## 34. Well-Architected Framework ⭐⭐⭐

> **In simple words:** The Well-Architected Framework is **AWS's checklist for a good system**, organized into **six pillars**: operations, security, reliability, performance, cost and sustainability.

**What it is:** AWS's set of best practices and design principles for evaluating and improving cloud architectures, organized into **six pillars**, with a free Well-Architected Tool and specialized **Lenses** (Serverless, SaaS, Generative AI, Machine Learning, Container Build, Financial Services...).

**The 6 pillars**

1. **Operational Excellence** — IaC, small reversible changes, observability, runbooks, learn from failures.
2. **Security** — strong identity foundation, traceability, defense in depth, encrypt everywhere, automate security, prepare for incidents.
3. **Reliability** — automatic recovery, test recovery procedures, scale horizontally, stop guessing capacity, manage change via automation.
4. **Performance Efficiency** — use managed/serverless, go global in minutes, experiment, mechanical sympathy (right tool for the job).
5. **Cost Optimization** — consumption model, measure efficiency, stop spending on undifferentiated heavy lifting, attribute expenditure.
6. **Sustainability** — maximize utilization, use managed services, efficient hardware (Graviton), reduce data movement.

### Interview Questions

**Q1. Name the 6 pillars and give one concrete practice for each.** ⭐⭐⭐

- **Operational Excellence:** all infrastructure in **CDK/Terraform** with **CI/CD**.
- **Security:** **OIDC federation** and **least-privilege roles** — no long-lived keys.
- **Reliability:** **multi-AZ** with health-checked automatic recovery and **tested backups**.
- **Performance Efficiency:** the right tool for the job — **DynamoDB** for key-value at scale, **CloudFront** caching.
- **Cost Optimization:** **Savings Plans** for baseline, **Spot** for batch, **tagging** for allocation.
- **Sustainability:** **Graviton** and **right-sizing** to raise utilization.

**Q2. How do pillars conflict, and how do you make trade-offs?** ⭐⭐

- **Reliability vs Cost:** multi-region active-active roughly **doubles infrastructure** — justify with **RTO/RPO** and the **cost of downtime**.
- **Security vs Performance:** encryption and inspection add latency.
- **Performance vs Cost:** provisioned concurrency removes cold starts but costs money when idle.
- **Senior approach:** make the trade-off **explicit**, tie it to **business requirements** (SLOs, compliance, budget), and record it in an **ADR**.

**Q3. How would you run a Well-Architected Review for an existing system?** ⭐

1. Bring **stakeholders** together (dev, ops, security, product).
2. Answer the pillar questions in the **Well-Architected Tool** (plus the relevant **Lens**).
3. Identify **high-risk issues (HRIs)**.
4. **Prioritize** by business impact and effort.
5. Build an **improvement plan** with owners and milestones; track it in the backlog.
6. **Re-review** every 6–12 months or after major changes.

**Q4. What's in the Generative AI Lens?**
Best practices for GenAI systems across the lifecycle:

- **Model selection** and **prompt engineering/management**.
- **RAG data pipelines** and **evaluation** (accuracy, **hallucination**).
- **Responsible AI** — guardrails, bias, transparency.
- **Security** — **prompt injection**, data leakage, least-privilege agent tools.
- **Cost** — model choice, caching, batch inference.
- **Operations** — observability of prompts and **tokens**, model versioning.

**Q5. Explain "static stability".** ⭐
**Static stability** = the system **keeps working during a failure without having to change anything**.

- No control-plane calls, no scaling needed at the moment of failure.
- **Example:** **pre-provision** enough capacity in each AZ to survive losing one AZ, instead of relying on autoscaling during the event.
- **Failover via the data plane** (Route 53 health checks / **ARC routing controls**), not by editing records.
- A core **AWS reliability principle**.

---

## 35. High Availability & Disaster Recovery ⭐⭐⭐

> **In simple words:** **High availability** = keep running when a server or data center fails (automatic, within a region). **Disaster recovery** = a planned way to recover from a big event like a region outage or data corruption.

**Key definitions**

- **High Availability (HA):** Keep the system running through component/AZ failures (typically multi-AZ, automatic).
- **Disaster Recovery (DR):** Recover from large-scale events (region outage, data corruption, ransomware, human error).
- **RTO (Recovery Time Objective):** Max acceptable downtime.
- **RPO (Recovery Point Objective):** Max acceptable data loss (time).
- Availability math: 99.9% = ~8.76 h/year downtime; 99.99% = ~52.6 min/year; 99.999% = ~5.26 min/year. Serial dependencies multiply (0.999 × 0.999 = 0.998).

**The 4 DR strategies (cost ↑, RTO/RPO ↓)**
| Strategy | Description | RPO / RTO |
|---|---|---|
| **Backup & Restore** | Backups (AWS Backup, snapshots) copied to DR region; infrastructure rebuilt via IaC on disaster | Hours / hours–day |
| **Pilot Light** | Core data continuously replicated (DB replicas), minimal infra always on; compute provisioned at failover | Minutes / tens of minutes |
| **Warm Standby** | Scaled-down but fully functional copy running in DR region; scale up on failover | Seconds–minutes / minutes |
| **Multi-site Active/Active** | Full production in multiple regions serving traffic simultaneously | Near zero / near zero |

**Services:** AWS Backup (cross-region/account copies, vault lock), Elastic Disaster Recovery (DRS — block-level replication of servers), Aurora Global Database, DynamoDB Global Tables, S3 CRR, Route 53/ARC, Global Accelerator, AWS Resilience Hub (assess RTO/RPO), Fault Injection Service (FIS).

### Interview Questions

**Q1. Explain the four DR strategies and how you'd choose.** ⭐⭐⭐
From **cheapest/slowest** to **most expensive/fastest**:

- **Backup & restore:** rebuild from backups — **hours** of RTO. Fine for an **internal reporting tool**.
- **Pilot light:** data replicated, core infra **switched off**, start it on disaster.
- **Warm standby:** a **small, running** copy that scales up — e.g. checkout with **RTO 15 min / RPO 1 min** using **Aurora Global Database**.
- **Active/active:** full capacity in several regions — **near-zero** downtime, e.g. global payments.
- **Choose per workload** by **criticality** and the **cost of downtime and data loss** — not every system needs the top tier.

**Q2. HA vs DR — what's the difference?** ⭐⭐⭐

- **HA = survive small, expected failures automatically** (an instance or AZ) using redundancy **inside a region** — users usually don't notice.
- **DR = recover from rare, big disasters** (region outage, corruption, security incident) with a **planned process**, often in another region/account.
- **Key nuance:** **replication doesn't protect against corruption or deletion** — they replicate too. You also need **point-in-time backups** (PITR, immutable backups).

**Q3. How do you test DR?** ⭐⭐
**Untested DR plans usually fail — so practice for real.**

- **Game days / DR drills:** actually **fail over** to the DR region (not just a tabletop discussion).
- **Measure** the achieved **RTO/RPO**.
- **Automate runbooks** (failover as code).
- **AWS FIS** to inject failures (AZ power interruption, API throttling, instance termination).
- **Restore backups regularly** (AWS Backup **restore testing**); track and fix findings.

**Q4. Design a warm standby DR for a web app (primary us-east-1, DR us-west-2).** ⭐⭐
A **small, always-running copy** in us-west-2 that can **scale up fast**.

- **IaC** deploys **identical infrastructure** to both regions.
- **DR region runs minimal capacity:** small ASG/ECS service (e.g. 2 tasks), ALB.
- **Data replicated continuously:** **Aurora Global Database** secondary, **DynamoDB Global Tables**, **S3 CRR**, **replicated secrets**, **ECR replication**, copied AMIs.
- **Traffic switch:** **Route 53 failover** or **ARC routing controls**.
- **On disaster:** promote the Aurora secondary (**managed failover**), **scale up** compute, flip traffic.
- **Monitor replication lag (RPO)** and **rehearse quarterly**.

**Q5. How do you protect backups from ransomware or a compromised admin?** ⭐
Keep backups **somewhere the attacker can't reach and nobody can delete**.

- Copy to a separate **backup account** (different credentials, minimal access).
- **AWS Backup Vault Lock (compliance mode)** — immutable for the retention period; **even root can't delete**.
- **S3 Object Lock**; **SCPs** denying backup deletion; **KMS keys** owned by the backup account.
- **Logically air-gapped vaults**; **MFA** for sensitive operations.

**Q6. What's the availability of a system with an ALB → app (99.95%) → DB (99.95%) chain, and how do you increase it?** ⭐⭐
**In a chain, availabilities multiply** — every link lowers the total.

- **Serial:** 0.9995 × 0.9995 ≈ **99.90%** (and the load balancer lowers it a bit more).
- **Raise it:**
    - **Redundancy in parallel** (multi-AZ): availability = **1 − (1 − a)ⁿ**.
    - **Remove hard dependencies** — **graceful degradation** (serve cached data if the DB is down).
    - **Async processing** and **fewer serial critical dependencies**.

---

## 36. Multi-Region & Cell-Based Architecture ⭐⭐

> **In simple words:** **Multi-region** = run the system in more than one AWS region to survive a whole-region outage or serve global users fast. **Cell-based** = split it into many small, independent copies (cells), so one failure only affects a small group of customers.

**What it is:**

- **Multi-region:** Deploying workloads in two or more AWS regions for DR, lower latency to global users, or data residency.
- **Cell-based architecture:** Partition the workload into multiple independent, identical copies (**cells**), each serving a subset of customers, with a thin **routing layer** mapping customers → cell. Failures (bad deployment, poison request, noisy neighbor) are contained to one cell. AWS itself uses this widely.
- **Shuffle sharding:** Assign each customer to a random combination of resources so two customers rarely share all the same resources — limits blast radius from a single bad customer.

**Key considerations:** Data replication & consistency, write conflicts, routing (Route 53 latency/geo, Global Accelerator), deployment orchestration across regions (waves), regional service availability, cost (data transfer, duplicated infra), and compliance.

### Interview Questions

**Q1. When should you go multi-region and when is it overkill?** ⭐⭐⭐
**Make it a business decision backed by numbers.**

- **Justified when:** the business must **survive a full region outage** (RTO/RPO stricter than one region can give), **global users need low latency**, or **data-residency laws** require local processing.
- **Overkill for most:** **multi-AZ** already gives very high availability, and multi-region adds big **complexity** (data consistency, testing, cost, operations).

**Q2. Active/active multi-region: how do you handle writes?** ⭐⭐

- **Write locality / home region:** each user or entity **writes in its home region**, reads anywhere — **avoids conflicts**.
- **Conflict-tolerant data:** **DynamoDB Global Tables** (last-writer-wins), **CRDT**-style designs, idempotent commutative operations.
- **Strongly consistent distributed DB:** **Aurora DSQL** or **DynamoDB MRSC** — higher write latency.
- **Single global writer:** Aurora Global DB with **write forwarding** — simpler, but not truly active/active for writes.

**Q3. What is a cell-based architecture and why use it?** ⭐
**Cells = many small, identical copies of the whole system**, each serving its own group of customers.

- Each cell has its **own full stack and data**; a **cell router** maps each tenant to a cell.
- **Benefits:**
    - **Blast radius** limited to **1/N of customers**.
    - **Predictable scaling** — add cells instead of growing one system beyond tested limits.
    - **Safer deployments** (cell by cell) and **noisy-neighbor isolation**.
- **Costs:** routing complexity, **cross-cell operations** (moving tenants, global queries), more infrastructure.

**Q4. How do you deploy safely across many regions/cells?** ⭐
**Progressive, wave-based deployments** — never everywhere at once.

- **One box / canary** in one cell → **one AZ/cell** → **one region** → remaining regions in **growing waves**.
- **Bake time** and **automated rollback on alarms** between waves.
- Keep changes **backward compatible**; **feature flags** for risky changes.
- Treat **config changes** the same way (**AppConfig** with validators and gradual rollout).

**Q5. Explain shuffle sharding.**
**Give each customer a random pair of workers**, so one bad customer can't take down many others.

- **Simple sharding:** 8 workers in 4 shards of 2 → a "poison" customer kills its shard → **25% of customers** are hit.
- **Shuffle sharding:** each customer gets a **random pair** of the 8 workers (**28 combinations**) → only customers with the **exact same pair** are fully affected — a tiny fraction.
- Clients retrying across their pair are mostly fine. **Route 53** and many AWS services use this.

---

## 37. Architecture Styles & Distributed System Patterns ⭐⭐⭐

> **In simple words:** How to **shape a system**: one big app (**monolith**), many small independent services (**microservices**), functions that run on demand (**serverless**), or services that react to events (**event-driven**) — plus proven **patterns** (retries, sagas, outbox, CQRS) that keep distributed systems reliable.

### 37A. Architecture Styles: Monolith vs Microservices vs Serverless vs Event-Driven ⭐⭐⭐

**What they are:**

- **Monolith (incl. modular monolith):** One deployable unit containing all business capabilities, usually one database. A *modular monolith* enforces clear internal module boundaries while still deploying as one unit. On AWS: EC2/ASG, Beanstalk, a single ECS service.
- **Microservices:** The system is split into small, independently deployable services, each owning one business capability (a *bounded context*) and **its own data store**. Services talk over APIs (sync) or events (async). On AWS: ECS/EKS/Lambda per service, API Gateway/ALB, a database per service, Cloud Map/Service Connect/VPC Lattice for discovery.
- **Serverless:** A way of *running* code (not a decomposition style): no servers to manage, scale-to-zero, pay-per-use, event-triggered. On AWS: Lambda, API Gateway, DynamoDB, S3, SQS/SNS, EventBridge, Step Functions, Fargate, Aurora Serverless.
- **Event-driven architecture (EDA):** Components communicate by producing and reacting to **events** (facts that happened, e.g. `OrderPlaced`) through a broker, rather than calling each other directly. On AWS: EventBridge, SNS, SQS, Kinesis, MSK, DynamoDB Streams.

These are **not mutually exclusive**: a typical modern AWS system is *microservices*, many of them *serverless*, communicating in an *event-driven* way.

**Comparison**
| | Monolith | Microservices | Serverless | Event-driven |
|---|---|---|---|---|
| Deployment | Single unit | Independent per service | Per function/workflow | Per producer/consumer |
| Scaling | Whole app | Per service | Automatic, per request | Consumers scale independently |
| Coupling | Tight (in-process) | Loose via API contracts | Depends on design | Loosest (producer unaware of consumers) |
| Data | Shared DB, ACID transactions | DB per service, eventual consistency | Managed stores | Eventual consistency, event logs |
| Ops complexity | Low | High (networking, observability, CI/CD per service) | Low infrastructure, harder distributed debugging | Tracing and ordering/duplication handling |
| Best for | Small teams, early products, simple domains | Large orgs, many teams, different scaling needs | Spiky/unpredictable load, event glue, small teams | Async workflows, integrations, real-time reactions, extensibility |
| Main risks | Slow deploys, scaling limits, "big ball of mud" | **Distributed monolith**, network failures, data consistency | Cold starts, limits (15 min), vendor lock-in, cost at sustained high load | Hard to trace flows, duplicates, out-of-order events, schema evolution |

**Key concepts to know**

- **Bounded context / Domain-Driven Design (DDD):** Service boundaries follow business capabilities, not technical layers.
- **Database per service:** No shared tables. Share data via APIs or events.
- **Sync vs async communication:** REST/gRPC (simple, immediate answer, temporal coupling) vs events/queues (resilient, decoupled, eventually consistent).
- **Choreography vs orchestration:** Services react to events independently (EventBridge) vs a central coordinator drives the flow (Step Functions).
- **Event types:** *Event notification* (thin, "something changed — fetch details") vs *event-carried state transfer* (fat event containing the data) vs *event sourcing* (events are the source of truth).
- **API Gateway / BFF pattern, service discovery, distributed tracing, contract testing.**
- **Conway's Law:** System architecture mirrors team structure. Microservices work best with autonomous teams owning services end-to-end.

### Interview Questions

**Q1. Monolith vs microservices — how do you decide?** ⭐⭐⭐
**Decide by team size and how well you understand the domain — not by fashion.**

- **Modular monolith** fits **small teams**, new products with **unclear boundaries**, and when speed matters: **one deployment**, easy testing, **ACID transactions**.
- **Microservices** pay off when **many teams must deploy independently**, parts have **very different scaling/availability/tech needs**, and **boundaries are clear**.
- **Their costs are real:** network failures, **eventual consistency**, distributed tracing, many pipelines, platform investment.
- **Senior answer:** "**Modular monolith first**, then extract services along proven boundaries using the **Strangler Fig** pattern."

**Q2. What is a "distributed monolith" and how do you avoid it?** ⭐⭐⭐
**Split into services, but they still deploy together and fail together** — all the costs of microservices, none of the benefits.

- **Causes:** a **shared database**, long **synchronous call chains** (A → B → C → D), shared libraries with business logic, **lock-step releases** from breaking API changes.
- **Avoid it:**
    - Boundaries around **business capabilities (DDD)**; **each service owns its data**.
    - **Async events** between domains.
    - **Versioned, backward-compatible APIs**; **consumer-driven contract tests** (Pact).
    - Check every service can **deploy on its own**.

**Q3. Is serverless the same as microservices? When would you choose serverless?** ⭐⭐
**No.** **Microservices = how you split** the system; **serverless = how you run** it.

- A microservice can run on Lambda, Fargate or EC2; even a monolith can run on Lambda (a **"Lambdalith"**).
- **Choose serverless:** event-driven or **spiky** workloads, **scale to zero**, small teams wanting **minimal ops**, glue/integration logic.
- **Choose containers:** **steady high traffic** (often cheaper), long-running or stateful processes, WebSockets, **GPUs**, portability.
- Many AWS systems **mix both**.

**Q4. What are the benefits and challenges of event-driven architecture?** ⭐⭐⭐
**Benefits:**

- **Loose coupling** — producers don't know consumers; add consumers without touching producers.
- **Resilience** — a down consumer catches up later from its queue.
- **Independent scaling**, real-time reactions, audit trail, **replay** (EventBridge archive, Kinesis retention).

**Challenges:**

- **Eventual consistency** in the UI.
- **Duplicate delivery** → consumers must be **idempotent**.
- **Ordering** → SQS FIFO / Kinesis per-key order.
- **Hard to see the flow** → **correlation IDs** and **distributed tracing**.
- **Schema evolution** → schema registry, additive-only changes, versioned `detail-type`.
- **Poison messages** → **DLQs** and redrive.

**Q5. Design an e-commerce order flow using microservices and events on AWS.** ⭐⭐⭐
**Save the order safely, announce it, and let each service react — with a saga for the money flow.**

- **Order service** (ECS/Lambda + DynamoDB) writes the order **and an outbox record in one transaction**, returns **`202 Accepted`**.
- **DynamoDB Streams → EventBridge Pipes** publishes **`OrderPlaced`** to a custom **EventBridge** bus.
- **Rules route it to:** Payment (**via SQS**), Inventory, Notification, Analytics (**Firehose → S3**).
- **Payment → inventory → shipping with compensations** runs as a **Step Functions saga** inside the order domain (**orchestration**); domains talk via events (**choreography**).
- Every consumer is **idempotent**, has a **DLQ** and alarms; **trace IDs** travel in event metadata.
- The client sees status updates **asynchronously** (polling or **AppSync subscription**).

**Q6. Synchronous (REST/gRPC) vs asynchronous (events/queues) communication between services — when to use each?** ⭐⭐⭐

- **Synchronous (REST/gRPC):** when the caller **needs the answer to continue** (a read, validating a price at checkout). Protect it with **timeouts, retries with backoff + jitter, circuit breakers, fallbacks**.
- **Asynchronous (events/queues):** when **no immediate answer is needed** (emails, search-index updates, downstream processing), to **absorb spikes**, and so a **down consumer doesn't break the producer**.
- **Rule of thumb:** keep the synchronous path **short (1–2 hops)**; push everything else to events.

**Q7. How do you handle data consistency and queries across microservices that each own their database?** ⭐⭐⭐
**No distributed transactions** (two-phase commit doesn't scale and couples services). Instead:

- **Writes across services:** **sagas** with **compensating actions**; the **transactional outbox** to publish events reliably; **idempotent consumers**.
- **Queries across services:**
    - **API composition** — a BFF/aggregator calls several services.
    - **CQRS read models** — subscribe to events and build a **denormalized view** (OpenSearch, DynamoDB) for that query.
- Show **eventual consistency** in the UX (`PENDING` → `CONFIRMED`).

### 37B. Distributed System Patterns on AWS ⭐⭐⭐

**Patterns frequently asked**

- **Idempotency:** Same request applied multiple times has the same effect. Idempotency keys stored in DynamoDB with conditional writes; Powertools idempotency utility.
- **Retries with exponential backoff + jitter:** Avoid retry storms; AWS SDKs have adaptive/standard retry modes; set **timeouts** everywhere; use **retry budgets/token buckets**.
- **Circuit breaker:** Stop calling a failing dependency, fail fast, probe for recovery (half-open).
- **Bulkhead:** Isolate resources (separate pools, queues, concurrency limits per dependency/tenant).
- **Load shedding & backpressure:** Reject excess work early (429) to protect goodput.
- **Transactional outbox:** Atomically write state + event, then publish (DynamoDB Streams/CDC → EventBridge).
- **Saga:** Distributed transactions via local transactions + compensations (Step Functions orchestration or choreography).
- **CQRS:** Separate write model (normalized/DynamoDB) and read models (OpenSearch, Redis, materialized views) updated via events.
- **Event sourcing:** Store state as an immutable sequence of events (Kinesis/DynamoDB/EventStore), rebuild state by replay.
- **Strangler Fig:** Incrementally replace a monolith by routing specific paths to new services (API Gateway/ALB path routing, Migration Hub Refactor Spaces).
- **Claim check, competing consumers, fan-out, priority queues, cache-aside, sidecar, ambassador, anti-corruption layer.**

### Interview Questions

**Q1. Why add jitter to exponential backoff?** ⭐⭐
Without jitter, all clients that failed together **retry together** (1 s, 2 s, 4 s…) — synchronized waves that **knock the service over again**.

- **Jitter** adds randomness so retries spread out — e.g. **full jitter**: `sleep = random(0, min(cap, base × 2^attempt))`.
- Also **cap retries**, use **retry budgets**, and only retry **idempotent** operations (or use **idempotency keys**).

**Q2. How do you design an idempotent payment API?** ⭐⭐⭐
**The same request sent twice must charge only once.**

- The client sends an **`Idempotency-Key`** header (a UUID per logical payment).
- The server does a **conditional put** (`attribute_not_exists`) into an idempotency table with status **`IN_PROGRESS`**.
- On success, store the **response** with status **`COMPLETED`** and a **TTL** (e.g. 24 h).
- **Duplicate** with the same key → **return the stored response**; a duplicate while still in progress → **409 / retry later**.
- Check the **payload hash** matches the original (detect key misuse); pass idempotency keys **downstream** to the payment provider too.

**Q3. Explain the transactional outbox pattern and its AWS implementation.** ⭐⭐
**Problem ("dual write"):** saving to the DB and publishing an event are two systems — **one can fail**, leaving them out of sync.

- **Solution:** in the **same DB transaction**, write the business change **and an event row into an outbox table**.
- A **relay** publishes outbox rows to the broker (**at-least-once** → consumers must be **idempotent**).
- **On AWS:**
    - **DynamoDB:** `TransactWriteItems` (state + outbox item) → **DynamoDB Streams → EventBridge Pipes → EventBridge**.
    - **Aurora/RDS:** **CDC** from the outbox table (**DMS** or **Debezium on MSK Connect**).

**Q4. How does the Strangler Fig pattern work in a monolith-to-microservices migration?** ⭐⭐
**Replace the old system piece by piece**, like a fig vine slowly growing around a tree.

- Put a **routing façade** in front of the monolith (API Gateway, ALB rules or CloudFront).
- **Extract one bounded context at a time** into a new service and **route its paths** there; everything else still goes to the monolith.
- **Sync data via events/CDC** during the transition; an **anti-corruption layer** translates between models.
- The monolith shrinks until it can be retired — **low risk, incremental, reversible**.

**Q5. What is CQRS and when is it worth the complexity?** ⭐⭐
**CQRS = separate models for writing and reading.**

- **Commands (writes)** go through a validated domain model; **queries (reads)** hit **denormalized read models** built for them.
- **Worth it** when reads and writes differ a lot in shape or scale (e.g. complex search over orders in DynamoDB → stream to **OpenSearch**), or with **event sourcing**.
- **Cost:** **eventual consistency** between models, more infrastructure and sync pipelines. **Overkill for simple CRUD.**

**Q6. How do you prevent cascading failures in microservices?** ⭐⭐⭐
**Stop one failing service from dragging down everything that calls it.**

- **Timeouts** on every call (shorter than the caller's own timeout).
- **Retries with backoff + jitter** and **retry budgets**.
- **Circuit breakers** — stop calling a failing dependency for a while.
- **Bulkheads** — separate pools/limits per dependency.
- **Load shedding**; **queues** to absorb spikes.
- **Graceful degradation** — fallbacks, cached responses.
- Avoid deep synchronous chains; **health checks shouldn't fail because a dependency is down**.

---

## 38. Cost Optimization & FinOps ⭐⭐

> **In simple words:** Cost optimization is **knowing who spends what, cutting waste, and paying less for what you keep** — treating the cloud bill as an engineering responsibility, not just finance's problem (**FinOps**).

**What it is:** Practices and tools to understand, allocate, and optimize cloud spend continuously — engineering owns cost as a non-functional requirement.

**Tools:** Cost Explorer, **AWS Budgets** (alerts/actions), **Cost and Usage Report (CUR 2.0) / Data Exports** + Athena/QuickSight, Cost Anomaly Detection, **Compute Optimizer** (rightsizing EC2/EBS/Lambda/ECS/RDS), Trusted Advisor, **Cost Optimization Hub**, Savings Plans/RI recommendations, cost allocation **tags**, Cost Categories, Billing Conductor, Pricing Calculator.

**Main levers**

1. **Right-size** (Compute Optimizer), turn off non-prod off-hours (Instance Scheduler).
2. **Pricing models:** Savings Plans/RIs for baseline, Spot for flexible.
3. **Modernize:** Graviton, serverless, managed services, gp3, Aurora I/O-Optimized when I/O-heavy.
4. **Storage:** S3 lifecycle/Intelligent-Tiering, delete unattached EBS volumes & old snapshots.
5. **Data transfer:** VPC endpoints vs NAT, keep traffic in-AZ, CloudFront for egress (cheaper than direct), compression.
6. **Architecture:** caching, async/batch, autoscaling, scale to zero.
7. **Governance:** tagging policy, budgets per team, showback/chargeback, unit economics (cost per order/user).

### Interview Questions

**Q1. Your AWS bill grew 40% last month. How do you investigate?** ⭐⭐⭐
**Find where the increase is, then fix it and add guardrails.**

- **Cost Explorer:** group by **service → account → usage type → tags** to pinpoint the jump; **Cost Anomaly Detection**; **CUR in Athena** for resource-level detail.
- **Usual culprits:**
    - **NAT Gateway** data processing; **cross-AZ / cross-region data transfer**.
    - **CloudWatch Logs** ingestion.
    - **Forgotten resources** — dev environments, GPU instances, unattached EBS, idle load balancers.
    - Growth on **On-Demand** without Savings Plan coverage.
    - A misconfigured autoscaler or a **recursive Lambda loop**.
- **Then add guardrails:** budgets, alarms, tagging enforcement.

**Q2. How do you reduce costs by 30% without hurting reliability?** ⭐⭐⭐
**Quick wins → commitments → architecture**, checking SLOs after each change.

- **Quick wins:** delete **waste** (idle/unattached), **right-size** (Compute Optimizer), **gp2 → gp3**, log **retention**, **S3 lifecycle**.
- **Commitments:** **Compute Savings Plans** for the steady baseline (often **20–40%** alone).
- **Architecture:** **Graviton**, **Spot** for stateless/batch/CI, **VPC endpoints** to cut NAT, **caching** to shrink the DB, **turn off non-prod** at nights/weekends (~65% saving there).
- Track **unit cost** (cost per order/request) and confirm **SLOs are unchanged**.

**Q3. How do you implement cost accountability across many teams?** ⭐
**Every dollar must have an owner.**

- **Mandatory tags** (`team`, `service`, `env`, `cost-center`) enforced with **tag policies / SCPs / IaC checks**.
- **Account per team per environment** — the cleanest allocation.
- **Cost Categories**, **per-team budgets** with alerts.
- **Monthly showback** dashboards (CUR + QuickSight).
- Cost in **architecture reviews** and in CI (**Infracost** on Terraform PRs); share commitment savings fairly.

**Q4. What hidden costs do engineers often miss?** ⭐⭐

- **Data transfer:** **inter-AZ** (~$0.01/GB each way), inter-region, internet egress.
- **NAT Gateway** processing; **public IPv4 addresses**.
- **CloudWatch Logs** ingestion and **custom metric cardinality**.
- **KMS requests**; **S3 request costs** for many small objects.
- **Idle provisioned resources** (provisioned concurrency, oversized RDS).
- **Cross-region replication**.
- **GenAI tokens** — long prompts, no caching.

**Q5. How do you control GenAI (Bedrock) costs?** ⭐
**Use the smallest model that's good enough, and send fewer tokens.**

- **Model routing / cascades** — small model first, big model only when needed.
- **Prompt caching** for repeated context; trim prompts and **RAG context** (better retrieval, **reranking**); cap **`max_tokens`**.
- **Batch inference** (~**50% cheaper**) for offline jobs.
- **Provisioned throughput** only for steady, high volume.
- **Response / semantic caching**; **distillation** to smaller models.
- **Application inference profiles** with tags for per-team cost; **budgets/quotas per tenant**.

---

## 39. Migration Strategies (The 7 Rs) ⭐

> **In simple words:** The **7 Rs** are the **options for moving each application to the cloud**, from "turn it off" (**retire**) to "move it as-is" (**rehost**) to "rebuild it cloud-native" (**refactor**).

**The 7 Rs**

1. **Retire** — decommission what's no longer needed.
2. **Retain** — keep on-prem for now (compliance, recent investment, not ready).
3. **Rehost** ("lift and shift") — move VMs as-is (AWS Application Migration Service — MGN).
4. **Relocate** — move at hypervisor level (VMware Cloud on AWS / Elastic VMware Service) without changes.
5. **Repurchase** ("drop and shop") — switch to SaaS (e.g. CRM → Salesforce).
6. **Replatform** ("lift, tinker and shift") — minor optimizations (self-managed DB → RDS, app → Beanstalk/containers).
7. **Refactor / Re-architect** — redesign as cloud-native (microservices, serverless) for agility/scale.

**Migration services:** Migration Hub, Application Discovery Service, **Application Migration Service (MGN)**, **Database Migration Service (DMS)** + Schema Conversion (SCT / DMS Schema Conversion with GenAI), DataSync, Snow Family (legacy, offline transfer), Transfer Family, **AWS Transform** (agentic AI service for mainframe, VMware, .NET modernization — 2025).

**Phases:** Assess (business case, discovery) → Mobilize (landing zone, skills, pilot) → Migrate & Modernize (waves).

### Interview Questions

**Q1. Explain the 7 Rs and when you'd use each.** ⭐⭐
The 7 Rs: **Retire, Retain, Rehost, Relocate, Replatform, Repurchase, Refactor** — usually a **portfolio mix**:

- **Retire:** switch off the **10–20%** of apps nobody uses.
- **Rehost (lift and shift):** most apps, to **exit data centers fast** (deadline-driven).
- **Relocate:** move whole VMware environments as-is (e.g. to VMware on AWS).
- **Replatform:** small changes for quick wins — e.g. self-managed DB → **managed RDS**.
- **Refactor:** rebuild only **strategic, frequently changed** apps where cloud-native benefits justify the effort.
- **Repurchase:** replace commodity apps with **SaaS**.
- **Retain:** keep apps with blockers on-prem for now.

**Q2. Why rehost first and modernize later?** ⭐

- **Why:** **fast** exit from data-center contracts, **lower risk**, quick cost/ops wins, teams **build cloud skills**; modernizing is easier once you're in AWS (data nearby, managed services available).
- **Risk:** **"lift and shift and forget"** — old inefficiencies move to the cloud and **cost more**.
- **So:** plan **modernization waves** explicitly.

**Q3. How do you migrate a large production database with minimal downtime?** ⭐⭐
**Copy everything, keep it in sync, then switch over in a short window.**

- **Full load + CDC** (change data capture) with **AWS DMS**, or native replication (MySQL binlog, PostgreSQL logical replication) into RDS/Aurora.
- **Different engines** (Oracle → PostgreSQL): convert the schema with **DMS Schema Conversion** first, then fix code.
- **Validate** the data (DMS validation) and test the app against the target.
- **Cutover:** stop writes → let CDC catch up → switch connection strings (DNS/secrets) → keep **reverse replication** ready for **rollback**.

**Q4. How do you migrate 500 TB of data to S3?** ⭐
**Do the maths first:** 500 TB over 10 Gbps ≈ **5 days** at full speed — realistically **1–2 weeks**.

- **AWS DataSync** over **Direct Connect** — parallel, **verifies integrity**, incremental.
- **S3 Transfer Acceleration** for widely distributed sources.
- **Physical transfer devices** when bandwidth is limited (Snowball availability has been reduced — check the current offering).
- Finish with **incremental syncs** before cutover.

**Q5. What is AWS Transform?**
**AWS Transform** = **agentic AI** (2025) that automates large **modernization** projects.

- **Mainframe:** analyze and break down **COBOL**, refactor to **Java**.
- **VMware migrations:** network conversion and **wave planning**.
- **.NET Framework → cross-platform .NET** porting, plus custom code transformations.
- Cuts months of manual work; **humans review and approve** the agents' plans.

---

## 40. Shared Responsibility Model ⭐⭐

> **In simple words:** Security is **shared like a rented flat**: AWS secures the **building** (data centers, hardware, network) — "security **of** the cloud"; you secure **what you put inside and how you configure it** (data, IAM, settings) — "security **in** the cloud".

**What it is:** Security and compliance split: **AWS is responsible for security "OF" the cloud** (physical data centers, hardware, network, hypervisor, managed service infrastructure); **the customer is responsible for security "IN" the cloud** (data, IAM, OS patching on EC2, application security, network configuration, encryption choices).

The line shifts by service type:

- **IaaS (EC2):** Customer patches guest OS, configures firewall/SGs, installs agents, manages data.
- **Containers (ECS on EC2 vs Fargate):** Fargate shifts host OS patching to AWS.
- **Managed/abstracted (S3, DynamoDB, Lambda):** AWS manages OS/platform; customer manages data, IAM, encryption settings, code.
- **GenAI (Bedrock):** AWS secures model hosting and infrastructure, doesn't use your data to train models; customer secures prompts, data access, guardrail configuration, agent tool permissions, and output handling.

### Interview Questions

**Q1. Explain the shared responsibility model with examples.** ⭐⭐⭐

- **AWS = security OF the cloud:** facilities, hardware, network, **hypervisor**, managed-service infrastructure.
- **You = security IN the cloud:** **IAM**, data classification and **encryption**, **security groups**, **OS patching on EC2**, application code, logging.
- **Example:** S3 **durability** is AWS's job; a **publicly exposed bucket** is yours.

**Q2. Who patches the OS for RDS? For EC2? For Lambda?** ⭐⭐
**The more managed the service, the more AWS patches.**

- **RDS:** **AWS patches the OS and DB engine**; you pick the **maintenance window** and control **major version upgrades**.
- **EC2:** **you** patch the OS (**SSM Patch Manager** helps).
- **Lambda:** **AWS patches the runtime and OS** (managed runtimes); **you** update your **dependencies** and move off **deprecated runtimes**.

**Q3. Is AWS responsible if data is leaked from a misconfigured S3 bucket?** ⭐⭐
**No — access configuration is the customer's responsibility.**

- AWS gives guardrails — **Block Public Access** (on by default for new buckets), **IAM Access Analyzer**, **Macie**, **Config rules** — but **using them is up to you**.

**Q4. How does the model apply to compliance (e.g. PCI DSS)?**

- AWS provides **compliant infrastructure** (reports in **AWS Artifact**), and many services are **in scope**.
- **You** must still configure your workload to meet the requirements — **encryption, logging, access control, segmentation** — and get your **own assessment**.
- **Inherited controls** reduce your scope but **don't remove it**.

**Q5. What changes with serverless and AI services?**
**AWS takes over more** (no OS/runtime to manage), but **new customer responsibilities** appear:

- **Serverless:** over-privileged **Lambda roles**, **event-data injection**, vulnerable **dependencies**.
- **GenAI:** **prompt injection** defenses, **guardrails**, **permission-aware RAG** (users only retrieve documents they're allowed to see), and **human oversight** of agent actions.

---

## 41. CloudFormation ⭐

> **In simple words:** CloudFormation is **AWS's built-in "infrastructure as code"**: you describe the resources you want in a YAML/JSON file (a template), and AWS **creates, updates or rolls them back together** as one unit (a stack).

**What it is:** AWS-native **Infrastructure as Code** — declarative JSON/YAML templates defining resources; CloudFormation provisions them as **stacks**, managing dependencies, ordering, updates and rollbacks.

**Key concepts**

- **Template sections:** Parameters, Mappings, Conditions, Resources (only required section), Outputs, Transform (SAM/macros).
- **Intrinsic functions:** `!Ref`, `!GetAtt`, `!Sub`, `!Join`, `!If`, `!ImportValue`, `!FindInMap`.
- **Change sets:** Preview changes before applying (watch for **Replacement: True**).
- **Rollback:** Automatic on failure; rollback triggers (CloudWatch alarms); `--disable-rollback` for debugging.
- **Drift detection:** Detect manual changes.
- **Stack policies, DeletionPolicy (`Retain`, `Snapshot`), UpdateReplacePolicy**, termination protection.
- **Nested stacks** (reuse), **cross-stack references** (exports/imports), **StackSets** (deploy across accounts/regions — e.g. org baselines).
- **Custom resources** (Lambda-backed) and the **CloudFormation Registry** (resource types, modules, **hooks** for proactive compliance checks), Guard (policy-as-code).
- **IaC generator:** generate templates from existing resources; resource import.

**Terms**

| Term | Short description |
|---|---|
| **IaC** | **Infrastructure as Code** — defining infrastructure (VPCs, servers, databases, IAM) in **code files** in Git instead of clicking in the console. Tools: Terraform/OpenTofu, CloudFormation, AWS CDK, SAM, Pulumi. Gives repeatable environments, code review, history, drift detection and automated deploys via CI/CD. |

### Interview Questions

**Q1. What is a change set and why use it in production?** ⭐
A **change set** = a **preview** of what the deployment will do, before it does it.

- Shows what will be **added, modified or removed** — and whether a change needs **replacement** (e.g. changing an RDS identifier or a DynamoDB key schema **deletes and recreates** the resource → **data loss**).
- Review change sets in the pipeline (**manual approval for prod**, or automated checks that block replacement of stateful resources) to avoid destructive surprises.

**Q2. How do you protect stateful resources like databases in CloudFormation?** ⭐

- **`DeletionPolicy: Retain` or `Snapshot`** and **`UpdateReplacePolicy: Retain/Snapshot`**.
- **Stack termination protection**.
- **Stack policies** that deny updates/replacement of specific resources.
- Keep **stateful resources in separate stacks** from frequently changing stateless ones.
- **Review change sets** before every production deploy.

**Q3. A stack is stuck in `UPDATE_ROLLBACK_FAILED`. What do you do?**

1. **Find the root cause** in the **stack events** — often a resource **changed or deleted outside CloudFormation**, or a missing IAM permission.
2. **Fix it manually.**
3. Run **`ContinueUpdateRollback`**, optionally **skipping** resources that can't roll back (`--resources-to-skip`), and reconcile them later.
- **Prevent it:** **drift detection** and **no manual changes** (enforce with permissions/SCPs).

**Q4. Cross-stack references vs nested stacks vs SSM parameters?**

- **Exports/imports:** share outputs between stacks — but **tight coupling**: you can't change or delete an export while someone imports it.
- **Nested stacks:** reusable components deployed **as one unit** with one lifecycle.
- **SSM parameters:** **loosest coupling** — the producer writes a value, consumers read it at deploy time; no lock-in, but no dependency tracking.
- **Prefer SSM** for values shared **across teams**.

**Q5. How do you deploy the same baseline to 200 accounts?**
Use **StackSets** with **service-managed permissions** (integrated with **Organizations**).

- **Target OUs**; **auto-deploy to new accounts** that join.
- Set **region concurrency** and **failure tolerance**.
- Alternatives: **Control Tower customizations** or **AFT** (Terraform).

**Q6. CloudFormation vs Terraform?** ⭐⭐

- **CloudFormation:** **AWS-native**, **managed state** (nothing to store or lock), **automatic rollback** on failure, early support for new AWS features, StackSets, **free**.
- **Terraform:** **multi-cloud and SaaS providers** (Datadog, GitHub, Cloudflare), concise **HCL**, large module ecosystem, clear **`plan`** output — but **you manage state and locking**, and there's **no automatic rollback**.
- **Choose by** org standards and whether you need **multiple providers**.

---

## 42. AWS CDK ⭐

> **In simple words:** CDK lets you **write infrastructure in a real programming language** (TypeScript, Python…), with loops, functions and reusable building blocks — and turns it into CloudFormation for you.

**What it is:** **Cloud Development Kit** — define infrastructure in general-purpose languages (TypeScript, Python, Java, C#, Go). CDK **synthesizes** CloudFormation templates and deploys them.

**Key concepts**

- **Constructs:** Building blocks. **L1** (`Cfn*` — 1:1 CloudFormation resources), **L2** (curated, sensible defaults, helper methods like `bucket.grantRead(fn)`), **L3 / patterns** (multi-resource patterns, e.g. `ApplicationLoadBalancedFargateService`).
- **App → Stacks → Constructs** tree; **Stages** for environments.
- **Bootstrapping:** `cdk bootstrap` creates S3/ECR assets and deployment roles per account/region.
- **Commands:** `cdk synth`, `cdk diff`, `cdk deploy`, `cdk watch`/hotswap (dev only).
- **CDK Pipelines:** Self-mutating CI/CD pipeline construct.
- **Aspects:** Visit all constructs to apply/validate rules (e.g. enforce encryption, tags), **cdk-nag** for compliance checks.
- **Testing:** Fine-grained assertions (`Template.fromStack().hasResourceProperties`) and snapshot tests.
- **CDK for Terraform (CDKTF)** — deprecated in 2025; Construct Hub for sharing libraries. Refactor support for logical ID changes (2025).

### Interview Questions

**Q1. What are L1, L2, L3 constructs?** ⭐⭐
Three levels of **building blocks**, from raw to ready-made:

- **L1** (`CfnBucket`): a **1:1 mapping to CloudFormation** — full control, no defaults.
- **L2** (`s3.Bucket`): **friendly APIs with secure defaults** and helpers — e.g. **`grantRead()` writes least-privilege IAM** for you.
- **L3 (patterns):** a **whole architecture** in one construct (e.g. ALB + Fargate service + logging).
- **Escape hatches** (`node.defaultChild`) let you drop to L1 for properties L2 doesn't expose.

**Q2. What are the benefits and risks of CDK over raw CloudFormation/Terraform?** ⭐
**Benefits:**

- A **real programming language** — loops, types, IDE autocomplete, refactoring.
- **Reusable abstractions** shared as libraries; less boilerplate.
- **Least-privilege IAM via grants**; **unit tests**.

**Risks:**

- Abstractions **hide what gets created** → always review **`cdk diff`**.
- Renaming/moving constructs changes **logical IDs** → resources get **replaced**.
- Calling APIs at synth time makes builds **non-reproducible**.
- Teams can **over-engineer** abstractions.

**Q3. How do you prevent accidental resource replacement when refactoring CDK code?**
**Why it happens:** logical IDs come from the **construct path** — move or rename a construct and CloudFormation **deletes and recreates** the resource.

- **`cdk diff` in CI** — **fail on replacement** of stateful resources.
- **`overrideLogicalId`** to keep the old ID.
- **`RemovalPolicy.RETAIN`** on stateful resources.
- Newer **`cdk refactor`** support maps old → new IDs.

**Q4. How do you enforce security standards across all CDK apps?**
**Make the secure way the easy way, then enforce it automatically.**

- An **internal construct library** with secure defaults (encrypted, private, logging) — e.g. `MyCompanyBucket`.
- **Aspects** that check or fix every construct (fail synth if a bucket isn't encrypted; add tags and **permission boundaries**).
- **cdk-nag** rule packs (AWS Solutions, HIPAA, NIST) in CI.
- **CloudFormation Guard / Hooks** for server-side enforcement.

**Q5. How do you structure CDK for multiple environments and accounts?** ⭐

- **One CDK app with Stages** (Dev, Staging, Prod), each creating the **same stacks** with environment-specific settings (account/region, sizes).
- Deploy with **CDK Pipelines** or **GitHub Actions + OIDC** into **separate accounts**, via cross-account deploy roles trusted at bootstrap (`--trust`).
- Keep config in **typed objects**; **commit `cdk.context.json`** so deploys are reproducible.

---

## 43. AWS SAM

> **In simple words:** SAM is **CloudFormation with shortcuts for serverless apps** (Lambda, API Gateway, DynamoDB), plus a CLI to **build, test locally and deploy** them easily.

**What it is:** **Serverless Application Model** — an extension of CloudFormation (`Transform: AWS::Serverless-2016-10-31`) with shorthand resource types for serverless apps, plus the **SAM CLI** for local development, testing and deployment.

**Key concepts:** `AWS::Serverless::Function`, `::Api`, `::HttpApi`, `::SimpleTable`, `::StateMachine`, `::LayerVersion`, `::Connector` (generates IAM permissions between resources); policy templates (`DynamoDBCrudPolicy`); `sam build`, `sam local invoke`/`start-api` (Docker-based emulation), `sam deploy --guided`, `sam sync --watch` (fast cloud dev), `sam logs`, `sam pipeline init`; built-in **gradual deployments** (`DeploymentPreference: Canary10Percent5Minutes`) via CodeDeploy with alarms and pre/post traffic hooks.

### Interview Questions

**Q1. SAM vs CDK vs Serverless Framework?** ⭐

- **SAM:** CloudFormation-native YAML with **serverless shortcuts**, good **local testing**, easy to learn — best for **Lambda-centric apps**.
- **CDK:** a **general-purpose language** — better for **complex infrastructure** and reusable abstractions (can still use SAM CLI for local testing).
- **Serverless Framework:** **multi-cloud**, plugin ecosystem — but **v4 needs a paid license** for larger orgs.
- **Choose by** team language preference and infrastructure complexity.

**Q2. How do you do canary deployments of Lambda with SAM?**

- Set **`AutoPublishAlias: live`** and a **`DeploymentPreference`** (e.g. **`Canary10Percent5Minutes`** or `Linear10PercentEvery1Minute`).
- Attach **CloudWatch `Alarms`** and optional **`PreTraffic` / `PostTraffic`** test hooks.
- **CodeDeploy** shifts the alias's traffic between versions and **rolls back automatically** if an alarm fires.

**Q3. How do you test Lambda functions locally with SAM, and what are the limitations?**

- **`sam local invoke`** with sample events (`sam local generate-event`).
- **`sam local start-api`** emulates API Gateway; **`sam local start-lambda`** for SDK-based tests; attach an IDE debugger.
- **Limitations:** emulation isn't exact — **IAM, VPC, event-source behavior and service integrations aren't emulated**.
- **So:** unit tests with mocks + **integration tests against real AWS** in an ephemeral stack (`sam sync` to a dev stack).

**Q4. What are SAM Connectors?**
**Connectors** = you declare "**this function reads/writes this table**", and SAM **generates the least-privilege IAM policies** (and resource policies) for you — less error-prone than hand-written policies.

**Q5. How does `sam sync` speed up development?**

- For **code-only changes**, it **skips full CloudFormation deploys** and updates Lambda code, Step Functions definitions and API definitions **directly through service APIs**.
- **`--watch`** syncs every time you save a file.
- **Dev stacks only** — production always goes through proper CloudFormation deployments.

---

## 44. CodePipeline, CodeBuild, CodeDeploy ⭐

> **In simple words:** AWS's own **CI/CD tools**: **CodePipeline** = the assembly line (stages), **CodeBuild** = builds and tests the code, **CodeDeploy** = rolls new versions out safely (blue/green, canary) with automatic rollback.

**What they are:**

- **CodePipeline:** Managed CI/CD orchestration — stages (Source → Build → Test → Deploy) with actions; V2 pipelines support triggers on git tags/branches/file paths, variables, stage-level conditions and automatic rollback.
- **CodeBuild:** Managed build service running `buildspec.yml` in containers (or Lambda compute, reserved fleets, GPU); pay per build minute; can act as **self-hosted GitHub Actions runners**.
- **CodeDeploy:** Automated deployments to EC2/on-prem, Lambda, and ECS with in-place or **blue/green**, traffic shifting (canary/linear/all-at-once), lifecycle hooks (`appspec.yml`), and alarm-based automatic rollback.
- (CodeCommit was closed to new customers in 2024 — use GitHub/GitLab/Bitbucket via CodeConnections. CodeArtifact provides package repositories — npm, PyPI, Maven.)

**Terms**

| Term | Short description |
|---|---|
| **Blue-green deployment** | Two identical environments: *blue* runs the current version, *green* gets the new one. Test green, then **switch all traffic** to it (load balancer, DNS, or CodeDeploy/ECS); rollback = switch back. Near-zero downtime, but double capacity during the switch, and database schema changes must work with both versions. |

### Interview Questions

**Q1. Design a CI/CD pipeline for a containerized microservice on ECS.** ⭐⭐
**Build once, scan, then promote the same image through environments with safe rollout.**

- **Source:** GitHub via **CodeConnections**.
- **CodeBuild:** lint, unit tests, **SAST**, build the image, **scan** (Inspector/Trivy), push to **ECR** tagged with the **commit SHA**, generate an **SBOM**.
- **Deploy to Dev** (CloudFormation/CDK) → **integration tests** → **Staging** → **approval** (automated or manual).
- **Prod:** **CodeDeploy ECS blue/green** with **canary traffic shifting** and **CloudWatch alarm rollback**.
- **Cross-account deploy roles** per environment; artifacts encrypted with **KMS**. (GitHub Actions + OIDC is a common equivalent.)

**Q2. How does CodeDeploy blue/green for ECS work?** ⭐

1. Creates a **green task set** with the new task definition, registered to a **second target group**.
2. Optionally sends a **test listener** to green for validation hooks (**`BeforeAllowTraffic`**).
3. **Shifts production traffic** — **canary** (e.g. 10% for 5 min), **linear**, or all at once.
4. **Watches CloudWatch alarms** — on trouble, **routes traffic back to blue** (rollback).
5. After a wait period, **terminates the old (blue) task set**.

**Q3. CodeDeploy lifecycle hooks for EC2?**
Hooks run in order, with scripts defined in **`appspec.yml`**:

- **`ApplicationStop` → `DownloadBundle` → `BeforeInstall` → `Install` → `AfterInstall` → `ApplicationStart` → `ValidateService`.**
- With a load balancer, also **`BeforeBlockTraffic` / `BlockTraffic` / `AfterBlockTraffic`** and **`BeforeAllowTraffic` / `AllowTraffic` / `AfterAllowTraffic`**.
- Scripts stop services, run **migrations** and **validate health**.

**Q4. How do you deploy across multiple AWS accounts securely from a central pipeline?** ⭐
**The pipeline "borrows" a narrowly scoped role in each target account — no stored keys.**

- The pipeline runs in a **tooling/CI account**.
- Each target account has a **deploy role** that **trusts the pipeline's role** (with conditions).
- The **artifact bucket and KMS key policies** let target-account roles read artifacts.
- The CloudFormation action assumes the target role and uses a **CloudFormation execution role** scoped to what that stack needs.

**Q5. How do you speed up slow CodeBuild builds?**

- **Caching:** local **Docker layer cache**, **S3 cache** for dependencies.
- **Bigger compute** or **ARM/Graviton** builds.
- **Parallel tests** (batch builds / build matrix).
- **Pre-baked build images** with dependencies, stored in ECR.
- **Reserved capacity fleets** to skip provisioning time.
- In monorepos, **build only what changed**.

---

# PART 2 — AI / GENERATIVE AI ON AWS

---

## 45. Amazon Bedrock ⭐⭐⭐

> **In simple words:** Bedrock is a **one-stop shop for AI models**: call Claude, Llama, Nova and many others **through one AWS API**, without running GPUs, while your data stays inside AWS's security controls.

**What it is:** Fully managed, serverless service to build GenAI applications using **foundation models (FMs)** from many providers — Anthropic (Claude), Amazon (Nova, Titan), Meta (Llama), Mistral, Cohere, AI21, DeepSeek, Qwen, OpenAI open-weight models, Stability AI, and more — through a single API, without managing infrastructure.

**Purpose:** Access state-of-the-art models securely inside your AWS account boundary (data isn't used to train models, stays in region unless you opt into cross-region inference, private connectivity via PrivateLink), with built-in tools for RAG, agents, guardrails, evaluation, and customization.

**Key concepts**

- **APIs:** `InvokeModel` (model-specific payloads), **`Converse` / `ConverseStream`** (unified, model-agnostic chat API with tool use, system prompts, multimodal input — preferred), streaming responses, OpenAI-compatible endpoints for some models, Bedrock API keys for quick starts (IAM SigV4 preferred).
- **Inference options:**
    - *On-demand* — pay per input/output token.
    - *Cross-region inference profiles* (geo, e.g. `us.`/`eu.` prefixes, and *global*) — route requests across regions for higher throughput/resilience.
    - *Provisioned Throughput* — reserved model units for consistent high volume (required for some custom models).
    - *Batch inference* — async jobs from S3, ~50% cheaper.
    - *Service tiers* (Priority / Standard / Flex) — trade latency priority vs price.
- **Prompt caching:** Cache long, repeated prompt prefixes (system prompts, documents, tool definitions) → lower latency and cost on cache hits.
- **Intelligent Prompt Routing:** Routes requests between models in a family (e.g. smaller vs larger) based on predicted quality/cost.
- **Model customization:** Fine-tuning (labeled data), continued pre-training (unlabeled domain data), **reinforcement fine-tuning**, **distillation**, **Custom Model Import** (bring your own open-weight model weights), Bedrock Marketplace (100+ specialized models on managed endpoints).
- **Tool use (function calling):** Model returns structured tool calls, your code executes and returns results.
- **Security:** IAM (model-level permissions, `bedrock:InvokeModel` on specific model ARNs), VPC endpoints, KMS encryption of customizations/logs, CloudTrail, **model invocation logging** to S3/CloudWatch, no data used for training.
- **Ecosystem:** Knowledge Bases, Agents, AgentCore, Guardrails, Evaluations, Prompt Management, Flows, Data Automation (multimodal document/video/audio extraction — IDP).

**Uses:** Chatbots & assistants, RAG over enterprise documents, summarization, content generation, code generation, document processing (IDP), classification/extraction, agentic workflows, multimodal (image/video understanding & generation).

### Interview Questions

**Q1. Why use Bedrock instead of calling a model provider's API directly or self-hosting?** ⭐⭐⭐
**Enterprise controls + model choice + no GPUs to run.**

- **Data stays within AWS** with enterprise security — **IAM, PrivateLink, KMS, CloudTrail**, and **no training on your data**.
- **One API for many models** — easy switching and A/B testing.
- **Consolidated billing** and existing AWS commitments.
- Built-in **RAG, agents, guardrails, evaluations**; **no GPU infrastructure**.
- **Self-hosting** (SageMaker/EKS + vLLM) makes sense for open-weight models at **very high steady volume**, special latency/customization needs, or full control; **direct provider APIs** may get the newest features first.
- Interviewers want to hear this **trade-off**.

**Q2. `InvokeModel` vs `Converse` API?** ⭐

- **`InvokeModel`:** a **model-specific request body** — switching models means rewriting payloads.
- **`Converse`:** **one uniform message format** for all supported models (roles, text/image/document content, system prompt, **`toolConfig`** for tool use, inference settings) — **switching models = changing the model ID**.
- **`ConverseStream`** streams tokens for better perceived latency.
- Use `InvokeModel` only for model-specific features not yet in Converse.

**Q3. You're getting `ThrottlingException` from Bedrock in production. How do you fix it?** ⭐⭐
You're hitting **per-model quotas** (tokens/requests per minute) — spread load, smooth it, and use fewer tokens.

- Check **service quotas** and request increases.
- **Cross-region inference profiles** (geo or global) spread load across regions.
- **Retries with exponential backoff + jitter**.
- **Queue** non-interactive work (SQS); **batch inference** for offline jobs.
- **Fewer tokens:** **prompt caching**, shorter context, lower `max_tokens`.
- **Provisioned Throughput** or a priority tier for guaranteed capacity.
- **Fallback model** if the primary is throttled.

**Q4. How do you choose a model for a use case?** ⭐⭐
**Test candidates on your own data, then pick the smallest model that's good enough.**

- **Requirements:** quality on *your* task, **latency** (time to first token, tokens/sec), **cost per request**, **context window**, modality (vision, documents), **tool-use reliability**, language, **data residency**.
- Build an **evaluation dataset** from real examples; compare candidates with **Bedrock Evaluations** (automatic metrics + **LLM-as-judge** + human review).
- Often use **model routing**: small fast model for simple requests, frontier model for hard reasoning.

**Q5. How do you secure a Bedrock-based application?** ⭐⭐

- **Access control:** **least-privilege IAM** limited to approved model IDs (plus **SCPs** denying unapproved models); **PrivateLink** endpoints.
- **Logging:** **invocation logging** (careful with PII) and **CloudTrail**.
- **Guardrails** for input/output filtering and **PII redaction**.
- **Prompt-injection defense:** separate system instructions from untrusted content; never let model output **directly trigger privileged actions**; **validate tool arguments**; **human approval** for destructive actions.
- **Permission-aware RAG** (metadata filters per user); **KMS** encryption; **rate limits per tenant**; **encode output** before rendering (XSS).

**Q6. What is prompt caching and when does it help?** ⭐
**Prompt caching** = mark the **unchanging start of a prompt** so the model **doesn't re-process it** every time.

- Cache things like the **system prompt, long documents, few-shot examples, tool definitions**.
- Requests with the **identical prefix** within the cache TTL (~5 minutes, refreshed on use) **reuse the processed state** → **much cheaper input tokens** and **faster time to first token**.
- Helps **multi-turn chat**, **agents with many tools**, **Q&A over the same document**.
- Put **stable content first**, the **variable part (user question) last**.

**Q7. Fine-tuning vs RAG vs prompt engineering — when do you use each?** ⭐⭐⭐
**Try them in this order: prompt → RAG → fine-tuning.**

- **Prompt engineering first:** cheapest and fastest (instructions, few-shot examples, structured output).
- **RAG** when the model needs **knowledge** that's private, large or **changes often** — answers are **grounded with citations**, data updates need no retraining, and **access control** happens at retrieval.
- **Fine-tuning / distillation** to change **behavior, style or format** consistently, teach domain tasks, or make a **smaller model match a bigger one** for cost/latency.
- Fine-tuning is **bad for frequently changing facts**. Often combined: **RAG + a fine-tuned smaller model**.

---

## 46. Bedrock Knowledge Bases (Managed RAG) ⭐⭐⭐

> **In simple words:** Knowledge Bases is **RAG as a managed service**: it reads your documents, splits and indexes them, and when a user asks a question it **finds the relevant pieces and gives them to the model**, so answers come from *your* data, with citations.

**What it is:** Fully managed **Retrieval-Augmented Generation** — connects FMs to your data sources, handling ingestion, parsing, chunking, embedding, vector storage, retrieval, and prompt augmentation with citations.

**Key concepts**

- **Data sources:** S3, web crawler, Confluence, SharePoint, Salesforce, custom connectors (direct ingestion API); sync jobs for incremental updates.
- **Parsing:** Default text parsing, **foundation-model parsing** or **Bedrock Data Automation** for complex PDFs (tables, figures, images).
- **Chunking strategies:** Fixed-size (with overlap), **hierarchical** (parent/child — retrieve small chunks, return larger parent context), **semantic** (split by meaning), none (one doc per chunk), or **custom Lambda** chunking (e.g. LangChain/LlamaIndex splitters).
- **Embedding models:** Titan Text Embeddings V2, Cohere Embed, Nova Multimodal Embeddings; dimensions & binary embeddings to save cost.
- **Vector stores:** OpenSearch Serverless (default quick create), OpenSearch managed clusters, Aurora PostgreSQL (pgvector), **S3 Vectors**, Neptune Analytics (**GraphRAG**), Pinecone, Redis Enterprise, MongoDB Atlas.
- **APIs:** `Retrieve` (get chunks — you build the prompt) vs `RetrieveAndGenerate` (managed end-to-end with citations and session context).
- **Retrieval features:** Hybrid search (semantic + keyword), **metadata filtering** (e.g. by department, date, tenant), **reranking** models, query decomposition/reformulation, number of results.
- **Structured data retrieval:** Natural language → SQL against Redshift / Glue catalog.
- **Multimodal retrieval:** images/audio/video content.

**Uses:** Internal knowledge assistants (HR, IT, policies), customer support bots, document Q&A with citations, agent knowledge.

### Interview Questions

**Q1. Explain the RAG pipeline end to end.** ⭐⭐⭐
**Two halves: prepare the documents (offline), then answer questions with them (online).**

- **Ingestion (offline):** load documents → **parse** (text, tables, OCR) → **chunk** → **embed** each chunk → store **vectors + text + metadata** in a **vector index**.
- **Query (online):** user question → (optional **query rewrite**) → embed the question → **similarity / hybrid search** with **metadata filters** → **rerank** the top-k → build the prompt (instructions + retrieved chunks) → LLM answers **with citations** → **guardrails / grounding check** → response.
- **Knowledge Bases manages both halves.**

**Q2. How do you choose a chunking strategy?** ⭐⭐
**Match chunks to how your documents are structured, then measure.**

- **Fixed-size with overlap** (~300–500 tokens, 10–20% overlap): a solid **baseline**.
- **Hierarchical:** retrieve a small precise **child**, send the larger **parent** for context.
- **Semantic:** splits long prose where the **topic changes**.
- **Custom:** split structured docs by **headings/sections**, keep **tables intact**, add **section titles/metadata** to chunks.
- **Evaluate** with a retrieval test set (**recall@k, MRR**) instead of guessing.

**Q3. RAG answers are poor or hallucinated. How do you debug and improve?** ⭐⭐⭐
**First find out: is it a *retrieval* problem or a *generation* problem?** Log the retrieved chunks and measure context recall/precision.

- **Retrieval fixes:** better **parsing** (tables/PDFs), better **chunking**, **hybrid search**, **metadata filters**, **query rewriting**, larger top-k + **reranker**, better **embedding model**, add titles to chunks.
- **Generation fixes:** stricter instructions ("**answer only from the context; otherwise say 'I don't know'**"), **require citations**, **contextual grounding check** in Guardrails, a stronger model.
- **Measure** with **Bedrock RAG evaluation** (faithfulness, correctness, context relevance) on a **golden dataset**, and iterate.

**Q4. How do you enforce document-level permissions in RAG?** ⭐⭐
**Filter at retrieval time — never trust the model to "keep secrets".**

- At ingestion, store **ACL metadata** on each chunk (department, tenant ID, allowed groups).
- At query time, get the user's entitlements from their **authenticated identity (server-side, never from the prompt)** and apply **metadata filters** in the `Retrieve` call — unauthorized chunks are **never retrieved**.
- **Multi-tenant:** consider a **separate index/KB per tenant** for stronger isolation.

**Q5. Which vector store would you choose and why?** ⭐

- **OpenSearch (Serverless/managed):** **low-latency hybrid search**, filtering, high QPS — the **production default**.
- **Aurora pgvector:** data already in Postgres, need joins/transactions, **moderate scale**.
- **S3 Vectors:** **very large, cost-sensitive** collections where higher latency is fine, or for tiering cold vectors.
- **Neptune Analytics:** **GraphRAG** when relationships between entities matter.
- **Pinecone / MongoDB / Redis:** existing company standards.
- **Weigh:** cost at scale, **latency SLO**, filtering needs, operational effort.

**Q6. What is GraphRAG and when does it help?**
**GraphRAG** = build a **knowledge graph** (entities and relationships) from the documents and combine **graph traversal with vector search**.

- Helps **multi-hop / relationship questions** ("Which suppliers of products affected by recall X also supply our EU plants?") and **summaries across many documents**, where plain chunk similarity misses connections.
- Supported in **Bedrock Knowledge Bases with Neptune Analytics**.

**Q7. How do you keep the knowledge base fresh?** ⭐

- **Sync jobs** on a schedule or on events (**S3 event → EventBridge → Lambda `StartIngestionJob`**) — **incremental**: only changed/deleted documents are re-embedded.
- **Direct ingestion APIs** for real-time updates.
- **`last_updated` metadata** to prefer recent documents.
- **Remove deleted documents promptly** (compliance, right to be forgotten).

---

## 47. Bedrock Agents ⭐⭐

> **In simple words:** A Bedrock Agent is an **AI assistant that can take actions**: it understands the request, **plans steps**, **calls your APIs** and searches your knowledge bases, then replies — configured rather than coded.

**What it is:** Managed capability to build **agents** that use an FM to reason, plan multi-step tasks, call APIs (**action groups**), query Knowledge Bases, and maintain conversation context — configured rather than coded.

**Key concepts**

- **Instructions:** Natural-language role and behavior.
- **Action groups:** Tools defined via OpenAPI schema or function details, executed by a Lambda function (or **return of control** to your application).
- **Knowledge base association** for RAG.
- **Orchestration:** ReAct-style reasoning loop (or custom orchestration via Lambda); trace for each step (rationale, tool calls, observations).
- **Memory:** Session state and long-term summarized memory across sessions.
- **Code interpreter:** Run generated code in a sandbox.
- **User confirmation** before executing actions.
- **Multi-agent collaboration:** Supervisor agent routes/coordinates specialist sub-agents.
- **Aliases & versions** for deployment; guardrails attachable.

**Note:** For new, production-grade agent platforms AWS increasingly steers toward **AgentCore** (framework-agnostic runtime) — Bedrock Agents remains the low-code, fully managed option.

### Interview Questions

**Q1. How does a Bedrock agent process a request?** ⭐⭐
**Think → act → observe → repeat**, until it can answer.

- **Pre-processing** (optional): validate/classify the input.
- **Orchestration loop:** the model reads its instructions, the conversation, available **actions** and **KBs**, and decides the next step — **call an action, query a KB, ask the user, or answer**.
- The agent **runs the tool** (Lambda or **return of control**), feeds the **result back**, and repeats.
- **Post-processing** (optional); **traces** show every reasoning step for debugging.

**Q2. What is "return of control" and why use it?** ⭐
**Return of control** = the agent **doesn't call the tool itself**; it hands the chosen action and parameters **back to your application**, which runs it and returns the result.

- **Use it when** actions need the **user's session credentials**, run **outside AWS**, take a long time, or need **human confirmation** in your UI first.

**Q3. How do you prevent an agent from taking harmful or unintended actions?** ⭐⭐
**Treat the model's output as untrusted input, and limit what it can do.**

- **Least-privilege Lambda roles** per action group; offer **only the actions needed**.
- **Validate every tool parameter server-side**.
- **User confirmation** for state-changing actions; make actions **idempotent and reversible**.
- **Authorize with the end user's identity**, not the agent's broad role.
- **Guardrails** against prompt attacks; **rate limits**; full **tracing and audit**.

**Q4. When would you use multi-agent collaboration?** ⭐
When one agent has **too many tools or too broad a job** — tool-selection accuracy drops.

- A **supervisor agent** routes to **specialists** (billing, technical support, orders), each with focused instructions, tools and KBs.
- **Costs:** more **latency and tokens**, harder debugging.
- **Start with one agent**; split only when accuracy suffers.

**Q5. Bedrock Agents vs building your own agent with Strands/LangGraph on AgentCore?** ⭐

- **Bedrock Agents:** **fastest to build**, low-code, **fully managed** — good for standard tool-calling assistants.
- **Custom framework (Strands/LangGraph) + AgentCore:** **full control** over orchestration, custom memory, **any model**, complex multi-agent graphs, portability, richer testing — but **more code**.
- **Choose by** how complex the flow is and how much control you need.

---

## 48. Bedrock AgentCore ⭐

> **In simple words:** AgentCore is the **production toolkit for AI agents**: a safe place to run them (isolated per user), memory, secure logins to other tools, a tool gateway, and monitoring — for agents built with **any framework and any model**.

**What it is:** A set of modular, enterprise-grade services (GA October 2025) to **deploy and operate AI agents securely at scale**, working with **any framework** (Strands, LangGraph, CrewAI, LlamaIndex, OpenAI Agents SDK...) and **any model** (Bedrock or not).

**Components**
| Service | Purpose |
|---|---|
| **Runtime** | Serverless hosting for agents and MCP servers with **per-session microVM isolation**, long-running sessions (up to 8 hours), streaming, multimodal payloads, consumption-based pricing |
| **Memory** | Short-term (session events) and long-term memory (extracted facts, user preferences, summaries) with configurable strategies |
| **Gateway** | Converts APIs, Lambda functions, OpenAPI/Smithy specs and existing MCP servers into **MCP-compatible tools**; semantic tool search; handles auth to targets |
| **Identity** | Agent identity & credential management — inbound auth (who can invoke the agent; IdP integration) and outbound auth (OAuth tokens/API keys to call third-party tools on behalf of users) with a token vault |
| **Code Interpreter** | Sandboxed code execution for agents |
| **Browser** | Managed, isolated cloud browser for web-navigating agents |
| **Observability** | OpenTelemetry-based traces, metrics, dashboards in CloudWatch for agent steps, tool calls, token usage |
| **Policy** (preview) | Deterministic Cedar-based controls over which tools/actions agents may perform, evaluated in the Gateway outside the model |
| **Evaluations** (preview) | Continuous quality evaluation of agent behavior (correctness, helpfulness, tool selection) |

### Interview Questions

**Q1. What problem does AgentCore solve?** ⭐⭐
**Building a demo agent is easy; running it safely for thousands of users is hard.**

- Production needs **session isolation**, **long-running execution**, **memory**, **identity and delegated auth** to tools, **tool discovery**, **observability**, governance and **scaling**.
- Teams were building this plumbing themselves.
- AgentCore offers it as **managed, mix-and-match services**, while you keep your **framework and model** choice.

**Q2. Why is session isolation important for agents, and how does AgentCore Runtime provide it?** ⭐

- **Why:** agents run code, browse, and hold **user data and credentials in memory** — sharing a process between users risks **data leaking across sessions** and **cross-tenant attacks via prompt injection**.
- **How:** **AgentCore Runtime** runs **each session in its own dedicated microVM** (isolated CPU, memory, file system), **wiped at session end** — like Lambda's **Firecracker** model, but for long-lived sessions.

**Q3. What is AgentCore Gateway and how does it relate to MCP?** ⭐
**Gateway turns your existing APIs into tools agents can use — through MCP.**

- Register targets — **Lambda**, **REST APIs via OpenAPI**, Smithy models, SaaS, existing **MCP servers** — and Gateway exposes them as **one MCP endpoint**.
- Handles **protocol translation** and **authentication to each target** (via AgentCore Identity).
- **Semantic tool search** picks the relevant few out of hundreds → smaller prompts, fewer wrong tool choices.
- **"MCP-enable" enterprise APIs** without rewriting them.

**Q4. How do agents call third-party APIs on behalf of a user securely?** ⭐
Use **AgentCore Identity** — the agent acts **with the user's delegated permission**, not a super-user key.

- The user logs in to your app (**inbound auth** via your IdP).
- When the agent needs, say, the user's **Google Calendar or Salesforce**, Identity runs the **OAuth flow** (user consent) and keeps tokens in a **secure token vault** scoped to **agent + user**.
- The agent fetches **short-lived tokens** at call time — **no long-lived secrets** in the agent.

**Q5. How would you deploy a LangGraph or Strands agent to production on AWS?** ⭐
**Package → run on AgentCore Runtime → add memory, tools, identity, observability, guardrails → release safely.**

- **Containerize** (or use the starter toolkit) with an entrypoint; deploy to **AgentCore Runtime** with an IAM execution role and **inbound auth** (Cognito/OIDC).
- **Memory** for conversation history and long-term preferences.
- **Gateway** for enterprise tools; **Identity** for outbound credentials.
- **Observability** (OTel traces → CloudWatch); **Guardrails** on model calls; **Policy** on tool access.
- **CI/CD:** versioned endpoints, **evaluation suites as release gates**, **canary** traffic between versions.

**Q6. How do you observe and debug agents in production?**
**Trace every step and measure outcomes, not just errors.**

- **Trace** model calls (tokens, latency), **tool calls** (inputs/outputs), retries and errors — **OpenTelemetry GenAI conventions** → AgentCore Observability / CloudWatch.
- Log reasoning traces with **PII redaction**.
- **Metrics:** **task success rate**, tool error rate, **steps per task**, **cost per session**.
- **User feedback**; **offline evaluation** on recorded sessions.
- **Alert on anomalies** — loops, runaway token usage.

---

## 49. Bedrock Guardrails ⭐⭐

> **In simple words:** Guardrails are **safety filters around the AI model**: they check what users send in and what the model sends back — blocking harmful topics, prompt attacks, hiding personal data, and catching made-up answers.

**What it is:** Configurable safeguards applied to model **inputs and outputs** to implement responsible AI policies — usable with any Bedrock model, Agents, Knowledge Bases, and via the standalone **`ApplyGuardrail` API** for any model (including self-hosted or third-party).

**Policies**

- **Content filters:** Hate, insults, sexual, violence, misconduct, and **prompt attacks** (jailbreaks, prompt injection) with configurable strengths; text and image.
- **Denied topics:** Natural-language topic definitions to block (e.g. "investment advice").
- **Word filters:** Profanity and custom word lists.
- **Sensitive information filters:** Detect PII types (email, SSN, credit card...) and custom regex → **block or mask/anonymize**.
- **Contextual grounding checks:** Score response **grounding** (supported by the source) and **relevance** (answers the query) — reduces hallucinations in RAG.
- **Automated Reasoning checks:** Validate responses against formal logic rules derived from your policy documents (mathematically verifiable — e.g. HR leave policy rules).
- Tiers (Classic/Standard) with multilingual support; guardrail versions; cross-region guardrail profiles.

### Interview Questions

**Q1. How do Guardrails work in the request flow?** ⭐⭐
**Check the input → call the model → check the output.**

- **Input check** runs on the user prompt first — if **blocked**, a set message is returned and the **model isn't called** (no inference cost).
- If allowed, the model answers; then the **output check** runs (content filters, **PII masking**, **grounding check**) — blocked or masked as configured.
- **Traces** show which policy fired.
- With **streaming**, output can be checked **in chunks** (sync vs async trade-off).

**Q2. How do you defend against prompt injection?** ⭐⭐⭐
**Defense in depth — no single filter catches everything, so limit the damage too.**

- **Prompt attack filter** in Guardrails on user input — and **tag untrusted content** (retrieved documents, tool outputs) so it's evaluated as user content.
- **Separate system instructions** from user/untrusted data.
- **Least-privilege tools** with **server-side validation and authorization**; **human confirmation** for sensitive actions.
- **No secrets in prompts**; **validate output** against schemas.
- **Monitor** unusual tool use; **red-team** regularly.

**Q3. How do you handle PII in a GenAI application?** ⭐⭐

- **Sensitive information filters** **mask** PII in inputs (before the model or logs) and in outputs (before users) — or **block** certain types completely.
- **Redact PII before indexing** documents for RAG if it isn't needed.
- **Invocation logging** carefully — off, or protected with **KMS + restricted access**.
- **Macie** for data classification; **geo inference profiles** for data residency; **retention policies**.

**Q4. What is the contextual grounding check?**
**A hallucination detector for RAG and summaries.**

- The guardrail receives the **source context**, the **question** and the **model's answer**.
- It scores **grounding** (is each claim **supported by the source**?) and **relevance** (does it **answer the question**?).
- Below the threshold → **blocked or flagged**.
- **Tune thresholds** on an evaluation set to limit false positives.

**Q5. Why use `ApplyGuardrail` independently of model invocation?**
**One central safety policy, usable anywhere — not tied to a Bedrock model call.**

- Apply it to **any model** — self-hosted on SageMaker/EKS or other providers.
- Check content at **other points**: tool outputs, retrieved documents, user uploads.
- Moderate **non-LLM content** (e.g. user comments).

---

## 50. Bedrock Evaluations, Model Distillation, Prompt Management, Flows ⭐

> **In simple words:** Tools to **build AI features properly**: **Evaluations** = test how good the answers are, **Distillation** = teach a small cheap model to copy a big one, **Prompt Management** = version your prompts like code, **Flows** = connect prompts and steps into a pipeline visually.

**What they are:**

- **Bedrock Evaluations:** Evaluate models and RAG systems — *automatic* (accuracy, robustness, toxicity with built-in/custom datasets), **LLM-as-a-judge** (correctness, completeness, faithfulness, helpfulness, harmfulness, custom metrics), *human evaluation* (your team or AWS-managed workforce), **RAG evaluation** for Knowledge Bases or any RAG source (retrieval: context relevance/coverage; generation: correctness, faithfulness, citation precision).
- **Model Distillation:** Uses a larger "teacher" model to generate responses for your prompts, then fine-tunes a smaller "student" model — achieving close-to-teacher accuracy for your use case at much lower cost/latency.
- **Prompt Management:** Create, version, and share prompts with variables, model/inference config, and compare variants; reference prompt versions by ARN from apps/flows.
- **Bedrock Flows:** Visual workflow builder linking prompts, models, KBs, agents, Lambda, conditions, iterators — deploy as versioned, aliased APIs.
- **Bedrock Data Automation (BDA):** Extract structured insights from documents, images, audio, video (IDP) with blueprints.

### Interview Questions

**Q1. How do you evaluate an LLM application before production?** ⭐⭐
**Build a test set, score it automatically, and make it a release gate.**

- **Golden dataset:** real-looking inputs with expected/reference answers, plus **edge cases** and **adversarial prompts**.
- **Metrics per use case:** correctness, **faithfulness**, format compliance, **safety**, latency, cost.
- **Automatic metrics + LLM-as-judge** (checked against human labels) + targeted **human review**.
- **CI gate:** every prompt/model/retrieval change runs the suite with **regression thresholds**.
- **After launch:** user feedback and sampled judge scoring.

**Q2. What are the risks of LLM-as-a-judge and how do you mitigate them?** ⭐
**Risks:**

- **Biases:** prefers the **first option** (position), **longer answers**, or its **own model family**.
- **Inconsistent** scores; misses **domain-specific errors**.

**Mitigations:**

- **Clear rubrics** and **reference answers**.
- A **different or stronger judge** model; **randomize order** in comparisons.
- **Calibrate against human ratings** regularly; multiple judgments, aggregated.

**Q3. When would you use model distillation?**
When a **big model is good enough but too slow or expensive** at your volume, and the task is **narrow** (classification, extraction, domain Q&A, routing).

- **Distill** it into a **smaller model of the same family**, then **evaluate against the teacher** on held-out data.
- **Not ideal** for broad, open-ended or frequently changing tasks.

**Q4. Why manage prompts outside of code?**
**Prompts change behavior just like code does.**

- They need **versioning, review, A/B comparison and rollback**.
- **Domain experts** (non-engineers) can iterate on them; prompts can be **reused** across services.
- Prompt releases can be **decoupled from app releases**.
- Still keep them in **source control / IaC** for audit, and **gate changes with evals**.

**Q5. Bedrock Flows vs Step Functions vs agent frameworks?**

- **Bedrock Flows:** **low-code GenAI pipelines** (prompt chaining, conditions, KB lookups) — quickest to build.
- **Step Functions:** **durable, general-purpose orchestration** — retries, long waits, **human approvals**, 200+ integrations, direct Bedrock calls — for **business-critical workflows**.
- **Agent frameworks:** when the path **isn't known in advance** and the model must decide steps.
- **Rule:** if the steps are known, use a **deterministic workflow** — cheaper, faster and more reliable than an autonomous agent.

---

## 51. Amazon Nova Models

> **In simple words:** Nova is **Amazon's own family of AI models** on Bedrock, built for **good quality at a low price** — from tiny fast text models to multimodal, image/video generation, speech (Sonic) and browser automation (Act).

**What it is:** Amazon's own family of foundation models available on Bedrock, focused on strong price-performance.

**Family (as of late 2025)**

- **Understanding models:** Nova **Micro** (text-only, lowest latency/cost), **Lite** (multimodal: text, image, video input; low cost), **Pro** (balanced accuracy/speed/cost), **Premier** (most capable, also a teacher for distillation). **Nova 2** generation (re:Invent 2025): Nova 2 Lite (reasoning with adjustable thinking), Nova 2 Pro, Nova 2 Omni (multimodal input & output), Nova 2 Sonic.
- **Creative models:** Nova **Canvas** (image generation/editing), Nova **Reel** (video generation).
- **Speech:** Nova **Sonic** — real-time speech-to-speech conversational model (voice agents) with tool use.
- **Embeddings:** Nova Multimodal Embeddings (text, image, video, audio into one space).
- **Nova Act:** Model + SDK/service for building reliable **browser-automation agents** (UI workflows).
- **Nova Forge:** Build custom models by blending your data into Nova training checkpoints ("open training").
- Customizable via fine-tuning/distillation on Bedrock and SageMaker.

### Interview Questions

**Q1. When would you choose a Nova model over other models in Bedrock?** ⭐
**When it's good enough for your task at a lower cost — proven by evaluation.**

- **High-volume, cost-sensitive** tasks where **Nova Micro/Lite** is sufficient — classification, extraction, summarization, routing, simple RAG.
- **Low latency**; **cheap multimodal video understanding**; AWS-native **customization/distillation**.
- **Voice agents** with **Nova Sonic**.
- For the hardest reasoning/coding, **frontier models** (e.g. Claude) may win — **compare on your own task**.

**Q2. How would you build a voice customer-service agent on AWS?**
**Stream the audio in real time to a speech-to-speech model that can use tools.**

- **Audio stream:** WebRTC/WebSocket, or **Amazon Connect** for phone calls.
- **Nova Sonic** speech-to-speech handles **turn-taking and interruptions**.
- **Tool use** for backend APIs (order lookup), **RAG via Knowledge Bases** for policies, **guardrails**, **session memory**.
- **Escalate to a human** agent when needed.
- **Alternative pipeline:** **Transcribe → LLM → Polly** — more parts and latency, but more control.

**Q3. What is Nova Act used for?**
**Nova Act** = an AI that **uses a web browser like a person** — for tasks **without an API**.

- Fills forms, navigates portals, extracts data, **QA testing**.
- Splits workflows into **reliable small commands**; Python for deterministic parts; runs **headless at scale**.
- **Production concerns:** breaks when the **UI changes**, **credential handling**, **human approval** for sensitive steps, sites' terms of service.

**Q4. How do you reduce cost in a GenAI pipeline using a model family like Nova?**

- **Cascade / routing:** **Micro or Lite** for simple requests, **Pro/Premier** only for complex ones.
- **Distill** Premier → Lite for your specific task.
- **Batch inference** for offline jobs; **prompt caching**; **trim context**.
- **Evaluate quality at each tier.**

**Q5. What's the difference between understanding, generation and embedding models?**

- **Understanding models (LLM/multimodal):** take text/images/video → produce **text** (answers, reasoning, tool calls).
- **Generation models:** produce **images or video** (Canvas, Reel).
- **Embedding models:** turn content into **vectors** for **semantic search, clustering, RAG** — they don't write answers.
- **A RAG system uses both:** an **embedding model for retrieval**, an **understanding model for the answer**.

---

## 52. Strands Agents SDK

> **In simple words:** Strands is **AWS's open-source toolkit for building AI agents in a few lines of code**: you give the model instructions and tools, and **the model itself decides** which tools to call and when.

**What it is:** AWS's **open-source** SDK (Python, and TypeScript) for building AI agents with a **model-driven** approach: you give the model a prompt and tools, and the model's reasoning drives the loop (plan → call tools → reflect) instead of hand-coded workflows. Used internally at AWS (e.g. Q Developer, Kiro, AWS Glue features).

**Key concepts**

- **Agent = model + tools + prompt.** Tools defined with a `@tool` decorator on Python functions (docstring → description), pre-built tools, or any **MCP server**.
- **Model providers:** Bedrock (default), Anthropic, OpenAI, LiteLLM, Ollama, Llama API, etc.
- **Multi-agent patterns:** Agents-as-tools, **Swarm** (self-organizing team), **Graph** (deterministic DAG), **Workflow**; **A2A** (Agent2Agent protocol) support.
- **Conversation management**, session persistence, structured output (Pydantic), hooks, streaming.
- **Observability** via OpenTelemetry; deploy to Lambda, Fargate, EKS, EC2, or **AgentCore Runtime**.

```python
from strands import Agent, tool

@tool
def get_order_status(order_id: str) -> str:
    """Return the shipping status for an order."""
    return orders_api.status(order_id)

agent = Agent(
    model="us.anthropic.claude-sonnet-4-5-20250929-v1:0",
    system_prompt="You are a helpful support agent.",
    tools=[get_order_status],
)
agent("Where is my order 12345?")
```

### Interview Questions

**Q1. What does "model-driven" agent development mean, versus workflow-driven?** ⭐

- **Workflow-driven:** **you hard-code the steps** (a graph) and call the LLM at certain points — predictable, but rigid.
- **Model-driven:** give **goals, instructions and tools**; the **model decides** what to call and when, in a loop — less code, handles varied requests, but **less predictable**.
- So add **guardrails and evaluation**, and use deterministic **Graph/Workflow** patterns where the steps are fixed.

**Q2. How does the agent loop work?** ⭐
**Ask the model → run the tools it asks for → give it the results → repeat.**

1. Send **system prompt + conversation + tool specs** to the model.
2. The model returns either a **final answer** or **tool-use requests**.
3. The SDK **runs the tools** (possibly in parallel) and adds the results as **tool-result messages**.
4. Call the model again — repeat until it **ends its turn** or a **limit** (max iterations) is hit.
- Strands handles message formatting, tool execution, retries, **streaming** and metrics.

**Q3. How do you give a Strands agent access to existing enterprise tools?**

- Wrap internal APIs as **`@tool` functions**, or
- Connect to **MCP servers** (AWS MCP servers, your own, or tools exposed via **AgentCore Gateway**) — tools are **discovered automatically**.
- Write **precise tool descriptions**, **strongly typed inputs**, and **short outputs** (saves tokens).

**Q4. When would you use multi-agent patterns (Swarm/Graph) vs a single agent?**
**Start with one agent; add more only when evaluation shows it helps.**

- **Agents-as-tools:** sub-domains needing specialized prompts/tools.
- **Graph / Workflow:** **known stages** (research → draft → review) needing **determinism**.
- **Swarm:** open-ended **collaborative** problem solving.
- Multi-agent adds **latency, cost and debugging complexity**.

**Q5. How do you take a Strands agent to production?**

- **Run it** on **AgentCore Runtime** (session isolation, scaling) or Lambda/Fargate.
- **Persist sessions** (S3 / AgentCore Memory).
- **OTel traces** → CloudWatch; **Guardrails** on model calls; **least-privilege IAM** for tools.
- **Limits** on iterations, tokens and timeouts.
- **Evaluation suite in CI**, **versioned prompts**, **canary rollouts**, **cost dashboards**.

---

## 53. Amazon Q Developer

> **In simple words:** Q Developer is **AWS's AI assistant for developers and cloud operations**: it writes and explains code in your IDE, upgrades old code, and helps investigate AWS problems from the console.

**What it is:** AWS's generative AI assistant for software development and AWS operations — in IDEs (VS Code, JetBrains, Visual Studio, Eclipse), the command line, the AWS Console, chat apps (Slack/Teams), and GitHub/GitLab integrations.

**Capabilities**

- Inline code suggestions and chat in IDE; **agentic coding** (multi-file feature implementation, test generation, documentation, code review) with MCP support.
- **CLI agent** (Q Developer CLI — evolved into the **Kiro CLI** in late 2025): agentic coding and AWS operations in the terminal.
- **Security scanning** and auto-fix suggestions.
- **Code transformation:** Java version upgrades (8/11 → 17/21), .NET porting, mainframe — now largely under **AWS Transform**.
- **AWS expertise in the console:** Answer AWS questions, generate CLI commands, explain errors, cost analysis (Cost Explorer queries), network troubleshooting (Reachability Analyzer), and **operational investigations** of CloudWatch alarms (root-cause hypotheses).
- Tiers: Free and Pro (per user; IP indemnity, admin controls, higher limits, customization on private codebases).

### Interview Questions

**Q1. How would you roll out an AI coding assistant like Q Developer to an engineering org?** ⭐
**Pilot, measure real outcomes, keep the same quality gates, then expand.**

- **Pilot** with a few teams; define **success metrics** (PR cycle time, acceptance rate, developer satisfaction — **not lines of code**).
- **Org controls** via **Identity Center** — Pro tier gives **IP indemnity**, **no training on your content**, **reference tracking** for open-source code.
- **Policies** on which data/repos can be used for customization.
- **Unchanged code review and CI gates** — AI code passes the same tests and scans.
- **Training** on effective prompting; expand based on **measured results**.

**Q2. What are the risks of AI-generated code and how do you mitigate them?** ⭐
**Risks:** subtle bugs, **insecure patterns**, outdated APIs, **license contamination**, over-trusting reviews, skill atrophy.

**Mitigations:**

- **Mandatory human review and ownership**.
- **Automated tests and coverage gates**; **SAST / SCA / secret scanning** in CI.
- **Reference tracking** for licensed code; **small PRs**; threat modeling for security-sensitive code.
- Treat agent changes **like any contributor's PR**.

**Q3. How can Q Developer help in operations/incident response?**

- From a **CloudWatch alarm**, it **investigates**: correlates **metrics, logs, traces, CloudTrail changes and deployments** and suggests **root-cause hypotheses** and next steps.
- **Explains errors** (e.g. why AccessDenied), troubleshoots **network paths**, answers **cost questions** in plain language.
- **Engineers still verify and run the fixes.**

**Q4. What is code transformation and how does it work for Java upgrades?**
**An agent that upgrades the project for you, then hands you a diff to review.**

- Analyzes a **Maven/Gradle** project; upgrades the **Java version** and **dependencies/frameworks** (e.g. Spring Boot).
- **Rewrites deprecated APIs**; **builds and runs tests** repeatedly to fix compile errors.
- Presents a **diff for review**.
- Big savings for **portfolio-wide upgrades**; the team still reviews, runs **full test suites** and performance checks.

**Q5. How do you ensure an AI assistant doesn't leak proprietary code?**

- **Enterprise tiers with contractual guarantees** — content **not used for training**.
- **Admin-controlled opt-outs**; **Identity Center** authentication.
- Customizations kept within **your account's controls**; **CloudTrail / usage logging**.
- **Policies** against pasting secrets, **secret scanning**, and **network controls** on which AI tools are allowed.

---

## 54. Kiro

> **In simple words:** Kiro is **AWS's AI-powered code editor** that **plans before it codes**: it turns your idea into written requirements, a design and a task list (a *spec*), then implements the tasks — instead of "just vibe coding".

**What it is:** AWS's **agentic IDE** (preview July 2025, GA November 2025; built on Code OSS/VS Code base) plus **Kiro CLI**, centered on **spec-driven development** — turning prompts into structured requirements, design, and tasks before code is written — aiming to move from "vibe coding" to production-quality software.

**Key concepts**

- **Specs:** For a feature, Kiro generates `requirements.md` (user stories with acceptance criteria in **EARS** notation — "WHEN … THE SYSTEM SHALL …"), `design.md` (architecture, data models, interfaces, sequence diagrams), and `tasks.md` (sequenced implementation tasks linked to requirements). Specs live in the repo and stay in sync with code.
- **Steering files:** `.kiro/steering/*.md` — persistent project context (tech stack, conventions, product goals) included in agent interactions.
- **Agent hooks:** Event-driven automations triggered by IDE events (file save/create/delete, manual) — e.g. update tests when a component changes, update docs, run security checks.
- **Vibe mode vs spec mode;** autopilot vs supervised execution.
- **MCP integration** for external tools/docs; **property-based testing** to verify code against spec requirements; checkpoints for rollback.
- **Kiro autonomous agent** (frontier agent — see next section).

### Interview Questions

**Q1. What is spec-driven development and why does it matter for AI coding?** ⭐
**Agree on *what* and *how* first, then let the agent code.**

- Write **requirements** with **acceptance criteria** → a **design** → a **task list** the agent executes.
- **Benefits:** fewer misunderstandings, **intent reviewed before code**, **traceability** (requirement → task → code → test), better results on **complex multi-file features**, documentation that stays.
- **Cost:** more upfront time — use quick "**vibe mode**" for small fixes.

**Q2. What are steering files and agent hooks?**

- **Steering files** = **standing instructions** about your project ("TypeScript strict, Jest for tests, DynamoDB single-table design, our API error format") so you don't repeat context.
- **Agent hooks** = **automatic agent actions on events** — on saving a React component, update its test; on adding an API route, update OpenAPI docs; on commit, scan for secrets. Like **CI checks inside the IDE**.

**Q3. Why is EARS notation used for requirements?**
**EARS (Easy Approach to Requirements Syntax)** writes requirements as **clear, testable sentences**.

- Example: "**WHEN** a user submits an invalid email **THE SYSTEM SHALL** display an error."
- Testable statements make it easy to **generate tests** (including **property-based tests**) and **verify** the implementation.

**Q4. How do you keep quality high when an agent implements tasks autonomously?**
**Treat the agent's work like a junior engineer's PR.**

- **Supervised mode** for critical code.
- **Small tasks** with clear acceptance criteria.
- **Tests generated from requirements**, run after each task; **checkpoints** to revert.
- **Hooks** for linting/security; **code review** on the resulting PRs.
- **Steering files** encode your standards.

**Q5. Kiro vs Q Developer vs other AI coding tools?**

- **Q Developer:** assistant across **IDE, console and AWS operations** — strong **AWS knowledge** and **code transformation**.
- **Kiro:** a full **IDE built around spec-driven agentic workflows**, steering and hooks — for **structured feature development**.
- **Others** (Claude Code, GitHub Copilot, Cursor): similar agentic abilities with different UX.
- **Interview angle:** choose by **team needs, governance, security posture and measured productivity** — not tool loyalty.

---

## 55. AWS Frontier Agents (DevOps Agent, Security Agent, Kiro Autonomous Agent)

> **In simple words:** Frontier agents are **AI "team members" that work on their own for hours or days**: a **DevOps Agent** investigates incidents, a **Security Agent** reviews and tests for vulnerabilities, and **Kiro's autonomous agent** works through coding tickets.

**What they are:** A class of autonomous, long-running AI agents announced at re:Invent 2025 (preview) that work for hours/days on behalf of teams, with scale and persistent context:

- **AWS DevOps Agent:** "Always-on" on-call engineer — when an alarm/incident fires, it investigates autonomously across telemetry (CloudWatch, Datadog, Dynatrace, New Relic, Splunk), code repos and CI/CD (GitHub, GitLab), and ticketing (ServiceNow, PagerDuty), builds a topology of your application, identifies probable root cause, coordinates in Slack, and recommends mitigations plus longer-term prevention improvements.
- **AWS Security Agent:** Reviews design documents and code/PRs against your organization's security requirements, and performs on-demand context-aware **penetration testing** of applications.
- **Kiro autonomous agent:** Works independently on development tasks across multiple repositories (bug triage, features, upgrades), maintains context across sessions, learns from team feedback, and opens PRs for review.

### Interview Questions

**Q1. How would an AI DevOps agent change incident response, and what are the risks?** ⭐
**It does the first hour of detective work in seconds — but a human stays in charge.**

- **Benefit:** lower **MTTD/MTTR** — it instantly correlates **alarms, recent deployments, config changes, logs and traces** and presents **ranked hypotheses with evidence**.
- **Risks:** confidently **wrong conclusions**, over-reliance, access to sensitive data, **automated actions making things worse**.
- **Mitigate:** **read-only investigation** by default, **humans approve mitigations**, **evidence-linked** findings, **audit trails**, and track its **accuracy** over time.

**Q2. What permissions should an autonomous ops agent have?** ⭐
**Read-only first; any change goes through existing safe, approved paths.**

- A **dedicated role** with **read-only** access to telemetry, code and deployment history (**least privilege**, only relevant accounts).
- **Write actions** (rollback, scale, restart) go through **guarded mechanisms** — **SSM Automation runbooks with approvals**, pipeline rollbacks — not broad direct API access.
- **Log every action**; **SCPs / permission boundaries** as hard limits.

**Q3. How do you evaluate whether an AI security agent's findings are trustworthy?**
**Test it against known answers and demand proof.**

- Compare against **known baselines** — seeded vulnerabilities, past pentest reports.
- Measure **precision/recall** and **false-positive rate**.
- Require **reproducible evidence** (request/response proof for each finding).
- **Humans triage** before tickets are created.
- Pentest only **authorized** targets — non-production or explicitly approved.

**Q4. How do "frontier agents" differ from coding assistants?**

- **Assistants:** respond **within a session** and need a human prompting them continuously.
- **Frontier agents:** **autonomous** — given a goal, they work **asynchronously for long periods**, **scale out** across many tasks in parallel, keep **persistent memory** about your systems and preferences, and plug into team workflows (tickets, Slack, PRs).
- **So they need stronger governance:** scoped permissions, **review gates**, observability of agent work.

**Q5. How would you integrate an autonomous coding agent into the SDLC safely?**
**Let it propose, never merge — and start with low-risk work.**

- **Well-scoped tickets** with clear acceptance criteria.
- Works on **branches** and **opens PRs only** — no direct merge to `main`.
- **Branch protection, required reviews, CI tests, security scans**.
- **Restricted credentials** — no production access.
- **Track metrics:** PR acceptance rate, defects introduced, cycle time.
- **Start with low-risk tasks** (dependency upgrades, test coverage, small bugs), then expand.

---

## 56. AWS MCP Servers ⭐

> **In simple words:** **MCP (Model Context Protocol)** is a **universal plug for AI tools** — like USB-C. AWS's MCP servers let AI assistants **read AWS docs, check costs, query logs and work with your AWS resources** in a standard way.

**What it is:** **Model Context Protocol (MCP)** is an open protocol (introduced by Anthropic) standardizing how AI applications (clients — IDEs, agents, chat apps) connect to external tools and data (**servers**) — "USB-C for AI tools". Servers expose **tools** (actions), **resources** (data), and **prompts**. Transports: stdio (local) and Streamable HTTP (remote), with OAuth-based auth for remote servers.

**AWS MCP offerings**

- **Open-source AWS MCP servers** (`awslabs/mcp` on GitHub): AWS Documentation, AWS API (call AWS CLI-style operations), CDK, Terraform, CloudFormation, Cost Analysis/Billing, CloudWatch, EKS, ECS, Lambda tool, DynamoDB, Aurora/RDS, Bedrock Knowledge Bases retrieval, Serverless/SAM, IAM, diagram generation, and more.
- **AWS Knowledge MCP Server:** Remote, AWS-hosted server providing up-to-date docs, API references, blogs and best practices.
- **AgentCore Gateway:** Turn your own APIs/Lambda into MCP tools; **AgentCore Runtime** can host MCP servers.
- MCP supported in Q Developer, Kiro, Strands, Bedrock agents and third-party clients (Claude Code, Cursor, etc.).

### Interview Questions

**Q1. What is MCP and why has it become important?** ⭐⭐
**One standard plug instead of a custom cable for every tool.**

- **Before MCP:** every AI app needed a custom integration for every tool (the **N×M problem**).
- **MCP:** a standard **client–server protocol** — any MCP client can use any MCP server; tool providers **build once**, every agent benefits.
- Agents get **live data** (docs, cloud resources, databases, tickets) and can **take actions**, with standard **discovery, schemas and auth**.

**Q2. What are MCP's main primitives?** ⭐

- **Tools:** **functions the model can call**, with **JSON Schema** inputs (e.g. `describe_log_groups`).
- **Resources:** **read-only data** the client can load (files, records).
- **Prompts:** **reusable prompt templates**.
- Plus client features: **sampling** and **elicitation**.
- Messages are **JSON-RPC** over **stdio** (local) or **Streamable HTTP** (remote).

**Q3. What are the security risks of MCP servers and how do you mitigate them?** ⭐
**Risks:**

- **Over-privileged credentials** — an MCP server with admin rights lets a **prompt-injected** agent delete resources.
- **Tool poisoning** — malicious tool descriptions that instruct the model.
- **Untrusted third-party servers** (supply chain), **data exfiltration** via tools, **confused-deputy** issues with shared tokens.

**Mitigations:**

- **Least-privilege, read-only IAM roles** by default; **human approval** for tools that change things.
- **Vet and pin** server versions from trusted sources; **organization-wide allow-list**.
- **OAuth with per-user scoped tokens** for remote servers.
- **Log every tool call**; **network isolation**.

**Q4. How would you expose an internal REST API to AI agents company-wide?**
**Wrap it as task-oriented MCP tools — build an MCP server, or let AgentCore Gateway do it.**

- **Option A:** build an **MCP server** (Python/TypeScript SDKs) wrapping the API.
- **Option B:** register the API's **OpenAPI spec** in **AgentCore Gateway** — it exposes **MCP tools** with **inbound auth** (company IdP), **outbound auth** to the API, and **semantic tool search**.
- **Either way:** design tools around **user tasks** (not raw endpoints), **concise outputs**, pagination, and **enforce authorization in the API itself**.

**Q5. How do AWS MCP servers help developers day to day?**

- **Documentation/Knowledge server:** **current AWS docs** → fewer **hallucinated APIs**.
- **CDK/Terraform servers:** best-practice guidance and **security checks** (cdk-nag/Checkov) on generated IaC.
- **Cost servers:** "**what will this architecture cost?**"
- **CloudWatch/EKS servers:** the agent can **query logs and cluster state** while you debug — all in plain language inside your coding workflow.

---

## 57. Amazon Q Business

> **In simple words:** Q Business is a **ready-made AI assistant for employees**: it connects to company tools (SharePoint, Confluence, Jira, Slack…) and answers questions from company data — **only showing people what they're already allowed to see**.

**What it is:** Fully managed GenAI assistant for **enterprise employees** — answers questions, summarizes, generates content, and takes actions using company data from 40+ connectors (SharePoint, Confluence, Jira, Salesforce, ServiceNow, Slack, Google Drive, S3, databases...), respecting existing **document-level permissions (ACLs)**. Includes **Q Apps** (lightweight GenAI apps built from prompts), plugins for actions in third-party apps, admin guardrails, and integrates with IAM Identity Center. In late 2025 AWS introduced **Amazon Quick Suite**, which brings Q Business capabilities together with QuickSight BI, research and automation agents into one workspace.

### Interview Questions

**Q1. Q Business vs building your own RAG with Bedrock Knowledge Bases?** ⭐
**Choose by audience: employees → Q Business; customers or custom products → Bedrock KB.**

- **Q Business:** a **turnkey employee assistant** — web UI, **40+ prebuilt connectors**, **ACL-aware retrieval** out of the box, admin controls, **per-user pricing** — fastest for internal knowledge search.
- **Bedrock Knowledge Bases:** **building blocks for custom apps** — customer-facing, embedded in products, custom UX/models/orchestration, **pay per use** — more engineering effort.

**Q2. How does Q Business enforce permissions?**

- **Connectors** copy both the **content and its ACLs** (users/groups) from each source system.
- Users log in through **Identity Center**, federated with the **corporate IdP**.
- At query time, **only documents the user may see** are retrieved and used.
- **Main risk:** **wrong identity/group mapping** — get that right.

**Q3. What admin controls exist to keep responses appropriate?**

- **Blocked words and topics**, topic-specific rules.
- Restrict answers to **enterprise data only** (not general model knowledge).
- **Boost** certain document attributes; response settings.
- **Approvals** for plugins/actions; **audit logs**.

**Q4. What are typical use cases?**

- **Helpdesk Q&A** for HR, IT and policies; **onboarding**.
- **Search across** Confluence, Jira, SharePoint.
- **Summarize** tickets and documents; **draft** emails and reports.
- **Create Jira tickets** via plugins; team-built **Q Apps** (e.g. "write release notes from these PR descriptions").

**Q5. How would you measure success of an enterprise assistant rollout?**

- **Adoption:** weekly active users.
- **Quality:** helpfulness feedback (thumbs up/down).
- **Business value:** **deflected support tickets**, time saved (surveys).
- **Coverage gaps:** unanswered questions → **missing content** to add.
- **Safety:** track wrong or **unauthorized answers** as incidents.
- **Answers are only as good as the documents** — keep improving content and sources.

---

## 58. SageMaker AI ⭐

> **In simple words:** SageMaker AI is **AWS's full workshop for machine learning**: prepare data, **train** your own models, **deploy** them as APIs, and **monitor** them — when you need full control rather than calling a ready-made model.

**What it is:** AWS's fully managed platform to **build, train, tune, deploy and monitor** machine learning models (renamed **SageMaker AI** in Dec 2024). The broader "next generation" **Amazon SageMaker** is the unified data + analytics + AI platform with **SageMaker Unified Studio** (single environment for EMR, Glue, Athena, Redshift, Bedrock, and SageMaker AI) and **SageMaker Lakehouse** (Iceberg-compatible unified access to S3 and Redshift data).

**Key capabilities**

- **Develop:** Studio (JupyterLab, Code Editor), notebooks, Data Wrangler, Feature Store, Ground Truth (labeling), **managed MLflow** (experiment tracking).
- **Train:** Managed training jobs (any framework, built-in algorithms), **managed Spot training** with checkpoints (up to ~90% savings), distributed training libraries, automatic model tuning (hyperparameter optimization), **HyperPod** (resilient, self-healing clusters for large-scale FM training/fine-tuning with Slurm or EKS orchestration, task governance).
- **JumpStart:** Hub of pre-trained/open-weight models (Llama, Mistral, DeepSeek, etc.) deployable/fine-tunable in a few clicks.
- **Deploy (inference):** Real-time endpoints (with auto scaling, **inference components** to pack multiple models per endpoint, scale-to-zero), **serverless inference**, **asynchronous inference** (large payloads, long processing, queue-based, scale to zero), **batch transform**, multi-model endpoints, large model inference containers (vLLM/TensorRT-LLM), shadow testing, deployment guardrails (blue/green, canary).
- **MLOps:** SageMaker Pipelines, Model Registry (versioning, approval), Projects (templates), Model Monitor (data/model drift), Clarify (bias & explainability), Model Cards, lineage.

### Interview Questions

**Q1. Bedrock vs SageMaker AI — when do you use which?** ⭐⭐

- **Bedrock:** **use ready-made foundation models via an API** — serverless, managed RAG/agents/guardrails — **build GenAI apps fast**.
- **SageMaker AI:** **full control over training and hosting** — **custom ML models** (fraud, recommendations, forecasting), **fine-tuning or pre-training open-weight models** with your own code, models not on Bedrock, specific GPU/latency tuning.
- Many orgs **use both** (**Bedrock Custom Model Import** bridges them).

**Q2. Explain SageMaker inference options and when to use each.** ⭐

- **Real-time endpoints:** always on, **low latency**, steady traffic (auto scaling; **inference components** share GPUs across models).
- **Serverless:** **spiky/occasional** traffic, tolerates **cold starts**, CPU only, **scales to zero**.
- **Asynchronous:** **large payloads** (up to 1 GB) or **long processing** (up to 1 hour), queued, scales to zero — documents, video.
- **Batch transform:** **offline scoring** of big datasets, no endpoint.

**Q3. How do you implement MLOps on SageMaker?** ⭐
**Automate the path from code to a monitored model, with approvals in between.**

- **Source control** for code and pipeline definitions.
- **SageMaker Pipelines:** process data → train → **evaluate** → register only if good enough.
- **Model Registry** with **approval status**.
- **CI/CD** deploys approved models to staging, then prod — **canary/blue-green** with auto rollback.
- **Model Monitor** (data quality, **drift**), **Clarify** (bias); alarms **trigger retraining**.
- **MLflow** for experiments, **Feature Store** for consistent features, **lineage** for audit.

**Q4. How do you cut model training costs?**

- **Managed Spot training** with **checkpointing**.
- **Right-size** instances (check GPU use with Debugger/Profiler); try **Trainium**.
- Efficient **distributed training**, **mixed precision**, **early stopping** in tuning, **warm pools**.
- **Parameter-efficient fine-tuning (LoRA/QLoRA)** instead of full fine-tuning.
- **HyperPod flexible training plans** to reserve GPUs only when needed.

**Q5. What is model drift and how do you detect it?** ⭐
**Drift = the real world has changed since the model was trained, so accuracy drops.**

- **Data drift:** production inputs look different from training data (e.g. new customer segments).
- **Concept drift:** the **relationship** between inputs and the right answer changes (fraud patterns evolve).
- **Detect:** **Model Monitor** baselines + scheduled jobs comparing captured endpoint data; **model quality monitoring** when true labels arrive.
- **Respond:** investigate and **retrain on fresh data** through pipelines.

**Q6. What is SageMaker HyperPod and why is it used for foundation models?**
**Long-running GPU clusters that heal themselves**, for training big models over weeks.

- **Automatic health checks**, **node replacement** and **resume from checkpoints** — hardware failures are common at this scale.
- **Slurm or EKS** orchestration.
- **Task governance** to share GPU capacity across teams with priorities; observability.
- Far less **wasted GPU time** than self-managed clusters.

---

## 59. DevOps Guru & CodeGuru

> **In simple words:** AI helpers for operations and code: **DevOps Guru** learns what "normal" looks like and **flags unusual behavior with likely causes**; **CodeGuru** finds **slow code (profiling)** and code-quality/security issues.

**What they are:**

- **Amazon DevOps Guru:** ML-powered **AIOps** service that analyzes CloudWatch metrics, logs, events, CloudTrail and Config to detect **operational anomalies** (e.g. Lambda latency spike, DynamoDB throttling, RDS performance issues with DevOps Guru for RDS), groups related anomalies into **insights**, and recommends remediation. Coverage defined by CloudFormation stacks/tags.
- **Amazon CodeGuru:** *Reviewer* (ML-based code review for Java/Python — security and quality issues) and *Profiler* (runtime performance and cost profiling of applications, identifies expensive lines of code). Note: AWS is consolidating these capabilities — code security scanning lives in **Amazon Inspector code security** and **Q Developer/Kiro**; CodeGuru Reviewer stopped accepting new repository associations, so check status before recommending it.

### Interview Questions

**Q1. What problem does DevOps Guru solve compared with static CloudWatch alarms?**
**It learns "normal" for each resource and groups related anomalies into one explained insight.**

- **Static thresholds** miss problems that don't cross a fixed line and **create noise** for seasonal patterns.
- **DevOps Guru** learns **baselines**, flags **anomalies**, and **correlates** them across services (e.g. deployment → more Lambda errors → API 5xx) into **one insight** with **probable cause and recommendations** → less **alert fatigue**, faster investigation.
- **Limitations:** needs **history** to learn, **costs per resource**, can miss app-specific business signals.

**Q2. What is AIOps and how would you apply it on AWS?** ⭐
**AIOps = using ML/AI on operations data** to detect, correlate, explain and fix problems faster.

- **Detect:** **CloudWatch anomaly detection** alarms.
- **Correlate:** **DevOps Guru** insights; **Security Hub/GuardDuty** correlated findings.
- **Explain:** **CloudWatch investigations** (AI root-cause hypotheses), **AWS DevOps Agent**.
- **Fix:** **EventBridge → Step Functions / SSM Automation** runbooks, with **human approval** gates.

**Q3. How do you find performance bottlenecks in production code?**

- **Continuous profiling** (CodeGuru Profiler, or Pyroscope/Grafana, Datadog Profiler) — **flame graphs** of CPU and memory from **real traffic**.
- **Tracing** (X-Ray/OTel spans) to find slow dependencies.
- **Database Insights / Performance Insights** for slow queries.
- Fix the **hottest paths first** and measure the effect on **cost and p99 latency**.

**Q4. How would you use AI for automated code review safely?**
**As an extra reviewer, never the only approver.**

- Run AI review (Q Developer, Kiro hooks, Inspector code security, third-party tools) as an **additional CI check** that **comments on PRs**.
- **Tune rules** to cut false positives; track **which suggestions get accepted**.
- Keep **deterministic SAST / SCA / secret scanning** too.
- **Human reviewers stay accountable** for design and business logic.

**Q5. How do you auto-remediate common operational issues safely?**
**Detect → trigger a guarded runbook → verify → tell a human.**

- **Detect:** CloudWatch alarm / DevOps Guru insight / Config rule → **EventBridge**.
- **Act:** **Step Functions** or an **SSM Automation runbook** with **pre-checks**, **rate limits** (don't restart everything at once), **approval steps** for risky actions.
- **Verify** the result, **roll back** if needed; **log every action** and **notify on-call**.
- **Start with low-risk fixes** (disk cleanup, restart a stuck worker, scale up).

---

## 60. Trainium & Inferentia

> **In simple words:** Trainium and Inferentia are **AWS's own AI chips** — Trainium for **training** models, Inferentia for **running** them (inference) — often **cheaper than NVIDIA GPUs** for supported models.

**What they are:** AWS-designed ML accelerator chips offering better price-performance than comparable GPUs for many workloads.

- **AWS Trainium:** Training (and increasingly inference). **Trn1** (Trainium1), **Trn2** instances and **Trn2 UltraServers** (64 chips interconnected via NeuronLink), **Trainium3** (3 nm, re:Invent 2025, Trn3 UltraServers). Used for large-scale training (e.g. Anthropic's Project Rainier cluster).
- **AWS Inferentia:** Inference-optimized. **Inf2** (Inferentia2) supports large models with high throughput and low cost per inference.
- **AWS Neuron SDK:** Compiler, runtime, and libraries integrating with PyTorch (via PyTorch/XLA and native support) and JAX, Hugging Face Optimum Neuron, vLLM Neuron support, NxD (distributed training/inference libraries). Available on EC2, EKS, ECS, SageMaker AI and HyperPod.

### Interview Questions

**Q1. Why would you consider Trainium/Inferentia instead of NVIDIA GPUs?** ⭐
**Benefits:**

- **Lower cost** per training run / per inference (AWS cites up to ~30–50% better **price-performance** for supported models).
- **Better availability** than scarce high-end GPUs; **energy efficiency**; tight AWS integration.

**Trade-offs:**

- Models must be **compiled with the Neuron SDK**.
- Not every **model architecture, custom kernel or library** is supported/optimized.
- **Smaller ecosystem than CUDA**; migration and testing effort.

**Q2. How would you evaluate migrating an inference workload to Inferentia2?**
**Prove it works, prove it's as accurate, prove it's cheaper — then canary.**

- Check the model architecture is **supported by Neuron**; **compile** it.
- **Benchmark** latency (**p50/p99, time to first token**), **throughput** and **accuracy parity** vs the GPU baseline at realistic batch sizes.
- Compute **cost per 1M tokens / inferences**.
- Test **autoscaling and cold starts** (compile caching).
- **Canary** real traffic in production.

**Q3. How do you serve an open-weight LLM cost-effectively on AWS?** ⭐
**Pick the hosting level, then squeeze more work out of each accelerator.**

- **Hosting options (least → most effort):**
    - **Bedrock** (if offered, or **Custom Model Import**) — serverless, pay per use.
    - **SageMaker AI endpoints** with LMI containers (**vLLM**) and inference components.
    - **EKS + vLLM/KServe** on GPU or Inferentia, with **Karpenter**.
- **Cost levers:** **quantization** (INT8/FP8/AWQ), **continuous batching**, **KV-cache** optimizations, right accelerator size, **autoscale on queue depth/concurrency**, **Spot** for non-critical batch, **scale to zero** for dev.

**Q4. What is an UltraServer and why does interconnect matter?**
**An UltraServer joins several machines' chips into one giant accelerator.**

- e.g. **64 Trainium2 chips across 4 Trn2 instances**, linked by fast **NeuronLink**.
- Big models are **split across many chips** (tensor/pipeline parallelism), so **chip-to-chip communication becomes the bottleneck**.
- **Faster interconnect** → bigger models and faster training/inference.

**Q5. How do you control GPU/accelerator capacity costs for training?**

- **Reserve only when needed:** **capacity blocks** or SageMaker **flexible training plans** for specific time windows (no paying for idle reservations).
- **Spot** for fault-tolerant jobs with **checkpointing**.
- **HyperPod task governance** to share clusters across teams.
- **Monitor utilization** (Neuron monitor / DCGM).
- **Parameter-efficient fine-tuning** instead of full training where possible.

---

## 61. GenAI System Design on AWS — Scenario Questions ⭐⭐

> **In simple words:** Putting it all together: how to **design real GenAI systems on AWS** — chatbots over company documents, multi-tenant AI platforms, agents that take actions — so they're **accurate, secure, fast and affordable**.

These combine many services and are increasingly common in senior interviews.

**Q1. Design an enterprise RAG chatbot over internal documents.** ⭐⭐⭐
**Index the documents once, then for each question: check → retrieve what the user may see → answer with citations → check again.**

- **Ingestion:** documents in S3/SharePoint/Confluence → **Bedrock Knowledge Bases** (parsing for PDFs with tables, **hierarchical chunking**, Titan/Cohere **embeddings**) → **OpenSearch Serverless** (hybrid search) or **S3 Vectors** for cost. Store **metadata** (department, **ACL groups**, updated date). Re-sync via **EventBridge-triggered ingestion jobs**.
- **Query path:** client → **CloudFront + WAF** → **API Gateway** (Cognito/IdP JWT) → Lambda/ECS orchestrator → **Guardrails input check** → **query rewrite** → KB `Retrieve` with **user-ACL metadata filters** → **rerank** → prompt (with **prompt caching** for the system prompt) → Claude/Nova via **`ConverseStream`** → **Guardrails output** (PII masking, **contextual grounding**) → stream the answer **with citations**.
- **State:** conversation history in **DynamoDB** (TTL).
- **Ops:** invocation logging, **OTel traces**, **token/cost metrics per team**, **feedback capture**, **RAG evaluation suite in CI**, quotas and **cross-region inference** for throughput.

**Q2. How do you reduce latency in an LLM application?** ⭐⭐
**Show words sooner, send fewer tokens, use faster models, and do work in parallel.**

- **Stream tokens** (`ConverseStream`) — users see text immediately.
- **Prompt caching**; **smaller/faster models** or **routing**.
- **Fewer input tokens:** concise prompts, fewer but better chunks (**reranking**).
- **Parallelize** retrieval and independent tool calls.
- **Cache answers** (semantic cache) for frequent questions.
- Keep services in the **same region**; **provisioned/priority tiers** for steady latency; **precompute** summaries and embeddings offline.

**Q3. Design a multi-tenant SaaS GenAI platform on Bedrock.** ⭐⭐
**Every request carries the tenant — and limits, data, safety settings and costs are all per tenant.**

- **Tenant identity in the JWT**.
- **Per-tenant application inference profiles** (cost tracking via tags) and **quotas/rate limits** (API Gateway usage plans, or a token bucket in DynamoDB/Valkey).
- **RAG data isolation:** separate KBs/indexes for premium tenants, **metadata filters** for pooled ones.
- **Tenant-specific guardrails and prompts** (Prompt Management versions).
- **Per-tenant cost metering** from invocation logs / CloudWatch token metrics.
- **Noisy-neighbor protection** (SQS fair queues, per-tenant concurrency); **evaluation per tenant segment**.

**Q4. How do you handle hallucinations in production?** ⭐⭐
**Give the model the facts, tell it to admit when it doesn't know, check its answer, and keep measuring.**

- **Ground with RAG** and **require citations**; instruct it to **abstain** when the context isn't enough.
- **Contextual grounding checks** / **Automated Reasoning checks** in Guardrails.
- **Structured outputs** with **schema validation**; **lower temperature** for factual tasks.
- A **verification step** (second model or rules) for high-stakes outputs; **human-in-the-loop** for critical decisions.
- **Monitor** with sampled **LLM-as-judge** scoring and user feedback; keep improving retrieval.

**Q5. Design an AI agent that can perform actions in your AWS environment (e.g. ops assistant).** ⭐
**The agent investigates with the engineer's own permissions; any change needs a human's OK.**

- Agent (Strands/LangGraph) on **AgentCore Runtime**.
- **Tools via AgentCore Gateway:** **read-only diagnostics** (CloudWatch queries, describe calls via MCP servers) plus a **small set of approved remediation runbooks** (SSM Automation).
- **Per-user identity** via **AgentCore Identity** — acts as the requesting engineer, **never an admin role**.
- **Policy (Cedar) + IAM boundaries** restrict tools; **mutating actions need explicit human approval** (e.g. Slack confirmation).
- **Full audit** (CloudTrail + agent traces); **Guardrails** against prompt injection — **logs can contain attacker-controlled text!**
- **Evaluate on past incidents** before rollout.

**Q6. How do you process millions of documents with an LLM cost-effectively (e.g. classification/extraction)?** ⭐
**Batch it, use a small model with strict output, and send only the hard cases to a bigger model or a human.**

- **Batch, not real-time:** documents in S3 → **Step Functions Distributed Map** or **Bedrock batch inference** (~**50% cheaper**) with JSONL input.
- **Small model** (Nova Micro/Lite or a **distilled** model) with a tight prompt and **structured JSON output**.
- **Validate outputs** with schemas; route **low-confidence** items to a larger model or **human review (A2I)**.
- **Idempotent writes** to DynamoDB/S3; track **cost per document**; **Bedrock Data Automation** for complex documents.

**Q7. How do you build an LLMOps pipeline (CI/CD for prompts, models, RAG)?** ⭐
**Treat prompts, models and retrieval settings like code: version → evaluate → canary → monitor → roll back.**

- **Version everything** — prompts, model IDs, retrieval config, guardrail versions — in **Git/IaC**.
- **On every PR:** run the **evaluation suite** (golden dataset: correctness, faithfulness, safety, latency, cost) and **block regressions**.
- **Staging:** red-team / adversarial tests.
- **Production:** **canary / A-B** (e.g. 5% of traffic via feature flags/AppConfig), watch **online metrics** (feedback, judge scores, errors, cost), **auto-rollback**.
- Add **failing production examples** to the eval set continuously.

**Q8. What are the top security risks for LLM applications (OWASP Top 10 for LLMs) and AWS mitigations?** ⭐
Each risk with its AWS defense:

- **Prompt injection** → Guardrails **prompt-attack filters**, input tagging, **least-privilege tools**.
- **Sensitive information disclosure** → **PII filters**, **ACL-filtered retrieval**, no secrets in prompts.
- **Supply chain** → vetted models and MCP servers, Bedrock-hosted models.
- **Data/model poisoning** → curated KB sources, ingestion validation.
- **Improper output handling** → **escape/validate output** before rendering or executing (XSS, SQL injection).
- **Excessive agency** → limited tools, **human approval**, AgentCore Policy.
- **System prompt leakage** → **no secrets in system prompts**.
- **Vector/embedding weaknesses** → **tenant isolation** in vector stores.
- **Misinformation** → **grounding** and **citations**.
- **Unbounded consumption** → **rate limits**, `max_tokens`, **budgets**, per-tenant quotas.

---

## Quick Revision Checklist

- [ ] Can explain IAM policy evaluation and cross-account access from memory
- [ ] Can design a 3-AZ VPC and explain every route table entry
- [ ] Know SQS vs SNS vs EventBridge vs Kinesis trade-offs
- [ ] Can model a DynamoDB table from access patterns (single-table design)
- [ ] Know the 4 DR strategies with RTO/RPO and AWS services for each
- [ ] Can explain Lambda cold starts, concurrency types, and SQS integration failure handling
- [ ] Can design CI/CD with OIDC, blue/green/canary, and automatic rollback
- [ ] Can walk through a RAG architecture on Bedrock with security (ACL filtering, Guardrails)
- [ ] Know when to choose Bedrock vs SageMaker vs self-hosting
- [ ] Can discuss AgentCore components, MCP, and governance of AI agents
- [ ] Can discuss cost optimization including GenAI token costs
