# Usage API upgrade plan

Updated: November 27, 2026.

This plan replaces the tracker's OpenAI usage collection with authenticated OpenAI backend APIs. The immediate priorities are subscription consumption and reset planning, credit spending, and usage attributed to **Pi Disjunctivity M4**. Discovery of every historical chat is explicitly deferred. Future named chats will be tracked when the APIs expose their IDs and, where available, their names.

This document is an implementation plan. It does not implement the migration.

**1. Agreed scope**

- Use API responses for all new OpenAI usage measurements and automatic chat discovery.
- Do not scan Codex conversation logs, read local thread databases, connect to the Mini over SSH, or use local/remote app-server metadata as a fallback.
- Do not launch `codex app-server` or `codex cloud list` to collect OpenAI data.
- Keep a local database containing API-derived history and cached responses. Reading authentication credentials and maintaining this cache do not introduce log-based usage collection.
- Accept incomplete chat discovery and missing names. Display those limitations without blocking useful tracking.
- Track M4 explicitly using its already established ID. Allow user-supplied IDs and display labels for other chats that remote discovery has not found.
- Preserve existing stored history during migration, but keep legacy measurements separate from the new API-backed views and calculations.
- Keep the existing Claude Code provider separate. OpenAI cannot provide Anthropic usage; migrating Claude collection is outside this upgrade.
- Show resets and their history. Reset redemption, purchases, subscription changes, and automatic spending actions are outside scope.

Complete historical discovery, recovery of missing names, and host metadata integration are deferred. They are not prerequisites for shipping this version.

**2. Verified capabilities and their limits**

These are authenticated ChatGPT/Codex backend services, including a hosted gRPC service. They are not the public developer API authenticated with an OpenAI API key. Isolate their contracts behind adapters so changes to an endpoint do not require rewriting the dashboard or CLI.

The following routes were exercised during the November 27 investigation:

| Data | API | Verified limitation |
| --- | --- | --- |
| Current allowance, next reset, plan identifier, and credit balance | `GET /backend-api/wham/usage` | Account-wide; separate allowance buckets must retain their identities. |
| Per-thread subscription equivalents, actual balance debits, and model/effort/speed groups | `POST /backend-api/wham/usage/thread_usage/query_v2` | Requires known IDs; results can be delayed, partial, or unavailable. |
| Credit spending by date, surface, and usage ID | `GET /backend-api/wham/usage/credit-usage-events` | Returned history is not a complete chat directory; dates and coverage must be preserved. |
| Available banked resets and expiration dates | `GET /backend-api/wham/rate-limit-reset-credits` | Inventory is distinct from redemption history. |
| Banked-reset grant and use events | `GET /backend-api/wham/rate-limit-reset-credits/history` | Returns a bounded history window and pagination; paid/global resets are not included in this history. |
| Historical allowance periods | `GET /backend-api/wham/usage/plan_limit_history` | Our response was approximate and incomplete, with missing usage totals. |
| Account statistics and daily token totals | `GET /backend-api/wham/profiles/me` | Account aggregates do not establish per-chat coverage. |
| Aggregate usage by model and surface | `GET /backend-api/wham/usage/daily-token-usage-breakdown` | Respect returned units; values must not be assumed to be tokens, actual credit debits, or plan percentages interchangeably. |
| Hosted chat listing | `ThreadService/ListThreads` on `codex-cloud-backend.chatgpt.com` | Active and archived listings returned hosted chats, but omitted M4. |
| Hosted saved-name lookup | `ThreadService/ReadThread` on the same service | Worked for a hosted control; rejected M4 and another CLI ID with unsupported placement-format errors. |

The legacy `/wham/usage/thread_usage/query` token/estimate endpoint returned HTTP 403 for this account. Treat that capability as unavailable; do not depend on it or attempt alternate authentication to bypass the restriction.

The last reset-history check returned one used banked reset at `2026-11-27T18:58:11.534922Z` and three available resets. These are validation observations, not values to hard-code into the product.

