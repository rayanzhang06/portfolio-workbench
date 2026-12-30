# Model risk diagnostics

## Shared procedure

1. Read the active channel and local project instructions. Use the read-only status check in SKILL.md first. Reuse the verified weekly decision. Only run the shared refresh when it is due. A failed gate blocks current conclusions.
2. Read `data_end`, freshness, and `run_manifest_path` from the validated `latest_signal.json`. Inspect the bound run JSON for `nav`, `positions`, `model_events` and decision records. Use the sibling `reference_run.json` when B0 diagnostics are absent from the protected mirror. Never source evidence from Dev outputs.
3. Analyze the completed artifacts only. Do not recalculate model orders, risk-budget targets or B0 state outside Nautilus. Do not read account records or fetch holdings for model-only questions.
4. Answer the requested statistic first, followed by its date and basis. Numerical risk analysis needs no trade-action preamble. Do not turn model HOLD into an assertion that the actual account needs no trades.

## Weekly Z and allocation explanations

- Select the latest model event with a finite `b0_zscore`. Display that event's date as well as the signal data end: daily market freshness does not make a weekly observation a daily value.
- For Order, report `b0_state` as the reversal state only. In a neutral state read the protected weekly event’s `budget_review.mix.score` and `selected`. A null mix means the reversal took precedence. Derive the domestic split from `budget_review.target` and keep it separate from total model weights.
- Obtain both capped gold weights from `budget_review.inputs.rate` and `momentum`, the effective gold/bond split from its target and the diagnostics from `order_gold_diagnostics` in the same week’s reference event. The reference portfolio’s asset weights do not describe Order.
- Check `held_observation.through` and `budget_review.through` for the previous trading session. Use recorded `amount` for group capital and `contributions` for risk shares.
- Distinguish the 20-trading-day EWMA half-life from the 60-return minimum warm-up; neither means the model uses a fixed 20- or 60-day sample.
- Explain weights using recorded state. A risk contribution target is not a fixed capital weight, and falling prices alone are not a sell rule. Check weekly observation, pending target, decision reason and aggregate gate deviation before attributing no trade to the gate. Do not infer the exact reason from the latest weight alone.

## Drawdown from the authoritative NAV

Sort the bound run's daily NAV by date. Compute running peak P and positive drawdown D = 1 - NAV/P using Python. Record the current peak date, current D, historical maximum M and its trough/peak dates over the same history.

Report these quantities separately:

- Gap to historical maximum depth: `100 * (M-D)` percentage points.
- Current fraction of historical maximum: `D/M` when M is nonzero.
- Additional loss from today's level to the same historical depth: `1 - (1-M)/(1-D)`. This is not the percentage-point gap.
- Optional recovery gain: `1/(1-D)-1`.

To contextualize severity, count the fraction of historical daily observations with shallower drawdown and name it a daily-observation statistic. It is not an independent-event percentile or a probability of future loss; include the sample start/end. Historical maximum is not a risk ceiling or remaining safe loss budget. Do not show a NAV curve.

## Descriptive asset correlations

For a general question about asset correlations, use a clearly labeled 60-common-session Pearson matrix of daily simple returns as a descriptive default. If the question specifically asks for strategy risk inputs, use the recorded model estimator/artifact instead; a Pearson matrix is not a substitute.

1. Read the validated run manifest's `catalog.manifest.source_files.files` entries and XSHG `sessions`.
2. Before reading mutable production CSVs, verify each file's SHA-256 against that bound manifest. Stop or use the immutable run snapshot if hashes differ.
3. Align the five closing-price series to the bound common calendar and cutoff. Apply only the production contract's allowed forward-fill limit, never unlimited filling. Compute returns with `pct_change(fill_method=None)`, retain jointly valid observations, then select the final 60 returns.
4. Report the actual return-window start/end and sample count. Compute `returns.corr(method='pearson')`; round only for display.
5. Label the result as descriptive Pearson correlation, not the production zero-mean EWMA estimate or the three-sleeve risk-budget matrix. Use the production instruments and currency basis, not USD index/spot substitutes.
6. Interpret weak positive gold/equity correlation as imperfect diversification, not inverse protection. Near-zero correlation does not imply absence of volatility or tail risk. Do not derive target allocations from the displayed matrix.
