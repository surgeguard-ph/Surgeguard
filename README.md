# SeqGuard

Mobile app (installable web app) to monitor and control the IoT-Based Sequential Power-On Relay Protection System: **Outlet 1, Outlet 2, Outlet 3**, live voltage / current / power, and per-outlet power-on delay.

It talks to your ESP32 through the **Blynk HTTPS API**, so your existing Blynk template and firmware keep working.

## Deploy with GitHub
1. Create a new GitHub repo and push this folder to the `main` branch.
2. Repo **Settings → Pages → Source: GitHub Actions**.
3. The workflow in `.github/workflows/pages.yml` publishes `app/` to `https://<your-user>.github.io/<repo>/`.
4. Open that link on your phone → **Add to Home Screen** (Android: menu → Install app).

## Connect to Blynk
Open ⚙ Settings in the app and enter:
- **Auth token**: Blynk console → Devices → your device → Device Info.
- **Server**: the region shown in your Blynk console URL (Philippines users are often on `sgp1.blynk.cloud`).
- **Virtual pins** (defaults below; change them to match your firmware):

| Function | Pin | Direction |
|---|---|---|
| Outlet 1 on/off | V0 | app → ESP32 |
| Outlet 2 on/off | V1 | app → ESP32 |
| Outlet 3 on/off | V2 | app → ESP32 |
| Voltage (PZEM-004T) | V3 | ESP32 → app |
| Current | V4 | ESP32 → app |
| Power | V5 | ESP32 → app |
| Outlet 1 delay (s) | V6 | both |
| Outlet 2 delay (s) | V7 | both |
| Outlet 3 delay (s) | V8 | both |

The token is saved in the phone's browser storage only. Never commit it to the repo.

## Run locally
```
cd app && python3 -m http.server 8080
```
