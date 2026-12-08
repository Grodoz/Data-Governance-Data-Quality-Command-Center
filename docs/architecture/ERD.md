# Entity Relationship Diagram (ERD)

## Enterprise Data Governance & Data Quality Command Center

### Version 1.0

---

# Purpose

This document defines the logical and physical relationships between governance, stewardship, quality management, and reporting entities within the Enterprise Data Governance & Data Quality Command Center.

The ERD serves as the foundation for:

- Database Design
- Entity Framework Models
- Business Rules
- Dashboard Development
- Reporting
- Testing

---

# Conceptual ERD

```text
                          +----------------+
                          |   Data Owner   |
                          +----------------+
                                   |
                                   | 1:M
                                   |
                                   v

+----------------+        +----------------+
| Data Steward   |------->| Data Domain    |
+----------------+ 1:M    +----------------+
                                   |
             +---------------------+-------------------+
             |                                         |
             | 1:M                                     | 1:M
             v                                         v

+-------------------------+          +-------------------------+
| Business Glossary Term  |          | Critical Data Element   |
+-------------------------+          +-------------------------+
                                                 |
                                                 | 1:M
                                                 v

                                  +-------------------------+
                                  | Data Quality Rule       |
                                  +-------------------------+
                                                 |
                                                 | 1:M
                                                 v

                                  +-------------------------+
                                  | Data Quality Issue      |
                                  +-------------------------+
                                                 |
                     +---------------------------+------------------------+
                     |                                                    |
                     | 1:M                                                | 1:M
                     v                                                    v

          +-------------------------+                   +-------------------------+
          | Issue History           |                   | Quality Score History   |
          +-------------------------+                   +-------------------------+




+-------------------------+
| Source System           |
+-------------------------+
            |
            | M:M
            |
            v

+-------------------------+
| Critical Data Element   |
+-------------------------+
```

---

# Logical Data Model

---

# DataOwner

## Primary Key

```text
DataOwnerId
```

## Attributes

```text
FirstName

LastName

Email

Department

Status
```

## Relationships

```text
One Owner
    →
Many Data Domains
```

---

# DataSteward

## Primary Key

```text
DataStewardId
```

## Attributes

```text
FirstName

LastName

Email

Department

Status
```

## Relationships

```text
One Steward
    →
Many Data Domains

One Steward
    →
Many Data Quality Issues
```

---

# DataDomain

## Primary Key

```text
DataDomainId
```

## Foreign Keys

```text
DataOwnerId

DataStewardId
```

## Attributes

```text
DomainName

Description

Status
```

## Relationships

```text
One Domain
    →
Many Business Glossary Terms

One Domain
    →
Many Critical Data Elements

One Domain
    →
Many Data Quality Issues

One Domain
    →
Many Quality Scores
```

---

# BusinessGlossaryTerm

## Primary Key

```text
GlossaryTermId
```

## Foreign Key

```text
DataDomainId
```

## Attributes

```text
TermName

Definition

Status

CreatedDate

UpdatedDate
```

---

# CriticalDataElement

## Primary Key

```text
CDEId
```

## Foreign Keys

```text
DataDomainId

DataOwnerId

DataStewardId
```

## Attributes

```text
ElementName

BusinessDefinition

CriticalityLevel

Status
```

---

# DataQualityRule

## Primary Key

```text
RuleId
```

## Foreign Key

```text
CDEId
```

## Attributes

```text
RuleName

RuleType

RuleDescription

Severity

Status
```

---

# DataQualityIssue

## Primary Key

```text
IssueId
```

## Foreign Keys

```text
RuleId

DataDomainId

AssignedStewardId
```

## Attributes

```text
IssueNumber

Description

Severity

Status

CreatedDate

DueDate

ResolvedDate
```

---

# IssueHistory

## Primary Key

```text
HistoryId
```

## Foreign Key

```text
IssueId
```

## Attributes

```text
PreviousStatus

NewStatus

ChangeDate

ChangedBy

Notes
```

---

# QualityScoreHistory

## Primary Key

```text
ScoreId
```

## Foreign Key

```text
DataDomainId
```

## Attributes

```text
MeasurementDate

CompletenessScore

ValidityScore

UniquenessScore

ConsistencyScore

TimelinessScore

OverallScore
```

---

# SourceSystem

## Primary Key

```text
SourceSystemId
```

## Attributes

```text
SystemName

SystemOwner

Description

Status
```

---

# Bridge Table

## SourceSystemCDE

Purpose:

Supports the many-to-many relationship between Source Systems and Critical Data Elements.

---

## Primary Key

```text
SourceSystemCDEId
```

## Foreign Keys

```text
SourceSystemId

CDEId
```

---

## Attributes

```text
CreatedDate

Status
```

---

# Physical Relationships

## DataOwner → DataDomain

```text
1:M
```

A single owner may own multiple domains.

---

## DataSteward → DataDomain

```text
1:M
```

A steward may manage multiple domains.

---

## DataDomain → BusinessGlossaryTerm

```text
1:M
```

A domain contains many glossary terms.

---

## DataDomain → CriticalDataElement

```text
1:M
```

A domain contains many critical data elements.

---

## CriticalDataElement → DataQualityRule

```text
1:M
```

A critical data element may have multiple associated quality rules.

---

## DataQualityRule → DataQualityIssue

```text
1:M
```

A quality rule may generate many issues.

---

## DataQualityIssue → IssueHistory

```text
1:M
```

Each issue may contain multiple lifecycle events.

---

## DataDomain → QualityScoreHistory

```text
1:M
```

Each domain stores historical score measurements.

---

## SourceSystem ↔ CriticalDataElement

```text
M:M
```

A source system may contain many CDEs.

A CDE may exist within many source systems.

---

# Unique Constraints

## DataDomain

```text
DomainName UNIQUE
```

---

## BusinessGlossaryTerm

```text
TermName UNIQUE
```

---

## DataQualityRule

```text
RuleName UNIQUE
```

---

## DataQualityIssue

```text
IssueNumber UNIQUE
```

---

## SourceSystem

```text
SystemName UNIQUE
```

---

# Business Rules

## Ownership

Each Data Domain must have:

```text
Exactly One Data Owner
```

---

## Stewardship

Each Data Domain must have:

```text
Exactly One Steward
```

---

## Governance

Each Critical Data Element must belong to:

```text
Exactly One Data Domain
```

---

## Quality Monitoring

Each Data Quality Rule must be associated with:

```text
Exactly One Critical Data Element
```

---

## Issue Management

Each Data Quality Issue must:

```text
Reference a Rule

Reference a Domain

Be Assigned to a Steward
```

---

# Dashboard Dependencies

## Executive Dashboard

Consumes:

```text
DataQualityIssue

QualityScoreHistory

DataDomain
```

---

## Steward Dashboard

Consumes:

```text
DataQualityIssue

IssueHistory

DataSteward
```

---

## Governance Dashboard

Consumes:

```text
BusinessGlossaryTerm

CriticalDataElement

DataQualityRule
```

---

# Version 1.0 ERD Summary

The ERD supports:

✅ Governance

✅ Stewardship

✅ Ownership

✅ Quality Rule Management

✅ Issue Management

✅ Trend Reporting

✅ Dashboard Reporting

✅ Executive Scorecards

✅ Operational Monitoring

---

# Next Phase

Following ERD approval, development should proceed with:

1. Database Schema Design
2. Entity Framework Models
3. DbContext Design
4. ViewModel Design
5. Dashboard Wireframes
6. Application Development
