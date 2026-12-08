# AndroidSensors — Feature Reference

Product reference for what each feature does, who it is for, and where it stops.
Reflects **version 4.2.1** (versionCode 25). Technical details live in [CLAUDE.md](../CLAUDE.md).

---

## The app at a glance

| | |
|---|---|
| **Promise** | Your phone's hidden hardware, turned into useful tools. Free, no ads, no subscriptions. |
| **Tools** | Metal Detector · Gravity Meter · Bubble Level · Space Ball · Wi-Fi Pulse |
| **Audience** | DIY users, students, tradespeople, the curious, and anyone waiting for their internet to come back |
| **Platform** | Android 7.0+ (minSdk 24), targets Android 16 (SDK 36) |
| **Languages** | English, Spanish, Portuguese (Brazil), Hindi, Chinese (Simplified). Some older labels are still English-only (see [Known gaps](#known-gaps-and-backlog)). |
| **Permissions** | Sensor tools: none. Wi-Fi Pulse: notifications, requested only when the user turns the alert on. No location, no Phone permission. |
| **Works offline** | All sensor tools. Wi-Fi Pulse monitors connectivity but sends no traffic of its own. |
| **Business model** | Free. Growth relies on Play Store search and reviews. |

---

## 1. 🔍 Metal Detector

**What it is:** Uses the phone's magnetometer (the compass sensor) to detect changes in the magnetic field caused by nearby metal.

**Use cases**
- Find a wall stud, nail or screw before drilling or hanging something
- Check for hidden pipes or metal in a wall or floor before cutting
- Locate a dropped screw, key or bolt in carpet, sand or grass
- Check whether an object is magnetic (iron/steel) or not
- Classroom demo of Earth's magnetic field and magnetic interference

**How the user uses it**
1. Open the tool and hold the phone away from metal while it calibrates (about 20 readings, shown as a progress bar).
2. Move the phone slowly over the surface.
3. Watch the radar and signal bar. They move from cyan → amber → orange → red as the signal gets stronger.
4. Tap **Recalibrate** when moving to a new spot; tap **Raw** to see the absolute field strength.

**What the user sees**
- Status: Calibrating → Scanning → Weak signal → Anomaly detected → Strong signature (flickers when strong)
- Deviation mode (default): change from the calibrated baseline, in µT
- Raw mode: total magnetic field strength, in µT (Earth's field is typically 25–65 µT)

**Success moment:** signal strength above 60% (counts toward the review prompt).

**Limits**
- Detects **magnetic metals** best (iron, steel). Aluminium, copper, gold and silver barely register.
- Short range: a few centimetres for small objects, roughly 5–15 cm for large ones; varies by phone.
- Electronics, magnets and phone cases with magnets interfere.
- Feedback is **visual only** — no sound or vibration (the README previously claimed audio alerts).
- Not a professional detector; not for safety-critical use.

**Analytics:** `feature_opened`, `recalibrate_tapped`, `win_achieved`, `sensor_unavailable`.

---

## 2. ⚖️ Gravity Meter

**What it is:** Shows how gravity is split across the phone's three axes in real time, using the gravity sensor (or the accelerometer with filtering on phones without one).

**Use cases**
- Learn and teach how phone orientation sensing works (physics classes, curious users)
- See which way the phone is facing: portrait, landscape, upside down, face up, face down
- Check that a phone's motion sensors are working (e.g. after a repair, or when auto-rotate misbehaves)
- Watch live sensor signals on a graph

**How the user uses it**
1. Open the tool and tilt or rotate the phone.
2. Watch the 3D sphere, the X/Y/Z bars and the live graph respond.

**What the user sees**
- A sphere that tilts with the phone
- X (pink), Y (amber), Z (blue) values in m/s²
- Total g-force (about 9.8 m/s² when still)
- Orientation badge, which changes when one axis clearly dominates
- An oscilloscope of the last 50 readings

**Success moment:** the first orientation detection.

**Limits**
- Shows gravity direction, not acceleration from movement.
- Orientation only changes when one axis is clearly dominant; in between, it keeps the last value.

**Analytics:** `feature_opened`, `win_achieved`, `sensor_unavailable`.

---

## 3. 📐 Bubble Level

**What it is:** A digital spirit level using the accelerometer and magnetometer together to measure tilt.

**Use cases**
- Hang a picture frame, mirror or TV straight
- Level a shelf, table, washing machine or appliance
- Check a surface before drilling, tiling or carpentry
- Set up a camera, tripod or 3D printer bed

**How the user uses it**
1. Choose a sensitivity: **Precision** (±0.5°), **Standard** (±2°, default) or **Rough** (±5°).
2. Place the phone flat on the surface.
3. Adjust until the diamond sits in the centre: the reticle turns green, the status reads **Level locked** and the phone gives a light vibration.

**What the user sees**
- A target reticle with a diamond marker that follows the tilt
- Pitch (forward/back) and roll (left/right) angles in degrees
- Status: Adjusting… / Level locked, with the current tolerance

**Success moment:** becoming level.

**Limits**
- Needs **both** an accelerometer and a magnetometer. On phones without a magnetometer the tool says "not available" — but the dashboard card still shows it as ready.
- No manual calibration (zero offset) for phones with a slightly bent case or camera bump; the code has the fields but no UI.
- Accuracy depends on the phone's sensors; not a replacement for a professional level on precision jobs.

**Analytics:** `feature_opened`, `sensitivity_changed` (mode), `win_achieved`, `sensor_unavailable`.

---

## 4. 🪐 Space Ball

**What it is:** A physics toy — a glowing ball that rolls with real gravity data, on a drifting starfield.

**Use cases**
- A satisfying, playful way to "feel" the gravity sensor
- Quick fidget / relaxation moment
- Demo of physics (velocity, friction, bouncing) for kids and students
- Show-off feature that makes the app memorable and shareable

**How the user uses it**
1. Tilt the phone to roll the ball.
2. Drag the ball and let go to throw it.

**What the user sees**
- The ball bounces off edges with sparks and a vibration (stronger hits, stronger vibration)
- A comet trail behind the ball and 80 background stars drifting with tilt (parallax)
- A one-time hint: "Drag to launch · Tilt to roll"

**Success moment:** a hard wall impact.

**Limits**
- Screen rotation is locked while playing (so tilting doesn't rotate the screen).
- No goals, scores or levels — it's a toy, not a game.

**Analytics:** `feature_opened`, `ball_thrown`, `win_achieved`, `sensor_unavailable`.

---

## 5. 📶 Wi-Fi Pulse (new in 4.2.0)

**What it is:** A one-tap alarm for when the internet is down. The user arms it once, puts the phone down, and the phone tells them the moment the internet really works again.

**The problem it solves:** During an outage, people keep picking up the phone to check whether the internet is back. Wi-Fi Pulse removes that. Every design decision is tested against: *"the user never has to look at the phone until the alert fires."*

**Use cases**
- Router restarting or power cut at home: get told when Wi-Fi and internet are back
- Internet provider outage (router fine, no internet): get told when service returns
- Waiting for an internet provider technician or a fix
- No mobile signal (metro, tunnel, lift, rural area) with Wi-Fi off: get told when mobile internet works again
- Prepaid data ran out and was topped up: get told when data actually starts working
- Landing after a flight / arriving abroad: get told when roaming data works
- Checking signal strength and band (2.4 / 5 / 6 GHz) of the current Wi-Fi, or mobile signal

**How the user uses it**
1. Open Wi-Fi Pulse (or use the **Internet alert** Quick Settings tile).
2. Optionally choose **Ring** (default) or **Notification**.
3. Tap **Notify me when it is back**. The first time, Android asks for notification permission.
4. Put the phone down. A waiting notification shows the live status on the lock screen.
5. When the internet works: the phone rings (up to 1 minute, even on silent) or shows a notification — "✓ The internet is back! · Back after 42 minutes".

**Which connection it watches (automatic, no setting)**
| Phone state | Watches |
|---|---|
| Wi-Fi switched **on** (connected or not) | Wi-Fi internet |
| Wi-Fi switched **off** | Mobile data internet |

Switching Wi-Fi on or off during a wait switches what it watches.

**What the user sees**
- Status: **Online on Wi-Fi / mobile data**, **Connected · no internet**, **Disconnected**, plus Wi-Fi off / airplane mode hints with a fix button
- Signal: e.g. `-54 dBm · EXCELLENT · 5 GHz` or `-95 dBm · GOOD · Carrier`, matching the status-bar bars; the orb's glyph lights up by strength
- While waiting: rotating, calm "take a break" lines (go outside, talk to someone, rest your eyes)
- If the phone stopped the alert in the background: a clear message, the alert turned back on (or "we could not alert you"), and a link to battery settings

**How it avoids false or late alerts**
- Waits until Android confirms the internet really works — not just until the router reconnects.
- While connected without internet, asks Android to re-check every 30 seconds instead of waiting minutes.
- Gives up after 12 hours with a quiet notification.

**Alert styles**
| | Ring (default) | Notification |
|---|---|---|
| Sound | Alarm sound, getting louder, even on silent | Normal notification sound |
| Duration | Until Stop / tap / app opened, max 1 minute | One notification |
| Do Not Disturb | Falls back to a normal notification | Respects DND |
| Left behind | A quiet notification only if nobody responded | The notification itself (tap to dismiss) |

**Success moment:** an alert delivered.

**Limits**
- Only knows about **this phone's** connection — it can't watch the home internet while you're away.
- Restarting the phone during a wait ends the wait (not restored after reboot).
- Aggressive battery savers (some Xiaomi, Samsung, Oppo, Vivo phones) can stop it; the app detects this on next open and explains.
- In long screen-off idle (Doze), the 30-second re-check pauses, so an alert after an internet-provider outage can still be late.
- Does not read the Wi-Fi name, 4G/5G type or cell info (would need location or Phone permission).
- No speed test (deliberately out of scope).

**Analytics:** `internet_alert_armed` (source, style, target), `internet_alert_fired` (wait minutes, style, target), `internet_alert_cancelled`, `internet_alert_timed_out`, `internet_alert_stopped_by_system` (outcome: restart_blocked / resumed / missed).

---

## Shared experience

**Dashboard (home)**
- Grid of the 5 tools with a short tagline and a **Ready / Offline** badge (Offline when the phone lacks the needed sensor).
- Animated entry with a light haptic tick per card on first open.
- **Reorder:** hold a card and drag it to a new spot, so favourite tools sit at the top. The order is saved. A hint ("Hold and drag a card to change the order") shows under the grid until the user reorders once.
- Drawer: **Write us a review** (opens the app's Play Store page) and **Send feedback** (email with device and app version prefilled).

**Onboarding (first launch only)**
- Two pages: Welcome, then "What's inside" listing the 5 tools. Skip, Back, Next / Get started.

**In every tool**
- ⓘ button and "Tap for sensor details" open a sheet with how-to-use steps and a science explainer.
- A clear "not available on this device" message when hardware is missing.

**Review prompt**
- After **4 success moments** across tools, the next return to the dashboard asks for a Play Store review. Each tool counts at most once per visit.

**Updates**
- Flexible in-app updates from Google Play: downloads in the background, then a **Restart** snackbar.

**Look and feel**
- One dark, futuristic "HUD" style across the app: deep navy background, cyan accents, monospace uppercase labels, dot-grid backgrounds.
- Displays edge-to-edge correctly on Android 15+.

---

## App-level analytics

| Event | Meaning |
|---|---|
| `feature_opened` / `first_feature_opened` | Which tools are used; which one users try first |
| `bottom_sheet_opened` | Users reading the explainer |
| `onboarding_get_started` / `onboarding_skipped` | Onboarding completion |
| `win_achieved` | A success moment, per tool |
| `review_requested` / `feedback_sent` | Review prompt shown / feedback email opened |
| `sensor_unavailable` | A tool opened on a phone without the needed hardware |

---

## Known gaps and backlog

**Gaps in shipped features**
- Some labels are hardcoded English (older tools' HUD labels and status text, some "not available" messages, onboarding feature rows).
- Bubble Level: dashboard shows it ready on phones without a magnetometer; no manual calibration.
- Metal Detector: no audio/vibration feedback.
- Wi-Fi Pulse: wait not restored after a phone restart.

**Wi-Fi Pulse ideas (discussed, not built)**
- **Sign-in needed** state for hotel/café/airport Wi-Fi, with an "Open sign-in page" button
- **Router vs internet provider** diagnosis ("your router works; the provider is down")
- **Connection details card**: link speed, Wi-Fi standard, channel, security, IP / router / DNS, with Copy
- **Signal Hunter**: walk around with a radar to find the best spot
- **Room survey**: save and compare signal per room
- **Notify when it drops**: the reverse alert
- **Outage log and uptime**, shareable for internet provider complaints
- **Home-screen widget**
- **Resume after reboot**

**Other ideas**
- New sensor tools: vibration meter (accelerometer), light meter (lux), compass
- Record and export readings (CSV) across tools
- Upgrade the Android Gradle Plugin to 9.x
