## MCP source precedence

All holdings acquisition uses the shared `scripts/collect_huabao_mcp.py` command first, invoked with project Python in both Codex and Hermes. See SKILL.md for the tested MCP identity, current-data date convention and confirmation contract. Only after MCP failure may the host attempt its existing web reader once; the web-reading instructions below describe that single fallback and do not authorize additional attempts. Model-only jobs remain account-independent. MCP monitor observations remain unconfirmed, expire after 24 hours and never enter account plans without explicit confirmation.

# Portfolio Workbench Data Contract

## User-Facing Operations

Use the project's active-release entry point.

```text
status
status --account
signal
rebalance --payload <confirmed-holding-json>
acknowledge --plan-id PLAN_ID --result executed|partial|not_executed --confirmed
```

Signal and rebalance require active production revision 16, NautilusTrader 1.230.0,
and an exact release binding to
`portfolio_workbench/nautilus_production_rev16/release_manifest.json`. The
complete `portfolio.nautilus_run.v1` and signal envelope must pass
`scripts/verify_nautilus_authority_v2.py` before publication or account
adaptation. Production rev4 is rollback-only and cannot generate a new signal.

`signal` and `rebalance` are deliberately separate. `signal` refreshes and
validates market data, publishes only `latest_signal.json`, and archives a
current account plan that no longer belongs to the newly published signal. It
does not read `records.jsonl` or call the account adapter. `rebalance` consumes
the already published and validator-passed `latest_signal.json`; it does not
refresh market data or generate another strategy run.

This separation is native to the frozen Rev16 production workbench. Files under
`portfolio_workbench/nautilus_production_rev16/` and their release manifest stay
byte-for-byte immutable; all strategy computation originates from that
validated release.

The production account adapter is
`portfolio_workbench.nautilus_production_rev16.account_adapter:build_execution_plan`.
It consumes one verified signal path and one confirmed holding snapshot. It
cannot recalculate the strategy or modify the signal.

Before every signal run, the required data end is
`latest_completed_xshg_session`. At Sunday 09:00 Singapore time this is the
previous XSHG trading day, normally Friday. All five caches must produce that
same common close. If refresh fails, a cache is reusable only when it reaches
that completed XSHG close. Otherwise `signal` returns
`status=market_data_unavailable` and publishes nothing. A valid fallback cache
still requires explicit confirmation before rerunning with `--no-refresh` in an
interactive session; scheduled runs fail closed and never use this fallback.

## Current Holding Resolution

- After the shared MCP collector fails, the Account Mode web fallback is the visible Investment Ledger account page at
  `https://tzzb.10jqka.com.cn/pc/index.html#/myAccount/a/Ii8kkCY`, read-only
  through authenticated Chrome DOM control. Codex uses the currently callable
  browser DOM adapter (`mcp__cua_repl.js` browser DOM/Playwright or structured
  page-text APIs), or legacy `chrome:control-chrome` when available. Read the
  selected adapter's documentation first. Hermes uses its built-in `browser_navigate`,
  `browser_snapshot`, `browser_click`, and `browser_console` tools attached by
  `browser.cdp_url` to a dedicated headed Hermes Chrome profile. Hermes must
  not depend on Codex's `node_repl` or `browser-client.mjs`. Read only visible
  DOM state; do not inspect browser secrets or call private page APIs or
  network endpoints. Browser DOM capability within `unified-computer-use` is
  allowed; native-app control, screenshot recognition and coordinate actions
  are not. A rejected browser permission must not be bypassed by changing adapters.
- Open the Huabao route directly. If redirected to the legacy summary route,
  click `华宝`, then require both its
  visible active state and the resulting route
  `https://tzzb.10jqka.com.cn/pc/index.html#/myAccount/a/Ii8kkCY`. Repeat both
  checks after every reload or route change. Never consume amounts from
  `汇总持仓`, `我的账户`, `爱基金`, or `平安`, even if one of those tabs is the
  landing view or shows numeric values.
