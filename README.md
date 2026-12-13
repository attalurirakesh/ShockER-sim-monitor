# ShockER · Sim Monitor

A patient monitor, defibrillator and pacer simulator for resuscitation training (ACLS), driven live by an instructor from a second device.

**Open it:** https://attalurirakesh.github.io/ShockER-sim-monitor/

## Running a session
1. On the instructor's phone or laptop, open the link and tap **Start new session**. A 5-character code appears.
2. On the learners' tablet or laptop, open the same link, type the code and tap **Join as monitor**.
3. Change rhythms and vitals on the controller; the monitor follows within a second or two. Shocks and pacing done on the monitor show up on the controller.

## What the instructor can do
- **Monitor tab:** pick a rhythm (rhythm presets change only the rhythm; vitals stay manual), set vitals with an optional trend time, and set how the patient responds to shocks and pacing (separate electrical and mechanical capture thresholds).
- **Cases:** start a built-in case (STEMI, PE, bradycardia, SVT, AF, VT, VF arrest, hyperkalaemic PEA, megacode, DKA, septic shock) to load its arrival state, then trigger its stages. Improve 5% / Deteriorate 5% nudge HR, BP, SpO₂, RR and EtCO₂. Save your own cases and stages, and copy/paste them to share with other instructors.
- **Artefacts tab:** a library of 12-lead ECGs, blood gases, labs, bedside tests and imaging/echo/POCUS reports, plus a case catalogue. Tap **Show on monitor** to put one on the learners' screen; learners can go back to the monitor and reopen it. Custom notes can be pushed too. Extra images and video clips can be added through `library/` (see `library/README.md`).

No account or sign-in is needed. Both devices need internet access: they link through free public MQTT relays (EMQX, HiveMQ, Mosquitto) over secure WebSockets on ports 8084, 8884 and 8081. Some hospital or school networks block those ports; if the status says "Connecting…" for more than a few seconds, try a phone hotspot or guest Wi-Fi. The relays are public, so don't type patient information into the app. Two tabs on the same computer also link without internet.

For training use only. Not a medical device.
