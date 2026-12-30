# ShockER · Sim Monitor

A patient monitor, defibrillator and pacer simulator for resuscitation training (ACLS), driven live by an instructor from a second device.

**Open it:** https://attalurirakesh.github.io/ShockER-sim-monitor/

## Running a session
1. On the instructor's phone or laptop, open the link and tap **Start new session**. A 5-character code appears.
2. On the learners' tablet or laptop, open the same link, type the code and tap **Join as monitor**.
3. To add another instructor, tap **Join with QR** beside the code on the monitor or the controller and let them scan it with a phone or tablet camera. The link opens ShockER and joins that session with its current rhythm, vitals and case, without changing anything on the monitor. On the monitor, the QR code closes by itself when an instructor joins. Typing the code and tapping **Rejoin as instructor** does the same. All instructors stay in step, and the latest change wins. Anyone with the QR code or session code can control the session, so show it only while instructors are joining.
4. Change rhythms and vitals on the controller; the monitor follows within a second or two. Shocks and pacing done on the monitor show up on the controller.

## What the instructor can do
- **Monitor tab:** pick a rhythm (rhythm presets change only the rhythm; vitals stay manual), set vitals with an optional trend time, and set how the patient responds to shocks and pacing (separate electrical and mechanical capture thresholds).
- **Arterial line tab:** tap a patient waveform (normal, vasodilated, vasoconstricted, low stroke volume, stiff arteries, pulse pressure variation, pulsus paradoxus, aortic stenosis, aortic regurgitation, pulsus alternans, AF) and, separately, the state of the line (working well, underdamped, overdamped, transducer too low or too high, blocked). Each is sent straight away. **Fast flush** runs a square wave test whose response matches the line, and **Large ABP view** enlarges the trace. Line faults change the ABP numbers but not the NIBP. Names and teaching notes stay on the controller.
- **Cases:** start a built-in case (STEMI, PE, bradycardia, SVT, AF, VT, VF arrest, hyperkalaemic PEA, megacode, DKA, septic shock) to load its arrival state, then trigger its stages. Improve 5% / Deteriorate 5% nudge HR, BP, SpO₂, RR and EtCO₂. Save your own cases and stages, and copy/paste them to share with other instructors.
- **Artefacts tab:** a library of 12-lead ECGs, blood gases, labs, bedside tests and imaging/echo/POCUS reports, plus a case catalogue. Tap **Show on monitor** to put one on the learners' screen; learners can go back to the monitor and reopen it. Custom notes can be pushed too. Artefacts open full screen on the monitor and scale to fit the window, so nothing needs scrolling. **Full screen** on the preview shows one on the instructor's own screen.
- **Your own artefacts:** in the Artefacts tab, open **+ Add your own artefact**, give it a name (only you see it) and a learner heading, then choose an image or video file or paste an https link. They are saved in that browser, can be pinned to your cases, and are sent to the monitor when you show them. **Export mine** / **Import** moves them to another device or to a colleague. Photos are resized to 1600 px; video files are limited to 2.5 MB (use a link for longer clips). Shared library files can still be added through `library/` (see `library/README.md`).

No account or sign-in is needed. Both devices need internet access: they link through free public MQTT relays (EMQX, HiveMQ, Mosquitto) over secure WebSockets on ports 8084, 8884 and 8081. Some hospital or school networks block those ports; if the status says "Connecting…" for more than a few seconds, try a phone hotspot or guest Wi-Fi. The relays are public, so don't type patient information into the app or upload images with patient identifiers. Two tabs on the same computer also link without internet.

For training use only. Not a medical device.
