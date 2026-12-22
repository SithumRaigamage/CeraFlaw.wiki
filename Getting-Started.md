# Getting started

Full instructions: [README](https://github.com/SithumRaigamage/CeraFlaw/blob/develop/README.md),
[configuration](https://github.com/SithumRaigamage/CeraFlaw/blob/develop/docs/operations/configuration.md) and
[troubleshooting](https://github.com/SithumRaigamage/CeraFlaw/blob/develop/docs/operations/troubleshooting.md).

## One-command demo

```bash
make setup    # first time: creates .venv and runs flutter pub get
make demo     # backend with the sample conveyor video + the macOS app
```

## Backend (Python 3.11+)

```bash
cd backend
pip install -r requirements.txt -r requirements-dev.txt
python -m ceraflaw                                         # http://127.0.0.1:5000
CERAFLAW_CAMERA=tests/data/sample.mp4 python -m ceraflaw   # no camera needed
```

All settings are `CERAFLAW_*` environment variables; see
[`backend/.env.example`](https://github.com/SithumRaigamage/CeraFlaw/blob/develop/backend/.env.example). Set `CERAFLAW_API_KEY` before
exposing the station on a network.

## App (Flutter stable 3.47+)

```bash
cd frontend
flutter pub get
flutter run -d macos     # or -d chrome, or an iOS / Android device
```

On a phone, set the backend address in **More > Settings** to the station's LAN
address (not `127.0.0.1`, which is the phone itself).

## Docker (backend only)

See [deployment](https://github.com/SithumRaigamage/CeraFlaw/blob/develop/docs/operations/deployment.md).
