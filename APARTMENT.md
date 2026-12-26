# Apartment pilot v0.2

## Launch locally (no API charges)
```sh
git clone -b tina-apartment-v02 https://github.com/jsoneunchan/tina.git
cd tina
python3 apartment.py --self-test
python3 apartment.py
```

Open http://127.0.0.1:8766 and select Resume. Scripted demo mode is explicitly labeled. The default clock is accelerated 60x. Restart preserves SQLite data and starts paused. Terminate permanently closes that run; use a fresh database for another experiment.

## Private live pilot (requires explicit spending approval)
Set OPENAI_API_KEY securely in the local shell and TINA_MODEL to an available model ID. Never commit keys or databases.
```sh
python3 apartment.py --db pilot-room.sqlite --speed 1 --model "$TINA_MODEL" --max-calls 20
```
Then resume via the local UI. The 20-call lifetime cap is persisted and counts failed attempts too. It is not a hard dollar cap. Use independent provider spending controls and review actual usage first. No live inference is needed for the demo. Live model decisions and scripted test records are labeled; use separate databases.

## Scope
- Seven interactive room objects and ten validated actions, independent resource effects, persistent chronology, bounded recent memory and keyword recall.
- Model can state, change or abandon intentions and propose arbitrary interest topics. Interest counts are descriptive self-reports, not proof of independent motivation.
- Simulated fictional cash, food, work and expenses. No actual commerce, browsing, messaging, publication or external tools.
- Provisional geometric character with an animated transition between action locations; not a final sprite or physical movement engine.
- Human-paced mode schedules the next decision according to action duration, but state changes are applied at the start of the action; this is not yet a fully synchronized simulation clock.
- All knowledge is fictional starter material. No actual NYC map or relationships yet.
- Local-only server with operator token; never expose directly to the internet.

## Before a seven-day live experiment
Run unit and UI smoke tests; validate live adapter with a small approved cap; test rest and hunger dynamics and failure recovery; replace fictional library with sourced materials; add scheduled backup, watchdog, persistent cloud volume and separate authenticated operator/public read-only viewer; measure spend and set a budget. Approve initial profile and final physical form. The existing city.py experiment remains separate and still lacks city.html.
