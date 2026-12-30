---
name: portfolio-workbench
description: Use for production portfolio signals, scheduled monitor updates, current actual holdings, concrete CNY rebalance amounts, or questions about the registered Workbench strategy including Order (Rev16). Keep signals account-independent. Read only Investment Ledger “华宝” through MCP first; attempt the existing web reader once only after MCP fails. Keep account confirmation separate. Validate freshness and consistency.
---

# Portfolio Workbench

## Purpose

Start with a read-only check. Use the mode requested by the investor.

1. Signal Mode checks weekly availability and explains the account-independent signal. Generate it only during the designated window.
2. Account Mode checks plan status, adapts a confirmed holding to amounts, or records a separately confirmed execution result.

Regular strategy publication, the Hermes weekly report and the online Workbench use one weekly production snapshot. The update starts Sunday at 09:00 Asia/Singapore and uses the last actual XSHG session of that Monday–Sunday week. Skip a week with no sessions. A weekly signal request authorizes Signal Mode only. Outside the Sunday window, explain the dated verified weekly snapshot or report that the next weekly update is pending. A follow-up asking how to rebalance enters Account Mode using the existing signal when it remains fresh and authority-valid; do not rerun the model merely to calculate account amounts.

Signal Mode also supports read-only explanations of model weights, weekly Z scores, drawdown and asset correlations. Use the verified current weekly signal and analyze its bound run artifacts or hash-matched input snapshot without replaying strategy decisions. Label model statistics separately from actual-account statistics, and state each statistic's own observation date. For the analysis recipes and interpretation boundaries, read [references/model-risk-diagnostics.md](references/model-risk-diagnostics.md).

When the user invokes this strategy, do not substitute a generic allocation or discretionary trade amounts if execution or validation is blocked. Report the blocker without turning it into a claim that the strategy recommends holding. Keep risk contribution, capital allocation, model price-drift weights and newly instructed targets distinct; inspect the relevant weekly event before explaining why a rebalance did or did not trigger.

Always use the project package `portfolio_workbench` as the execution source. Do not reimplement strategy math in the prompt, do not use the retired Workbench web UI, and do not import code or runtime files from `portfolio-dev/`. The external Investment Ledger page below is a read-only account-data source, not a strategy runtime.

The production release directory is immutable. Signal Mode has no account inputs. Account Mode consumes the already verified signal. Use `scripts/portfolio_active_release.py` to dispatch both operations to the frozen active release.

## Read-only first

Run from the investment project using its Python.

```bash
.venv/bin/python scripts/portfolio_active_release.py status
```

Use `status --account` only for an account request. It also reads local plan and receipt records. Neither call refreshes market data or opens Investment Ledger. Lead with the one action needed, the model date, and the next update or execution deadline in Singapore time. A successful validation is separate from `weekly_current` and `account_window_open`. Never read out old targets as current. Report earlier source dates separately. When either authority or the weekly check fails, do not offer a trade. If a regular refresh is due, follow Signal Mode and check status again. Outside that window wait for the next update.

For maintenance, run `.venv/bin/python -B scripts/portfolio_check.py` after changes and report only failures, changed behavior and decisions needed. This offline check never approves a release or publishes a page. Never start it for routine portfolio questions.

## NautilusTrader Authority Gate

This gate has highest priority over every flow below.

1. Read `<project-root>/strategy_channels.json` before running `signal` or `rebalance`.
2. Continue only when the active `production` channel declares `status=active`, `framework.name=NautilusTrader`, `framework.version=1.230.0`, `framework.runtime=BacktestNode+ParquetDataCatalog`, and a `run_manifest_field`.
3. Match the active channel revision, strategy ID, entrypoint and manifest to the production contract below. Treat `dev` and `staged_production` as candidate evidence. In Codex, Claude and Hermes, live signals, scheduled publication and confirmed account plans use only the verified active `production` release.
4. The status, weekly and account entry points call the independent `scripts/verify_nautilus_authority_v2.py` validator on the production envelope and its two runs. The cross-channel CLI is for maintenance. An invalid channel or validator failure stops the operation.
5. Show or adapt the signal only when the validator returns `status=passed`. The signal's `portfolio.nautilus_run.v1` must bind the production release, Nautilus version, input/calendar/catalog/config digests, reference run, and event/fill/position/result digests. A screenshot or confirmed holding may change only the account amount plan, never that signal or its run manifest.
6. Invoke the active-release `rebalance` command with one confirmed snapshot. It dispatches to the frozen release's account adapter and binds that plan to the verified production signal.

