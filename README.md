# Tina / Observatory 0.1

A local, dependency-free Python prototype. Fictional New Yorker; no city map. Inspired by the observe/decide/act pattern in [Pino Agent Loop](https://github.com/frommybrain/pino-agent-loop), but this is an independent Python implementation, not a fork or copy of its code. Earlier Tino specification remains historical; this prototype adopts the later scope.

## Launch (macOS / Linux)

Clone this repository and open Terminal in the tina folder. Python 3.10+ required.

```sh
python3 -m unittest -v
python3 tina.py
```

Open http://127.0.0.1:8765 in your browser. Click Resume, then One decision. Default mode is scripted test behavior, clearly labeled, with no API expense. Quit with Ctrl+C in Terminal. State survives restart and always starts paused. Terminate this run is permanent for that database; use a different --db path for a new experiment.

For an accelerated scripted test with one simulated half-hour every 2 seconds:

```sh
python3 tina.py --db demo.sqlite --interval 2
```

## Enable live model only if you approve charges

Set OPENAI_API_KEY in your shell securely (never put it in the profile, code or public UI). Set TINA_MODEL to an exact model ID available to your API account. Then:

```sh
python3 tina.py --db pilot.sqlite --model "$TINA_MODEL" --max-calls 20
```

This uses the OpenAI Responses API with a strict JSON decision schema and no model-accessible tools. It starts paused, and calls only when the operator steps or explicitly enables the interval and resumes. The 20-attempt lifetime cap is persisted per database, including failed requests. Output is capped at 1,000 tokens per call. Reported token usage is accumulated; missing usage on failures is possible. This is **not a hard dollar cap**. Set independent provider spending controls where available. No API was called during development; live adapter is untested. A timeout may incur charges; stopping discards an outstanding proposal but does not guarantee cancellation of provider inference. Do not expose this localhost server publicly; it has no multi-user authentication.

## What is implemented

- Editable profile with provisional fictional situation and obligations.
- SQLite state, append-only application event records, local artifacts and moderated library. Use `--db /path/on/external/drive/tina.sqlite` for local external storage (use a filesystem supporting SQLite locking; keep WAL sidecars together and use SQLite backup APIs).
- Selective recent context and explicit recall/investigate actions with different resource costs. Simple substring retrieval, not semantic retrieval or automatic memory consolidation.
- Action allowlist, simulated energy, compute, time, daily expenses and rest. Feedback includes failed retrieval, rejected actions, missed obligations and unpaid expenses. All simulated amounts are placeholders.
- Local observatory with state, recent event records, draft creations, knowledge moderation, geometry based on recent action diversity and operator pause/terminate. Geometry is a provisional mapping, not a measure of cognition.
- No real commerce, external communications, public posting, web research, or autonomous access to arbitrary files. The model cannot execute code, modify rules or use private keys.

## Next build gates

1. Approve fictional profile, resource allocation and actual daily obligations; curate founding texts for ingestion (the bundled library is only five editorial test notes, not primary-source scholarship).
2. Measure actual API usage and validate the live adapter; add verified budget reservations in dollars, complete observation logging, memory consolidation, sourced feedback and a real-time scheduler. The current clock is accelerated, not human-time.
3. Implement a testnet-only smart contract treasury, independent signer and pause, review and test before real funds. No contract included in this release.
4. Separate authenticated operator and read-only public viewer, audit security, add verified source ingestion and explicit approval of public artifacts. Current audit is append-only via app, not tamper-proof against someone with filesystem access. Local operator token prevents ordinary cross-origin writes, not a production auth system.
5. Run a private live pilot, then publish introductory Pino/Tina article and the seven-day experiment. No claim of consciousness, emergence, or human fidelity from scripted tests.

Profile changes affect the next startup and may change existing experimental conditions; use a fresh database when changing profiles/model/settings. No user biography or private conversation is included by default.
