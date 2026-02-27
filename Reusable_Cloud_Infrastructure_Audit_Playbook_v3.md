
# Reusable Cloud Infrastructure Audit & Rationalization Playbook (v3)

---

## Purpose of This Document

This playbook is designed to serve as a reusable, consultant‑grade framework for auditing, rationalizing, and restructuring cloud infrastructure environments.  
It is not tied to any single AWS account or architecture. Instead, it provides a structured approach that can be applied to:

- Cost optimization initiatives
- Migration readiness assessments
- Change‑state transformations
- Security posture evaluations
- Technical debt reduction efforts
- General environment health diagnostics

The framework follows a staged model:

1. Clarify intent  
2. Gather information (without premature conclusions)  
3. Assess health and risk  
4. Design interventions  
5. Execute and validate  

The goal is structured understanding before structured change.

---

# Phase 1 — Engagement Framework & Objective Definition

Before opening the AWS console, clarify intent.

Every audit begins with context. Understanding *why* the audit exists determines how deep to go and what trade‑offs matter most.

### Typical Audit Categories

- Cost optimization
- Migration planning (to/from cloud, hybrid, multi‑cloud)
- Security review
- Change‑state initiative
- Infrastructure restructuring
- Post‑incident recovery
- Unknown environment takeover

### Stakeholder Questions

- What triggered this audit?
- What concerns exist today?
- Are costs increasing unexpectedly?
- Is the environment undocumented?
- Is this migration‑driven or stability‑driven?
- What level of downtime tolerance exists?
- Who currently has production access?
- Is there existing documentation? Where?

### Organizational Context

Understand:

- Cloud maturity (native start vs migrated)
- In‑house team vs contractor‑built
- Size of engineering org
- Compliance requirements (SOC2, HIPAA, ISO, etc.)
- Growth expectations (stable vs scaling)

This stage prevents solving the wrong problem.

---

# Phase 2 — Information Gathering (Bird’s‑Eye Mapping)

At this stage, do not make decisions. Map the terrain.

Think of this as reconstructing the architecture before modifying it.

---

## 2.1 Cost Surface Mapping

Cost Explorer provides one of the clearest overviews of environment structure because everything that runs incurs cost.

Review:

- 3–6 month spend trends
- Top 5 services by cost
- Always‑on services
- Scaling services
- Spikes or anomalies
- Cross‑region charges
- NAT gateway spend
- Data transfer charges

Look for patterns, not conclusions.

---

## 2.2 Region & Account Topology

Inventory:

- Regions in use
- Multi‑account structure (prod/dev/staging)
- Cross‑region replication
- DR patterns

Multiple regions often imply:
- Disaster recovery design
- Historical experiments
- Incomplete decommissioning

Document — do not judge yet.

---

## 2.3 Networking & VPC Topology

Map:

- VPC count
- CIDR block overlap
- Subnet segmentation (public/private/isolated)
- Route tables
- Internet gateways
- NAT gateways
- VPC peering / Transit Gateway
- Load balancers (ALB/NLB)

Red flags to watch for:

- 0.0.0.0/0 overly permissive rules
- Multiple unused NAT gateways
- Excess VPC sprawl
- Overlapping CIDR blocks blocking future scaling

Networking determines blast radius and cost surface.

---

## 2.4 Compute Inventory

Group compute into categories before evaluating:

### A. Full Server Models
- EC2
- Lightsail

### B. Container Orchestrated
- ECS
- EKS
- Fargate

### C. Serverless / Function‑Driven
- Lambda
- App Runner

### D. Edge & CDN Compute
- CloudFront functions
- Lambda@Edge

Document:

- Which model is dominant?
- Is there consistency?
- Is compute over‑provisioned?
- Are dev/staging environments always on?
- Are instances right‑sized?

Trade‑off awareness:

- EC2 → maximum flexibility, higher operational overhead
- Containers → portability, orchestration complexity
- Serverless → minimal maintenance, event‑driven limits

Do not optimize yet. Map usage patterns first.

---

## 2.5 Database & State Layer Review

Identify:

- Relational databases (RDS, Aurora)
- NoSQL (DynamoDB)
- Caching (Redis/ElastiCache)
- Read replicas
- Multi‑AZ configuration
- Backup policies
- PITR status

Ask:

- What questions does the business ask of the data?
- Are complex joins required?
- Is the database underutilized?
- Is it over‑engineered?
- Are there staging databases left running?

Relational is often default due to flexibility.  
But default does not mean necessary.

---

## 2.6 Storage & Data Layer

Inventory:

- S3 buckets
- Versioning status
- Lifecycle rules
- Cross‑region replication
- Backup buckets
- Public exposure settings

Classify buckets:

- Static hosting
- Application storage
- Backup
- Experimental / residual

Look for inconsistency in governance patterns.

---

## 2.7 Security & IAM Surface

Inventory:

- IAM users
- IAM roles
- IAM groups
- Inline vs managed policies
- Access keys age
- Root usage
- MFA enforcement
- Security groups
- NACL configuration

Red flags:

- Many users, few groups
- Long‑lived access keys
- Overly broad policies
- Admin permissions everywhere

Security posture defines long‑term survivability.

---

## 2.8 Observability & Drift Controls

Assess logging and monitoring systems.

Look for:

- CloudWatch metrics and alarms
- CloudWatch log groups
- CloudTrail configuration (account activity logging)
- AWS Config rules
- Centralized logging architecture
- Retention policies
- Alert routing (SNS, Slack, PagerDuty)

Ask:

- Would we detect misuse?
- Would we detect cost anomalies?
- Would we detect drift from intended state?

An environment without observability is operating blind.

---

# Phase 3 — Health Assessment & Pattern Recognition

Now begin analysis.

Separate two types of analysis:

1. Analysis to understand  
2. Analysis to intervene  

### Evaluate Impact

For each finding:

- Is it financial?
- Is it security‑related?
- Is it architectural debt?
- Is it operational fragility?

### Risk Classification

- Low risk — cleanup candidate
- Medium risk — needs alignment
- High risk — immediate remediation
- Critical — business exposure

Group findings by theme rather than service.

Patterns matter more than individual misconfigurations.

---

# Phase 4 — Strategic Decision Design

Only now do decisions occur.

For each intervention:

- What problem does this solve?
- What trade‑off is introduced?
- What new complexity appears?
- What cost shifts occur?

Examples:

- Consolidate VPCs → simpler routing, reduced NAT cost, potential migration friction
- Migrate RDS → lower cost, reduced query flexibility
- Convert EC2 dev to serverless → lower idle cost, higher cold start considerations

Every decision carries a trade‑off.

Document both sides.

---

# Phase 5 — Implementation Framework

Structure execution carefully.

### Change Plan

- Define scope
- Define rollback
- Define validation criteria
- Schedule maintenance windows

### Post‑Change Validation

- Verify metrics
- Confirm cost deltas
- Confirm security posture
- Confirm performance stability

Never optimize without validation.

---

# Phase 6 — Maturity Scoring (Optional)

Assess overall maturity:

- Level 1 — Ad hoc / Experimental
- Level 2 — Structured but inconsistent
- Level 3 — Governed and documented
- Level 4 — Automated and policy‑driven
- Level 5 — Proactive optimization culture

This helps guide long‑term roadmap conversations.

---

# Closing Philosophy

This playbook prioritizes:

- Structured mapping before action
- Pattern recognition before optimization
- Risk classification before execution
- Trade‑off awareness before migration

Cloud environments rarely fail due to one misconfiguration.  
They drift due to unmanaged complexity.

The role of an audit is not to “fix things quickly.”  
It is to restore architectural intentionality.
