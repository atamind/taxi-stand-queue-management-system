# Real-Time Taxi Stand & Queue Management System

[![PHP Version](https://img.shields.io/badge/PHP-8.2%2B-777BB4.svg)](https://www.php.net/)
[![Python Version](https://img.shields.io/badge/Python-3.8%2B-3776AB.svg)](https://www.python.org/)
[![Firebase](https://img.shields.io/badge/Firebase-Realtime_DB-FFCA28.svg)](https://firebase.google.com/)
[![Leaflet](https://img.shields.io/badge/Leaflet-1.9.4-199900.svg)](https://leafletjs.com/)
[![License: All Rights Reserved](https://img.shields.io/badge/License-All_Rights_Reserved-red.svg)](#)

<p align="justify">
This project provides a comprehensive, real-time solution for monitoring and managing a taxi stands. It features a Python backend that continuously fetches data from a third-party telematics API, processes it, and syncs it with a Firebase Realtime Database. The frontend consists of two distinct web applications: a Progressive Web App (PWA) for drivers to view station queues, and a dedicated Kiosk Display for station dispatchers, showing vehicle locations and statuses on an interactive map.
</p>

<p align="justify">
The system is designed for high availability and performance, with features like multi-threaded data fetching, state persistence, and a dynamic, responsive user interface built with vanilla JavaScript and Leaflet.js.
</p>

---

## Features

*   **Dual Frontend Applications:**
    *   **Driver PWA:** <p align="justify">A mobile-first Progressive Web App for drivers, showing real-time vehicle queues at different taxi stands, average wait times, and vehicle status.</p>
    *   **Kiosk/Dispatcher App:** <p align="justify">A large-screen dashboard for station dispatchers, featuring a live map with vehicle locations, a sortable vehicle list, and a real-time queue display side-by-side.
*   **Real-time Vehicle Tracking:** The Python backend fetches live vehicle data (GPS coordinates, speed, taximeter status) from a telematics API and pushes updates to all clients via Firebase.</p>
*   **City-Wide Traffic Intelligence:** <p align="justify">A dedicated `traffic_analyzer.py` service uses Playwright to automate Google Maps at predefined coordinates, capturing both visual map traffic layers and on-screen traffic lists. The system performs image-based color analysis (green/orange/red) and extracts textual congestion data (road segment descriptions) from the UI. Traffic data is updated every ~12 minutes and visualized in both Driver PWA and Station Operator Kiosk. This module uses a separate Firebase Realtime Database shared across multiple taxi stands in the same city.</p>
*   **Interactive Map Display:** <p align="justify">The Kiosk app uses Leaflet.js to display vehicle locations with custom icons indicating status (occupied/available) and direction. It also visualizes taxi stand boundaries using GeoJSON polygons.</p>
*   **Dynamic Queue Management:** <p align="justify">The backend processes vehicle locations to determine which stand they are in, manages FIFO queues, calculates average departure times, and handles complex logic like skipped vehicles and temporarily closed vehicles.</p>
*   **Voice Assistant & Audio Cues:** <p align="justify">The driver PWA includes text-to-speech (TTS) announcements for vehicle arrivals and departures, with options to mute specific stations.</p>
*   **Robust Error Handling:** <p align="justify">The system can identify and flag problematic vehicles with outdated data and display user-friendly error screens in case of major data interruptions.</p>
*   **Location-Based Security:** <p align="justify">The driver PWA includes an optional security feature that restricts access unless the user's device is physically near one of the registered vehicles, preventing unauthorized use.
*   **On-Demand "End-of-Shift Report" Calculation:** A built-in shift-end calculator for drivers to compute their earnings and expenses, with data persistence in `localStorage`.</p>
* **Weather-Aware Driver Assistance:** <p align="justify">The Driver PWA retrieves daily weather conditions for the taxi station's region and provides context-aware recommendations to assist drivers with routine vehicle maintenance. For example, it may recommend washing the vehicle on clear days or postponing washing when rain is expected.</p>

---

## Screenshots

### 1. Driver PWA
<p align="justify">
The Driver Progressive Web App (PWA) is designed specifically for taxi drivers. It provides a real-time view of all taxi stand zones (mıntıkas) belonging to a station, allowing drivers to monitor queue positions, waiting times, and daily operational information from a mobile-friendly interface.
</p>

#### Live Queue Monitoring

<p align="justify">
The main screen displays every zone within the station along with the current vehicle queue. Drivers can instantly see:
</p>

- Real-time queue order for every zone.
- How long each vehicle has been waiting (minutes in queue).
- Estimated departure times based on live queue progression.
- Automatic real-time updates without page refreshes.
- Voice notifications for vehicle arrivals and departures.

<p align="center">
<img src="screenshots/driver-pwa.png" width="30%">
</p>

#### End-of-Shift Report Assistant

Using the **"Karpin Kes"** button, drivers can generate an end-of-shift report before handing the vehicle back to its owner.

The assistant simplifies the daily settlement process by calculating the amount that should be delivered after considering various operational expenses.

It allows drivers to record information such as:

- Total distance driven during the shift.
- Fuel purchases.
- Vehicle washing expenses.
- Parking fees and other miscellaneous costs.
- Additional notes or deductions.

Based on these inputs, the application automatically calculates the final settlement amount, helping reduce manual calculations and minimizing reporting errors.

<p align="center">
<img src="screenshots/shift-report-1.png" width="30%">
</p>

<p align="center">
<img src="screenshots/shift-report-2.png" width="30%">
</p>

<p align="center">
<img src="screenshots/shift-report-3.png" width="30%">
</p>

---

### 2. Dispatcher Kiosk

The Dispatcher Kiosk is intended for large-screen displays inside taxi stations. It combines live queue management with real-time stand tracking, allowing dispatchers to monitor both vehicle positions and station activity from a single interface.

**Features:**
- Interactive Leaflet map with live vehicle locations.
- Google Maps traffic layer for monitoring current traffic conditions.
- Real-time status of every vehicle (available, occupied, etc.).
- Click any vehicle from the list to instantly focus its current location on the map.
- Live queue information for every taxi stand, synchronized with the Driver PWA.
- Automatic updates through Firebase without refreshing the page.

<p align="center">
<img src="screenshots/dispatcher-kiosk.png" width="100%">
</p>


## Architecture

The application uses a decoupled architecture. The Python backend acts as a data processor and bridge between the external telematics API and the Firebase Realtime Database. The frontend applications (Driver PWA and Kiosk App) are clients that subscribe to Firebase for live data updates.

```mermaid
graph TD

    subgraph External["External Services"]
        API[Telematics API]
        Maps[Google Maps Traffic]
    end

    subgraph Backend["Backend"]
        Main[main.py]
        Traffic[traffic_analyzer.py]
        GeoJSON[duraklar.geojson]
        Backup[state_backup.json]
        SQLite[(SQLite)]
    end

    subgraph Cloud["Cloud Services"]
        StandDB[Stand Realtime Database]
        TrafficDB[Shared City Traffic Realtime Database]
    end

    subgraph Frontend["Frontend"]
        PWA[pwa.php]
        Kiosk[kiosk.php]
    end

    API -->|Vehicle telemetry| Main
    Maps -->|Traffic imagery| Traffic

    GeoJSON -->|Taxi stand boundaries| Main
    SQLite -->|Secondary data| Main

    Main -->|Persists state| Backup
    Main -->|Publishes stand data| StandDB

    Traffic -->|Publishes traffic data| TrafficDB

    StandDB -->|Stand updates| PWA
    StandDB -->|Stand updates| Kiosk

    TrafficDB -->|Traffic updates| PWA
    TrafficDB -->|Traffic updates| Kiosk
```

---

### API & Data Flow

<p align="justify">
This project does not expose a public REST API. Instead, it follows a unidirectional data flow architecture built around two independent backend services and two Firebase Realtime Databases.

- `main.py` is the sole writer to the Taxi Stand Firebase Realtime Database.
- `traffic_analyzer.py` is the sole writer to the Shared City Traffic Realtime Database.
- Both frontend applications subscribe to both databases in real time and operate as read-only clients.
</p>

1.  **Data Fetching (Backend):** The Python script runs in a continuous loop, making multi-threaded requests to the telematics API for each vehicle in the stand.

2.  **Data Processing (Backend):** For each vehicle, the script:
    *   Determines its location relative to the `duraklar.geojson` boundaries.
    *   Updates its status in the corresponding taxi stand queue.
    *   Calculates its waiting duration if it's in a queue.
    *   Identifies "problematic" vehicles with stale data.

3.  **Data Sync (Backend to Firebase):** The script constructs a JSON object representing the entire stand's state (`duraklar`, `sorunlu_araclar`, `son_guncelleme`) and pushes it to Firebase.

    *Example Firebase Data Structure:*
    ```json
    "taksi_verileri": {
      "son_guncelleme": "05.07.2026 | 22:10:05",
      "sorunlu_araclar": [],
      "duraklar": {
        "merkez": {
          "title": "Merkez",
          "ortalama_kalkis": 350,
          "liste": [
            {
              "code": "101",
              "plate": "35T1234",
              "entry_duration": 720,
              "is_closed": false
            }
          ]
        }
      }
    }
    ```
    *Example Shared City Traffic Database Structure:*

    ```json
    {
    "taksi_verileri": {
        "trafik_durumu": {
        "agacli_yol": {
            "durum": "AcikYol",
            "yer_ismi": "Ağaçlı Yol"
        },
        "akcay_cd_donus": {
            "durum": "YogunYol",
            "yer_ismi": "Havalimanı > Akçay Cd."
        },
        "akcay_cd_gidis": {
            "durum": "CokYogunYol",
            "yer_ismi": "Akçay Cd. > Havalimanı"
        },
        "alsancak_liman_kavsagi_gidis": {
            "durum": "AcikYol",
            "yer_ismi": "Altınyol > Alsancak Liman Yolu"
        },
        "...": {
            "...": "..."
        }
        }
    }
    }
    ```

Each entry represents a predefined road segment monitored by `traffic_analyzer.py`. The `durum` field stores the analyzed traffic condition, while `yer_ismi` contains the human-readable road segment displayed in the frontend applications.

4.  **Real-time Updates (Firebase to Frontend):** The frontend applications establish a persistent connection to Firebase. Whenever data changes in the `taksi_verileri` node, Firebase automatically pushes the updates to all connected clients, and the JavaScript `renderData` function updates the UI without needing a page refresh.

---

## Project Structure

```text
taxi_project/
├── backend/
│   ├── main.py                 # Main Python data processing script
│   ├── state_backup.json       # Automatically generated backend state backup
│   ├── traffic_analyzer.py     # Playwright-based city-wide traffic analyzer
│   ├── codes_and_plates.json   # Vehicle mappings
│   ├── duraklar.geojson        # Taxi stand boundary definitions
│   ├── traffic_points.json     # Predefined coordinates for traffic monitoring
│   └── requirements.txt        # Python dependencies
│
├── frontend/
│   ├── pwa.php                 # Entry point for the Driver PWA
│   ├── kiosk.php               # Entry point for the Kiosk App
│   ├── sw.js                   # Service Worker for PWA functionality
│   ├── manifest.json           # PWA manifest
│   ├── css/
│   │   ├── style.css
│   │   └── style_map.css
│   └── js/
│       ├── main.js             # Core application logic, Firebase listeners
│       ├── config.js           # Frontend configuration
│       ├── ui.js               # UI rendering and DOM manipulation
│       ├── audio.js            # Text-to-speech and sound effects
│       ├── pwa.js              # PWA installation logic
│       └── location-worker.js  # Web Worker for background location checks
│
└── README.md                   # This file
```

---

## Performance & Design Decisions

*   **Decoupled Architecture:** Using Firebase as a message broker between the backend and frontend allows for a highly scalable and resilient system. The frontend does not depend on the backend server being directly accessible.
*   **Multi-Threaded Backend:** The backend uses Python's `threading` module to fetch data for all vehicles concurrently, significantly reducing the loop time compared to sequential requests.
*   **Stateful Backend:** The script maintains the state of all vehicles in memory and persists it to `state_backup.json`. This allows the application to recover its state after a restart, preserving queue order and wait times.
*   **Client-Side Rendering:** All UI updates are handled on the client side in response to Firebase data changes. This creates a fast, responsive experience without full page reloads.
*   **Progressive Web App (PWA):** The driver application is a PWA, enabling it to be "installed" on a mobile device's home screen for a native-app-like experience and enabling features like offline caching and potential background sync.

---

## Tech Stack

| Category | Technology |
|----------|------------|
| **Backend** | Python 3.8+, Requests, Playwright, OpenCV, NumPy, Firebase Admin SDK |
| **Frontend** | Vanilla JavaScript (ES6+), Leaflet.js, HTML5, CSS3, Progressive Web App (PWA) |
| **Database** | Firebase Realtime Database (Taxi Stand Data & Shared City Traffic Data), SQLite (secondary data) |
| **External APIs & Services** | Pars Taksi Telematics API, Google Maps Traffic, OpenStreetMap (map tiles) |
| **Deployment** | Standard PHP-compatible web server (Apache, Nginx, etc.) |

---

## Installation

### Prerequisites
*   A web server with PHP support (e.g., Apache, Nginx).
*   Python 3.8 or higher installed on the server for the backend script.
* Two Firebase Realtime Database projects:
  * Taxi Stand Database (used by `main.py`)
  * Shared City Traffic Database (used by `traffic_analyzer.py`)

### Backend Setup
1.  Clone the repository to your server.
2.  Navigate to the `backend` directory:
    ```bash
    cd backend
    ```
3.  Create and activate a virtual environment:
    ```bash
    python -m venv venv
    # On Linux/macOS:
    source venv/bin/activate
    # On Windows:
    venv\Scripts\activate
    ```
4.  Install the required Python dependencies:
    ```bash
    pip install -r requirements.txt
    ```

### Frontend Setup
1.  Upload the contents of the `frontend` directory to the public web root of your PHP server (e.g., `/var/www/html`).
2.  Ensure the server has the correct file permissions to read the `.php`, `.html`, `.css`, and `.js` files.

---

## Configuration

### Backend

The backend is configured entirely through **environment variables**. No sensitive information or deployment-specific settings are stored in the repository.

#### Required Environment Variables

| Variable | Description |
|----------|-------------|
| `FIREBASE_CREDENTIALS` | Absolute path to the Firebase service account JSON file. |
| `FIREBASE_DATABASE_URL` | Taxi Stand Firebase Realtime Database URL used by `main.py`. |
| `TRAFFIC_FIREBASE_DATABASE_URL` | Shared City Traffic Firebase Realtime Database URL used by `traffic_analyzer.py`. |
| `TELEMATICS_API_BASE_URL` | Base URL of the third-party telematics API. |
| `TELEMATICS_API_USERNAME` | Telematics API username. |
| `TELEMATICS_API_PASSWORD` | Telematics API password. |

Both backend services share the same Firebase service account credentials while publishing data to different Firebase Realtime Database instances.

#### Example Environment Variables

```text
FIREBASE_CREDENTIALS=/opt/taxi_project/config/serviceAccountKey.json
FIREBASE_DATABASE_URL=https://stand-project.firebaseio.com
TRAFFIC_FIREBASE_DATABASE_URL=https://shared-traffic.firebaseio.com

TELEMATICS_API_BASE_URL=https://api.example.com
TELEMATICS_API_USERNAME=your_username
TELEMATICS_API_PASSWORD=your_password
```

#### Setting Environment Variables

##### Linux

Temporary:

```bash
export FIREBASE_CREDENTIALS="/opt/taxi_project/config/serviceAccountKey.json"
export FIREBASE_DATABASE_URL="https://stand-project.firebaseio.com"
export TRAFFIC_FIREBASE_DATABASE_URL="https://shared-traffic.firebaseio.com"

export TELEMATICS_API_BASE_URL="https://api.example.com"
export TELEMATICS_API_USERNAME="your_username"
export TELEMATICS_API_PASSWORD="your_password"
```

Persistent:

Add the same commands to `~/.bashrc`, `~/.profile`, or reference them from your `systemd` service.

---

##### macOS

Temporary:

```bash
export FIREBASE_CREDENTIALS="/opt/taxi_project/config/serviceAccountKey.json"
export FIREBASE_DATABASE_URL="https://stand-project.firebaseio.com"
export TRAFFIC_FIREBASE_DATABASE_URL="https://shared-traffic.firebaseio.com"

export TELEMATICS_API_BASE_URL="https://api.example.com"
export TELEMATICS_API_USERNAME="your_username"
export TELEMATICS_API_PASSWORD="your_password"
```

Persistent:

Add the same commands to `~/.zshrc` (default) or `~/.bash_profile`.

---

##### Windows (Command Prompt)

Temporary:

```cmd
set FIREBASE_CREDENTIALS=C:\firebase\serviceAccountKey.json
set FIREBASE_DATABASE_URL=https://stand-project.firebaseio.com
set TRAFFIC_FIREBASE_DATABASE_URL=https://shared-traffic.firebaseio.com

set TELEMATICS_API_BASE_URL=https://api.example.com
set TELEMATICS_API_USERNAME=your_username
set TELEMATICS_API_PASSWORD=your_password
```

Persistent:

```cmd
setx FIREBASE_CREDENTIALS "C:\firebase\serviceAccountKey.json"
setx FIREBASE_DATABASE_URL "https://stand-project.firebaseio.com"
setx TRAFFIC_FIREBASE_DATABASE_URL "https://shared-traffic.firebaseio.com"

setx TELEMATICS_API_BASE_URL "https://api.example.com"
setx TELEMATICS_API_USERNAME "your_username"
setx TELEMATICS_API_PASSWORD "your_password"
```

---

##### Windows (PowerShell)

Temporary:

```powershell
$env:FIREBASE_CREDENTIALS="C:\firebase\serviceAccountKey.json"
$env:FIREBASE_DATABASE_URL="https://stand-project.firebaseio.com"
$env:TRAFFIC_FIREBASE_DATABASE_URL="https://shared-traffic.firebaseio.com"

$env:TELEMATICS_API_BASE_URL="https://api.example.com"
$env:TELEMATICS_API_USERNAME="your_username"
$env:TELEMATICS_API_PASSWORD="your_password"
```

Persistent:

```powershell
[System.Environment]::SetEnvironmentVariable("FIREBASE_CREDENTIALS","C:\firebase\serviceAccountKey.json","User")
[System.Environment]::SetEnvironmentVariable("FIREBASE_DATABASE_URL","https://stand-project.firebaseio.com","User")
[System.Environment]::SetEnvironmentVariable("TRAFFIC_FIREBASE_DATABASE_URL","https://shared-traffic.firebaseio.com","User")

[System.Environment]::SetEnvironmentVariable("TELEMATICS_API_BASE_URL","https://api.example.com","User")
[System.Environment]::SetEnvironmentVariable("TELEMATICS_API_USERNAME","your_username","User")
[System.Environment]::SetEnvironmentVariable("TELEMATICS_API_PASSWORD","your_password","User")
```

> **Security Note:** Never commit credentials, API keys, or service account files to version control. Store secrets using environment variables or your deployment platform's secret management system.

### Frontend

All client-side settings are managed in `frontend/js/config.js`.

Typical configuration options include:

- Firebase client SDK configuration
- Feature flags
- Map behavior
- UI constants and appearance

---

## Deployment

The system consists of three independent deployable components.

| Component | Description |
|----------|-------------|
| **Web Frontend** | PHP application serving the Driver PWA and Dispatcher Kiosk |
| **Main Backend (`main.py`)** | Processes vehicle telemetry and publishes stand data |
| **Traffic Backend (`traffic_analyzer.py`)** | Collects and publishes city-wide traffic information |

Both backend services are designed to run continuously and independently. Communication with frontend clients occurs exclusively through Firebase Realtime Database.

### Linux (systemd)

#### 1. Create the environment file

```bash
sudo mkdir -p /etc/taxi_project
sudo nano /etc/taxi_project/taxi_project.env
```

Populate the file using the environment variables described in the **Configuration** section.

Secure the file:

```bash
sudo chmod 600 /etc/taxi_project/taxi_project.env
```

#### 2. Create a dedicated service account

```bash
sudo useradd --system --home /opt/taxi_project --shell /usr/sbin/nologin taxi
sudo chown -R taxi:taxi /opt/taxi_project
```

#### 3. Create the service files

```bash
sudo nano /etc/systemd/system/main.service
sudo nano /etc/systemd/system/traffic_analyzer.service
```

Configure each service with:

- Working directory
- Environment file
- Python executable
- Script (`main.py` or `traffic_analyzer.py`)
- Automatic restart

#### 4. Enable and start the services

```bash
sudo systemctl daemon-reload

sudo systemctl enable main.service traffic_analyzer.service
sudo systemctl start main.service traffic_analyzer.service
```

Useful commands:

```bash
sudo systemctl status main.service traffic_analyzer.service

sudo systemctl restart main.service traffic_analyzer.service

sudo systemctl stop main.service traffic_analyzer.service

journalctl -u main.service -f
journalctl -u traffic_analyzer.service -f
```

---

### Windows (NSSM)

Install each backend as an independent Windows Service using **NSSM (Non-Sucking Service Manager)**.

#### 1. Create the services

```cmd
nssm install StandBackend
nssm install TrafficBackend
```

Configure each service with:

- Python executable
- Working directory
- Script (`main.py` or `traffic_analyzer.py`)
- Automatic startup
- Restart on failure
- Environment variables
- stdout/stderr log files

Useful commands:

```cmd
net start StandBackend
net start TrafficBackend

net stop StandBackend
net stop TrafficBackend

sc query StandBackend
sc query TrafficBackend

sc start StandBackend
sc start TrafficBackend

sc stop StandBackend
sc stop TrafficBackend
```

Services can also be managed using:

- `services.msc`
- Task Manager → Services

---

### macOS (launchd)

#### 1. Create the LaunchAgents directory

```bash
mkdir -p ~/Library/LaunchAgents
```

#### 2. Create the service files

```text
~/Library/LaunchAgents/com.taxi.stand.plist
~/Library/LaunchAgents/com.taxi.traffic.plist
```

Each property list should define:

- `ProgramArguments`
- `WorkingDirectory`
- `EnvironmentVariables`
- `RunAtLoad`
- `KeepAlive`
- `StandardOutPath`
- `StandardErrorPath`

#### 3. Load the services

```bash
launchctl load ~/Library/LaunchAgents/com.taxi.stand.plist
launchctl load ~/Library/LaunchAgents/com.taxi.traffic.plist
```

Useful commands:

```bash
launchctl list | grep taxi

launchctl unload ~/Library/LaunchAgents/com.taxi.stand.plist
launchctl unload ~/Library/LaunchAgents/com.taxi.traffic.plist

launchctl load ~/Library/LaunchAgents/com.taxi.stand.plist
launchctl load ~/Library/LaunchAgents/com.taxi.traffic.plist
```

---

## Logging

Both backend services write diagnostic information to **stdout** and **stderr**. It is recommended to rely on the operating system's native service manager for log collection and rotation.

| Platform | Logging |
|----------|---------|
| Linux | `journalctl` |
| Windows | NSSM log files or Windows Event Viewer |
| macOS | `launchd` log files |

Typical log entries include:

- Service startup and shutdown
- Firebase initialization
- Authentication status
- Vehicle synchronization
- Traffic analysis execution
- Database updates
- Unexpected exceptions and stack traces

---

## Usage

After completing the installation and deployment steps, access the applications through your web server.

---

### Driver PWA

Open:

```text
https://your-domain.com/pwa.php
```

The Driver PWA is optimized for mobile devices and can be installed on the home screen for a native app-like experience.

---

### Dispatcher Kiosk

Open:

```text
https://your-domain.com/kiosk.php
```

The Dispatcher Kiosk is designed for large landscape displays and provides a live overview of vehicle locations, queue status, and traffic conditions.

> **Note:** The frontend applications automatically receive real-time updates from Firebase once the backend services (`main.py` and `traffic_analyzer.py`) are running.

---



## Future Improvements

*   **Admin Dashboard:** Create a separate web interface for administrators to manage vehicle lists, stand boundaries (`.geojson`), and user permissions without editing files directly.
*   **Historical Data & Analytics:** Log queue times and vehicle movements to a time-series database to analyze stand performance, peak hours, and driver efficiency.
*   **Automated Shift Reports:** Automatically generate "End-of-Shift Report" for drivers based on telematics data (distance traveled, trip count) instead of manual input.
*   **Push Notifications:** Use the PWA's Service Worker to send push notifications to drivers when they reach the front of a queue.

---

## License

This project and its accompanying documentation are proprietary and confidential. All rights reserved. No part of this repository (including code, design, configuration, and documentation) may be reproduced, distributed, or transmitted in any form or by any means without the prior written permission of the copyright holder.
