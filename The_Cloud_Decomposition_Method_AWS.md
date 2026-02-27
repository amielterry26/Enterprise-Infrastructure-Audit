# The Cloud Decomposition Method

## A Systems-Based Approach to AWS Infrastructure Assessment

------------------------------------------------------------------------

## I. The Auditor's Stance

When entering an unfamiliar AWS environment, resist the urge to optimize
immediately.

Do not begin by deleting resources.\
Do not begin by resizing instances.\
Do not begin by enforcing best practices.

Begin by orienting.

The purpose of this methodology is not to teach AWS services. It is to
teach structured decomposition --- the ability to walk into complexity
and break it into intelligible parts without becoming reactive.

Observation precedes judgment.\
Structure precedes optimization.\
Intent precedes intervention.

------------------------------------------------------------------------

## II. Define Intent Before Touching the Console

Before opening the AWS console, clarify why the audit exists.

Typical triggers include:

-   Cost pressure or unexplained billing growth
-   Security concerns or audit requirements
-   Migration initiatives (cloud-to-cloud or hybrid expansion)
-   Performance instability
-   Organizational maturity reset

Ask stakeholders:

-   What problem are you trying to solve?
-   What changed recently?
-   What does "success" look like after this audit?
-   Who currently owns architectural decisions?
-   How mature is the internal cloud knowledge?

Without intent, every service appears equally important.\
With intent, priorities emerge.

------------------------------------------------------------------------

## III. Establish System Shape (Bird's Eye Mapping)

Before diving into individual services, map the terrain.

Inventory at the macro level:

-   Regions in use
-   Accounts and account segmentation
-   VPC topology
-   Subnet distribution
-   Core service categories (compute, storage, database, networking,
    security)

You are drawing a map before exploring the terrain.

At this stage, do not judge.\
Document only what exists.

Key questions:

-   Is the topology centralized or fragmented?
-   Are environments (dev, staging, prod) clearly separated?
-   Is naming consistent?
-   Does structure suggest intentional design or organic growth?

------------------------------------------------------------------------

## IV. Decompose by Layer

Each major AWS domain should be evaluated using the same four-part lens.

### 1. Observation --- What Exists?

Document the current state.

For Compute: - EC2, ECS, EKS, Lambda, App Runner, Fargate, Lightsail

For Networking: - VPCs, CIDRs, route tables, NAT gateways, IGWs, NACLs

For Databases: - RDS, Aurora, DynamoDB, ElastiCache

For Storage: - S3 buckets, EBS volumes, snapshots, lifecycle rules

For Security & IAM: - IAM users, roles, policies, group structures -
Security groups - Encryption configuration

For Observability: - CloudWatch - CloudTrail - AWS Config - Logging
centralization

Do not optimize yet. Document first.

------------------------------------------------------------------------

### 2. Pattern Recognition --- What Does This Suggest?

Look for signals:

-   Redundant services
-   Overlapping VPCs
-   Inconsistent environment parity
-   Mixed security postures
-   Orphaned resources
-   Unclear ownership

Architecture reveals itself through patterns.

------------------------------------------------------------------------

### 3. Inquiry --- What Questions Does This Raise?

Examples:

-   Why are there five VPCs?
-   Why are production and staging identical in cost profile?
-   Why do individual IAM users exist without group structure?
-   Why are NAT gateways active in low-traffic environments?
-   Why are EC2 instances used for workloads that could be serverless?

The goal is not to accuse.\
The goal is to surface architectural friction.

------------------------------------------------------------------------

### 4. Stability Assessment --- What Would Predictability Look Like?

Assess systems by stability, not size.

Instead of asking: "How many EC2 instances?"

Ask: - Is lifecycle controlled? - Is scaling predictable? - Is failure
isolated? - Is blast radius limited? - Is access bounded and
intentional?

Stability is the metric of maturity.

------------------------------------------------------------------------

## V. Detect Drift and Architectural Entropy

Architectural drift occurs gradually.

Common indicators:

-   Inconsistent tagging and naming
-   Environment asymmetry
-   Security groups with overly permissive rules
-   Manual provisioning without infrastructure-as-code
-   Services created during experimentation that were never removed
-   Backup strategies that overlap or conflict

Drift is not failure.\
Drift is unmanaged growth.

The role of the auditor is to detect it before it compounds.

------------------------------------------------------------------------

## VI. Assess Alignment with Business Intent

Now compare findings with original objectives.

Ask:

-   Does compute structure match workload patterns?
-   Does database strategy match data complexity?
-   Is cost proportional to revenue or scale?
-   Does security posture match risk tolerance?
-   Does observability match operational expectations?

Alignment is the intersection of architecture and purpose.

------------------------------------------------------------------------

## VII. Decision Philosophy

Only after observation and analysis should intervention begin.

All changes should answer:

-   What instability does this reduce?
-   What misalignment does this correct?
-   What complexity does this eliminate?
-   What risk does this mitigate?

Typical intervention categories:

-   Remove (orphaned or redundant resources)
-   Consolidate (VPCs, security groups, IAM structures)
-   Harden (networking rules, encryption enforcement)
-   Migrate (right-size compute, adjust database models)
-   Leave intact (if aligned and stable)

Not every finding requires action.\
Some require documentation.

------------------------------------------------------------------------

## VIII. Implementation Discipline

Every architectural change must follow controlled execution:

1.  Define scope
2.  Define expected outcome
3.  Define rollback path
4.  Implement incrementally
5.  Validate post-change
6.  Monitor for regression

Architecture is not improved through aggression.\
It is improved through disciplined iteration.

------------------------------------------------------------------------

## IX. Final Audit Output

An effective audit should produce:

-   A mapped system topology
-   A documented list of anomalies
-   A categorized risk profile (low / medium / high)
-   A prioritized remediation roadmap
-   A governance reset recommendation (if required)

The final deliverable should demonstrate:

"I know how to decompose this environment and make structured
decisions."

------------------------------------------------------------------------

## Closing Principle

The purpose of this method is not to memorize AWS services.

It is to cultivate the ability to enter any cloud environment, separate
observation from judgment, decompose complexity into layers, and align
infrastructure with intent.

If this method is internalized, the practitioner will not simply perform
audits.

They will understand systems.
