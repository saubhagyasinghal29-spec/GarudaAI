# 🦅 GarudaAI - Gesture Detection & Injury Prediction System

> Built during a Hackathon | ML & Computer Vision powered application

---

## 🎯 About The Project

**Garuda** is a hackathon project that uses **Computer Vision** and **Machine Learning** to:

- 🖐️ **Detect human gestures** in real-time using body landmark tracking
- 🦴 **Predict injury risk** by analyzing **joint angles** from body movements
- 📊 Provide intelligent feedback based on posture and movement patterns

The system captures body movements through a camera, maps key joints, calculates angles, and predicts whether a movement pattern could lead to injury — useful in **sports, physiotherapy, fitness, and rehabilitation**.

---

## 👥 Team

| Name | Role |
|------|------|
| [saubhagyasinghal29-spec](https://github.com/saubhagyasinghal29-spec) | ML & Computer Vision |
| [Naman-Tulsyan](https://github.com/Naman-Tulsyan) | Full Stack / Backend |

---

## 🧠 My Contribution (ML & Computer Vision)

- Built **real-time gesture detection** pipeline using computer vision
- Extracted and calculated **joint angles** from human body landmarks
- Developed **injury prediction model** based on joint angle patterns
- Integrated ML inference with the backend using Python

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| Computer Vision | Python, OpenCV, MediaPipe |
| ML / Prediction | Scikit-learn / TensorFlow, Jupyter Notebook |
| Backend | Python |
| Frontend | TypeScript |

---

## 🔍 How It Works

```
Camera Input
     ↓
Body Landmark Detection (MediaPipe / OpenCV)
     ↓
Joint Angle Calculation (Elbow, Knee, Shoulder, etc.)
     ↓
Gesture Classification
     ↓
Injury Risk Prediction Model
     ↓
Result & Feedback Output
```

---

## 📁 Project Structure

```
Garuda-/
├── frontend/        # TypeScript web interface
├── backend/         # Python backend + ML models
│   ├── models/      # Trained ML models
│   ├── cv/          # Computer Vision pipeline
│   └── app.py       # Main server
├── notebooks/       # Jupyter Notebooks (EDA, Training)
├── .gitignore
└── package-lock.json
```

---

## ⚙️ Getting Started

### Prerequisites
- Python 3.x
- Node.js & npm
- Webcam / Camera

### Installation

```bash
# Clone the repository
git clone https://github.com/saubhagyasinghal29-spec/Garuda-.git
cd Garuda-

# Backend & ML setup
cd backend
pip install -r requirements.txt

# Frontend setup
cd ../frontend
npm install
```

### Run the App

```bash
# Start backend
cd backend
python app.py

# Start frontend
cd frontend
npm start
```

---

## 💡 Use Cases

- 🏋️ **Fitness & Sports** — Detect unsafe movement patterns during workouts
- 🏥 **Physiotherapy** — Monitor patient rehabilitation exercises
- 🧘 **Yoga / Posture Correction** — Real-time posture feedback
- ⚽ **Athlete Training** — Prevent sports injuries before they happen

---

## 🏆 Hackathon Project

Built under time pressure with passion — solving a real-world problem at the intersection of **AI, health, and human movement**.

---

## 🤝 Contributors

- [saubhagyasinghal29-spec](https://github.com/saubhagyasinghal29-spec) — ML & Computer Vision
- [Naman-Tulsyan](https://github.com/Naman-Tulsyan) — Full Stack Development

---

## 📄 License

Open Source — feel free to explore and build on it!