- The web valuation/update date must reach the latest completed XSHG session.
  Nonzero holdings paired with a displayed zero total are inconsistent data,
  not a real zero balance. Reject the snapshot with
  `ACCOUNT_SUMMARY_INCONSISTENT`.
- Reject data when holdings, cash and non-strategy amounts exceed total assets
  by more than CNY 0.02, dates or totals cross tabs/refresh states, or total and
  cash would need to be inferred from a rounded allocation percentage.
- Treat an absent strategy asset as zero only when the full unfiltered holding
  list is visible and every displayed row was extracted. Record the absence in
  the recognition notes; otherwise ask rather than infer.
- If the single web fallback is stale or unsynchronized, ask the user to `访问投资账本app`; if authentication is required, ask the user to log in in Chrome. Stop that acquisition request rather than reloading or switching adapters repeatedly; after the user completes the action, start a new acquisition request with MCP first. Never request or enter credentials.
- Request a screenshot when MCP has failed and the host's web fallback is unavailable, incomplete, or unsuccessful. The source order is MCP, at most one existing Chrome reader attempt, then a user-confirmed screenshot; do not insert screenshot or coordinate computer control into the web-reading attempt. In Hermes,
  distinguish runtime unavailability before navigation (`当前 Hermes 会话缺少
  Chrome 账户读取能力，因此无法开始读取投资账本。`) from a page read that
  started and then failed (`投资账本读取仍失败`). Both sources require explicit
  user confirmation before `rebalance` saves them.
- Do not silently treat the last record in `records.jsonl` as current after a
  failed web read. Reuse it only after the user explicitly selects that dated
  snapshot and confirms that no account changes occurred after it.
- A plan is current only when its decision run and pending identity match the
  latest verified signal. A new signal never rebuilds an account plan from
  history; it archives any prior latest plan as superseded.

## Display-only Monitor Observation

For an authorized display-only monitor refresh, macOS native Chrome
accessibility text is also permitted, as specified in SKILL.md. This path does
not attach a browser debugger. It writes only an unconfirmed
`portfolio.monitor_observation.v1` with `capture_method=macos-accessibility-chrome`;
it cannot confirm holdings or create account plans. A native screenshot may
verify active-tab appearance, but amounts and dates come from accessibility text.
The exact Huabao route, complete list, current valuation date and reconciliation
checks still apply. Source-upload and observation times remain separate fields.

The 2026-09-19 approved GitHub Pages monitor is public. Account read failure does
not block model refresh: only a freshly refreshed, authority-verified model can
be newly published, with absent accounts or explicitly stale last-published
observations retaining their original dates. Stale observations have null model
amounts, model weights and deviations; no trade plans are published. Do not read
confirmed account records as an automatic fallback. Publication journals retain
validated model artifacts and file hashes for resumable deployment. The weekly update starts Sunday at 09:00 Asia/Singapore. The existing Codex job can retry at 10:00, 11:00 and 12:00. Hermes uses the same validated weekly signal. Weeks without sessions are skipped.

## Active Production Rev16 Strategy

```text
order_equal_20_trend
```

- Production revision is 16. National growth/value price ratios are observed at 21 consecutive XSHG closes. Outside the 40-day spread reversal (250-day Z score, first outward ±2 sigma breach, exit at zero or eight weeks), sum the signs of all 210 later-minus-earlier differences. Positive selects growth, negative selects value, zero splits growth/value 40/60.
- Nasdaq remains invested. The gold/bond sleeve averages separately capped rate and momentum gold weights after 240 observations. Each score is scaled by 20% divided by 60-day annualized gold volatility and capped at 100%. During warm-up only, the combined score is scaled and capped. The balance is CBA21801, mapped to 511090.
- All three sleeves target one third of total risk. The execution model uses its own settled group holdings, minimum 60 completed returns and zero-mean EWMA with a 20-session half-life through the prior XSHG close. The protected weekly event records `budget_review.target`, `mix` (null in reversal weeks), `inputs`, `contributions` and `through`. The account-independent instruction is the validated latest signal, which can retain drifted weights when the gate holds.
- The execution engine first builds from cash. Later batches require half the sum of absolute weight gaps across the five assets to reach 5%. The rule covers domestic equity and gold/bond internal changes as well as changes between sleeves. The model executes at the next XSHG close, with a fee of 0.0001 on buys and sells. There is no insurance or leverage.
- The account adapter uses the same one-way transfer formula on confirmed amounts, including the cash weight gap and dividing by investable value after excluding non-strategy holdings. It does not modify the model target.

