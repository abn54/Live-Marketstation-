# IST 402 — Assignment 4, Part 4.3

**AI-Assisted Automated Trading and Interaction** · abn54 · December 3, 2026

## Final demonstration video — 59.80 seconds

**[WATCH THE FINAL DEMO VIDEO](https://abn54.github.io/Live-Marketstation-/part-4-3/7739587/)**

This public page opens a video player with **Play demo** and **Download MP4** controls; no sign-in is required. Actual browser playback and the complete downloaded file were verified on December 3, 2026. [Public playback/download checks](https://github.com/abn54/Live-Marketstation-/blob/2f748d40a40937af1f2bf7f4c9c7cd8e839a3ecf/evidence/part-4-3-public-video.json). This replaces the earlier raw-file link, whose download check had missed a blank-browser playback problem.

This is the single combined demonstration/process screencast. It preserves complete selected narration, the full live voice reply, original speed, the full application frame and a closing thank-you. Section labels guide the viewer; one filler transition is muted. [Video duration and integrity verification](https://github.com/abn54/Live-Marketstation-/blob/2f748d40a40937af1f2bf7f4c9c7cd8e839a3ecf/evidence/part-4-3-video-verification.json).

- **Repository:** [abn54/Live-Marketstation-](https://github.com/abn54/Live-Marketstation-).
- **Tested implementation:** [1171d9d](https://github.com/abn54/Live-Marketstation-/commit/1171d9d9027cd8ec9833639161432c42ae1c40b7).
- **Submitted source/evidence snapshot:** [2f748d4](https://github.com/abn54/Live-Marketstation-/commit/2f748d40a40937af1f2bf7f4c9c7cd8e839a3ecf). Application code is unchanged from the tested implementation; later commits add documentation/media and public playback verification. A following report-only commit pins this document to that source/evidence snapshot.

## Completed work and design

The Vue 3/FastAPI/SQLite workstation preserves genuine Yahoo streaming data, chart/volume, completed-bar SMA 9/21, persistent observations/replay and earlier simulations. Part 4.3 adds checked AI decisions, automatic simulated execution, grounded chat, actual chart-image interpretation and live two-way speech. **All trading remains simulated.**

`POST /api/ai/decision` sends Gemini recent accepted Yahoo candles/quote, source/receipt ages, completed SMAs/latest crossover, candidate action, simulated account and recent orders/fills. It receives strict buy/sell/hold JSON with symbol, snapshot identity, confidence and explanation. The server checks schema/identity, finite confidence, SMA agreement, current-session freshness, unchanged controls/completed candle and account eligibility before acting. Non-hold actions need confidence ≥0.60; confidence is not a calibrated probability.

SMA crossovers explain the regime: fast above slow while flat permits buy; fast below slow while long permits sell; otherwise hold. AI can approve the candidate or hold. Unlike the Part 4.2 event-only strategy, this bot can enter an existing regime. A valid action atomically saves audit and pending order, then fills on a **later fresh Yahoo quote** after the checked response/watermark. Defaults use 95% cash, 10 bps fee and 5 bps slippage. Cash, positions, equity, realized/unrealized P&L and fills remain inspectable. Automation is opt-in, one attempt per completed minute, capped at 10 attempts/10 minutes; pause/restart invalidates late responses and provider failure disarms it.

## Required AI interaction

- **Chat:** receives the bounded market/indicator/account snapshot, recent simulated activity and conversation history; it explains the account and decisions.
- **Vision:** receives the actual chart PNG and question together through Gemini Live, plus numeric context. The UI displays the interpretation; SQLite records image identity/dimensions rather than image bytes.
- **Voice:** receives a frozen workstation snapshot and microphone PCM through FastAPI/Gemini Live, returning spoken audio and transcripts. The video preserves the student's question and Gemini's account-specific reply. End/failure/tab or symbol change releases audio resources; sessions last at most two minutes.

These conversational features have no order tools. Text/decision uses `gemini-3.5-flash-lite`; vision/voice uses `gemini-3.8-live`. Credentials stay server-side in ignored configuration. The student confirmed Free tier with billing disabled; model allowlists and no paid fallback preserve that preference.

## Verification and evidence

- **Automated:** 83 Python and 9 voice-controller/DSP tests passed, plus Vue build and strategy/AI verifiers. Tests cover invalid decisions, stale/revised/paused context, unavailable services, audio/session failures, cleanup/reconnect and persistence. [Tests](https://github.com/abn54/Live-Marketstation-/blob/2f748d40a40937af1f2bf7f4c9c7cd8e839a3ecf/evidence/part-4-3-tests.txt) · [Build](https://github.com/abn54/Live-Marketstation-/blob/2f748d40a40937af1f2bf7f4c9c7cd8e839a3ecf/evidence/part-4-3-build.txt).
- **Live provider:** real structured decision/chat, chart interpretation and bidirectional backend audio passed. An automatic checked buy filled 0.15889247 BTC at simulated $59,729.13, with $9.49 fee and $500 cash; an independent SQLite read confirmed persistence. [Provider run](https://github.com/abn54/Live-Marketstation-/blob/2f748d40a40937af1f2bf7f4c9c7cd8e839a3ecf/evidence/part-4-3-gemini-run.json) · [Actual simulated fill](https://github.com/abn54/Live-Marketstation-/blob/2f748d40a40937af1f2bf7f4c9c7cd8e839a3ecf/evidence/part-4-3-gemini-auto-fill.json).
- **Mocked checks:** synthetic prices/mock AI separately verify automatic buy/sell accounting, hold, invalid output and provider outage. These are not live performance. The earlier automated speech probe used labeled synthetic input; the student video separately demonstrates the browser microphone. [Mocked result](https://github.com/abn54/Live-Marketstation-/blob/2f748d40a40937af1f2bf7f4c9c7cd8e839a3ecf/evidence/part-4-3-mocked-verification.json).
- **Clean checkout/CI:** locked installs, all 92 tests, build, both verifiers, isolated genuine-recording import and production HTTP/WebSocket passed at `1171d9d`; absent credentials produced unavailable without fallback. [Fresh checkout](https://github.com/abn54/Live-Marketstation-/blob/2f748d40a40937af1f2bf7f4c9c7cd8e839a3ecf/evidence/part-4-3-clean-checkout.json) · [Successful GitHub Actions](https://github.com/abn54/Live-Marketstation-/actions/runs/45436500802).

## Process, revisions and limitations

Codex generated/revised the implementation, tests and documents; the student recorded/narrated the demonstration. Key decisions were deterministic account checks and later-quote execution to avoid hindsight. Real exhausted OpenAI credit prompted the authorized Gemini Free tier revision. Vision 503s and an image-ordering failure led to coupled image/question input through Live; complete-log counter scans were replaced with incremental counts without deleting records. Full prompts/decisions, tests and uncertainties are curated in the [process evidence log](https://github.com/abn54/Live-Marketstation-/blob/2f748d40a40937af1f2bf7f4c9c7cd8e839a3ecf/docs/evidence-log.md) and [AI/tool disclosure](https://github.com/abn54/Live-Marketstation-/blob/2f748d40a40937af1f2bf7f4c9c7cd8e839a3ecf/AI-USE.md).

At the student's request, seven chronological excerpts reduced the 212.72-second Kaltura recording to 59.80 seconds. The revised clip revisits saved November decision/account and chat/vision results, includes a December live microphone exchange, labels the execution design and retains a complete verification statement; it does not claim those saved results are new December trades. The first edit was revised after feedback about incomplete cuts; duration, full decoding, speech-boundary and frame checks were repeated. No separate process recording is required.

Limits include free-tier quota/capacity, frozen/bounded context, microphone/autoplay dependencies, possible model error and simplified fills without market depth, partial fills, impact or taxes. Results do not establish profitability. This is a loopback workstation without multiuser authentication.

[Startup/database initialization](https://github.com/abn54/Live-Marketstation-/blob/2f748d40a40937af1f2bf7f4c9c7cd8e839a3ecf/README.md) · [Agent instructions](https://github.com/abn54/Live-Marketstation-/blob/2f748d40a40937af1f2bf7f4c9c7cd8e839a3ecf/AGENTS.md) · [AI data flow, checks and SQLite schema](https://github.com/abn54/Live-Marketstation-/blob/2f748d40a40937af1f2bf7f4c9c7cd8e839a3ecf/docs/part-4-3-design.md) · [Detailed verification](https://github.com/abn54/Live-Marketstation-/blob/2f748d40a40937af1f2bf7f4c9c7cd8e839a3ecf/docs/part-4-3-verification.md).

**Canvas submission: upload only this `report.md`.** Source and the single final video remain in the accessible linked repository.
