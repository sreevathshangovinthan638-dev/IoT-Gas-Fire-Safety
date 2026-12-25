# Safety monitor · local validation

**In progress.** [GitHub](https://github.com/sreevathshangovinthan638-dev/IoT-Gas-Fire-Safety) · Local execution only · Hosted deployment pending.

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

## Deployment preparation

[Hosting guide](DEPLOYMENT.md) · Local 390 px browser workflow passed. Cloud verification is tracked separately.