See `portfolio_workbench/nautilus_production_rev16/strategy_spec.md` for the release specification. Use the reference observations for the Z score and external inputs, the protected review for the chosen weights and the verified envelope for any account adaptation.

## Market Data

- `cni_growth`: CNI 980080.
- `cni_value`: CNI 980081.
- `nasdaq`: split-adjusted 513100 secondary-market close.
- `china_bond_composite`: CBA21801 ChinaBond 30-year Treasury wealth index. Confirmed account instrument is 511090. The prior 161119 position is classified separately as non-strategy.
- `gold`: split-adjusted 518880 secondary-market close.

The common mainland session calendar is authoritative. ETF observations may be
forward-filled for at most two common sessions. An unfinished current session,
missing latest completed session, excessive staleness, or calendar conflict is
a hard failure. The active Rev16 channel has no historical activation waiver.

## G3 signal inputs

Rev16 refreshes `g3_gold_usd.csv` from GoldPrice.com and four original `g3_fred_<series>.json` responses from the official FRED API v1 with the production price inputs. The API key is read from `FRED_API_KEY` or the private 0600 `~/.config/portfolio-workbench/fred-api-key` file. The source manifest records the series and request parameters without the key. Gold observations are considered available at 14:00 Shanghai time on the following calendar day. The DGS6MO, DGS1, DGS2 and DFF observations become available after 17:00 New York time on the following US federal business day. These inputs drive the G3 target. Trade valuation still uses 518880 and CBA21801.

## Mutable Files

`portfolio_data/` is the only mutable root:

- `data_cache/{cni_growth,cni_value,nasdaq,china_bond_composite,gold}.csv`
- `data_cache/g3_gold_usd.csv` and four `data_cache/g3_fred_<series>.json` files
- `records.jsonl`
- `outputs/latest_signal.json`
- `outputs/latest_execution_plan.json`
- `outputs/nautilus_runs/`
- `outputs/superseded_execution_plans/`
- `uploads/screenshots/` (screenshot fallback only)

## Signal And Plan Contracts

The production signal schema is `portfolio_workbench.daily_signal.v5`. It
contains strategy/revision, active status, framework, data end, strategy action,
reason, exact target, pending identity, linked reference/protected run IDs,
manifest path and manifest, normalized decision, and input/prior/next state
identities. It contains no actual-account input.

The account plan schema is
`portfolio_workbench.nautilus_execution_plan.v1`. It binds one decision and one
confirmed snapshot, keeps `strategy_action` separate from `account_action`, and
lists five concrete CNY orders. The plan identity includes a digest of snapshot
date, total value, amounts and ETF mappings.

## Confirmed Holding Payload

Check `status --account`. Record the verified `signal_sha256` before asking for confirmation. A plan requires an open account window, the same decision, a holding valued at its weekly close and a capture no more than 24 hours old. Use explicit CNY amounts to cents. The confirmed components must reconcile to the total within CNY 0.01. Display-only observations still use the separate 0.02 collection tolerance.

