# Safety monitor · verification

**26 December 2026 · Public runtime** — The public [browser app](pages/index.html) runs on GitHub Pages without Render calls. History stays in the tab. The Python implementation remains available locally for comparison. Render instructions below refer to the previous deployment. Local browser outputs matched Python for 288 cases. Local MQTT stays in the Python implementation.

[Live demo](https://sv638-safety.onrender.com) · [GitHub](https://github.com/sreevathshangovinthan638-dev/IoT-Gas-Fire-Safety) · Verified on 25 December 2026 at 390 px. Use fictional data only. Allow time for a cold start.

Recorded a simulated reading and verified the JSON export. [Hosting guide](DEPLOYMENT.md)

Built locally as a software-only educational simulation.

## Evidence

2 automated test methods passed locally. Streamlit dashboard opened locally. [Browser capture](app/preview.png).

AppTest covered fault and flame states. Edge logged a reading and displayed the report control.

## Remaining verification and limitations

Physical hardware, MQTT end-to-end, audible playback and external notifications. No real emergency dispatch, gas calibration or actuator control. Never rely on this simulator for safety. Treat any feature outside the listed checks as unverified. GitHub Actions is configured separately from local validation.

## Resume description

Created an educational IoT simulation with stale-reading checks, local hazard notifications and downloadable event history.

## Follow-up verification

Simulated alerts display a local toast and status. The event log includes source, alert and control mode. Tests exercise manual overrides, automatic ventilation, flame, audio widget and notification. No external dispatch or physical control.

