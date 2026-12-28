# 🌱 FarmLens AI

### AI-powered crop health analysis for smarter agricultural decisions.

[![Live Demo](https://img.shields.io/badge/Live-Demo-brightgreen)](https://farmlens-ai-alpha.vercel.app/)
[![GitHub](https://img.shields.io/badge/GitHub-Repository-black)](https://github.com/rajputpranav611-byte/farmlens-ai)

FarmLens AI is an AI-powered agricultural application designed to help farmers identify potential crop diseases through leaf image analysis and receive accessible guidance for the next steps.

Built for Bharat Academix CodeQuest 2026, the project focuses on making preliminary crop health insights easier to access through a mobile-friendly interface.

## 🎯 The Problem

Farmers can experience significant crop losses when plant diseases are not identified early.

Access to agricultural experts may be limited, and identifying symptoms manually can be difficult without sufficient knowledge.

FarmLens AI aims to make preliminary crop health analysis more accessible.

## 💡 The Solution

FarmLens AI allows users to upload or capture a photograph of a crop leaf and receive an AI-generated analysis.

The application presents disease insights, confidence information, severity assessments, and suggested treatment steps in an accessible format.

## ✨ Key Features

<table align="center">
  <tr>
    <td align="center">
      <img width="300" alt="Screenshot 2026-12-28 233535" src="https://github.com/user-attachments/assets/af4c1325-9101-4c8c-811d-372cb85d8e16" />
    </td>
    <td align="center">
      <img width="300" alt="Screenshot 2026-12-28 233909" src="https://github.com/user-attachments/assets/b43d9b68-acaa-4028-96ae-d0ff202e716d" />
    </td>
  </tr>
</table>

### 📸 AI Crop Disease Analysis
- Upload crop leaf images.
- Capture images using a mobile camera.
- Analyze images using Gemini-powered AI workflows.
- Display potential disease identification results.

### 📊 Crop Health Insights
- Disease information.
- Confidence information.
- Severity assessment.
- Suggested treatment recommendations.

### 📜 Scan History
Keep track of previous crop analyses for easier reference.

### 🌍 Nearby Agricultural Stores
Explore nearby agricultural stores through an interactive map powered by Leaflet and OpenStreetMap.

### 📄 Export and Sharing
- Generate downloadable PDF reports.
- Share diagnostic information through supported sharing workflows.

### 📱 Mobile-Friendly Experience
Designed with a responsive interface to make crop scanning and result viewing accessible on mobile devices.

## 🔄 Application Workflow

```text
Open FarmLens AI
       |
       v
Upload or Capture Crop Image
       |
       v
AI-Powered Image Analysis
       |
       v
Crop Health Report
       |
       v
Disease Insights & Recommendations
       |
       v
Save / Export / Share Results
       |
       v
Explore Nearby Agricultural Stores
```

## 🛠️ Technology Stack

### Frontend
- React 18
- Vite
- Tailwind CSS
- JavaScript
- Leaflet
- React Leaflet

### Backend & AI
- Node.js
- Express.js
- Google Gemini API

### Additional Libraries
- html2canvas
- jsPDF
- Lucide React

### Deployment
- Vercel

## 🏗️ Architecture

FarmLens AI follows a frontend and backend-assisted architecture.

1. The user submits a crop image through the interface.
2. The application processes the image-analysis request.
3. The backend-assisted AI workflow communicates with Gemini.
4. The generated analysis is presented as a crop health report.
5. Users can review recommendations and use available history, export, and store discovery features.

## 🚀 Getting Started

### Prerequisites

- Node.js
- npm
- Google Gemini API key

### Clone the repository

```bash
git clone https://github.com/rajputpranav611-byte/farmlens-ai.git

cd farmlens-ai
```

### Install dependencies

```bash
npm install
```

### Configure environment variables

Configure the Gemini API credentials required by the backend.

Use the environment variable names expected by the existing server implementation. Never commit API keys or other secrets to GitHub.

### Start the frontend

```bash
npm run dev
```

### Start the backend

Open a second terminal:

```bash
npm run dev:server
```

Follow the terminal output for the local application and backend addresses.

## 🔮 Future Improvements

- Dedicated TensorFlow.js crop disease classification model.
- Regional language support.
- Improved offline capabilities.
- Weather-based agricultural insights.
- Farmer community features.
- Government agricultural scheme discovery.
- More comprehensive crop health information.

## ⚠️ Important Disclaimer

FarmLens AI provides preliminary AI-generated crop health insights. Its predictions and treatment suggestions should not be treated as definitive agricultural diagnoses. Farmers should consult qualified agricultural experts before making important crop treatment decisions.

## 👨‍💻 Creator

**Pranav Baria**

Computer Science & Engineering Student  
Bharat Academix CodeQuest 2026 Participant

## 🌐 Links

- **Live Application:** https://farmlens-ai-alpha.vercel.app/
- **GitHub Repository:** https://github.com/rajputpranav611-byte/farmlens-ai

## 📄 License

See the repository's license information.
