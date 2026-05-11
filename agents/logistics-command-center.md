# Logistics Command Center Report Bot

## Overview

The Logistics Command Center Report Bot is a central logistics reporting concept that unifies shipment, warehouse, cost, risk, fulfillment, and carrier insights into one conversational AI experience. It is designed to support Arabic and English business questions and return executive-ready KPI answers, tables, and recommended actions.

## Business Problem

Logistics teams often need to collect information from multiple Oracle EBS screens, reports, and operational teams before understanding shipment status, warehouse performance, carrier delays, or fulfillment risk. This creates delays in decision-making and makes it harder for managers to get a single operational picture.

## Target Users

- Logistics managers
- Warehouse supervisors
- Supply chain analysts
- Operations executives
- Customer service teams
- Finance users reviewing logistics costs

## Inputs

- Natural-language questions in Arabic or English
- Shipment numbers, order numbers, customer names, item numbers, or date ranges
- Warehouse, carrier, region, or organization filters
- User role and data access permissions
- Oracle EBS logistics and order management data

## Processing Logic

The bot identifies the user's intent, maps the question to relevant logistics KPIs, applies user filters, retrieves read-only ERP data, calculates summary metrics, and produces a concise answer. When useful, it also highlights exceptions such as late shipments, high-cost carriers, delayed fulfillment, or warehouse bottlenecks.

## Oracle EBS Data Sources

Conceptual Oracle EBS sources may include Order Management, Shipping Execution, Inventory, Warehouse Management, and Purchasing data. Relevant tables or views may include sales order headers and lines, delivery details, shipment records, inventory transactions, carrier information, and organization-level warehouse data.

## Expected Outputs

- Natural-language KPI answers
- Shipment and fulfillment summary tables
- Dashboard-ready metrics
- Carrier performance insights
- Delay and risk alerts
- Recommended operational actions

## Example Questions

- What shipments are delayed this week?
- Show me fulfillment performance by warehouse for this month.
- Which carriers have the highest delay rate?
- What are the top logistics cost risks in the current quarter?
- ما هي الشحنات المتأخرة لهذا الأسبوع؟

## Status

Concept / PRD / prototype design.

## Notes

This is a portfolio documentation project. It does not include credentials, real production data, client-specific information, or live Oracle EBS access.