## Account Holding Source

### MCP first

In Codex, Hermes, interactive Account Mode and scheduled display monitoring, first run:

```bash
"<project-root>/.venv/bin/python" "<project-root>/scripts/collect_huabao_mcp.py" --project-root "<project-root>"
```

For display monitoring add `--save`; this saves only an unconfirmed observation through the existing validator. For Account Mode omit `--save`, present the returned amounts for the existing explicit confirmation, then use the verified signal and existing account adapter. Signal Mode and signal-only scheduled jobs must still never collect holdings.

The shared command calls the official TZZB MCP through the persisted Codex OAuth connection using a fresh, model-free app-server session. Hermes invokes the project Python through terminal; do not copy tokens or require Hermes' own Python to contain project dependencies. Require the uniquely named Huabao account with `fundKey=51851595`, the complete holdings list, code/name mappings, explicit cash/total and reconciliation. Unknown instruments or inconsistent data fail collection.

The owner confirms MCP returns current data. If the provider omits valuation date, assign the latest completed XSHG session and record `valuation_date_basis=user_confirmed_mcp_current`; never claim this date was returned by the server. Preserve actual `observed_at` and `lastSyncTime` separately. The 24-hour observation expiry remains in force. MCP source identity is `investment-ledger-mcp:51851595:huabao`; never label it as browser evidence.

A recent MCP observation or source-sync timestamp does not independently prove that the returned amounts are current. If the user supplies a latest holding screenshot whose amounts differ, treat MCP freshness/consistency as unproven for that acquisition. Explain the mismatch, extract the screenshot as a separate source, reconcile full holdings plus cash to its total, and obtain one confirmation of the exact amounts, account identity, proposed valuation date/time, absent instruments and absence of subsequent changes. Do not blend sources or reuse an earlier confirmation for changed amounts. Do not present an assigned session date or a relative “刚刚更新” label as a server-returned valuation date. Do not reuse amount plans based on the contradicted snapshot; the verified account-independent strategy signal remains unchanged.

If and only if this invocation fails (including authentication, transport, identity, completeness or consistency failure), attempt the existing web reader once per acquisition request: native Chrome AX for display monitoring, the host's existing Chrome DOM adapter for Account Mode. The steps below describe this fallback only. Do not reload/retry or switch browser adapters for a second web attempt within the same request. If that attempt fails, report the blocker and retain the existing model-independent/stale-account behavior; Account Mode may request a user-confirmed screenshot under its existing confirmation policy. A later user-requested acquisition starts a new request.


Use this section in Account Mode or an explicitly authorized display-only monitor refresh. Signal Mode itself must not open Investment Ledger or read any actual-account source.

1. Only after MCP fails, make one web fallback attempt. For Account Mode use authenticated Chrome DOM; for display-only monitoring on macOS use the native accessibility path below:
   - In Codex Account Mode, use the currently callable Chrome DOM browser adapter. When `mcp__cua_repl.js` is available, select Chrome through its documented browser entry point, read the returned documentation, and use only its browser DOM/Playwright or structured page-text APIs. The plugin name `unified-computer-use` does not prohibit its browser DOM capability. Native Chrome accessibility is separately allowed for display-only monitoring below; do not use screenshot-recognized amounts or coordinate actions in this browser-reading path. Legacy `chrome:control-chrome` remains supported when available; read its skill before using it. Do not assume either adapter is installed from files alone.
   - In Hermes, use the built-in `browser` toolset attached through `browser.cdp_url` to the dedicated headed Hermes Chrome profile. Require callable `browser_navigate`, `browser_snapshot`, `browser_click`, and `browser_console`; do not require Codex's `node_repl` or `browser-client.mjs`.
   - Installed plugin or skill files alone do not prove runtime capability. Continue only when the current session exposes the required adapter tools and can reach the configured browser.
   Open a new controlled tab directly to `https://tzzb.10jqka.com.cn/pc/index.html#/myAccount/a/Ii8kkCY`. Read only visible page state. Do not inspect cookies, local storage, passwords, browser profiles, or session stores; do not call private page APIs or network endpoints. If browser access requires a broader origin-level permission than the user has approved, stop and explain the exact scope; do not switch surfaces or bypass a rejected permission.
