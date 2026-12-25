# Safety monitor

[GitHub Pages](https://sreevathshangovinthan638-dev.github.io/IoT-Gas-Fire-Safety/) · Redirects to the Python dashboard on Render. Pages publishes on pushes to main.

[Live demo](https://sv638-safety.onrender.com) · [GitHub](https://github.com/sreevathshangovinthan638-dev/IoT-Gas-Fire-Safety) · Verified on 25 December 2026 at 390 px. Use fictional data only. Allow time for a cold start. [Verification](PROJECT_STATUS.md)

Explore fictional hazard signals and sensor faults with a browser-only alarm.

![Verified local screen](app/preview.png)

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
  Operator --> Streamlit --> Evaluation --> SQLite
  SQLite --> Report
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
