# Architecture Overview

This document describes a high-level conceptual architecture for Oracle EBS AI agents and report bots. The design is intended for read-only reporting, summarization, and decision support.

## Conceptual Flow

```text
User Question
    -> AI Agent / Report Bot
    -> Intent Understanding
    -> Oracle EBS Data Layer
    -> KPI / Calculation Layer
    -> Natural Language Answer + Dashboard Output
```

## Layer Descriptions

## User Question

The user asks a business question in natural language. Questions may be in English or Arabic and may include filters such as date range, organization, customer, supplier, warehouse, shipment, or invoice.

## AI Agent / Report Bot

The agent acts as the conversational interface. It interprets the business request, validates the required context, and prepares a response format suitable for the user's role.

## Intent Understanding

The intent layer classifies the question, identifies required entities, maps the request to the correct business domain, and determines which metrics or reports are needed.

## Oracle EBS Data Layer

The data layer represents read-only access to approved Oracle EBS tables, views, APIs, or reporting extracts. Access should be controlled by role-based permissions and should not expose credentials to users or documentation.

## KPI / Calculation Layer

This layer calculates business metrics such as fulfillment rate, overdue amount, return cycle time, discount opportunity, risk range, or carrier delay rate. Calculations should be traceable and validated against finance or operations definitions.

## Natural Language Answer + Dashboard Output

The response layer returns concise business answers, KPI cards, tables, alerts, recommendations, or dashboard-ready summaries. The system should avoid guessing numbers when source data is incomplete or unavailable.

## Design Principles

- Keep Oracle EBS access read-only for reporting use cases.
- Separate natural-language reasoning from validated business calculations.
- Use role-based access control for every data request.
- Provide traceable outputs that can link back to source reports or records.
- Require human approval for financial or operational actions.
