# Tesla Production & Demand Planning Suite

A full reporting infrastructure project simulating Tesla's 
production and demand planning environment.

## Overview
Four-dashboard Tableau suite covering sales actuals vs plan, 
production output by factory, delivery timeline adherence, 
and exception management.

## Live Dashboard
<img width="2198" height="1398" alt="Overview" src="https://github.com/user-attachments/assets/e55495c0-930c-43e8-b3f0-ada115723c6e" />
<img width="2198" height="1398" alt="Production" src="https://github.com/user-attachments/assets/79a5c1f9-c2c7-483d-a895-4ac62f55395a" />
<img width="2198" height="1398" alt="Delivery" src="https://github.com/user-attachments/assets/dcf3fe1e-72c1-415e-aa12-8e2ca705bb93" />
<img width="2198" height="1398" alt="Exceptions" src="https://github.com/user-attachments/assets/f62c0bee-9827-4696-be44-7397f316ba65" />

Tableau Public link: [tesla-planning-analytics](https://public.tableau.com/views/TeslaProductionDemandPlanningSuite/Overview?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

## Stack
SQL · Python (pandas) · Tableau · D3.js

## Dashboards
- Overview: Sales actuals vs plan, demand by region, supply-demand balance
- Production: Output vs forecast by factory, weekly run rate
- Delivery: Timeline adherence vs 20-day target, regional risk
- Exceptions: Critical/warning/resolved trend, exception log

## Key Design Principles
- Exception-first: surfaces risk before it becomes a problem
- Signal-noise framework: every metric answers a real decision
- Semantic color: red = risk, green = on-track, amber = monitor