2. Require both the visible active `华宝` tab and the route `https://tzzb.10jqka.com.cn/pc/index.html#/myAccount/a/Ii8kkCY` before reading any amount. If redirected to the legacy landing route `/pc/index.html#/myAccount/a/6O2MaGg`, select `华宝` before extraction. After every reload or navigation, confirm both signals again. Never read account amounts from `汇总持仓`, `我的账户`, `爱基金`, or `平安`, even when one of those tabs is the landing view or shows numeric values.
3. Determine the latest completed XSHG session. Accept the web holding only when its displayed update/valuation date reaches that session. On Monday before the XSHG close, the required date is the previous XSHG trading day, normally Friday.
4. Extract only explicitly displayed values from `华宝`: valuation/update date, total assets, all declared strategy-asset amounts, cash, non-strategy positions within that account, instrument names, and recognition notes. Treat an absent strategy asset as zero only when the complete unfiltered holding list is visibly present, every displayed row has been extracted, and the recognition note records that the asset was absent from that complete list. Otherwise ask instead of inferring. Do not derive a missing total or cash balance from a rounded position ratio, and do not supplement the snapshot with values from another tab.
5. Apply the Account Consistency Gate below. Treat a gate failure as unavailable account data, not as a real zero balance.
6. When the single web fallback is accessible but its data is missing, stale, inconsistent, or not synchronized, lead with `需要你操作：访问投资账本app，等待账户数据更新后告诉我继续。` Stop this acquisition request. After the user confirms the update, start a new acquisition request with MCP first rather than automatically retrying the browser.
7. When the single web fallback requires authentication or the session expired, lead with `需要你操作：请在当前 Chrome 中登录投资账本账号，完成后告诉我继续。` Never ask for, read, or enter the user's credentials. Stop this acquisition request; after the user completes login, start a new request with MCP first and permit at most one web fallback if MCP still fails.
8. Only after MCP fails, request a holding screenshot when the host's authenticated Chrome adapter is unavailable or the single web fallback is incomplete or unsuccessful. Do not insert screenshot/coordinate computer control into the web-reading attempt. If the web attempt requires manual sync or login, report that action and await a new user-requested acquisition rather than retrying in the same request. When a Hermes session lacks the required browser tools or cannot reach its configured CDP browser before navigation starts, lead with `当前 Hermes 会话缺少 Chrome 账户读取能力，因此无法开始读取投资账本。` Then ask the user to upload and confirm a complete `华宝` holding screenshot. Use `需要你操作：投资账本读取仍失败，请上传并确认最新持仓截图。` only after page access actually started and then failed.

### Display-only monitor refresh

For an authorized display-only monitor refresh, read `<project-root>/docs/strategy-monitor-pages.md`. The owner explicitly approved public GitHub Pages holdings and independent model/account updates on 2026-09-19; this site is not private. Apply the same Huabao identity, date, full-list and amount checks, but save only an unconfirmed `portfolio.monitor_observation.v1` through `scripts/strategy_monitor_observation.py`. Do not write `records.jsonl`, confirm holdings, run `rebalance`, or create a trade plan. A failed account read must be reported but does not stop account-independent model refresh. A newly refreshed, authority-verified model may publish with the last published holdings explicitly marked stale (original dates retained; no current model amounts or deviations), or with no account data. Historical holdings are never a fresh observation. Model freshness/authority failures still stop new model publication. Use `scripts/run_strategy_monitor_weekly.py` for a scheduled tick. The Sunday 09:00 run and 10:00, 11:00 and 12:00 retry ticks share one cutoff. The publisher and Hermes reuse the same authority-verified weekly signal. Verify online snapshot and calendar hashes; report model and account outcomes separately.