For an Investment Ledger reading, use exactly three outer fields. Set `confirmed` to true only on the investor's explicit confirmation, set `signal_sha256` to the saved digest, and put the complete unchanged `portfolio.monitor_observation.v1` object in `observation`. Preserve capture time, source identity, source sync time if supplied, evidence, valuation date basis and instrument names. The authenticated web fallback uses `capture_method=chrome-dom`, the on-page valuation date and `valuation_date_basis=displayed_valuation_date`. Preserve the web source URL, Huabao source ID, complete visible evidence and the verified `holding.bond_execution_symbol` for the declared long bond. Never reclassify an accessibility probe as a DOM reading. Never merge sources.

For the screenshot fallback only, use this shape with actual file name, timezone-aware capture time, recognized names and explicitly confirmed amounts.

```json
{
  "signal_sha256": "<digest from status>",
  "observed_at": "YYYY-MM-DDTHH:MM:SS+08:00",
  "screenshot_path": "/absolute/path/holding.png",
  "valuation_date": "YYYY-MM-DD",
  "total_value": 100000.0,
  "asset_amounts": {
    "cni_growth": 0.0,
    "cni_value": 0.0,
    "nasdaq": 0.0,
    "china_bond_composite": 0.0,
    "gold": 0.0
  },
  "cash_amount": 100000.0,
  "non_strategy_amount": 0.0,
  "etf_names": {},
  "source_id": "holding.png",
  "confirmed": true
}
```

The example represents an all-cash snapshot, not default account values. Explicitly populate all five asset amounts, cash, non-strategy amount and ETF mappings from the confirmed snapshot; do not rely on CLI zero defaults.

The append-only journal stores confirmed amounts, evidence identifiers and request digest. A retry can repair the latest plan after a write interruption. Check receipts and the latest confirmed holding before using any cached plan. An explicit `acknowledge` appends a separate `portfolio.execution_ack.v1` entry. Never rewrite the original plan or model signal to represent a fill.

## Non-strategy Exit Requests

- Treat a user's request to stop retaining a non-strategy position as a pending liquidation instruction, not evidence that a sale occurred or proceeds are available. Preserve the confirmed actual holding, cash, observation timestamps and source identity.
- The frozen Rev16 adapter excludes `non_strategy_amount` from investable value and does not itself create a liquidation order. Do not relabel 161119 as the 511090 strategy bond, modify the frozen release, or append a projected post-sale balance to `records.jsonl` as a real holding.
- If estimating allocation after liquidation, label the input and output explicitly as a hypothetical post-liquidation scenario, keep the actual snapshot beside it, and derive the five strategy orders through the unchanged verified adapter. State the assumed gross proceeds, fees/price uncertainty and funds-availability prerequisite. Do not publish the scenario as an unconditional canonical account plan or claim execution.
- When the user's changed instruction makes a prior retained-position plan unsuitable, preserve that plan in the superseded-plan archive and clearly tell the user not to execute it. Generate the next canonical account plan only from confirmed actual holdings and available funds, with a still-fresh verified signal.

## Account Adaptation Verification Recipe

1. Retain the source observation with `observation_id`, `observed_at`, source-sync timestamp and `valuation_date_basis`; construct a separate confirmed payload rather than overwriting the original unconfirmed observation. Confirm its observation age is below 24 hours.
2. Save the current signal's run ID, pending identity and SHA-256, then invoke the active-release `rebalance --payload` command once. Verify the returned plan against the corresponding journal row. Keep the original source observation private.
3. Read the saved plan and the appended record identified by its snapshot reference. Match all source amounts, total, valuation date, ETF names and source ID to the payload, and match both decision identity fields to the verified signal. Confirm the signal SHA-256 did not change.
4. Use decimal arithmetic on adapter outputs to reconcile total buys, total sells, starting cash and cash residual. Check the sum of target amounts equals `investable_value`, which excludes retained non-strategy assets. Do not recompute or round the strategy weights to derive alternative orders.
5. Resolve the next execution close from the signal session and its version-matched XSHG calendar. Present pending orders, retained assets and before-fee cash separately; reserve actual fees and obey trading units without silently changing the authoritative amount plan.
