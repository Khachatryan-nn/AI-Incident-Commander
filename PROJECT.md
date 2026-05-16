
## 1. Project Overview & Philosophy

**Project Name:** AI Incident Commander (Working Title)

**Target Market:** B2B Enterprise DevOps, SRE, and Platform Engineering Teams.

**Core Value Proposition:** Accelerates Mean Time to Resolution (MTTR) and automates multi-system incident triage by synthesizing fragmented telemetry into evidence-backed, human-readable investigation graphs.

### Architectural Core Principles

1. **The LLM is NOT the Control Plane:** The LLM is strictly an ephemeral reasoning and synthesis layer. It does not own state, track execution loops, or directly orchestrate infrastructure commands.
2. **Deterministic Fallbacks:** The platform must remain highly functional even during a total upstream AI API outage. Timeline generation, anomaly detection, data ingestion, and evidence gathering are entirely deterministic.
3. **No Uncited Hypotheses:** Every root-cause suggestion or timeline event must explicitly cite concrete data points (e.g., metric anomaly windows, log cluster fingerprints, specific deployment diffs).

---

## 2. System Architecture

```
[Telemetry Ingress] -> [Redpanda/Kafka] -> [Deterministic Pipeline (Scrubbing/De-dup)] -> [ClickHouse/Postgres]
                                                                                                  |
                                        [Temporal Workflow Engine] <------------------------------+
                                                    |
                                    [AI Gateway (LiteLLM/Routing Engine)]
                                                    |
                             -----------------------------------------------
                            |               |               |               |
                         GPT-5.5        Opus 4.7        Gemini       Local Fallback

```

### Layer 1: Ingestion & Stream Processing

High-throughput telemetry is buffered and canonicalized before any storage or analysis occurs.

* **Ingress Workers:** Stateless webhook receivers capture real-time feeds from PagerDuty, Slack, GitHub, Datadog, Prometheus, and Kubernetes event streams.
* **Message Broker:** **Redpanda** (or Apache Kafka) acts as the high-throughput, fault-tolerant event streaming backbone to ingest bursty traffic during critical P1/P2 outages.
* **Storage Matrix:**
* **ClickHouse:** High-performance columnar store optimized for raw time-series telemetry, traces, and compressed log clusters.
* **PostgreSQL:** ACID-compliant store handling relational application metadata, tenant boundaries, role-based access controls (RBAC), and durable state tracking.



### Layer 2: Normalization, Deduplication & Data Compression

To bypass API rate limits, avoid context-window bloat, and maintain a $5 cost footprint per incident instead of $500, a deterministic pipeline trims incoming data down to its pure informative value.

* **Normalization:** All disparate payloads are transformed into a single unified Canonical Event Schema tracking `tenant_id`, `signal_type`, `fingerprint`, and metadata.
* **Fingerprinted Deduplication:** High-frequency alert fires and repeating error templates are clustered using deterministic hashing (Service + Error Class + Time Window) before hitting the storage tier.
* **Hierarchical Synthesis:** Raw data (e.g., 20,000 raw logs) is algorithmically reduced to anomaly windows, top-K representative events, and temporal diffs from known baselines. Only this compressed "Evidence Pack" is ever sent downstream to expensive frontier models.

### Layer 3: Security & Compliance Boundary

Designed as a security-first product to satisfy rigid enterprise procurement policies.

* **Local Redaction Pipeline:** Running inside the client-controlled environment or a secure VPC, an automated preprocessing layer executes high-entropy secret detection, allowlist field parsing, and regex-based scrubbing to mask PII, tokens, and database connection strings *before* outbound transit.
* **SOC 2 Type II Compliance Readiness:** Built into the foundational engineering lifecycle via strict audit logging, end-to-end data encryption (at rest and in transit via TLS 1.3/AES-256), SAML/SSO authentication, and rigorous tenant isolation.

### Layer 4: AI Gateway & Resiliency Mesh

Upstream frontier LLMs are assumed to be flaky, high-latency, and unreliable distributed dependencies.

* **AI Mesh Infrastructure:** Built using an **AI Gateway Layer** (custom or utilizing frameworks like LiteLLM) handling load-balancing, token budgets, circuit breaking, and cross-model retries.
* **Graceful Degradation Matrix:**
* **Mode A (Full AI):** Frontier models (GPT-5.5 / Claude Opus 4.7) handle advanced causal reasoning, report drafting, and deep-horizon synthesis.
* **Mode B (Degraded AI):** Falls back seamlessly to optimized open-weight local models (**Llama / Mistral / Qwen**) deployed on internal infrastructure to handle baseline summaries and lightweight root-cause analysis hints.
* **Mode C (Deterministic Only):** Total LLM bypass. The UI still serves timeline aggregations, raw metric correlations, and event linkages completely derived from programmatic heuristics.



