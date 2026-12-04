# Krishak Mitra: Cumin Wilt Field Monitor

Early-warning system for *Fusarium oxysporum* f.sp. *cumini* (cumin wilt). An ESP32 reads soil moisture, soil temperature, soil pH, air temperature and humidity, scores the risk, and a web app shows live status and alerts before leaves wilt.

```
Sensors -> ESP32 (risk rules, LED/buzzer) -> Wi-Fi/4G -> Firebase RTDB -> Web app (this repo)
```

## Risk rules
| Factor | Normal range | Weight | Source |
|---|---|---|---|
| Soil temperature | 15-25 °C | 30 | project deck |
| Air temperature | 20-30 °C | 20 | project deck |
| Relative humidity | 40-70 % | 20 | assumption, verify |
| Soil moisture | 30-60 % | 20 | assumption, verify |
| Soil pH | 6.5-8.5 | 10 | assumption, verify |

Score 0 = healthy, 1-39 = yellow, 40+ = red. Keep the ranges in `index.html` and the firmware in sync.

## Setup
1. **Firebase:** create a Realtime Database and copy its URL.
2. **Firmware:** open `firmware/esp32_cumin_monitor/esp32_cumin_monitor.ino`, set Wi-Fi and the database URL, calibrate the moisture and pH constants, upload.
3. **App:** put the URL in `config.js` (`.../field1/latest.json`).
4. **Deploy:** push to `main`. In the repo go to *Settings > Pages > Source: GitHub Actions*. The site appears at `https://<user>.github.io/<repo>/`.

## Security
Test-mode database rules are open to everyone. Before real use, require authentication and add `?auth=<secret>` in the firmware URL. Do not commit secrets: this repo is public on Pages.

## Roadmap
History graph, Cloud Function for SMS/push, deep-sleep power saving, EC and leaf-wetness sensors, baseline drift detection.
