# Enterprise Systems Assessment Framework

*(Microsoft‑Heavy / Corporate Infrastructure Focused)*

------------------------------------------------------------------------

## Purpose

This document provides a structured method for reviewing enterprise IT
environments, particularly those centered around Microsoft
technologies.\
It is designed to be practical, transferable, and usable across
organizations of different sizes.

The goal is  to:

-   Understand how the environment is structured
-   Identify risks, inefficiencies, or gaps
-   Align systems with organizational intent
-   Provide clear, actionable findings

This framework can be used for routine reviews, migrations,
modernization efforts, cost optimization, or general system health
assessments.

------------------------------------------------------------------------

# Phase 1 -- Engagement & Context Gathering

Before logging into any admin portal, gather context.

### 1. Organizational Framing

Document:

-   What prompted?
-   What outcomes are expected?
-   What current concerns (if any) exist?
-   Is this routine, reactive, or part of a larger initiative?
-   Who are the key stakeholders?

Clarify:

-   Is the environment cloud-only, hybrid, or primarily on-premises?
-   Is IT fully internal, co-managed, or outsourced to an MSP?
-   Are there compliance or legal requirements affecting retention,
    backups, or licensing that need to be noted up front?

This stage defines scope and intent.

------------------------------------------------------------------------

# Phase 2 -- Map the Terrain (Bird's-Eye Overview)

Do not dive into configuration details yet.

Start with a broad inventory.

### Infrastructure Overview

Document:

-   Tenant structure (single vs multiple)
-   Domains in use
-   Hybrid configuration (Active Directory, Azure AD / Entra ID sync)
-   On-premises servers (if any)
-   Virtual machines (Azure or local)
-   Third-party SaaS platforms
-   Email platform and mail flow configuration
-   Backup solution(s)

Understand where data lives and who controls it.

------------------------------------------------------------------------

# Phase 3 -- Inventory & System Surface Review

Now move into structured review by domain.

------------------------------------------------------------------------

## Identity & Access

Review:

-   Number of Global Admin accounts
-   Role assignments and privilege distribution
-   MFA enforcement
-   Conditional Access policies
-   External user access
-   Service accounts
-   Password management approach

Questions to consider:

-   Are privileges aligned with role responsibilities?
-   Are former users fully deprovisioned?
-   Is there separation between standard users and administrative roles?
-   Is identity centrally managed or fragmented?

------------------------------------------------------------------------

## Licensing & Cost Review

Start broad before getting specific.

Review:

-   Total number of licenses vs active users
-   Unassigned licenses
-   Inactive accounts consuming licenses
-   Major subscription categories
-   Overall monthly spend trends
-   Duplicate or overlapping services

If available, use Microsoft billing dashboards or subscription reports
to identify:

-   Cost spikes
-   Unused subscriptions
-   Storage growth trends
-   Backup or archival cost accumulation

Focus on patterns rather than isolated line items.

------------------------------------------------------------------------

## Collaboration & Data Systems

Review:

-   SharePoint structure
-   Teams sprawl and lifecycle
-   OneDrive storage usage
-   External sharing configuration
-   Retention policies

Look for:

-   Unmanaged site proliferation
-   Orphaned Teams or SharePoint sites
-   Excessive external sharing
-   Lack of retention controls

------------------------------------------------------------------------

## Device & Endpoint Management

If applicable, review:

-   Device enrollment status
-   Management platform usage
-   Patch compliance
-   Endpoint security posture
-   BYOD policies

Questions:

-   Are all corporate devices enrolled?
-   Are there unmanaged endpoints?
- Are there third party endpoint managemnet software in place?
-   Are updates automated or manual?

------------------------------------------------------------------------

## Server & Workload Review

If hybrid or Azure-based workloads exist:

Review:

-   Virtual machine inventory
-   Backup coverage
-   Update processes
-   Access controls
-   Monitoring configuration

Assess whether workloads:

-   Have documented ownership
-   Are actively maintained
-   Have defined recovery procedures

------------------------------------------------------------------------

## Security Controls

Review:

-   MFA enforcement rate
-   Email protection configuration
-   Audit logging
-   Alerting mechanisms
-   Data loss prevention policies
-   Backup integrity

Assess whether security controls are:

-   Reactive or proactive
-   Documented or ad-hoc
-   Centrally monitored or siloed

------------------------------------------------------------------------

# Phase 4 -- Structured Health Assessment

At this stage, shift from observation to evaluation.

For each domain, assess:

-   Stability
-   Clarity of ownership
-   Cost efficiency
-   Security posture
-   Operational maturity
-   Any clarifying questions to ask leadership. 

Document findings in clear language:

-   Observation
-   Risk level (Low / Medium / High)
-   Business impact
-   Recommendation

Avoid assumptions. Tie recommendations to documented evidence.

------------------------------------------------------------------------

# Phase 5 -- Findings & Recommendation Summary

Summarize:

-   Top risks
-   Quick wins
-   Cost optimization opportunities
-   Structural improvements
-   Long-term strategic considerations

Recommendations should be:

-   Practical
-   Scoped
-   Prioritized
-   Aligned with stakeholder goals

------------------------------------------------------------------------

# Phase 6 -- Implementation Planning (If Requested)

If moving forward with change:

Define:

-   Scope of work
-   Change order
-   Validation steps
-   Rollback considerations
-   Ownership per action item

This phase converts assessment into action.

------------------------------------------------------------------------

# Core Principle

The objective of this framework is to help the engineer decompose
complex environments into understandable domains, assess them
methodically, and make reasoned decisions based on context rather than
assumption.

It is designed to support thoughtful systems analysis --- not just
service inspection.

Authored by: Amiel Terry & __*Arcane Systems LLC*__ 🧙🏾‍♂️