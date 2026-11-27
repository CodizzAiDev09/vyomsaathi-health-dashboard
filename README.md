# VyomSaathi Mission Health Dashboard

A single-file, offline-capable prototype for simulated deep-space crew health monitoring. It shows how onboard decision support can score vitals, issue crew protocols, and buffer priority packets during a 16-minute one-way delay to Earth.

> **Educational prototype only.** This is decision support, not a medical device. Crew names and readings are fictional.

**Live demo:** <https://codizzaidev09.github.io/vyomsaathi-health-dashboard/>

## Highlights

- Six fictional astronauts with synthetic vitals refreshed every 1.5 seconds
- Scenario modes: auto demo, all normal, sudden speech loss with fatigue, and solar storm
- Nine views: overview, crew detail, trends, medication reliability, dose lab, ground link, hardware, proof, and AI assistant
- Onboard normal / warning / critical classification with no internet dependency
- Real sensor input over Web Serial from an ESP32, plus a built-in test device
- Evidence page with self-tests, decision timing, and an exportable CSV log
- Transparent dose model capped at label maximums and requiring physician approval
- One `index.html` file: no build step, package manager, or backend

## Quick start

Open the live demo, or run it locally:

```powershell
git clone https://github.com/CodizzAiDev09/vyomsaathi-health-dashboard.git
cd vyomsaathi-health-dashboard
start index.html
```

You can also double-click `index.html` in Windows Explorer. Chrome or Edge is recommended for the hardware link because Web Serial is not available in every browser or preview environment.

## Suggested demo

1. Leave the mode on **Auto demo** and watch the alert appear on Overview.
2. Open **Crew detail** and tick the steps in the crew protocol.
3. Open **Ground link** to see priority packets being queued.
4. Open **Hardware** and start the **test device**. Low-oxygen mode creates a critical alert.
5. Open **Proof** and run the self-test, then copy the evidence log as CSV.
6. Open **Dose lab** to compare Earth and space dose estimates.
7. Open **AI assistant** and ask, “Who needs attention now?”

## How it works

`tick()` runs every 1.5 seconds. It selects the active scenario, generates readings, overlays any live sensor values for the selected astronaut, stores history, records status changes, and redraws the current view.

| Signal | Critical | Warning |
| --- | --- | --- |
| Heart rate | `> 120 bpm` | `> 100 bpm` |
| SpO₂ | `< 90%` | `< 94%` |
| Temperature | — | `>= 38 °C` |
| Respiration | — | `> 24 /min` |
| Voice activity | `< 20` | — |

The dose lab uses a transparent heuristic:

```text
potency = 0.9 ^ (months stored / shelf life × degradation factor)
```

The default factor is `1.5x`, based on a NASA analysis of spaceflight drug stability. It is not a validated deep-space dosing rule. Recommendations never exceed the label maximum and always require a physician or flight surgeon to approve.

## Hardware link

The dashboard accepts one JSON object per second over USB serial:

```json
{"hr": 72, "spo2": 97, "temp": 36.7, "resp": 15, "speech": 85}
```

Accepted ranges:

| Key | Range |
| --- | --- |
| `hr` | 30–220 bpm |
| `spo2` | 70–100% |
| `temp` | 30–43 °C |
| `resp` | 5–40 /min |
| `speech` | 0–100 |

Readings outside these ranges are ignored so a loose sensor does not create a false alarm. The hardware link applies to the astronaut selected on the Crew detail page. Real readings are tagged `LIVE` and expire after about 9 seconds without a new packet.

Core wiring:

| Sensor | Connections |
| --- | --- |
| MAX30102 | VIN → 3.3V, GND → GND, SDA → GPIO21, SCL → GPIO22 |
| DS18B20 | Red → 3.3V, black → GND, data → GPIO4, 4.7 kΩ pull-up from data to 3.3V |

The Arduino sketch is embedded in `index.html` and can be copied from the **Hardware → Copy code** button. Required libraries: SparkFun MAX3010x, OneWire, and DallasTemperature.

## Safety and limitations

- Hobby sensors are not medical grade and have not been calibrated here.
- Brain-shift measurement, voice detection, and some vitals are simulated.
- Drug potency is a model estimate, not a clinical rule.
- No space-qualified hardware or validated deep-space dose-response is claimed.
- The assistant uses model output when available and a local rule-based fallback otherwise.
- Final decisions belong to the crew physician and ground flight surgeons.

## Repository layout

| Path | Purpose |
| --- | --- |
| `index.html` | Complete dashboard, styles, logic, and embedded firmware sketch |
| `README.md` | Project overview and usage guide |
| `CONTRIBUTING.md` | How to propose changes |
| `SECURITY.md` | Security reporting and data-handling notes |
| `LICENSE` | MIT License |

## Sources used in the app

- [NASA drug stability analysis](https://ntrs.nasa.gov/citations/20210022179)
- [Putcha et al., 2011](https://pmc.ncbi.nlm.nih.gov/articles/PMC3085701)
- [Mars radiation context](https://www.space.com/18753-mars-radiation-manned-mission.html)
- [SwRI Mars surface radiation measurements](https://www.swri.org/press-release/swri-scientists-publish-first-radiation-measurements-surface-mars)