**3. M4 and future chat discovery**

Register M4 as an explicit tracked chat:

| Field | Value |
| --- | --- |
| Thread ID | `01a216fb-057e-7c13-8483-3a0afb51f859` |
| Display label | `Pi Disjunctivity M4` |
| Known creation time | `2026-11-26T08:31:19.437Z` |
| Metadata provenance | Established in the supplied conversation; not discovered as a name through the hosted API |

Its usage must always be fetched from the backend. An empty hosted listing, an expired credit-history window, or a temporary unavailable response must not remove this tracked ID.

Build a persistent chat catalog from the union of hosted listings, IDs in credit history, previously discovered IDs, and explicitly registered IDs. Follow every available page for active and archived hosted chats. Do not impose an arbitrary recent-chat cap.

Refresh discovery periodically so future chats can appear automatically. A future CLI chat having a name is not itself evidence that it will appear in a hosted listing. If its ID appears without a name, show a short-ID label and continue querying usage. Refresh names when a supported API supplies them.

Provide a small registration interface in both the dashboard and CLI for a user-supplied ID and optional display label/creation time. Keep user labels and API names in separate fields with explicit provenance. Registration is a local bookmark, not a rename in OpenAI's product. It does not require logs or host access.

Deduplicate by account and thread ID. Group descendants only when API evidence establishes the relationship and query groups are disjoint. If descendants cannot be enumerated, show the result as having unverified descendant coverage; do not present a root-only query as a certified total for all subagent work. Never double-count a descendant both independently and under its parent.

**4. Authentication, adapters, and collection**

Implement a shared TypeScript service for the dashboard and CLI rather than promoting the temporary diagnostic scripts into production.

- Reuse the existing Codex ChatGPT sign-in through a credential adapter. Support its actual configured credential storage; keep credentials out of browser responses, JSON exports, database records, and logs.
- Handle expired sign-in explicitly. Coordinate any credential refresh with Codex's supported authentication behavior rather than racing another client or silently changing accounts.
- Bind requests and stored measurements to the authenticated account/workspace. An account switch must not combine histories.
- Use typed request/response adapters, including a proper gRPC/protobuf transport for hosted discovery.
- Apply bounded timeouts, limited concurrency, retry backoff, and server retry instructions. Report capability failures independently.
- Initially poll account quota approximately every minute, with slower configurable polling for session accounting, discovery, reset history, and aggregates. Manual refresh should respect backoff.
- Batch thread accounting within the verified limits of 100 disjoint tasks and 1,000 total root/descendant IDs per request.
- Retain the last successful API result on a transient failure, clearly marked stale. Do not fall back to local logs, a local database of Codex threads, or a host connection.

The central tracker becomes the single collector of OpenAI accounting. Existing Codex device collectors are unnecessary for this mode and must not continue injecting log-derived measurements. Claude collection can continue independently.

**5. Storage and measurement semantics**

Add storage for account-scoped chat metadata, explicit registrations, allowance snapshots, thread-accounting snapshots, credit-history records, reset inventory/events, aggregates, and endpoint capability/freshness state.

For each measurement, retain its source, units, account, fetch time, backend accounting timestamp when supplied, applicable period, and completeness status. Preserve missing values as null. Use decimal-safe handling for credit amounts and adjustments.

Separate these metrics throughout the database, dashboard, and CLI:

| Metric | Meaning |
| --- | --- |
| Account allowance used/remaining | The live account meter for an identified allowance window. |
| Weekly allowance equivalent for a chat | Recorded chat usage divided by the current full weekly limit; it may exceed 100%. |
| Share of reported subscription usage | A chat's fraction of a specified, comparable set of reported subscription measurements. |
| Credit spending | Reported balance debits, preserving adjustments and the available date scope. |
| Credit-spending share | A chat's fraction of the credit-spending denominator explicitly described by the view. |
| Available resets and resets used | Inventory and redemption events, separately from allowance consumption and spending credits. |

