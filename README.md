
<div align="center">

# 🎯 FocusLens

### AI-Powered Study Intelligence & Productivity Assistant

**Observe • Understand • Reason • Act**

An intelligent study companion that combines computer vision, generative AI, real-time focus tracking and personalized feedback to help students build productive study habits.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini_2.5_Flash-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)

![AI](https://img.shields.io/badge/Artificial_Intelligence-8B5CF6?style=flat-square)
![Computer Vision](https://img.shields.io/badge/Computer_Vision-0EA5E9?style=flat-square)
![Hackathon](https://img.shields.io/badge/24_Hour-AI_Hardware_Hackathon-orange?style=flat-square)
![Architecture](https://img.shields.io/badge/Architecture-Modular-success?style=flat-square)

**Built for the 24-Hour AI Hardware Hackathon**

[Overview](#-overview) •
[Features](#-key-features) •
[Architecture](#-system-architecture) •
[Installation](#-installation) •
[Usage](#-usage)

</div>

---

## 📌 Overview

**FocusLens** is an AI-powered study intelligence system designed to help students improve concentration, identify distractions and understand their study patterns.

Unlike conventional productivity applications that primarily rely on timers and manual activity tracking, FocusLens uses a webcam to observe the study environment, computer vision to extract contextual information, and Google Gemini to generate intelligent recommendations.

The system integrates visual observations, focus scoring, voice assistance, session tracking and historical analytics into a unified Streamlit dashboard.

---

## 🎯 Problem Statement

Students frequently experience productivity challenges such as:

- Smartphone distractions during study sessions.
- Difficulty maintaining consistent concentration.
- Lack of awareness about declining focus.
- Fatigue and irregular study breaks.
- Limited insights into personal study habits.
- Dependence on manual productivity tracking.

Traditional study timers measure time spent studying but do not necessarily measure the quality of a study session.

FocusLens addresses this gap through AI-assisted workspace analysis and contextual feedback.

---

## 💡 Proposed Solution

FocusLens follows an intelligent four-stage framework:

| Stage | Technology | Responsibility |
|---|---|---|
| Observe | Webcam & OpenCV | Capture the study environment |
| Understand | Afferens Vision API | Identify objects and visual indicators |
| Reason | Gemini 2.5 Flash | Interpret context and generate recommendations |
| Act | Voice & Streamlit | Deliver feedback and record insights |

```mermaid
flowchart LR
    A["Observe<br/>Webcam & OpenCV"]
    B["Understand<br/>Vision API"]
    C["Reason<br/>Gemini AI"]
    D["Act<br/>Voice & Dashboard"]

    A --> B --> C --> D
    D -. Continuous Monitoring .-> A

    style A fill:#2563eb,color:#fff
    style B fill:#0891b2,color:#fff
    style C fill:#7c3aed,color:#fff
    style D fill:#059669,color:#fff
```

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 📹 Live Camera Monitoring | Continuous observation of the study workspace |
| 🔍 Object Detection | Identifies phones, books, people and workspace objects |
| 🧠 AI Reasoning | Gemini-powered contextual study state analysis |
| 📊 Focus Scoring | Estimates concentration on a scale of 0–100 |
| 📱 Distraction Detection | Identifies and records potential distractions |
| 🔊 Voice Assistance | Delivers context-aware recommendations |
| 😴 Fatigue Indicators | Uses visual indicators to estimate possible fatigue |
| ⏰ Session Management | Start, pause, resume and end study sessions |
| ☕ Break Recommendations | Suggests breaks based on study context |
| 📈 Productivity Analytics | Visualizes focus trends and distraction patterns |
| 📄 Automated Reports | Generates session, daily and weekly summaries |
| ⚙️ Custom Configuration | Adjustable camera, voice and monitoring preferences |

### Study State Classification

The AI reasoning module categorizes the observed study environment into the following states:

| State | Interpretation |
|---|---|
| 🟢 Focused | Indicators of active study engagement |
| 🟡 Distracted | Potential distraction or reduced attention |
| 🔵 On Break | Temporary study interruption |
| 🟠 Fatigued | Possible signs of tiredness |
| 🔴 Idle | No active study engagement detected |

These classifications are AI-generated estimates rather than definitive measurements of attention or mental state.

---

## 🏗️ System Architecture

FocusLens follows a modular, service-oriented application architecture that separates the presentation layer, AI integrations, application services and persistent storage.

```mermaid
flowchart TD

    USER["Student / User"]

    subgraph UI["Presentation Layer"]
        DASH["Streamlit Dashboard"]
        ANALYTICS["Analytics"]
        REPORTS["Reports"]
        SETTINGS["Settings"]
    end

    subgraph AI["Vision & Intelligence Layer"]
        CAMERA["Camera Service<br/>OpenCV"]
        VISION["Vision Service<br/>Afferens API"]
        GEMINI["AI Reasoning Service<br/>Gemini 2.5 Flash"]
    end

    subgraph SERVICES["Application Service Layer"]
        FOCUS["Focus Service"]
        SESSION["Session Service"]
        VOICE["Voice Service"]
        REPORT["Analytics Service"]
        LOGGER["Logging Service"]
    end

    subgraph STORAGE["Data Layer"]
        DB[("SQLite Database")]
        LOGS["Application Logs"]
        FILES["Generated Reports"]
    end

    USER --> DASH
    DASH --> CAMERA
    DASH --> SETTINGS
    CAMERA --> VISION
    VISION --> GEMINI

    GEMINI --> FOCUS
    GEMINI --> VOICE
    GEMINI --> SESSION

    FOCUS --> DB
    SESSION --> DB
    REPORT --> DB

    VOICE --> USER
    FOCUS --> DASH

    DB --> REPORT
    REPORT --> ANALYTICS
    REPORT --> REPORTS
    REPORT --> FILES

    LOGGER --> LOGS
```

### Architecture Layers

| Layer | Responsibility |
|---|---|
| Presentation Layer | Dashboard, settings, analytics and reports |
| Vision Layer | Camera capture and visual context extraction |
| Intelligence Layer | AI reasoning and recommendation generation |
| Service Layer | Focus scoring, session tracking and voice assistance |
| Data Layer | Persistent storage, logging and report management |

---

## ⚙️ Application Workflow

```mermaid
flowchart TD

    A([Start Study Session])
    B["Initialize Webcam"]
    C["Capture Workspace Frame"]
    D["Analyze Objects & Visual Indicators"]
    E["Send Context to Gemini"]
    F["Determine Study State"]
    G["Calculate Focus Score"]
    H{"Distraction or Fatigue Detected?"}
    I["Generate Context-Aware Guidance"]
    J["Update Dashboard"]
    K["Store Session Metrics"]
    L{"Session Ended?"}
    M["Generate Session Report"]
    N([End Session])

    A --> B --> C --> D --> E --> F --> G --> H

    H -->|Yes| I
    H -->|No| J

    I --> J
    J --> K --> L

    L -->|No| C
    L -->|Yes| M --> N
```

### 1. Observe

- Capture frames using OpenCV.
- Apply configurable camera resolution and frame intervals.
- Prepare visual data for analysis.

### 2. Understand

Analyze visual indicators such as:

- Person and workspace presence.
- Smartphones and potential distractions.
- Books and notebooks.
- Keyboard and mouse.
- Coffee cups and backpacks.
- Head pose and eye gaze.
- Possible fatigue indicators.

### 3. Reason

Google Gemini processes the extracted context to estimate:

- Current study state.
- Potential distractions.
- Focus level.
- Recommended actions.
- Break requirements.
- Personalized feedback.

### 4. Act

The application delivers results through:

- Real-time dashboard updates.
- Text-to-speech recommendations.
- Distraction alerts.
- Session event logging.
- Persistent focus score tracking.
- Productivity reports.

---

## 🧮 Focus Scoring Algorithm

FocusLens uses a documented rule-based scoring approach to estimate study engagement.

### Scoring Parameters

| Parameter | Score Adjustment |
|---|---:|
| Initial base score | 100 |
| Distracting object detected | -15 per object |
| Looking away from screen | -20 |
| High fatigue indicators | -25 |
| Study materials present | +5 |
| Input devices visible | +3 |

### Mathematical Representation

```text
Raw Score = 100
            - (15 × distracting_objects)
            - (20 × looking_away)
            - (25 × high_fatigue)
            + (5 × study_materials)
            + (3 × input_devices)

Final Score = max(0, min(100, Raw Score))
```

Boolean indicators use 1 when detected and 0 otherwise.

### Example

Consider a study environment containing:

- One distracting smartphone.
- Books and notebooks.
- Keyboard and mouse.
- No fatigue indicators.
- No looking-away penalty.

```text
Focus Score = 100 - 15 + 5 + 3

Focus Score = 93 / 100
```

The score is restricted to the range of 0–100.

> Focus scores are heuristic productivity indicators, not scientifically validated measurements of concentration.

---

## 🛠️ Technology Stack

### Core Technologies

| Category | Technology | Purpose |
|---|---|---|
| Programming Language | Python | Application development |
| Frontend | Streamlit | Interactive web dashboard |
| Generative AI | Google Gemini 2.5 Flash | Contextual reasoning |
| Computer Vision | OpenCV | Camera capture and image processing |
| Vision Integration | Afferens Vision API | Object and visual context analysis |
| Database | SQLite3 | Persistent session storage |
| Data Visualization | Plotly | Interactive charts |
| Voice Assistance | pyttsx3 | Text-to-speech feedback |
| HTTP Communication | Requests | External API integration |
| Configuration | Environment variables | API keys and application settings |

### Technical Concepts

- Computer Vision
- Generative AI Integration
- Prompt Engineering
- REST API Integration
- Modular Software Architecture
- Database Management
- Real-Time Monitoring
- Data Visualization
- Event Logging
- Text-to-Speech
- Environment-Based Configuration

---

## 📂 Project Structure

```text
FocusLens/
│
├── app.py
├── config.py
├── requirements.txt
├── README.md
├── .env.example
│
├── database/
│   └── database.py
│
├── services/
│   ├── logger_service.py
│   ├── camera_service.py
│   ├── vision_service.py
│   ├── gemini_service.py
│   ├── voice_service.py
│   ├── session_service.py
│   ├── focus_service.py
│   └── analytics_service.py
│
├── ui/
│   ├── dashboard.py
│   ├── cards.py
│   ├── charts.py
│   └── camera_view.py
│
├── pages/
│   ├── Analytics.py
│   ├── Reports.py
│   └── Settings.py
│
├── models/
│   └── session.py
│
├── utils/
│   ├── constants.py
│   ├── helpers.py
│   ├── prompts.py
│   └── styles.py
│
├── logs/
│   └── focuslens.log
│
└── reports/
    └── Generated Reports
```

### Module Responsibilities

| Module | Responsibility |
|---|---|
| `app.py` | Main Streamlit application |
| `config.py` | Application configuration |
| `camera_service.py` | Webcam capture and management |
| `vision_service.py` | Vision API integration |
| `gemini_service.py` | Gemini AI communication |
| `focus_service.py` | Focus score calculation |
| `session_service.py` | Study session lifecycle |
| `voice_service.py` | Text-to-speech assistance |
| `analytics_service.py` | Productivity analysis and reports |
| `logger_service.py` | Application logging |
| `database.py` | SQLite database operations |
| `prompts.py` | Specialized AI prompts |

---

## 🗄️ Database Design

FocusLens uses SQLite to maintain study sessions, focus scores, events, distractions and generated reports.

```mermaid
erDiagram

    SESSIONS ||--o{ EVENTS : contains
    SESSIONS ||--o{ FOCUS_SCORES : records
    SESSIONS ||--o{ DISTRACTIONS : detects
    SESSIONS ||--o{ REPORTS : generates

    SESSIONS {
        string session_id PK
        datetime start_time
        datetime end_time
        int study_duration
        int break_duration
        float average_focus_score
        int phone_detections
    }

    EVENTS {
        string event_id PK
        string session_id FK
        string event_type
        datetime timestamp
        string study_state
        float focus_score
        string detected_objects
        string voice_message
    }

    FOCUS_SCORES {
        string score_id PK
        string session_id FK
        datetime timestamp
        float score
        string study_state
        string detected_objects
    }

    DISTRACTIONS {
        string distraction_id PK
        string session_id FK
        datetime timestamp
        string object_type
        int duration_seconds
    }

    REPORTS {
        string report_id PK
        string session_id FK
        string summary
        string achievements
        string suggestions
        float overall_rating
    }
```

### Database Tables

| Table | Purpose |
|---|---|
| `sessions` | Stores study session information |
| `events` | Records study states and important activities |
| `focus_scores` | Maintains historical focus measurements |
| `distractions` | Records distraction events |
| `reports` | Stores generated productivity summaries |

---

## 🧠 AI Reasoning & Prompt Engineering

FocusLens uses specialized Gemini prompts for different application scenarios.

### Vision Analysis

Analyzes detected objects and visual context to generate structured insights.

Expected response fields:

```json
{
  "study_state": "Focused",
  "focus_score": 93,
  "voice_message": "Great progress! Keep going.",
  "recommended_action": "Continue studying"
}
```

### Session Summary

Generates personalized study performance insights.

```json
{
  "achievements": [
    "Maintained consistent focus"
  ],
  "improvements": [
    "Reduce smartphone distractions"
  ],
  "suggestions": [
    "Take regular study breaks"
  ],
  "rating": 8.5
}
```

### Break Recommendation

Evaluates whether a study break may be beneficial.

```json
{
  "should_break": true,
  "break_reason": "Extended study session",
  "break_duration": 5,
  "activity": "Stretch and relax"
}
```

The above JSON responses are illustrative examples of the documented response structures.

---

## 🚀 Installation

### Prerequisites

Ensure the following are available:

- Python 3.8 or higher, subject to dependency compatibility.
- Git.
- Functional webcam.
- Internet connection for external AI APIs.
- Google Gemini API key.
- Afferens Vision API key if using the external vision integration.

### Step 1 — Obtain the Repository

Download or clone this repository using its GitHub Code menu.

Open a terminal in the project root directory containing `app.py` and `requirements.txt`.

### Step 2 — Create a Virtual Environment

```bash
python -m venv venv
```

#### Windows PowerShell

```powershell
.\venv\Scripts\Activate.ps1
```

#### Windows Command Prompt

```cmd
venv\Scripts\activate.bat
```

#### Linux / macOS

```bash
source venv/bin/activate
```

### Step 3 — Install Dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### Step 4 — Configure Environment Variables

#### Windows

```cmd
copy .env.example .env
```

#### Linux / macOS

```bash
cp .env.example .env
```

Add your API keys to the `.env` file.

### Step 5 — Start the Application

```bash
streamlit run app.py
```

Open the following URL in your browser:

```text
http://localhost:8501
```

---

## 🔐 Environment Configuration

### Google Gemini API

1. Visit [Google AI Studio](https://aistudio.google.com/).
2. Generate an API key.
3. Add the key to your `.env` file.

### Afferens Vision API

1. Visit [Afferens](https://www.afferens.ai/).
2. Obtain an API key if using the vision integration.
3. Add the key to your `.env` file.

### Example `.env` File

```env
# AI Configuration
GEMINI_API_KEY=your_gemini_api_key
AFFERENS_API_KEY=your_afferens_api_key

# Database Configuration
DATABASE_PATH=focuslens.db

# Camera Configuration
CAMERA_INDEX=0
FRAME_INTERVAL=5
CAMERA_WIDTH=1280
CAMERA_HEIGHT=720
CAMERA_FPS=30

# Feature Configuration
VOICE_ENABLED=true
VISION_API_ENABLED=true

# Logging Configuration
LOG_LEVEL=INFO
LOG_FILE=focuslens.log

# Study Session Configuration
BREAK_INTERVAL=40
BREAK_DURATION=5
VOICE_COOLDOWN=30
```

### Security Recommendations

- Never commit actual API keys.
- Add `.env` to `.gitignore`.
- Keep personal study data out of public repositories.
- Rotate credentials if accidentally exposed.

Recommended `.gitignore` entries:

```gitignore
.env
venv/
.venv/
__pycache__/
*.pyc
*.db
logs/
reports/
```

---

## 📖 Usage

### Starting a Study Session

1. Launch the Streamlit application.
2. Allow the application to access the webcam.
3. Position the camera toward your study workspace.
4. Select **Start Session**.
5. Begin studying.

### During the Session

FocusLens provides:

- Live camera monitoring.
- Current study state.
- Real-time focus score.
- Potential distraction alerts.
- AI-generated recommendations.
- Voice guidance.
- Break suggestions.

### Ending the Session

Select **End Session** to finish monitoring and generate a study summary containing:

- Total study duration.
- Average focus score.
- Detected distractions.
- Achievements.
- Improvement areas.
- Personalized recommendations.

---

## 📊 Dashboard & Analytics

### Dashboard

The primary interface provides:

- Live workspace camera feed.
- Current focus score.
- Study state classification.
- AI-generated insights.
- Session duration.
- Distraction notifications.

### Analytics

The analytics module provides:

- Focus score trends.
- Historical session analysis.
- Study state distribution.
- Distraction patterns.
- Productivity insights.

### Reports

The reporting module supports:

- Individual session reports.
- Daily study summaries.
- Weekly productivity summaries.
- AI-generated recommendations.

### Settings

The settings module allows configuration of:

- Camera preferences.
- Monitoring frequency.
- Voice assistance.
- Break intervals.
- Application preferences.

---

## ⚙️ Configuration Reference

| Parameter | Default | Description |
|---|---:|---|
| `CAMERA_INDEX` | 0 | Camera device index |
| `CAMERA_WIDTH` | 1280 | Camera frame width |
| `CAMERA_HEIGHT` | 720 | Camera frame height |
| `CAMERA_FPS` | 30 | Camera frames per second |
| `FRAME_INTERVAL` | 5 | Seconds between frame analyses |
| `VOICE_ENABLED` | true | Enable voice guidance |
| `VOICE_COOLDOWN` | 30 | Minimum interval between voice messages |
| `BREAK_INTERVAL` | 40 | Minutes before break recommendation |
| `BREAK_DURATION` | 5 | Recommended break duration in minutes |
| `FOCUS_SCORE_THRESHOLD` | 80 | High-focus threshold |
| `TEMPERATURE` | 0.7 | Gemini response variability |
| `MAX_TOKENS` | 500 | Gemini response token limit |

---

## 🔧 Troubleshooting

### Camera Not Working

- Check operating system camera permissions.
- Close other applications using the webcam.
- Try another camera index.

Test camera connectivity:

```bash
python -c "import cv2; c=cv2.VideoCapture(0); print(c.isOpened()); c.release()"
```

### Gemini API Errors

- Verify the API key.
- Check internet connectivity.
- Check API usage limits.
- Confirm that the configured model is available.

### Voice Assistance Not Working

- Verify `VOICE_ENABLED=true`.
- Check system audio settings.
- Ensure the required text-to-speech engine is installed.

On supported Linux distributions:

```bash
sudo apt-get install espeak
```

### Database Errors

- Verify database path configuration.
- Check directory write permissions.
- Back up the database before attempting a reset.

---

## ⚡ Performance Considerations

- Increase the frame analysis interval to reduce processing frequency and API usage.
- Reduce camera resolution if processing is slow.
- Maintain adequate workspace lighting.
- Close unnecessary background applications.
- Configure voice cooldown to avoid repeated notifications.
- Monitor external API quotas.

Higher analysis intervals reduce processing load but may also reduce responsiveness to short distractions.

---

## 🔒 Privacy & Responsible AI

FocusLens analyzes webcam-derived information to estimate study engagement.

Users should:

- Enable monitoring only with informed consent.
- Avoid capturing other people without permission.
- Review external API data-processing policies.
- Avoid exposing sensitive workspace information.
- Protect stored session data and generated reports.

AI-generated focus scores and fatigue indicators are approximate and may be inaccurate.

FocusLens is intended as a personal productivity assistant, not a medical diagnostic tool or an employee surveillance system.

---

## 🔮 Future Roadmap

### Computer Vision Enhancements

- [ ] Multiple camera support
- [ ] Advanced pose estimation
- [ ] Hand gesture recognition
- [ ] Dedicated eye-tracking integration
- [ ] Custom AI model training

### Productivity Enhancements

- [ ] Advanced calendar integration
- [ ] Personalized study schedules
- [ ] Multi-user support
- [ ] Team productivity analytics

### Platform Enhancements

- [ ] Cloud synchronization
- [ ] Mobile companion application
- [ ] Biometric sensor integration
- [ ] Advanced emotion recognition research

---

## 🎓 Learning Outcomes

This project demonstrates practical experience in:

- Python application development.
- Computer vision and webcam integration.
- Generative AI API integration.
- Prompt engineering and structured AI responses.
- Modular application architecture.
- SQLite database design.
- Real-time data visualization.
- Text-to-speech integration.
- Environment configuration and credential management.
- Building an end-to-end AI-powered application.

---

## 🤝 Contributing

Contributions, bug reports and feature suggestions are welcome.

1. Fork the repository.
2. Create a feature branch.

```bash
git checkout -b feature/new-feature
```

3. Commit your changes.

```bash
git commit -m "Add new feature"
```

4. Push the branch.

```bash
git push origin feature/new-feature
```

5. Open a pull request.

---

## 👨‍💻 Developer

**Ajay Kumar Yerragunta**

Information Technology Undergraduate  
Vasavi College of Engineering, Hyderabad

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/YerraguntaAjayKumar)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/ajaykumaryerragunta)
[![Portfolio](https://img.shields.io/badge/Portfolio-111827?style=for-the-badge&logo=githubpages&logoColor=white)](https://yerraguntaajaykumar.github.io/Myportfolio/)

---

## 🙏 Acknowledgments

- [Google Gemini](https://ai.google.dev/) — Generative AI reasoning.
- [Afferens](https://www.afferens.ai/) — Vision API integration.
- [OpenCV](https://opencv.org/) — Computer vision and camera processing.
- [Streamlit](https://streamlit.io/) — Interactive application development.
- [Plotly](https://plotly.com/python/) — Data visualization.
- [SQLite](https://sqlite.org/) — Persistent data storage.

---

<div align="center">

### 🎯 Focus Better. Study Smarter. Grow Consistently.

**FocusLens — AI Study Intelligence System**

Built with Python, Computer Vision and Generative AI.

⭐ Star this repository if you find the project interesting!

</div>
