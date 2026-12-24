# IFS Ultimo — Product Overview & Architecture

**Target @Marll22 Repository:** `Marll22/HelloID-Conn-Prov-Target-Ultimo`
**Category:** Enterprise Asset Management (EAM) / Cloud CMMS (part of IFS)
**Primary Industries:** Manufacturing, Logistics & Maritime, Infrastructure, Healthcare, Facilities, Fleet

## 1. Core Architecture & Data Model
IFS Ultimo is a cloud SaaS EAM platform known for rapid deployment, strong European/global manufacturing & healthcare footprint, EHS/HSE safety integration (Permit to Work, LOTO, Incidents), and a clean, well-documented REST API + developer portal (`developer.ultimo.net`).

### Primary Entities
- **Equipment / Objects & Locations:** Structured asset/object register, functional hierarchies, spaces/buildings, and fleet units.
- **Jobs / Work Orders & Maintenance Concepts:** Corrective jobs, preventive maintenance concepts, inspections, routes, and contractor dispatch.
- **EHS / HSE Safety:** Lockout/Tagout (LOTO), Work Permits, Management of Change (MoC), and Safety Incidents integrated directly into work order workflows.
- **Inventory, Purchasing & Contracts:** Warehouses, articles/spare parts, purchase orders, suppliers, and SLA/service contracts.
- **Identity & Users:** Employees, Departments, Cost Centers, and identity provisioning (e.g., HelloID connector).

## 2. Standout Differentiators for Nuvolo Bot to Study
1. **Integrated EHS / Permit-to-Work + LOTO:** Safety permits and LOTO isolations are native, gated steps inside the maintenance work order lifecycle.
2. **Agent-Ready Developer Portal (`developer.ultimo.net`):** Publishes both `llms.txt` and an official GitBook MCP server (`https://developer.ultimo.net/~gitbook/mcp`) for AI-assisted integration development.
3. **Modular Software Editions:** Clean edition packaging (EAM, Fleet, Healthcare/Biomed, Infra) sharing one core data model.

## Verified Sources
- https://developer.ultimo.net/llms.txt
- https://developer.ultimo.net/api-guide/rest.md
- https://www.ifs.com/solutions/ifs-ultimo-eam