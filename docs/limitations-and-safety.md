# Limitations and Safety

This repository describes documentation-only concepts for Oracle EBS AI agents and report bots. Any real implementation would need security, governance, validation, and compliance review before use with enterprise data.

## Read-Only Access

The concepts are intended for read-only reporting and decision support. Agents should retrieve and summarize approved data without directly modifying Oracle EBS records.

## No Production Credentials

This repository must not contain production credentials, database passwords, API keys, tokens, connection strings, VPN details, or private environment configuration.

## No Direct Oracle Transaction Execution

The agents should not directly create, update, approve, pay, cancel, ship, receive, or post Oracle EBS transactions. Any transactional action should remain inside approved enterprise workflows.

## No Guessing Numbers

Agents should not invent financial, logistics, customer, or operational numbers. If data is missing, unavailable, restricted, or unclear, the response should say so and request the required context.

## Role-Based Access Control

Access should depend on the user's role, responsibility, organization, and approved data permissions. Users should only see data they are authorized to access.

## Audit Logs

Real implementations should log user requests, data access events, generated outputs, and approval steps where appropriate. Audit logs help support compliance, review, and incident investigation.

## Data Quality Dependency

Agent outputs depend on the quality, completeness, timeliness, and consistency of the underlying Oracle EBS data. Inaccurate master data, missing transactions, or inconsistent definitions can affect results.

## Human Approval for Financial Actions

Financial recommendations, payment decisions, credit actions, budget decisions, and risk responses should require human review and approval. The agent should support analysis, not replace accountable finance governance.

## Portfolio Scope

The files in this repository are designed for portfolio presentation and concept review. They do not represent deployed systems, production integrations, or client-specific implementations.
