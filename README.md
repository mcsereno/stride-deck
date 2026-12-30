# Stride Deck

A touchscreen running app draft for Morgan's NordicTrack T10. Dark console UI with a virtual 400 m track, focus view, weekly plan, and simulated easy/interval sessions. No build step or dependencies.

## Try it

Open `preview.html` directly for a self-contained preview, or serve the source files below. The preview is a generated snapshot; regenerate it after source edits.

Run `npm run dev`, then open http://localhost:3000. `npm test` checks workout math and calendar parsing. Any static host can serve this directory. Internet access loads optional Google Fonts; system fonts work offline.

## What works

- Start, pause, resume, reset and complete a simulated workout in real time.
- Watch distance move the runner around the track; switch to Focus view.
- Load a 31-minute interval demo, with automatic simulated target pace changes.
- Import an `.ics` file to view dated calendar events. Imported data stays in memory and clears on reload. Calendar strings render as text, never HTML.
- Responsive layouts for desktop, tablet and mobile.

## Integration status

All running metrics and initial plan statistics are demo data. No Runna account, iPhone, Apple Watch, QZ, or treadmill connection is active. Calendar import displays event dates/descriptions only; it does not infer completion, total plan progress, intervals or target paces. Recurrence expansion is not implemented. Calendar dates preserve the source event's calendar day; time zones are not converted.

QZ already receives live speed on the user's console, but this app's connection to QZ has not been tested. No code sends speed, incline, start or stop commands. The on-screen start/pause buttons affect the simulator only.

## Next steps

1. Inspect a real Runna iCalendar feed, including completed and upcoming events, to establish available fields and retention window.
2. Test QZ's documented WebSocket interface in the installed Android build. Build a read-only telemetry adapter, with explicit disconnect/stale-data states and unit conversion.
3. Test keeping QZ active while this UI is in the foreground on the T10.
4. Choose local Android hosting or an APK shell; remote HTTPS pages can encounter restrictions when connecting to local unencrypted WebSockets.
5. Keep workout recording in Runna on the phone/watch until any recording integration is separately verified.

A future calendar-feed proxy must keep private feed URLs out of Git, client bundles, logs and public responses. Don't commit real calendar exports or credentials.

## Structure

- `index.html`: screens and semantic controls
- `src/style.css`: console layout and responsive design
- `src/app.js`: UI and simulator wiring
- `src/core.js`: pure workout math and basic iCalendar parsing
- `tests/core.test.js`: boundary and import checks

This draft is original UI code. It does not copy or bundle QZ source. QZ is a possible external integration, not an installed dependency. This is a browser prototype, not yet an Android APK or iFIT replacement.