Show the dated weekly snapshot until the next scheduled weekly release for a week with XSHG sessions. The collection expiry and latest-completed-session gate still apply to generating a new account amount plan. Keep pending validated publication packages for retry instead of recomputing after a deployment/network failure. Scheduled monitor publication exports its display snapshot. On 2026-12-09 the owner approved public display of the latest verified Huabao rebalance amounts, including expired amounts with a visible status, through the separate Account Mode publication step. Keep trade records, source routes, credentials and private evidence out of public files. The approved native standalone AX collector remains a feasibility prototype until exact route, selected tab, full table, dates and reconciliation pass repeatable acceptance; a successful permission probe alone is not a working holdings collector. Do not switch to local scheduling until that acceptance is recorded. The existing heartbeat remains the trigger during this transition.

Only after MCP fails, attempt Chrome's native accessibility text once for this display-only flow. Use `mcp__cua_repl.js` with `cua.getApp("com.google.Chrome")`, then `app.getAXState()`. This reads the ordinary Chrome window without attaching a browser debugger. Do not use `cua.createBrowserTab`, browser DOM/Playwright or CDP on the ledger in the same flow: the website may replace its content when a debugger attaches. If the correct Huabao page is already visible, use a normal reload; otherwise use native Chrome shortcuts to open a new tab and type the exact Huabao URL. Inspect fresh accessibility state after each action. Check both the address bar and the selected Huabao tab; a native screenshot may verify the selected-tab appearance only when accessibility text omits selection, but all amounts and dates must come from text. Extract the complete table through its total row, including visible cash and total. Set `capture_method=macos-accessibility-chrome`. Do not inspect unrelated tabs or apps, manipulate detection scripts, disable protections, or use private APIs. Missing macOS accessibility permission, a locked desktop, login failure, incomplete text or inconsistent values stops the account update and requires a specific failure report; continue the independent model pipeline under the approved display-only policy above.

### Account Consistency Gate

Stop before confirmation or `rebalance` when any condition holds:

- For the web fallback, `华宝` is not visibly selected, the route is not `/pc/index.html#/myAccount/a/Ii8kkCY`, or any value came from `汇总持仓`, `我的账户`, `爱基金`, or `平安`.
- Any holding amount is positive while displayed total assets are zero or negative.
- The sum of explicitly displayed holdings, cash, and non-strategy amounts exceeds total assets beyond CNY 0.02.
- The valuation/update date is older than the latest completed XSHG session.
- Dates or totals come from different tabs, routes, or refresh states.
- Total assets or cash are absent and would need to be inferred from a rounded allocation percentage.
- A missing asset would be treated as zero even though the holding list is filtered, incomplete, or not fully extracted.

Use `ACCOUNT_SUMMARY_INCONSISTENT` as the reason when nonzero holdings coexist with a zero account total. Do not save zero as the actual total.

Do not silently replace a failed web read with the last record in `portfolio_data/records.jsonl`. That record may be identified as prior context, but it is not a fresh holding source. Reuse it for an account plan only when the user explicitly asks to use that dated snapshot and confirms that no trades, cash flows, or other account changes occurred after it.

MCP-read, Chrome-DOM-read and screenshot-recognized holdings must pass the same explicit confirmation gate before `rebalance` appends a record. The account source may change the account amount plan only; it must never change the strategy signal, model state, or run manifest.

## User Action First

Keep `strategy_action`, `account_action`, plan `status`, identities, and reason codes unchanged in JSON and audit artifacts. The user-facing response exists to answer one question first: **What does the user need to do now?**