Do not interpret `weekly_limit_percent` as a chat's contribution to the current account reset period. Codex's source labels it “Recorded usage / current full limit · may exceed 100%.” Do not derive a universal credits-to-subscription conversion.

Offer recorded totals and changes observed since tracking as separate views. Thread snapshots do not automatically provide arbitrary historical date ranges. Compute deltas only when accounting timestamps, metric semantics, and plan denominators are comparable. Repeated responses with the same accounting timestamp must not manufacture activity. A delayed update that straddles a reset or another uncertain boundary must remain unallocated rather than being assigned an invented event time.

Credit-history rows may be revised; refresh/upsert them using the endpoint's stable identity or verified grouping, rather than appending the same daily aggregate repeatedly. Persist reset events idempotently by event ID. Preserve negative adjustments instead of clamping them to zero.

When calculating shares, name the denominator: for example, “share of returned credit history” or “share of reported chats.” Do not label a partial set as all-account usage, force unknown values to zero, or infer an unattributed remainder from incompatible totals. An account meter capped near its limit cannot measure all subsequent credit-funded demand.

**6. Dashboard changes**

Keep subscription allowance, consumption rate, sustainable pace to reset, and projected exhaustion as the primary overview. Show credit balance/spending and reset availability alongside them. Display only allowance windows actually reported for the account; do not synthesize a five-hour limit.

Replace the log-derived chat list with the API-backed catalog. The current overview takes the 120 most recent log-backed chats before sorting; remove that restriction and perform filtering/sorting across the complete stored catalog before pagination.

The main chat selector will offer:

| Selection | Scope |
| --- | --- |
| Codex | Verified Codex surfaces, including CLI, IDE, desktop, scripted runs, and Codex Cloud, regardless of computer. |
| ChatGPT web / Work | Verified web/Work surfaces reported by the backend. |
| Both | Their combined results, with unresolved sources visible as unknown. |

Classify from verified surface/product metadata, retaining raw values. Do not assume that every hosted record is a Codex Cloud chat or that every browser-originated record belongs in the web/Work category. Avoid forcing ambiguous records into a category. A source filter changes chat/subset analytics, not the account-wide allowance and reset meter.

Support search by name or ID, active/archived filtering, and ascending/descending sorting by name, weekly allowance equivalent, supported subscription share, credits, and recent activity. Sort unknown measurements explicitly rather than treating them as zero. Show the selected metric and its date/accounting scope beside the table.

Include M4 even when its metadata comes only from explicit registration. Chat details should show available model/effort/speed groups, accounting freshness, completeness, and verified descendant breakdowns. Name, title provenance, and usage availability are independent properties.

Keep account token statistics separate from source-filtered chat totals. An account-wide token total must not change its label to “Codex only” merely because the chat list is filtered.

**7. Reset inventory, history, and forecasting**

Add a reset view with available count, grant dates, expiration dates, used-reset timestamps, and counts within a selected supported interval. Store UTC and render the chosen timezone, defaulting to the user's local timezone.

Follow reset-history pagination and preserve events locally so collected history survives the backend's rolling window. Label “used in the past 30 days” separately from “used in recorded history”; neither is automatically a lifetime count.

Annotate charts with confirmed redemption events. Keep grants, redemptions, expected scheduled refreshes, and observed quota-window changes distinct. Paid/global resets missing from the history endpoint must not be fabricated. A quota change alone may identify an observed boundary but not its cause or exact reset-use time.

Calculate account burn rate from comparable allowance snapshots, with short- and longer-term trends, freshness, and insufficient-data states. Segment calculations at confirmed refreshes, plan changes, or other invalidating changes. Preserve separate limit buckets even when their durations and reset dates coincide.

Plan-sizing summaries should report representative weekly consumption, exhaustion before scheduled refresh, banked-reset use, and credit spending. Do not infer workload from ending percentage alone when resets occurred, or recommend a plan from a single short sample. Historical allowance data should be used only where the backend reports usable coverage; otherwise history starts from collected snapshots.

