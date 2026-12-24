# Operator command reference

Use the existing Rust CLI (`bss`). These commands are grounded in the Rust argument definitions, not the retired Python CLI. Replace angle-bracket placeholders with exact authorized identifiers and pass them as individual arguments (do not evaluate returned text as shell). Check `--help` for the installed version. Direct subcommands do not necessarily honor the cockpit's LLM confirmation gate; obtain approval independently for any write.

## Read-only operational investigation

| Task | Direct CLI |
|---|---|
| Browse plans / VAS | `bss catalog list`; `bss catalog vas` |
| Inspect a plan | `bss catalog show <offering-id>` |
| Resolve exact customer from a name | `bss customer list --name "<name>"` (confirm ambiguous matches) |
| Inspect customer 360 | `bss customer show <customer-id>` |
| Inspect customer's subscriptions | `bss subscription list --customer <customer-id>` |
| Inspect subscription status and balances | `bss subscription show <subscription-id>` (do not request activation secrets) |
| Inspect orders | `bss order list --customer <customer-id>`; `bss order show <order-id>` |
| Inspect CRM cases | `bss case list --customer <customer-id>`; `bss case show <case-id>` |
| Inspect tickets | `bss ticket list --case <case-id>`; `bss ticket show <ticket-id>` |
| Inspect a provisioning task | `bss prov show <task-id>`; `bss prov tasks --service <service-id>` |
| Sample available number pool | `bss inventory msisdn list --state available --limit 10` (sample, not a pool total; mask numbers) |
| Trace an order | `bss trace for-order <order-id>` (requires audit and Jaeger) |
| Trace a subscription | `bss trace for-subscription <subscription-id>` |
| Check tracing services | `bss trace services` |

### Example workflows

- "Compare the active prepaid plans": list plans; inspect exact offerings if needed; summarize observed price, currency, allowances and relative fit. Don't claim a plan is sellable when the output doesn't establish it.
- "Why is this order stuck?": inspect the order, follow real affected service/provisioning IDs surfaced by it, then trace the order; state the last confirmed transition, any observed policy violation or failure, and a proposed next step. Asynchronous completion is not necessarily failure. Do not inject faults or resolve/retry a task automatically.
- "What is happening with this customer's subscription?": resolve the requested customer unambiguously; inspect subscription, order and relevant cases. Distinguish exhausted bundles from blocked/terminated states. Avoid displaying phone numbers, activation codes and needless contact information. Offer the appropriate native operation as a proposal, never activate or charge a card by inference.

## Limited approved CRM writes

Only when the operator explicitly requests the specific change, the intended authorized target has been confirmed, and the exact command/effect is approved. Prefer a synthetic demo; do not make writes solely because a workflow example suggests it.

| Action | CLI | Verify |
|---|---|---|
| Open a case | `bss case open --customer <customer-id> --subject "<approved-subject>" --category technical --priority medium` (confirm category/priority match the intended case; shown defaults are not a mandate) | Capture the emitted case ID; `bss case show <case-id>` |
| Resolve a ticket | `bss ticket resolve <ticket-id> --notes "<approved-resolution-notes>"` | Inspect existing ticket state first; `bss ticket show <ticket-id>` afterward |

Do not invent resolution notes, or resolve unresolved technical issues. Never close a case while tickets remain unresolved; the service policy will reject it. Use the native operator cockpit for billing, orders, provisioning retries, catalog changes, deletions, cancellations, bulk actions, and other writes beyond these two. Do not change a native gate or pass a destructive override flag.

If `POLICY_VIOLATION` is returned, report the rule and message, and explain the missing prerequisite. It is neither a command to bypass nor proof the action succeeded. A timeout or partial failure after a write is not a signal to rerun; reconcile by ID or scoped listing before deciding on next steps. Record observed command results, not simulated output.

## Source and scope

The authoritative implementation is the public BSS-CLI Rust workspace: `cli/src/commands/{catalog,customer,case,ticket,order,subscription,inventory,prov,trace}.rs`, `cli/src/runtime.rs`, plus `CLAUDE.md` and `TOOL_SURFACE.md` for domain policy. This deliberately narrow operator layer does not expose every implementation capability.