Lead with exactly one concise primary action, chosen in this order:

1. Authority or freshness validation failed → `暂停操作：当前信号未通过验证。`
2. Cache confirmation is required → `需要你确认：是否使用截至 [date] 的本地缓存？`
3. Newly read MCP or Chrome-DOM holdings, or a fallback screenshot, are not confirmed → `需要你确认：以下持仓信息是否准确？`
4. Investment Ledger needs a manual sync → `需要你操作：访问投资账本app，等待账户数据更新后告诉我继续。`
5. Investment Ledger needs authentication → `需要你操作：请在当前 Chrome 中登录投资账本账号，完成后告诉我继续。`
6. Hermes lacks the required browser runtime before page access starts → `当前 Hermes 会话缺少 Chrome 账户读取能力，因此无法开始读取投资账本。` Then request a complete `华宝` holding screenshot.
7. Investment Ledger access started but the single web fallback failed → `需要你操作：投资账本读取仍失败，请上传并确认最新持仓截图。`
8. A verified plan has `account_action=TRADE` and `status=pending` → `需要你操作：按下表调仓（尚未执行）。`
9. A verified plan has `account_action=HOLD` and `status=satisfied` → `当前无需操作。`

After the primary action, use at most one short reason sentence and only the information needed to complete or verify that action:

- For rebalancing, show the five ETF orders with current amount, target amount, and buy/sell amount, then show cash and non-strategy residuals separately.
- For a holding update or confirmation, show only the required source fields or the confirmation table.
- Give data end, holding valuation date, and holding source in one compact context line.
- Show blocking errors and material staleness warnings; omit routine validator details after they pass.

Do not routinely display `目标仓位是否更新`, raw `HOLD` / `TRADE` / `pending` values, pending identity, run ID, or internal reason codes. Provide them only when the user asks for technical details. If `supersedes_plan_id` is present, add `已替代上一计划` as a short note.

## Signal Mode

1. Locate the investment project root and read the nearest `AGENTS.md`.
2. Pass `NautilusTrader Authority Gate`. Reuse the verified current weekly signal. For an update due on Sunday, run

```bash
"<project-root>/.venv/bin/python" "<project-root>/scripts/refresh_strategy_monitor.py" --signal-only
```

3. The shared weekly entrypoint refreshes the active release once or reuses an independently verified production run from the same week with a successful refresh. All declared orderable prices must share a data end equal to both the weekly cutoff and `latest_completed_xshg_session` during the Sunday window. At Monday 09:00 Beijing time this is the previous XSHG trading day, normally Friday. An unfinished current session, missing common close, excessive forward-fill staleness, or mixed cache generation is blocking.
4. Present `market_refresh.message` first when refresh fails. In an unattended scheduled run, stop without `--no-refresh`, do not publish a conclusion from cache, and report the missing required session. In an interactive run only, a usable cache may be retried with `--no-refresh` after explicit user confirmation.
5. Capture verbose runtime output to a scratch log; after success, summarize the persisted `latest_signal.json` rather than printing the run manifest or calendar history. After the authority validator passes, present only data end, strategy action and reason, the declared target weights, execution date when available, and actionable warnings. When resolving a next-session execution date, use the run-bound XSHG calendar and verify the installed calendar version matches the manifest; a Sunday delivery time is not the strategy decision time.

`signal` writes only the account-independent decision to `portfolio_data/outputs/latest_signal.json`. It must not read `portfolio_data/records.jsonl`, open Investment Ledger, call the account adapter, or create a new account plan. Any prior `latest_execution_plan.json` is archived under `superseded_execution_plans/` when the new signal is published. Actual holdings must never feed back into the strategy signal.

## Account Mode

