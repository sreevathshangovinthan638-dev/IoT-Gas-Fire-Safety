# Safety monitor · master implementation guide

**26 December 2026 · Public runtime** — The public [browser app](pages/index.html) runs on GitHub Pages without Render calls. History stays in the tab. The Python implementation remains available locally for comparison. Render instructions below refer to the previous deployment. Local browser outputs matched Python for 288 cases. Local MQTT stays in the Python implementation.

[Overview](README.md) · [Architecture](#architecture) · [Setup](#local-setup) · [Checks](#checks) · [Release](#release) · [Source map](#source-map)

Explore fictional hazard signals and sensor faults with a browser-only alarm.

**Reference revision** [c79ac51e](https://github.com/sreevathshangovinthan638-dev/IoT-Gas-Fire-Safety/tree/c79ac51effeb1f376ccacb052e94d4940e91cbf5) · GitHub Pages · JavaScript · Sensor simulator · MQTT

## Reproduce the reference

Use Git and PowerShell in a new directory. The optional detached checkout reproduces the source before this manual was added. Keep the guide open on main. For active development skip the checkout and create a branch.

```powershell
git clone https://github.com/sreevathshangovinthan638-dev/IoT-Gas-Fire-Safety.git
cd IoT-Gas-Fire-Safety
git checkout --detach c79ac51effeb1f376ccacb052e94d4940e91cbf5
```

Use an isolated environment. Python requirements are not a full dependency lock. Record working versions with `python -m pip freeze`. 

## Implementation order

1. Validate temperature, gas and flame inputs. Prioritize sensor faults over simulated readings.
2. Exercise Clear, Watch and Alarm, including the simulated flame and manual ventilation overrides.
3. Test audio and alert filtering. Compare exported UTC events. Keep physical devices disconnected.

Start in [app.py](app/app.py) for evaluation. [dashboard.py](app/dashboard.py) handles access, history and JSON reports. Keep local MQTT ingestion isolated from the public simulator. Test faults before interpreting output.

## Local setup

Use Python 3.14 and an isolated environment. From the repository root run the following in PowerShell.

```powershell
cd app
python -m venv .venv
.venv/Scripts/Activate.ps1
python -m pip install -r requirements.txt
python -m unittest
$env:DASH_PASSWORD = [guid]::NewGuid().ToString('N')
Write-Host $env:DASH_PASSWORD
python -m streamlit run app.py --server.address=127.0.0.1 --server.port=8508
```

Keep the single-operator dashboard on localhost. The password is checked in memory. events.sqlite3 is a local, unencrypted log. The JSON report includes up to 1,000 recent events. Do not load sensitive customer or operational records.

## Walkthrough

Change the simulated signal or select flame. Inspect the alert, buzzer flag and ventilation state. Record the reading, test the failure switch and export history. Browser audio can be blocked by autoplay settings.

## Architecture

```mermaid
flowchart LR
  Operator --> Streamlit --> Evaluation
  Evaluation --> SessionHistory --> Report
  Evaluation --> LocalSQLite --> Report
```

## Workflow

```mermaid
flowchart TD
  N0["Signal"] --> N1["Validation"] --> N2["Hazard rule"] --> N3["Simulated alert"] --> N4["Event log"]
```

## Design and data



Optional simulation input uses a trusted, isolated localhost MQTT broker on port 1883. Publish non-retained JSON to demo/safety every five seconds. Example payload `{"temperature": 26, "gas": 20, "flame": false}`. A reading expires after 15 seconds. The dashboard never publishes actuator commands. There is no physical hardware interface.

See [project status](PROJECT_STATUS.md) for verification boundaries and remaining work.

## Follow-up verification

Simulated alerts display a local toast and status. The event log includes source, alert and control mode. Tests exercise manual overrides, automatic ventilation, flame, audio widget and notification. No external dispatch or physical control.

## Checks

- [test_flow](app/test_dashboard.py)
- [test_ventilation_and_alarm](app/test_dashboard.py)

**Recorded checks** — AppTest covered fault and flame states. Edge logged a reading and displayed the report control.

**Public smoke test** — Recorded a simulated reading and verified the JSON export. Repeat at 390 px and compare [desktop](app/preview.png) and [mobile](app/mobile.png) previews. Record the commit, inputs, expected output and actual result.

**Limitations and open checks** — Physical hardware, MQTT end-to-end, audible playback and external notifications. No real emergency dispatch, gas calibration or actuator control. Never rely on this simulator for safety.

## Release

1. Run the local tests above. [Application CI](.github/workflows/verify-app.yml) and [Pages](.github/workflows/pages.yml) run independently. A successful static deployment alone cannot verify the backend.
2. The [Pages entry](pages/index.html) runs directly in the browser. The following Streamlit steps apply only to the legacy fallback. Build the CPU image from app/Dockerfile. Check /_stcore/health, submit an event and parse its download. Update the redirect after verifying the destination.
3. Follow [deployment settings](DEPLOYMENT.md). Replace original account names and service addresses in a fork. Keep secrets outside Git and use fictional inputs only.
4. Open [the demo](https://sreevathshangovinthan638-dev.github.io/IoT-Gas-Fire-Safety/) and repeat the walkthrough. If a release fails, redeploy the last passing revision and compatible configuration. Back up data before migrations. Code rollback alone cannot undo database changes.

## Storage and migration

Cloudflare D1 `sv638-safety` contains a 25 December 2026 snapshot of 6 rows from local SQLite history. It does not receive live writes. Recreate locally without production data or cloud credentials.

Public sessions hold the latest 100 events. Private mode uses events.sqlite3. Compare simulator or model outputs and exported fields before replacing the public runtime.

## Troubleshooting

Check service health, package installation and public mode. Use the operator password only locally. Empty history after a new public session is expected.

## Source map

Keep the following tracked files in their relative locations.

- [.github/workflows/pages.yml](.github/workflows/pages.yml)
- [.github/workflows/verify-app.yml](.github/workflows/verify-app.yml)
- [app/.dockerignore](app/.dockerignore)
- [app/.gitignore](app/.gitignore)
- [app/Dockerfile](app/Dockerfile)
- [app/SPACE.md](app/SPACE.md)
- [app/app.py](app/app.py)
- [app/dashboard.py](app/dashboard.py)
- [app/requirements.txt](app/requirements.txt)
- [app/test_dashboard.py](app/test_dashboard.py)
- [pages/index.html](pages/index.html)
