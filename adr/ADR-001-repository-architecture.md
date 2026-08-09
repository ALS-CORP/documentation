# ADR-001 - Repository Architecture

## Status

Accepted

## Date

2026-08-09

## Context

ALS-CORP is designed as a fictional enterprise cybersecurity
environment and practical engineering laboratory.

The project covers multiple technical domains, including:

- Documentation
- Infrastructure
- Active Directory
- Blue Team
- Red Team
- Cloud Security
- DevSecOps
- Automation
- Architecture and diagrams

The repository architecture must support clear separation
between these domains while maintaining centralized visibility
through the ALS-CORP GitHub organization.

## Problem

We need to decide whether ALS-CORP should use a monorepo or
multiple repositories.

## Options

### Option A — Monorepo

All ALS-CORP components would be maintained inside a single
Git repository.

Advantages:

- Centralized repository
- Simple initial structure
- Single version history
- Easier initial setup

Disadvantages:

- Different technical domains become tightly coupled
- Repository can become increasingly large and complex
- Permissions and workflows are less granular
- Individual domains are harder to present independently

### Option B — Multiple Repositories

Each major technical domain is maintained in a dedicated
repository inside the ALS-CORP GitHub organization.

Example:

- documentation
- infrastructure
- active-directory
- blue-team
- red-team
- cloud
- devsecops
- diagrams

Advantages:

- Clear separation of responsibilities
- Independent Git history
- Independent issues and pull requests
- Independent CI/CD workflows
- Easier organization of technical domains
- Better representation of an enterprise engineering structure

Disadvantages:

- More repositories to maintain
- Cross-repository changes require additional coordination
- Requires stronger organizational conventions

## Decision

ALS-CORP will use a multiple-repository architecture.

Each major technical domain will have its own repository
inside the ALS-CORP GitHub organization.

The documentation repository will serve as the central
documentation and governance repository.

## Rationale

The primary objective of ALS-CORP is to simulate the structure
and engineering practices of a real enterprise cybersecurity
environment.

Separating technical domains into dedicated repositories
provides clearer ownership boundaries, independent histories,
and independent development workflows.

This structure also improves portfolio presentation by
allowing each technical area to be explored independently
while remaining part of the same organizational ecosystem.

## Consequences

### Positive

- Better separation of technical domains
- Easier navigation
- Independent issue tracking
- Independent pull requests
- Independent CI/CD pipelines
- Clearer portfolio structure
- Better simulation of enterprise engineering practices

### Negative

- More repositories must be maintained
- Cross-domain changes require coordination
- Naming and documentation conventions become important

## Alternatives Rejected

### Monorepo

Rejected because the project intentionally represents
multiple technical domains operating within an enterprise
environment.

The additional organizational overhead of multiple repositories
is considered acceptable because it provides greater separation,
clarity and portfolio value.

## Review

This decision may be revisited if the architecture of ALS-CORP
changes significantly or if repository fragmentation becomes
an operational problem.