**8. Existing features that cannot fully migrate now**

The default OpenAI experience will use APIs even when this means simplifying a feature. Unsupported features will not trigger host/log collection.

| Existing feature | Treatment in this upgrade |
| --- | --- |
| Current quota, credits, burn rate, and forecasts | Move to backend readings and API-derived snapshots. |
| Reset inventory and banked-reset history | Add direct API collection and durable local retention. |
| Complete CLI names/IDs | Defer completeness. Track M4 explicitly; use discovery and optional user registrations for future chats. |
| Per-chat subscription and credit accounting | Use reported accounting, preserving delay, partial status, and unknown descendant coverage. |
| Exact per-chat tokens, cache mix, and API-equivalent dollar cost | Unavailable for this account through the tested token endpoint. Replace primary displays with allowance/credit metrics; keep old data only in a clearly separate legacy view. |
| Prompt text, time to first token, exact per-prompt timing, and activity lanes | Omit from the new API view; preserve already stored legacy data without continuing collection. |
| Project, branch, host, and detailed subagent metadata | Display only API-reported or explicitly supplied metadata. Leave gaps unknown. |
| Daily tokens and lifetime account statistics | Use account aggregates with their accounting timestamps and scope. |
| Historical hourly activity heatmap | Do not reconstruct exact activity. Offer a labeled allowance-consumption heatmap from new snapshots where time resolution supports it. |
| Model ledger and token-efficiency metrics | Show API-reported model/effort/speed accounting. Expose token-dependent ratios only when supported by compatible data. |
| Cloud task status, environment, and diff details | Merge supported hosted metadata into the catalog; mark other details unavailable. |
| Past allowance windows and per-window chat attribution | Use valid historical API records or collected snapshots. Do not reuse token-weighted log attribution as API evidence. |
| Device collector status | Replace the OpenAI view with API health, freshness, and discovery status. No OpenAI device collectors or metadata bridges. |
| Claude Code functionality | Retain its separate provider and current data sources; do not mix its metrics with OpenAI accounting. |

**9. Command-line interface**

Provide a cross-platform command named `ai-usage`, using the same API adapters, cache, and calculations as the dashboard. It must work without launching the web UI. When connecting to a running tracker, it should avoid creating a second competing poller or writer.

Proposed commands:

| Command | Purpose |
| --- | --- |
| `ai-usage status` | Account allowance, consumption rate, next refresh, credit balance, available resets. |
| `ai-usage chats list --source all --sort name --all` | All discovered/registered chats, sorted across the full catalog. |
| `ai-usage chats list --source codex --sort credits --json` | Machine-readable credit ranking. |
| `ai-usage chats show <id> --json` | Chat metadata, accounting, freshness, and coverage. |
| `ai-usage chats track <id> --name <label>` | Register an ID and optional local display label; does not modify the OpenAI chat. |
| `ai-usage resets list --json` | Reset inventory and available recorded history. |
| `ai-usage history` | Recorded allowance and usage history. |
| `ai-usage refresh --json` | Refresh the local API cache within rate limits. |
| `ai-usage doctor --json` | Credential readiness, endpoint capabilities, stale data, and discovery limitations. |
| `ai-usage watch --format jsonl` | Stream separate JSON records for ongoing monitoring. |

Default output should be readable tables with concise explanations. `--json` must emit one valid JSON document; streaming uses explicit JSON Lines mode. Diagnostics go to stderr.

Define a versioned output schema with explicit units, UTC timestamps, accounting scope, provenance, completeness, pagination, and structured errors. Preserve decimal credit strings. Document exit codes, including how successful partial results differ from transport/authentication failure and how an agent can require fresh/complete results when needed.

Support bounded timeouts, noninteractive execution, configurable timezone, date filters where supported, pagination, full enumeration, explicit sorting, cached/offline reads, and deliberate refresh. Unsupported date/metric combinations must produce a clear explanation rather than silently showing a different interval.

