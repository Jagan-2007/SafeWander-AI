# SafeWander AI 🌍
### AI-Powered Tourist Safety and Risk Monitoring Platform

SafeWander AI is a smart tourist safety platform designed to improve traveller security through location tracking, environmental risk assessment, geofencing, digital identity verification and emergency assistance.

The platform provides separate interfaces for tourists and authorities to monitor safety conditions and manage incidents.
## 📸 Project Preview

![SafeWander AI Tourist Dashboard](tourist-dashboard.png)
## 🚀 Key Features

### 1. Tourist Dashboard
- Tourist safety dashboard.
- GPS-based location tracking.
- Location simulation for demonstrations.
- Safety status and risk score display.
- Emergency SOS interface.

### 2. AI-Powered Safety Assistance
- Interactive safety assistant.
- Rule-based safety responses.
- Environmental risk assessment.
- Risk-level calculation based on predefined conditions.

### 3. Geofencing and Restricted Zones
- Identify restricted and high-risk geographical zones.
- Detect tourist entry into designated zones.
- Display location-based safety alerts.

### 4. Digital Tourist Identity
- Digital tourist identity records.
- Deterministic SHA-256 identity hash generation.
- QR-based public verification interface.
- Simulated blockchain identity proof for demonstration.

### 5. Environmental Risk Monitoring
- Predefined environmental risk conditions.
- Rain, flood, cyclone and thunderstorm risk categories.
- Environmental safety recommendations.
- Compound risk assessment.

### 6. Authority Dashboard
- Authority monitoring interface.
- Incident management.
- Responder management and dispatch interface.
- Safety-zone monitoring.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React 19, TypeScript |
| Build Tool | Vite |
| Styling | Tailwind CSS |
| Icons | Lucide React |
| Backend Services | Firebase |
| Authentication | Firebase Authentication |
| Database | Cloud Firestore |
| AI SDK | Google GenAI SDK |
| QR Code | qrcode |
| Animation | Motion |

## 📁 Project Structure

```text
SafeWander-AI/
│
├── src/
│   ├── components/
│   │   ├── tourist/
│   │   ├── authority/
│   │   ├── auth/
│   │   └── common/
│   │
│   ├── context/
│   ├── data/
│   ├── firebase/
│   ├── hooks/
│   ├── services/
│   ├── types/
│   ├── utils/
│   │
│   ├── App.tsx
│   ├── index.css
│   └── main.tsx
│
├── .env.example
├── .gitignore
├── package.json
├── package-lock.json
├── tsconfig.json
├── vite.config.ts
└── README.md
```

## ⚙️ Installation and Setup

### Prerequisites
- Node.js
- npm
- Git
- Visual Studio Code

### 1. Clone the repository

```bash
git clone https://github.com/Jagan-2007/SafeWander-AI.git
```

### 2. Navigate to the project directory

```bash
cd SafeWander-AI
```

### 3. Install dependencies

```bash
npm install
```

### 4. Configure environment variables

Create a `.env` file using `.env.example` as a reference.

Add the required Firebase and other API configuration values.

Never upload private credentials or secret API keys to GitHub.

### 5. Start the development server

```bash
npm run dev
```

### 6. Open the application

```text
http://localhost:3000/
```

## 🔐 Security Considerations

- Firebase authentication integration.
- Role-based authorization should be enforced through trusted backend checks and Firestore security rules.
- Avoid storing sensitive tourist information directly on a public blockchain.
- Configure API key restrictions and database permissions before deployment.

## 🧪 Prototype Limitations

This repository currently contains prototype and demonstration functionality.

- Environmental risk data uses predefined conditions rather than live weather feeds.
- Risk prediction uses predefined scoring logic rather than a trained machine learning model.
- Blockchain identity proofs are simulated and do not represent actual on-chain transactions.
- The AI assistant uses rule-based responses in the reviewed implementation.
- Emergency SOS and responder workflows require real notification and dispatch integrations.

## 🔮 Future Enhancements

- Live weather API integration.
- Machine learning-based risk prediction.
- Dynamic safe-route recommendations.
- Real-time emergency notifications.
- Secure blockchain identity verification.
- Offline emergency assistance.
- Multilingual AI safety assistant.

## 🎯 Project Objective

To develop a technology-driven tourist safety platform that helps travellers make safer decisions while enabling authorities to monitor incidents and coordinate assistance.

## 👨‍💻 Author

**M. Jagan**

- GitHub: https://github.com/Jagan-2007
- LinkedIn: https://linkedin.com/in/jagan-m-6348a7332

---

⭐ If you find this project interesting, consider giving the repository a star.
