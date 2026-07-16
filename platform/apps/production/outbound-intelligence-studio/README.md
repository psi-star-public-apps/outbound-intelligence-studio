# Outbound Intelligence Studio

Outbound Intelligence Studio combines the existing lead intake, campaign management, and outbound workflow into one campaign-scoped command center.

## Purpose

This app unifies the current three-stage lead management system:

- intake and campaign routing from `lead-intake-v2`
- campaign research, sourcing, enrichment, scoring, and pipeline visibility from `campaign-manager-v2`
- message settings, generation, review/send, and audit from `outbound-v2`

The app owns and installs the shared `lead_enrichment` pipeline contracts while adding the app-owned `lead_ops` schema for salesperson routing, assignment history, saved filter views, and run-console metadata.

## What This App Owns

- A first-run Setup Guide for readiness, campaign setup, routing setup, and next actions.
- A single Command Center for selected campaign health and next actions.
- A unified lifecycle board/table across intake, routing, salesperson assignment, sourcing, enrichment, scoring, generation, review, send, and blockers.
- A Run Console for stage timeline, eligible counts, blockers, stale/running posture, and stage run history.
- A Review Desk for owner-filtered draft review and send readiness.
- A Routing Admin workspace for salesperson routing rules, owner pools, capacity, round-robin posture, fallback queues, and manual assignment overrides.
- Drawer-based dossiers for campaign context, lead context, draft context, filters, run diagnostics, and routing rules.

## What This App Does Not Own Yet

- Replacement of the existing stage flows with a single monolithic flow.
- Deletion or mutation of the existing `lead-intake-v2`, `campaign-manager-v2`, or `outbound-v2` retained app fixtures.
- Bypassing outbound readiness gates. Draft generation and send are still downstream of scored/contact-ready leads.

## Data Model

### Shared Pipeline Data

The app installs `workspace-data-model:lead-enrichment` and owns the shared `lead_enrichment` tables consumed by the retained split apps:

- `lead_enrichment.campaigns`
- `lead_enrichment.intake_submissions`
- `lead_enrichment.companies`
- `lead_enrichment.people`
- `lead_enrichment.company_opportunities`
- `lead_enrichment.campaign_assignment_decisions`
- `lead_enrichment.campaign_message_settings`
- `lead_enrichment.research_artifacts`
- `lead_enrichment.company_profiles`
- `lead_enrichment.leads`
- `lead_enrichment.outbound_drafts`
- `lead_enrichment.app_ui_state`

### App-Owned Routing Data

The app adds `workspace-data-model:lead-ops-routing` with additive-only install policy. It creates app-owned tables under `lead_ops`:

- `lead_ops.sales_teams`
- `lead_ops.salespeople`
- `lead_ops.salesperson_team_memberships`
- `lead_ops.routing_rules`
- `lead_ops.routing_rule_conditions`
- `lead_ops.routing_rule_owner_pools`
- `lead_ops.assignment_decisions`
- `lead_ops.assignment_overrides`
- `lead_ops.salesperson_capacity_snapshots`
- `lead_ops.saved_filter_views`
- `lead_ops.stage_run_log`

## Salesperson Routing Order

Routing follows this order:

1. Manual override.
2. Existing account ownership.
3. Campaign owner policy.
4. Territory or segment rule match.
5. Capacity gate.
6. Round-robin owner pool.
7. Fallback queue.

The first implementation ships the model, admin surface, fallback queue, assignment history, workload read models, deterministic routing preview, and apply-routing flow.

## Pages

- `page:setup-guide` — first-run setup walkthrough, readiness checks, campaign setup workbench, and routing configuration workbench.
- `page:command-center` — whole-pipeline command center.
- `page:campaign-lab` — campaign setup, research artifacts, message settings.
- `page:intake` — intake summary and queue.
- `page:pipeline` — unified lifecycle board/table and owner workload.
- `page:review-desk` — owner-filtered draft review.
- `page:run-console` — stage timeline, status, and blockers.
- `page:audit` — assignment, delivery, and run history.
- `page:routing-admin` — routing rules, salespeople, fallback queue, and manual override entry point.

## End-to-End Operator Walkthrough

1. Open `page:setup-guide` and check readiness cards plus the setup checklist.
2. Open `page:campaign-lab` to create or refine campaigns, campaign basics, research artifacts, and message settings.
3. Return to `page:setup-guide` and confirm the campaign workbench shows campaign basics and message settings are ready.
4. Open `page:routing-admin` to add sales teams, salespeople, capacity limits, routing rules, rule conditions, and owner pools.
5. Use the routing preview in `page:routing-admin` to inspect who would receive work before applying assignments.
6. Run salesperson routing from `page:routing-admin` when owner pools, conditions, and capacity are ready.
7. Use `page:command-center` to monitor campaign health, lifecycle stages, blockers, and next actions.
8. Use `page:intake`, `page:pipeline`, and `page:review-desk` for queue work, lifecycle inspection, and draft review.
9. Use `page:run-console` to inspect stage readiness and blockers.
10. Use `page:audit` to verify assignments, delivery, and stage run history.

## Drawer Surfaces

The app uses supported `DrawerFrame` and `ModalFrame` resources rather than unsupported sheet primitives.

- Command lead dossier drawer.
- Command filter drawer.
- Command run diagnostics drawer.
- Campaign drawer.
- Intake lead dossier drawer.
- Pipeline lead dossier drawer.
- Pipeline filter drawer.
- Review draft drawer.
- Review lead dossier drawer.
- Review filter drawer.
- Run diagnostics drawer.
- Audit lead dossier drawer.
- Audit run diagnostics drawer.
- Routing rule drawer.
- Manual assignment modal.

## State Strategy

The app handle is `outbound-intelligence-studio`.

Actor-scoped UI state should use `lead_enrichment.app_ui_state` keys such as:

- `selected_campaign`
- `selected_submission`
- `selected_company`
- `selected_lead`
- `selected_draft`
- `selected_channel`
- `pipeline_filters`
- `review_filters`
- `run_console_filters`
- `routing_admin_filters`

The current read models fall back to selected campaign state from `campaign-manager-v2` and `outbound-v2` to ease migration.

## Implementation Status

This retained fixture currently implements the first combined-app vertical slice:

- new app skeleton
- additive routing workspace data model
- nine pages including first-run setup guide
- lifecycle board/table
- combined stage timeline
- run console status
- blocker list
- setup readiness, checklist, campaign workbench, and routing workbench read models
- routing admin read models
- deterministic salesperson-routing preview and apply queries
- salesperson routing Flow Builder execution flow
- review desk read models
- audit read models
- page-local drawers and modal
- drawer-opening events

Next implementation slices should add:

- explicit selected-row state writes from table interactions
- saved filter create/update actions
- manual assignment persistence query
- richer stage run buttons for the inherited intake/campaign/outbound flows
- bindings for existing non-routing stage flows under the combined app