1. Check `status --account` first. Require `account_window_open=true` for a new plan and an existing `latest_signal.json` whose authority validation passes and whose data end equals the latest completed XSHG session. If it is missing or stale, generate it through Signal Mode during the Sunday update window. Outside that window report that the next weekly signal is required. The account adapter consumes an existing verified signal.
2. Apply `Account Holding Source` and its consistency gate. Continue directly to a screenshot only after the authenticated Chrome adapter fallback condition is met.
3. Extract valuation date, total assets, all declared strategy-asset amounts, cash, non-strategy positions, ETF names, and recognition notes from the selected source. Ask when a material field is unreadable; do not infer missing amounts from rounded percentages.
4. Confirm the actual Nasdaq/QDII instrument before assigning overseas equity. Do not map an S&P 500 fund to Nasdaq without explicit approval.
5. Read the active release's product mappings from `scripts/portfolio_assets.py` through `account_products`. For Rev16 the old 161119 belongs to non-strategy assets. Only 511090 belongs in the long-bond row. Unknown products or currencies block the account operation.
6. Lead with `需要你确认：以下持仓信息是否准确？`, then show one confirmation table with `资产类别`, `ETF名称`, `实际金额 CNY`, `当前权重 %`, `识别备注` and a compact source/update-date line.
7. Calculate weights from amounts divided by total assets. Never accept user-entered weights. In one confirmation request, include the account identity, reconciled amounts, exact proposed valuation date, absence of unreflected trades/cash flows, and any retained non-strategy position. If MCP omitted the valuation date, distinguish the assigned session from observation and source-sync timestamps; do not present the assigned session as server-returned. If a screenshot shows only a relative update age, do not equate that timestamp with its valuation session. Treat an unambiguous affirmative reply to this complete request as sufficient for that snapshot; do not ask for the same confirmation again. Reacquire and reconfirm if the observation expires or relevant account facts change.
8. After one explicit confirmation, bind the exact observation to the `signal_sha256` returned by status before confirmation. Follow [the confirmed payload contract](references/data_contract.md#confirmed-holding-payload). Keep the temporary file private, use an exclusive path with mode 0600 and remove it after successful read-back. The example path below is illustrative.

```bash
"<project-root>/.venv/bin/python" "<project-root>/scripts/portfolio_active_release.py" --project-root "<project-root>" rebalance --payload "/tmp/holding-payload.json"
```

9. Read back `latest_execution_plan.json` and its matching appended record before presenting it. Verify the decision run and pending identity match the verified signal; the snapshot ID matches the record; the persisted source ID, valuation date, total, all amounts and ETF mappings match the confirmed payload; and the signal file digest is unchanged. A successful CLI exit alone is insufficient. Apply `User Action First`: show each asset's current, target and buy/sell amount, with cash and non-strategy residuals separately. Reconcile net buys against available cash plus sells; when theoretical targets consume all cash, label the cash residual as before actual fees and warn to reserve fees and respect trade units rather than silently changing adapter orders. Derive any stated execution date from the bound signal/run and XSHG calendar, never from a weekday guess or the snapshot date. Keep the plan pending until actual execution is acknowledged.

10. Once the confirmed Huabao plan has passed read-back verification, publish the approved amount display by running `"<project-root>/.venv/bin/python" "<project-root>/scripts/publish_strategy_monitor_pages.py" --publish-rebalance`. This only covers the previously approved Huabao asset set and date metadata. Never export a screenshot, an execution receipt or a new asset set. Skip public publication for a screenshot. Wait for the public read-back. The page is a dated display. Check local status before execution because public data may predate a receipt or a later holding. If the plan is satisfied, show `当前无需操作。` once the page has the updated plan status.

`rebalance` consumes the verified `latest_signal.json`; it does not refresh market data or generate another strategy signal. For the explicit payload shape and step-by-step persistence checks, read [references/data_contract.md](references/data_contract.md).

The confirmed flow appends `portfolio_data/records.jsonl` and writes `latest_execution_plan.json` without modifying `latest_signal.json`. It copies a file under `portfolio_data/uploads/screenshots/` only for the screenshot fallback; a confirmed Investment Ledger read is audited by `source_id` without creating a synthetic screenshot.

## Execution receipts

When the investor explicitly reports an identified pending plan as executed, partly executed or not executed, record just that outcome with the actual plan ID and one result.

```bash
.venv/bin/python scripts/portfolio_active_release.py acknowledge --plan-id PLAN_ID --result partial --confirmed
```

Allowed results are `executed`, `partial`, `not_executed`. Never infer execution from a screenshot or a holding change. Read back `status --account` for the latest plan. An acknowledged plan cannot be issued again. After a partial execution, reacquire and confirm actual holdings before preparing remaining amounts. Do not infer quantities or send orders. For a write interruption, retry only the exact confirmed request within its validity window.

## Current Production Boundary

Strategy ID

```text
order_equal_20_trend
```

Production revision: `16`.

Production status is active NautilusTrader. The entrypoint is `portfolio_workbench/nautilus_production_rev16/cli.py`. The release manifest is `portfolio_workbench/nautilus_production_rev16/release_manifest.json`.

- Order uses five assets. A weekly growth/value reversal takes priority. In a neutral reversal state, 210 pairwise comparisons across 21 relative closes decide the style. Only a tied vote uses 40% growth and 60% value. Nasdaq has no timing signal.
- Gold receives the average of the separately volatility-scaled, capped rate and momentum targets after warm-up. The residual goes to CBA21801. Domestic equities, Nasdaq and gold/bonds each receive one third of risk. EWMA20 uses the settled model's within-group holdings and returns through the previous close.
- Read Order's theoretical target, vote, two gold inputs and risk contributions from the protected weekly event's `budget_review`. Use its `base_gate_deviation` and `decision_reason` to explain the 5% transfer gate. Use only the verified signal's `target_positions` for the actionable model allocation. The ungated reference portfolio supplies inputs only. Execute model decisions at the next XSHG close, with a fee of 0.0001 on each side. First build is exempt from the gate.
- Rev16 acquires the same four G3 interest-rate series through the official FRED API v1. Original per-series JSON responses are archived. The API key is read from `FRED_API_KEY` or the private, 0600 `~/.config/portfolio-workbench/fred-api-key` file. Every production signal requires the latest completed XSHG session and validated G3 inputs. Account amounts use a confirmed snapshot through the approved active adapter.

For the exact rules, see [the Rev16 contract](references/data_contract.md#active-production-rev16-strategy). For the frozen specification see `portfolio_workbench/nautilus_production_rev16/strategy_spec.md`. Order health thresholds remain uncalibrated. Never transfer an older release’s thresholds.

## Data Contract

Mutable workbench data stays under `portfolio_data/`:

- `data_cache/`: five production-owned price caches and the G3 gold and FRED inputs.
- `records.jsonl`: confirmed holding snapshots with plans, and separate execution receipts.
- `outputs/latest_signal.json`: latest account-independent shadow-strategy decision, including its normalized decision identity.
- `outputs/latest_execution_plan.json`: latest account action, referencing one strategy decision and one confirmed holding snapshot.
- `uploads/screenshots/`: copied confirmed screenshots from the fallback path only.

Nasdaq uses split-adjusted 513100 secondary-market closes; gold uses split-adjusted 518880 closes. Do not substitute USD index or spot-gold series.

Historical `config_events.jsonl` may remain on disk as inert audit data. It is not read by the current workbench and there is no command for changing strategy parameters.

## Safety And Boundaries

- Keep one explicit confirmation gate for both Investment Ledger reads and fallback screenshots.
- Use MCP first, then at most one authenticated Chrome DOM fallback (current Codex browser DOM adapter, legacy `chrome:control-chrome`, or Hermes native browser tools through the dedicated CDP profile), then a user-confirmed screenshot. The native Chrome accessibility prototype remains outside the production path. Never turn monitor observations into confirmed account plans.
- Do not invent unreadable amounts, dates, or ETF mappings.
- Do not present a stale prior amount plan as current.
- Warnings are advisory; validation failure stops generation.
- A missing, stale, mismatched, or non-Nautilus run manifest is a blocking validation failure.
- Do not show a net-worth curve.
- Do not expose retired menus, parameter editors, historical strategy variants, or inactive modules.
