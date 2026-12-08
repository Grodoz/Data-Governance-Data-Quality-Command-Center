# Database Design Specification

## Enterprise Data Governance & Data Quality Command Center

### Version 1.0

---

# Purpose

This document defines the physical database architecture for the Enterprise Data Governance & Data Quality Command Center.

The specification translates the logical data model into a relational SQL Server design including:

- Tables
- Primary Keys
- Foreign Keys
- Indexes
- Constraints
- Naming Standards
- Data Quality Controls

---

# Database Platform

## Database Engine

```text
Microsoft SQL Server
```

## Data Access Technology

```text
Entity Framework Core
```

## Database Name

```text
DataGovernanceCommandCenter
```

---

# Database Naming Standards

---

## Tables

### Format

```text
PascalCase

Singular
```

Examples:

```text
DataDomain

DataOwner

DataSteward

CriticalDataElement
```

---

## Primary Keys

### Format

```text
<TableName>Id
```

Examples:

```text
DataDomainId

RuleId

IssueId
```

---

## Foreign Keys

### Format

```text
ReferencedTableId
```

Examples:

```text
DataDomainId

DataOwnerId

RuleId
```

---

## Indexes

### Format

```text
IX_<Table>_<Column>
```

Examples:

```text
IX_DataDomain_DomainName

IX_DataQualityIssue_Status
```

---

## Foreign Keys

### Format

```text
FK_<ChildTable>_<ParentTable>
```

Examples:

```text
FK_DataDomain_DataOwner

FK_DataQualityRule_CriticalDataElement
```

---

# Table Specifications

---

# Table: DataOwner

## Purpose

Stores ownership assignments for governed information assets.

---

## Columns

| Column | Type | Null |
|----------|----------|----------|
| DataOwnerId | INT IDENTITY | No |
| FirstName | NVARCHAR(50) | No |
| LastName | NVARCHAR(50) | No |
| Email | NVARCHAR(255) | No |
| Department | NVARCHAR(100) | No |
| Status | NVARCHAR(25) | No |
| CreatedDate | DATETIME2 | No |

---

## Constraints

```text
PK_DataOwner

UQ_DataOwner_Email
```

---

# Table: DataSteward

## Purpose

Stores stewardship assignments.

---

## Columns

| Column | Type | Null |
|----------|----------|----------|
| DataStewardId | INT IDENTITY | No |
| FirstName | NVARCHAR(50) | No |
| LastName | NVARCHAR(50) | No |
| Email | NVARCHAR(255) | No |
| Department | NVARCHAR(100) | No |
| Status | NVARCHAR(25) | No |
| CreatedDate | DATETIME2 | No |

---

## Constraints

```text
PK_DataSteward

UQ_DataSteward_Email
```

---

# Table: DataDomain

## Purpose

Stores governed business domains.

---

## Columns

| Column | Type | Null |
|----------|----------|----------|
| DataDomainId | INT IDENTITY | No |
| DomainName | NVARCHAR(100) | No |
| Description | NVARCHAR(1000) | Yes |
| DataOwnerId | INT | No |
| DataStewardId | INT | No |
| Status | NVARCHAR(25) | No |
| CreatedDate | DATETIME2 | No |
| UpdatedDate | DATETIME2 | No |

---

## Constraints

```text
PK_DataDomain

UQ_DataDomain_DomainName

FK_DataDomain_DataOwner

FK_DataDomain_DataSteward
```

---

# Table: BusinessGlossaryTerm

## Purpose

Stores approved business terminology.

---

## Columns

| Column | Type |
|----------|----------|
| GlossaryTermId | INT IDENTITY |
| DataDomainId | INT |
| TermName | NVARCHAR(200) |
| Definition | NVARCHAR(MAX) |
| Status | NVARCHAR(25) |
| CreatedDate | DATETIME2 |
| UpdatedDate | DATETIME2 |

---

## Constraints

```text
PK_BusinessGlossaryTerm

UQ_BusinessGlossaryTerm_TermName

FK_BusinessGlossaryTerm_DataDomain
```

---

# Table: CriticalDataElement

## Purpose

Stores business-critical data assets.

---

## Columns

| Column | Type |
|----------|----------|
| CDEId | INT IDENTITY |
| DataDomainId | INT |
| DataOwnerId | INT |
| DataStewardId | INT |
| ElementName | NVARCHAR(200) |
| BusinessDefinition | NVARCHAR(MAX) |
| CriticalityLevel | NVARCHAR(25) |
| Status | NVARCHAR(25) |

---

## Constraints

```text
PK_CriticalDataElement

FK_CriticalDataElement_DataDomain

FK_CriticalDataElement_DataOwner

FK_CriticalDataElement_DataSteward
```

---

# Table: DataQualityRule

## Purpose

Defines measurable quality controls.

---

## Columns

| Column | Type |
|----------|----------|
| RuleId | INT IDENTITY |
| CDEId | INT |
| RuleName | NVARCHAR(200) |
| RuleType | NVARCHAR(50) |
| RuleDescription | NVARCHAR(MAX) |
| Severity | NVARCHAR(25) |
| Status | NVARCHAR(25) |

---

## Constraints

```text
PK_DataQualityRule

UQ_DataQualityRule_RuleName

FK_DataQualityRule_CriticalDataElement
```

