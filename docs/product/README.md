# InventoryTransferForge product documentation

This directory records the current multi-echelon inventory allocation and inter-warehouse transfer concept, its boundaries, adjacent products, provisional naming status, and open discovery questions.

## Documents

- [Product overview](overview.md) — problem context, potential users, network inputs, and capability areas.
- [Capability scope and boundaries](scope.md) — shortage/surplus detection, transfer/replenishment ranking, data quality, and human approval.
- [Competitive landscape](competitive-landscape.md) — directional comparison with Blue Yonder, o9 Solutions, and Kinaxis.
- [Naming status](naming.md) — provisional working identity and outstanding checks.
- [Discovery questions](discovery-questions.md) — evidence needed to validate network structure, demand assumptions, lead times, service levels, transport costs, and planner workflows.

## Current status

InventoryTransferForge is an exploratory multi-echelon inventory decision-support concept. The initial customer segment, network structure, SKU profile, planning horizon, data availability, decision criteria, and operational authority remain unresolved. The documents intentionally describe discovery themes rather than architecture or implementation decisions.

## Documentation principles

- Distinguish observed stock from available, reserved, in-transit, and projected quantities.
- Preserve the assumptions behind demand, production, lead-time, and transport context.
- Make service impact, cost, and economic trade-offs visible.
- Treat recommendations as options for planner review, not confirmed operational commitments.
- Protect commercially sensitive sales, inventory, order, and transport information.
- Do not publish private planning metadata, internal identifiers, or unrelated project information.
