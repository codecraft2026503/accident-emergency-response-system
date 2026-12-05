# 🚑 Accident Emergency Response System (AERS)

An emergency response system where users raise accident alerts from a mobile app, and admins monitor and manage the response from a dashboard.

## Features

**Mobile App**
- One-tap SOS and Voice SOS (English, Hindi, Marathi)
- AI severity prediction (Minor / Moderate / Severe) with confidence score
- Assigns nearest hospital and police station
- Notifies emergency contacts
- Ambulance request with map tracking (movement simulated for demo)
- Accident history and user profile (with blood group)

**Admin Dashboard**
- Live accident map
- Severity monitoring
- Hospital, police and ambulance management
- User management and accident history
- Reports and analytics with CSV export

## Tech Stack

- **Mobile:** Flutter (Dart)
- **Backend:** Python, Flask, Gunicorn
- **Database:** MySQL
- **ML:** scikit-learn (severity prediction)
- **Admin:** Python
- **DevOps:** Docker, Docker Compose

## Project Structure

```
├── backend/         # Flask API, schema.sql, seed.py
├── ml/              # Severity prediction model
├── admin/           # Admin dashboard
├── mobile/aers_app/ # Flutter mobile app
└── docker-compose.yml
```

## Setup

1. Clone the repo
   ```
   git clone https://github.com/codecraft2026503/accident-emergency-response-system.git
   cd accident-emergency-response-system
   ```

2. Create a `.env` file in the root folder
   ```
   DB_PASSWORD=your_password
   DB_NAME=aers
   ```

3. Create `backend/.env`
   ```
   DB_HOST=127.0.0.1
   DB_PORT=3307
   DB_USER=root
   DB_PASSWORD=your_password
   DB_NAME=aers
   JWT_SECRET=your_secret
   ```

4. Start MySQL and the backend
   ```
   docker compose up -d
   ```

5. Seed demo data
   ```
   cd backend
   pip install -r requirements.txt
   python seed.py
   ```

6. Run the admin dashboard
   ```
   cd admin
   pip install -r requirements.txt
   python main.py
   ```

7. Run the mobile app
   ```
   cd mobile/aers_app
   flutter pub get
   flutter run
   ```

## Screenshots

Screenshots are available in my [portfolio](https://github.com/codecraft2026503).

## Author

**Saniya Pathan**
B.Tech CSE student
GitHub: [codecraft2026503](https://github.com/codecraft2026503)
LinkedIn: [saniya-pathan](https://linkedin.com/in/saniya-pathan-b85160434)