---

# Table: DataQualityIssue

## Purpose

Tracks quality exceptions.

---

## Columns

| Column | Type |
|----------|----------|
| IssueId | INT IDENTITY |
| RuleId | INT |
| DataDomainId | INT |
| AssignedStewardId | INT |
| IssueNumber | NVARCHAR(30) |
| Description | NVARCHAR(MAX) |
| Severity | NVARCHAR(25) |
| Status | NVARCHAR(25) |
| CreatedDate | DATETIME2 |
| DueDate | DATETIME2 |
| ResolvedDate | DATETIME2 |

---

## Constraints

```text
PK_DataQualityIssue

UQ_DataQualityIssue_IssueNumber

FK_DataQualityIssue_DataQualityRule

FK_DataQualityIssue_DataDomain

FK_DataQualityIssue_DataSteward
```

---

# Table: IssueHistory

## Purpose

Stores issue status changes.

---

## Columns

| Column | Type |
|----------|----------|
| HistoryId | INT IDENTITY |
| IssueId | INT |
| PreviousStatus | NVARCHAR(25) |
| NewStatus | NVARCHAR(25) |
| ChangeDate | DATETIME2 |
| ChangedBy | NVARCHAR(100) |
| Notes | NVARCHAR(MAX) |

---

## Constraints

```text
PK_IssueHistory

FK_IssueHistory_DataQualityIssue
```

---

# Table: QualityScoreHistory

## Purpose

Stores historical quality measurements.

---

## Columns

| Column | Type |
|----------|----------|
| ScoreId | INT IDENTITY |
| DataDomainId | INT |
| MeasurementDate | DATETIME2 |
| CompletenessScore | DECIMAL(5,2) |
| ValidityScore | DECIMAL(5,2) |
| UniquenessScore | DECIMAL(5,2) |
| ConsistencyScore | DECIMAL(5,2) |
| TimelinessScore | DECIMAL(5,2) |
| OverallScore | DECIMAL(5,2) |

---

## Constraints

```text
PK_QualityScoreHistory

FK_QualityScoreHistory_DataDomain
```

---

# Table: SourceSystem

## Purpose

Stores source system metadata.

---

## Columns

| Column | Type |
|----------|----------|
| SourceSystemId | INT IDENTITY |
| SystemName | NVARCHAR(200) |
| SystemOwner | NVARCHAR(100) |
| Description | NVARCHAR(MAX) |
| Status | NVARCHAR(25) |

---

## Constraints

```text
PK_SourceSystem

UQ_SourceSystem_SystemName
```

---

# Table: SourceSystemCDE

## Purpose

Bridge table linking source systems to critical data elements.

---

## Columns

| Column | Type |
|----------|----------|
| SourceSystemCDEId | INT IDENTITY |
| SourceSystemId | INT |
| CDEId | INT |
| Status | NVARCHAR(25) |
| CreatedDate | DATETIME2 |

---

## Constraints

```text
PK_SourceSystemCDE

FK_SourceSystemCDE_SourceSystem

FK_SourceSystemCDE_CriticalDataElement

UQ_SourceSystem_CDE
```

---

# Data Quality Controls

---

## Domain Name Uniqueness

Enforcement:

```sql
UNIQUE (DomainName)
```

---

## Glossary Term Uniqueness

Enforcement:

```sql
UNIQUE (TermName)
```

---

## Rule Name Uniqueness

Enforcement:

```sql
UNIQUE (RuleName)
```

---

## Issue Number Uniqueness

Enforcement:

```sql
UNIQUE (IssueNumber)
```

---

## Steward Email Uniqueness

Enforcement:

```sql
UNIQUE (Email)
```

---

## Owner Email Uniqueness

Enforcement:

```sql
UNIQUE (Email)
```

---

# Check Constraints

---

## Domain Status

Allowed Values:

```text
Active

Inactive
```

---

## Rule Types

Allowed Values:

```text
Completeness

Validity

Uniqueness

Consistency

Timeliness
```

---

## Issue Severity

Allowed Values:

```text
Critical

High

Medium

Low
```

---

## Issue Status

Allowed Values:

```text
New

Assigned

In Progress

Resolved

Closed
```

---

## Criticality Level

Allowed Values:

```text
High

Medium

Low
```

---

# Performance Optimization

## Recommended Indexes

```text
IX_DataQualityIssue_Status

IX_DataQualityIssue_Severity

IX_DataQualityIssue_AssignedStewardId

IX_DataQualityRule_RuleType

IX_CriticalDataElement_DataDomainId

IX_QualityScoreHistory_MeasurementDate
```

---

# Version 1.0 Database Deliverables

The physical database shall support:

✅ Governance

✅ Stewardship

✅ Ownership

✅ Business Glossary

✅ Critical Data Elements

✅ Data Quality Rules

✅ Issue Management

✅ Issue History

✅ Quality Scorecards

✅ Trend Reporting

✅ Executive Dashboard

✅ Steward Dashboard

✅ Governance Dashboard

---

# Next Phase

Following database approval:

1. Entity Framework Model Design
2. DbContext Design
3. ViewModel Design
4. Controller Design
5. Dashboard Implementation
6. Application Development
