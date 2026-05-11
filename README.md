# HealthAI Android App

A health-focused Android application developed as a group project. HealthAI combines machine learning disease prediction models with an AI-powered chatbot to help users better understand their health.

## Features

### Authentication
- Email/password login and registration with validation
- Google Sign-In via Firebase
- Twitter OAuth login
- Password reset via email
- Email verification on sign-up

### Health Prediction Models
Three ML-backed prediction tools, each sending user inputs to a REST API and returning a risk assessment:

- **Breast Cancer Prediction** — based on tumour measurements (radius, texture, perimeter, area, smoothness, compactness, concavity)
- **Heart Disease Prediction** — based on clinical inputs (chest pain type, blood pressure, cholesterol, ECG results, exercise-induced angina, thalassemia)
- **Lung Disease Prediction** — symptom-based lung condition risk assessment

### AI Chatbot
Conversational health assistant powered by OpenAI's GPT-3, accessible from the main dashboard.

### User Profile & Settings
- Full registration flow capturing personal details, date of birth, gender, postal code, phone number
- Health insurance provider selection (Irish Life Health, Laya Healthcare, VHI Healthcare)
- Insurer policy number storage
- In-app settings with notification preferences
- Ratings and review submission

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Language | Java |
| Min SDK | Android 11 (API 30) |
| Target SDK | Android 13 (API 33) |
| Backend | Firebase (Auth, Firestore, Realtime Database) |
| ML API | Custom REST endpoints (Python/Flask on Render) |
| Chatbot API | Custom endpoint wrapping OpenAI GPT-3 (Heroku) |
| HTTP Client | OkHttp 4.10 |
| Auth Providers | Firebase, Google Play Services, Twitter OAuth |
| UI | Material Design 3, ConstraintLayout |

## Project Structure

```
app/src/main/java/com/example/healthai/
├── LoginActivity.java
├── RegisterActivity.java
├── ForgotPasswordActivity.java
├── GoogleSignInActivity.java
├── TwitterActivity.java
├── HomeActivity.java
├── UserDetailsActivity.java
├── SettingsActivity.java
├── ChatbotActivity.java
├── BreastPredictionModelActivity.java
├── HeartPredictionModelActivity.java
├── LungPredictionModelActivity.java
├── InsuranceActivity.java
├── DoctorContactActivity.java
├── RatingsActivity.java
└── ...
```

## Setup

> The live Firebase project and backend inference servers are no longer active. To run the app yourself you will need to provision your own backends.

### 1. Firebase

1. Create a Firebase project at [console.firebase.google.com](https://console.firebase.google.com)
2. Enable **Authentication** (Email/Password and Google providers)
3. Create a **Firestore** database
4. Download `google-services.json` from your project settings and place it at `app/google-services.json`
   - See `app/google-services.json.example` for the expected shape

### 2. API Keys

In `app/src/main/res/values/strings.xml`, replace the placeholder values:

```xml
<string name="default_web_client_id">YOUR_GOOGLE_WEB_CLIENT_ID</string>
<string name="twitter_api_key">YOUR_TWITTER_API_KEY</string>
```

### 3. ML Backends

The prediction endpoints are referenced in:
- `BreastPredictionModelActivity.java`
- `HeartPredictionModelActivity.java`
- `LungPredictionModelActivity.java`
- `ChatbotActivity.java`

Update the hardcoded URLs to point to your own deployed model servers.

### 4. Build

Open in Android Studio, sync Gradle, and run on a device or emulator (API 30+).

## Team

Developed as a Year 3 group project by a team of 4 students.
