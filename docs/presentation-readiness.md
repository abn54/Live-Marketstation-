# Presentation readiness — December 5, 2026

The running Vue/FastAPI/SQLite workstation was rehearsed for the in-class presentation. Application code is unchanged from tested source `1171d9d`; the rehearsal required no code fix, database reset, credential change or paid fallback. [Curated check results](../evidence/presentation-readiness-2026-12-05.json).

## Automated checks

`npm test` passed 83 Python tests and 9 actual voice-controller/DSP tests using browser API doubles. `npm run build`, `npm run strategy:verify` and `npm run ai:verify` also passed. Indicator checks compare Python batch/incremental and TypeScript results to pandas rolling means; accounting checks use known examples. The genuine-recording strategy verifier used an isolated database and ended with five simulated fills and $9,909.38 equity. The AI verifier used mocked model replies and synthetic prices in memory; its success does not establish provider availability. The existing clean-checkout evidence applies to the unchanged application source.

## Current live and browser observations

- Yahoo quote and applied candle updates reached the client WebSocket. Independent read-only SQLite queries matched observation identities, source times and payload values. No live prices were generated.
- The Vue chart displayed fresh source ages, candlesticks, volume and completed SMA 9/21. Intentional feed interruption retained the chart with an unavailable label; reconnect returned to live after a new pricing message. Recorded replay restarted/paused with a checkpoint, while live action controls were disabled.
- A fresh Gemini decision returned **hold** (activity 43), passed the application checks and created no new order. Fresh grounded chat (44) and an actual chart PNG interpretation (45) completed. The opt-in auto bot made one new checked **hold** (47), then was paused. The older November simulated fill remains historical evidence, not a new December trade.
- A labeled prerecorded synthetic question traversed the actual FastAPI/Gemini Live audio bridge. Gemini transcribed the question and returned 13.59 seconds of spoken audio with an account-specific response. This was a live provider check with synthetic input, not student microphone evidence.
- Separately, the actual browser microphone/controller reached LIVE and received a real spoken greeting. Streamed playback advanced with sound enabled and no media error. The explicitly injected interruption reported FAILED and microphone release; reconnect reached LIVE and End returned IDLE. No new student-spoken question/answer was claimed in this rehearsal. The separate submitted December 3 recording preserves a genuine student microphone exchange.

Vision took longer than the browser automation's short selector wait. A later inspection confirmed successful completion; that selector timeout was not treated as provider failure or success. Start image interpretation before the timed explanation and identify the captured/saved result clearly. Allow response time rather than reading long model output aloud.

## Backtest to explain

Saved BTC-USD run `4f22498cb0654fc994e5d3dd781e0146` uses the available November 7–December 5 observations, SMA 9/21, $10,000 starting cash, 10 bps fees per side and 5 bps slippage. It processed 357,558 receipts and produced 665 fills, **$3,002.08 ending equity**, **−69.98% return**, **70.12% maximum drawdown** and **$3,705.68 total fees**. Cash is $150.30; realized P&L is −$6,994.01 and unrealized P&L is −$3.91. The resulting equity reconciles to initial cash plus realized and unrealized P&L. This is a frozen receipt-order simulation, separate from the AI account. A new run can produce a different result.

The loss is a valid result, not an implementation failure or a forecast. Completed-bar decisions, later-quote execution, observed gaps, fees/slippage and simplified fills limit its interpretation. No market-depth, partial-fill or tax model exists.

## Presentation operation

Open `http://127.0.0.1:3000/`; if needed, run `npm run dev` from the project directory and leave its terminal running. Select BTC-USD and confirm current Yahoo source age. Use the left rail to move between the chart, AI workstation and Strategy laboratory. Rehearse a spoken question and full reply using the classroom microphone/speaker setup before presenting; do not confuse a connected badge or synthetic probe with that exchange.

The in-class demonstration is about four minutes including response time and transitions. It requires no additional upload. Speaking notes remain local/ignored and are not included in GitHub. The Part 4.3 report and 59.80-second submitted recording are unchanged. At the end of rehearsal the bot was off, voice ended, live collection active and all existing records retained. External Yahoo/Gemini availability on presentation day must be checked again; label unavailable services, saved results and mocked checks honestly.
