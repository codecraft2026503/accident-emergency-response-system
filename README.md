<div align="center">

# 🚑 Accident Emergency Response System

### ⚡ One tap. Help on the way.

<br>

**When every minute counts, AERS does the calling for you.**

Press one button. The nearest hospital, police station and your family are alerted, a machine learning model estimates how serious the accident is, and an admin watches it all live.

<br>

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

<br>

[**📱 Get the APK**](#-get-the-app) · [**✨ Features**](#-features) · [**🧠 How it works**](#-how-it-works) · [**🚀 Run it**](#-run-it-yourself) · [**🛠 Troubleshooting**](#-troubleshooting) · [**⚠️ Honest limits**](#%EF%B8%8F-honest-limits)

</div>

<br>

## 📊 At a glance

<div align="center">

| 📱 | 🖥️ | 🌐 | 🗣️ | 🧠 |
|:---:|:---:|:---:|:---:|:---:|
| **14** | **11** | **10+** | **3** | **3** |
| app screens | admin pages | API endpoints | voice languages | severity levels |

</div>

<br>

## 💡 The idea

In a road accident the **first few minutes matter most**, and most people freeze or do not know who to call.

AERS turns that moment into **one tap**:

1. 📍 Your location is shared automatically
2. 🏥 The nearest hospital and 🚓 police station are found and notified
3. 👨‍👩‍👧 Your emergency contacts are informed
4. 🧠 An ML model estimates the severity so responders know what to expect
5. 🖥️ An admin sees it live and sends an ambulance

> 🎓 College major project by **Saniya Pathan** and **Adnan**.

<br>

## ✨ Features

<table>
<tr>
<td width="50%" valign="top">

### 📱 Mobile app (Flutter)

- 🆘 **One-tap SOS**
- 🎙️ **Voice SOS** in English, Hindi and Marathi
- 💥 **Auto SOS** when the phone detects a sudden hit, with an "Are you OK?" countdown
- 🧠 **AI severity**: Minor, Moderate or Severe with a confidence score
- 🏥 **Nearest hospitals and police** with distance and a call button
- 👨‍👩‍👧 **Family notifications**
- 🚑 **Ambulance tracking** on a map *(simulated)*
- 🩸 **Blood donor** search by blood group
- 🕘 Accident history and profile

</td>
<td width="50%" valign="top">

### 🖥️ Admin dashboard (Python)

- 📊 Totals, trend chart and severity chart
- 🗺️ **Live accident map**
- 🚨 Accident and severity monitoring
- 🏥 Hospital, police and ambulance management
- 👥 User management
- 🕘 Accident history
- 📄 Reports and analytics with **CSV export**
- 🔐 Admin login with JWT

</td>
</tr>
</table>

<br>

## 🧠 How it works

```mermaid
flowchart LR
    A["📱 Android app<br/>Flutter"] -->|REST + JWT| C["⚙️ Flask API<br/>gunicorn :5000"]
    B["🖥️ Admin app<br/>Python"] -->|REST + JWT| C
    C --> D[("🗄️ MySQL 8")]
    C --> E["🧠 RandomForest<br/>severity model"]
```

<details>
<summary><b>▶ What happens when someone presses SOS</b></summary>

<br>

```mermaid
sequenceDiagram
    participant U as 📱 User
    participant S as ⚙️ Backend
    participant A as 🖥️ Admin
    U->>S: POST /api/sos with location and token
    S->>S: Find nearest hospital and police (haversine in SQL)
    S->>S: Create accident and write notifications
    S->>S: /api/predict stores the severity
    A->>S: Dashboard polls every few seconds
    S-->>A: New accident appears
    A->>S: Assign ambulance, update status
    S-->>U: App shows the change
```

</details>

<details>
<summary><b>▶ The ML model</b></summary>

<br>

| | |
|---|---|
| **Task** | Predict accident severity: Minor, Moderate or Severe |
| **Inputs** | Vehicle type, people count, speed (km/h), impact in g, hour of day |
| **Model** | RandomForestClassifier, 150 trees, max depth 10 |
| **Data** | 6000 generated rows from a risk score based on speed, impact, people, vehicle and night time |
| **Test accuracy** | about 0.81 |

Example: a bike, 2 people, 80 km/h, 7 g impact at 11 pm is predicted as **Severe**.

</details>

<br>

## 📱 Get the app

> **No Flutter. No Android Studio.** GitHub builds the Android app for you.

### Option A: download a ready-made APK

1. Open the [**Releases**](../../releases) page.
2. Download `aers-app.apk` from the latest build.
3. Install it and allow *Install unknown apps* when asked.

> ⚠️ **The backend address is built into the APK.** Each release lists it in the description as `API_URL = ...`. Choose the one that matches how your phone reaches your laptop.

| Phone connects over | Address inside the APK |
|---|---|
| 🔌 USB cable (`adb reverse`) | `http://localhost:5000` |
| 📶 Same Wi-Fi | `http://<your laptop IP>:5000` |

### Option B: build your own in one click

1. Open the **Actions** tab and choose **Build APK**.
2. Click **Run workflow** and put your laptop address in `api_url`, for example `http://192.168.1.10:5000`. Find your IP with `ipconfig`.
3. Wait about 6 to 10 minutes. The APK appears under **Releases**.

<br>

## 🚀 Run it yourself

**You need:** Docker Desktop, Python 3.12 (admin app only) and Git.

```bash
# 1. Get the code
git clone https://github.com/codecraft2026503/accident-emergency-response-system.git
cd accident-emergency-response-system
```

**2. Create two environment files**

<table>
<tr>
<td>

`.env` (root)
```
DB_PASSWORD=your_password
DB_NAME=aers
```

</td>
<td>

`backend/.env`
```
DB_HOST=127.0.0.1
DB_PORT=3307
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=aers
JWT_SECRET=your_secret
```

</td>
</tr>
</table>

> 🔒 Never commit real passwords. `.env` stays in `.gitignore`.

```bash
# 3. Start MySQL and the backend
docker compose up -d

# 4. Load demo data (ONCE only, running it twice duplicates hospitals)
cd backend
pip install -r requirements.txt
python seed.py

# 5. Check the API, you should see {"status":"ok"}
# open http://localhost:5000/api/health

# 6. Run the admin dashboard
cd ../admin
pip install -r requirements.txt
python main.py
```

<details>
<summary><b>▶ Run the mobile app from source (optional)</b></summary>

```bash
cd mobile/aers_app
flutter pub get
flutter run
```

</details>

<br>

## 🔌 API

Every endpoint except register, login and health needs `Authorization: Bearer <token>`.

| Method | Endpoint | Purpose |
|:---:|---|---|
| `POST` | `/api/register` | Create a user |
| `POST` | `/api/login` | JWT, role and user |
| `GET` | `/api/me` | Current user |
| `GET` `POST` `DELETE` | `/api/contacts` | Emergency contacts |
| `POST` | `/api/sos` | Create accident and notify hospital, police, family |
| `POST` | `/api/accidents` | SOS plus type, vehicle number, people, description |
| `GET` | `/api/accidents` | Admin sees all, user sees own |
| `GET` | `/api/hospitals/nearby?lat=&lng=` | 10 nearest hospitals with distance |
| `POST` | `/api/predict` | Severity and confidence |
| `GET` | `/api/health` | `{"status":"ok"}` |

<br>

## 🛠 Troubleshooting

| What you see | Likely reason | Fix |
|---|---|---|
| Phone browser times out | Wrong IP, firewall or Wi-Fi client isolation | Use the Wi-Fi IPv4 from `ipconfig`, allow port 5000, or use a hotspot |
| `ERR_CONNECTION_RESET` | Backend not running | Start Docker Desktop and run `docker compose up -d` |
| Browser login works but the app cannot connect | APK has a different address | USB: run `adb reverse tcp:5000 tcp:5000`. Wi-Fi: build a new APK with the current IP |
| `failed to connect to the docker API` | Docker Desktop is off | Open it and wait for the engine |
| `activate` blocked in PowerShell | Execution policy | `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` |
| `errno 112` or no space | Disk is full | Free some space |
| Build APK fails | Version mismatch on the runner | Open the failed run in Actions and read the error |

<br>

## ⚠️ Honest limits

I would rather say this up front than have someone find out later.

| Part | Status |
|---|:---:|
| SOS flow, login, database, API, admin dashboard | ✅ Working |
| Hospitals, police, ambulances, blood donors | 🧪 Test data seeded in Pune |
| Alerts | 🧪 Stored as database rows. No real SMS, call or push yet |
| Ambulance movement | 🧪 Simulated |
| ML model | 🧪 Trained on generated data, so 81% shows it learned the data rules, not real-world accuracy |

> The app uses plain `http`, which is fine on a local network. Use HTTPS before any real deployment.

<br>

## 🗺️ Roadmap

- [x] One-tap and voice SOS
- [x] AI severity prediction
- [x] Admin dashboard with live map
- [x] APK built automatically on GitHub
- [ ] Real push notifications (Firebase Cloud Messaging)
- [ ] Real accident dataset for the model
- [ ] Real hospital, police and ambulance integrations
- [ ] Server address setting inside the app, so one APK works everywhere
- [ ] HTTPS and cloud deployment

<br>

## 📁 Project structure

```
accident-emergency-response-system/
├── 📂 backend/            Flask API, schema.sql, seed.py, model
├── 📂 ml/                 Severity model training
├── 📂 admin/              Admin dashboard
├── 📂 mobile/aers_app/    Flutter app
├── 📂 .github/workflows/  build-apk.yml (builds the APK)
└── 🐳 docker-compose.yml
```

<br>

<div align="center">

## 👩‍💻 Made by

**Saniya Pathan** · B.Tech CSE

[![GitHub](https://img.shields.io/badge/GitHub-codecraft2026503-181717?style=for-the-badge&logo=github)](https://github.com/codecraft2026503)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-saniya--pathan-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/saniya-pathan)

with **Adnan** · [@AddyKhan257](https://github.com/AddyKhan257)

<br>

⭐ **Star this repo if it helped you!** ⭐

</div>