### Layer 5: State Machine & Durable Execution

To eliminate the fragile, in-memory execution loops standard in generic "AI agents," all long-running asynchronous investigation tasks are orchestrated deterministically.

* **Durable Workflows:** Built on **Temporal** (or Cadence). Every step of an active investigation loop (e.g., `CollectTelemetry` $\to$ `ClusterLogs` $\to$ `FindDeployments` $\to$ `EvaluateEvidence`) is executed as a durable, stateful, checkpointed step.
* **State Recovery:** If a worker container crashes mid-investigation, Temporal rehydrates the state machine from its event stream history. The system resumes execution precisely where it left off, avoiding redundant LLM API spend.
* **Operational Knowledge Graph:** Ephemeral reasoning text lives in an in-memory layer (Redis), while the core persistent representation of an active incident—tracking evidence nodes, causal links, and confidence metrics—is saved as a structured operational graph within PostgreSQL.

---

## 3. Product Guardrails & Liability Isolation

To overcome engineering cynicism and eliminate infrastructure liability, the product explicitly separates reasoning from direct control.

* **The Read-Only Constraint:** The platform is natively isolated from performing automated cluster modifications or state write-backs. It recommends, drafts, and synthesizes; it does *not* execute commands.
* **Command Sandboxing:** For future-state execution features, all generated suggestions must pass through a strict, deterministic, allowlisted **Policy Engine** verifying environmental parameters, service blast radii, and role permissions. No command can be run without manual, human-in-the-loop validation (implementing a strict two-person rule for production rollbacks).

---

## 4. Deployment Architecture Tiers

To scale from early stage MVP validation up to enterprise procurement without taking on unmanageable operational overhead, deployment follows a strict multi-phase packaging path.

| Tier | Distribution Method | Operational Ownership | Ideal Target Persona |
| --- | --- | --- | --- |
| **Tier 1: Multi-Tenant SaaS** | Fully Hosted Public Cloud | Engineering Team (Us) | Early adopters, mid-market agile tech startups |
| **Tier 2: Single-Tenant VPC** | Isolated Cloud VPC (Our Cloud Account) | Engineering Team (Us) | Security-conscious growth tech, enterprise pilots |
| **Tier 3: Private SaaS / Managed On-Prem** | GitOps-managed Kubernetes Operator (ArgoCD/Flux) | Shared Control Plane / Customer Boundaries | Heavily regulated enterprise (Finance, Health, Defense) |

*Note on On-Premises Packaging:* To prevent version drift and deployment entropy, the self-hosted tier is packaged as a unified **Kubernetes Operator** utilizing fixed, certified dependency matrices (explicitly locking target versions of EKS, GKE, AKS, Redpanda, and ClickHouse), avoiding raw Helm charts entirely.

---

## 5. Development Phased Roadmap

### Phase 1: Read-Only MVP & Timeline Synthesis (Months 1–3)

* **Objective:** Target immediate, acute developer pain points with zero production risk.
* **Deliverables:**
* Slack Bot integration + PagerDuty incident alert triggers.
* Read-only telemetry consumption hooks for Datadog, Prometheus, and GitHub.
* Automated timeline generation matching an active incident directly to recent Git commits and pull requests.
* Automated markdown postmortem draft generation.



### Phase 2: Durable Agentic Investigation & Gateway Hardening (Months 4–6)

* **Objective:** Deliver deep context synthesis via durable distributed states.
* **Deliverables:**
* Integration of the **Temporal** workflow engine to handle long-running, multi-step investigation loops.
* Deployment of the **AI Gateway** layer with active token tracking, caching, and fallback model sequencing.
* Implementation of local log-scrubbing components and data-masking layers.



### Phase 3: Interactive Policy-Gated Copilot (Months 7+)

* **Objective:** Safely close the mitigation loop.
* **Deliverables:**
* Script generation engines for safe mitigation actions (draft rollbacks, config repairs).
* Slack-native interactive buttons routing commands through the deterministic Policy Engine.
* Multi-tiered Enterprise Private SaaS packaging matrices.



---

## 6. Team & Operational Profile

* **Initial Team Structure:** 1 to 3 highly technical founders handling system engineering, distributed infrastructure architecture, and LLM orchestration.
* **Go-To-Market Mechanics:** Driven via **Founder-Led Sales**. Selling directly to SRE Leads, DevOps Managers, and VPs of Engineering through technical demos, clear ROI metrics (MTTR reductions), and concrete data isolation proofs.
* **Operational Commitment:** Because availability software demands high operational readiness, the early technical team shares an uncompromised 24/7 on-call rotation to guarantee the uptime and API contract testing of integration webhooks.