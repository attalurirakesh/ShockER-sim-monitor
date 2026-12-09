# ShockER · Sim Monitor

A patient monitor, defibrillator and pacer simulator for resuscitation training (ACLS), driven live by an instructor from a second device.

**Open it:** https://attalurirakesh.github.io/ShockER-sim-monitor/

## Running a session
1. On the instructor's phone or laptop, open the link and tap **Start new session**. A 5-character code appears.
2. On the learners' tablet or laptop, open the same link, type the code and tap **Join as monitor**.
3. Change rhythms and vitals on the controller; the monitor follows within a second or two. Shocks and pacing done on the monitor show up on the controller.

No account or sign-in is needed. Both devices need internet access: they link through free public MQTT relays (EMQX, HiveMQ, Mosquitto) over secure WebSockets on ports 8084, 8884 and 8081. Some hospital or school networks block those ports; if the status says "Connecting…" for more than a few seconds, try a phone hotspot or guest Wi-Fi. The relays are public, so don't type patient information into the app. Two tabs on the same computer also link without internet.

For training use only. Not a medical device.
