# EV Charging Station Finder ⚡

A location-based EV charging station finder built with HTML, CSS, JavaScript, Leaflet, Python Flask and Firebase Cloud Firestore.

## Architecture

- **Frontend:** `docs/` — static website published with GitHub Pages.
- **Backend:** `backend/` — Flask API deployed separately (for example, Render).
- **Database:** Firebase Cloud Firestore collection named `charging_stations`.
- **Map:** Leaflet + OpenStreetMap tiles.

> GitHub Pages cannot run Python Flask. Deploy the Flask API separately and configure the frontend API URL.

## Firestore document format

Create a collection named `charging_stations`. Each document should contain:

```json
{
  "name": "Chennai EV Charging Station",
  "latitude": 13.0827,
  "longitude": 80.2707,
  "vehicle_type": "Both",
  "operator": "Sample Operator",
  "address": "Chennai, Tamil Nadu",
  "sockets": ["Two Wheeler Charging", "Four Wheeler Charging"]
}
```

Use numeric values for `latitude` and `longitude`. Supported `vehicle_type` values in the sample UI are `Two Wheeler`, `Four Wheeler`, `Both`, and `Unknown`.

## 1. Firebase setup

1. Open Firebase Console and select your project.
2. Create or open **Cloud Firestore**.
3. Create collection `charging_stations`.
4. Add documents using the format above.
5. In Firebase Project Settings → Service Accounts, generate a private service-account key for the backend.
6. Keep that JSON file outside this repository. Never commit it.

The backend uses Firebase Admin SDK. Its service-account credentials are privileged and must only be configured as a secret on the backend host.

## 2. Deploy Flask backend to Render

1. Push this repository to GitHub.
2. In Render, create a **New → Blueprint** (or Web Service) connected to this repository.
3. If using Blueprint, Render can read `render.yaml` from the repository root.
4. Add environment variable `FIREBASE_SERVICE_ACCOUNT_JSON` with the complete service-account JSON content.
5. Add `FRONTEND_ORIGIN` with your exact GitHub Pages origin, for example `https://YOUR_USERNAME.github.io` (no repository path).
6. Deploy the service and copy its HTTPS URL, e.g. `https://your-service.onrender.com`.
7. Test `https://YOUR-SERVICE.onrender.com/api/health`.

If creating a Web Service manually, use:
- Root directory: `backend`
- Build command: `pip install -r requirements.txt`
- Start command: `gunicorn app:app`

## 3. Configure frontend API URL

Edit `docs/js/app.js` and replace:

```js
const API_BASE_URL = "https://YOUR-FLASK-SERVICE.onrender.com";
```

with your actual Render service URL. Do not add a trailing slash.

## 4. Deploy frontend to GitHub Pages

1. Open the GitHub repository → **Settings → Pages**.
2. Under Build and deployment, choose **Deploy from a branch**.
3. Select branch `main` and folder `/docs`.
4. Save and wait for the published URL.
5. Ensure `FRONTEND_ORIGIN` in Render matches the website origin exactly.

## 5. Local testing

Python 3.10+ is recommended.

From the `backend` directory:

```bash
python -m venv .venv
```

Activate the environment:

**Windows PowerShell**
```powershell
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
$env:GOOGLE_APPLICATION_CREDENTIALS="C:\secure\firebase-service-account.json"
$env:FRONTEND_ORIGIN="http://127.0.0.1:5500"
python app.py
```

Serve the `docs` folder using VS Code Live Server (or another local static server). Set `API_BASE_URL` in `docs/js/app.js` to `http://127.0.0.1:5000` while testing locally. For production, change it back to the deployed HTTPS API URL.

## API endpoints

### Health check

`GET /api/health`

### Nearby stations

`GET /api/stations?lat=13.0827&lon=80.2707&radius=5`

Radius is in kilometres. The response contains station records sorted by distance.

## Important limitations and security

- The sample backend reads all documents in `charging_stations` and filters them in Python. This is suitable only for a small demo dataset; use geospatial indexing/geohashes and pagination for larger datasets.
- This example does not write station records to Firestore. Add authenticated, validated admin-only write endpoints if needed.
- The Firebase Admin service account bypasses Firestore Security Rules. Protect the backend, keep credentials secret, and do not expose write endpoints publicly.
- CORS is not authentication. Add authentication, rate limiting, and abuse protection before production use.
- The sample vehicle classification depends on the `vehicle_type` value you store. Do not infer compatibility when the source data does not establish it.
- This project displays stored station records; it does not provide live charger availability, pricing, or occupancy.
- Browser geolocation requires user permission and a secure context (HTTPS or localhost).
- OpenStreetMap data and Overpass API data have coverage and usage limitations. This package uses Firestore for station search; it does not automatically import Overpass results.

## License and attribution

Map tiles and map data are provided by OpenStreetMap contributors. Review the [OpenStreetMap copyright and attribution requirements](https://www.openstreetmap.org/copyright).