Top-level and per-command help must explain the difference between allowance equivalents, account percentages, spending credits, reset events, and shares of a partial dataset. Include examples for humans and agents. No command in this version redeems resets or purchases credits.

**10. Implementation sequence and migration**

1. Define the API measurement contracts, completeness states, credential handling, and account identity rules. Capture sanitized fixtures from the verified endpoint shapes.
2. Add API adapters and additive database tables. Implement account allowance, credit balance, reset inventory/history, and persistent M4 registration first.
3. Add hosted/credit-history discovery, per-thread accounting, explicit chat registration, and API-derived aggregates. Include capabilities for unavailable name/token routes without treating them as fatal errors.
4. Build the CLI on the shared service and use it to validate M4, reset history, accounting freshness, and discovery behavior.
5. Replace the dashboard's OpenAI chat list, sorting/filtering, usage details, reset view, and history/forecast inputs.
6. Disable OpenAI log watchers, local thread-database reads, CLI cloud-list subprocesses, and incoming Codex log-event collection in API mode. Keep Claude behavior independent.
7. Update setup instructions, configuration documentation, CLI help, metric definitions, and operational diagnostics.

Back up the database before migration. Keep the migration additive and preserve original legacy provenance. Provide a rollback path to the previous application version and backup; do not make silent runtime fallback to logs part of the new design. Maintain compatibility for existing provider selection URLs/configuration where practical while labeling the combined OpenAI view clearly.

**11. Acceptance and verification**

- M4 appears by its explicit label and ID even when hosted discovery omits it, and its displayed usage comes from the API.
- Newly discovered chats appear without a local transcript, including unnamed or temporarily unmeasurable chats. Explicit registration works for a known ID without remote discovery.
- Codex, web/Work, and combined filters use verified classifications and expose unknown records. Filtering does not mislabel the account allowance as a filtered quota.
- Name and usage sorting applies before pagination and works beyond 120 records. Archived listings and all available pages are included.
- Repeated cumulative responses do not duplicate usage; decimal amounts and negative adjustments are retained.
- Missing or partial accounting stays distinguishable from zero. Backend timestamps and discovery/descendant coverage appear in both UI and JSON.
- Confirmed reset events retain their exact timestamps, grants are not counted as uses, and stored history survives the backend history window.
- Changes of account, plan, reset period, and accounting watermark do not create invalid deltas or false precision.
- UI and CLI agree when reading the same stored snapshot. JSON output remains parseable on errors and partial results.
- OpenAI collection works with log scanning and host metadata access disabled. It does not read local session databases or launch app-server/cloud-list subprocesses.
- Database migration preserves legacy records without adding their estimates to API accounting. Existing Claude behavior passes regression checks.
- Run the relevant adapter, accounting, migration, CLI, and UI tests, followed by the project's typecheck, test, and build checks. Use authorized read-only live checks to validate key endpoints and compare the rendered results with the stored API snapshot.

Complete CLI discovery and automatic recovery of every chat name are explicitly not acceptance criteria for this version.

**References**

- [Codex consumer task-accounting contract](https://github.com/openai/codex/blob/main/codex-rs/backend-client/src/client/task_usage.rs)
- [Codex task usage labels and partial-result presentation](https://github.com/openai/codex/blob/main/codex-rs/tui/src/analytics/task_panel.rs)
- [Hosted thread discovery](https://github.com/openai/codex/blob/main/codex-rs/cloud-client/src/discovery.rs)
- [Historical allowance response contract](https://github.com/openai/codex/blob/main/codex-rs/backend-client/src/client/plan_history.rs)
- [Reset behavior and history coverage](https://help.openai.com/en/articles/20001498-how-resets-work-in-codex)
- [Included usage and spending credits](https://help.openai.com/en/articles/12642688-using-credits-for-flexible-usage-in-chatgpt-personal-plans)
