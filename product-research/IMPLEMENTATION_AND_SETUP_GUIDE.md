# IFS Ultimo — Implementation & Setup Guide

## 1. Implementation Phases
1. **Edition & Scope Alignment:** Select target IFS Ultimo edition/modules (Maintenance, Inventory, Purchasing, HSE/Permits, Healthcare/Fleet) and define multi-site structure.
2. **Core Data & Hierarchy Setup:** Configure Sites, Locations/Spaces, Equipment/Object types, Cost Centers, Departments, and Employees (often automated via SCIM/HelloID provisioning).
3. **Workflow & Safety Configuration:** Set up Job/Work Order statuses, Preventive Maintenance Concepts, Permit-to-Work/LOTO gates, and Mobile offline profiles.
4. **API & ERP Integration:** Generate Ultimo REST API keys, configure REST endpoints (see `specs/ultimo-rest-api-guide.md`), and connect ERP (SAP, Microsoft Dynamics, Exact, Oracle) and BMS/IIoT.
5. **Training & Go-Live:** Role-based training for planners, technicians, and safety officers; phased site rollout.

## Verified Sources
- https://developer.ultimo.net/llms.txt
- https://developer.ultimo.net/api-guide/rest.md