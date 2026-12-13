# Cyber Matrix

**Cyber Matrix** is a web-based penetration testing and reconnaissance platform. It brings common offensive-security tools together behind one dashboard, so a tester can scan a target, see the results, track scan history, and export reports without switching between terminals.

> 🎓 This is our **Final Year Project (FYP)** at **FAST National University of Computer and Emerging Sciences (FAST-NUCES)**.

📄 **Project Report:** [Read the full FYP report](https://drive.google.com/file/d/1cxrfecW5F1XnhnjrE77Oi87RJVTmLHj2/view?usp=sharing)

---

## 👥 Team

This is a group project by three members:

- **Abdullah Saqib**
- **Muhammad Qasim**
- **Muhammad Hassan Muzaffar**

---

## ✨ Features

- **Target Information** – WHOIS, DNS and web technology fingerprinting (`whois`, `whatweb`)
- **Subdomain Enumeration** – discover subdomains of a target (`assetfinder`)
- **IP & Port Scanning** – find open ports and running services (`nmap`)
- **Asset Enumeration** – map a target's exposed assets
- **Vulnerability Scanning** – web server scanning with `nikto`
- **CVE Lookup** – match detected technologies to known CVEs via the NVD API
- **Password Hash Cracking** – crack hashes with John the Ripper
- **Subnet Calculator** – IP/subnet calculations (SipCalc)
- **AI Chatbot** – a RAG assistant (Google Gemini + Qdrant) that answers questions about the platform and security topics
- **Dashboard & History** – per-user scan statistics and history, with PDF report export
- **Authentication** – sign up with email verification, JWT login, and password reset

## 📸 Screenshots

| Dashboard | AI Chatbot |
|---|---|
| ![Dashboard](docs/screenshots/dashboard.png) | ![AI Chatbot](docs/screenshots/chatbot.png) |

| Target Information | Subdomain Enumeration |
|---|---|
| ![Target Information](docs/screenshots/target-info.png) | ![Subdomain Enumeration](docs/screenshots/subdomain-enumeration.png) |

| IP & Ports | CVE Reporting |
|---|---|
| ![IP and Ports](docs/screenshots/ip-and-ports.png) | ![CVE Reporting](docs/screenshots/cve-reporting.png) |

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18, Material UI, Redux Toolkit, React Router, Axios |
| Backend | Python, Flask, Flask-JWT-Extended, Flask-Mail, ReportLab |
| Database | MongoDB |
| AI / Chatbot | Google Gemini, LangChain, Qdrant, HuggingFace embeddings (`BAAI/bge-small-en-v1.5`) |
| Scanning engine | Remote Kali Linux machine, reached over SSH (Paramiko) |

## 📁 Project Structure

```
cyber-matrix/
├── docs/screenshots/   # README images
├── backend/            # Flask API
│   ├── app/
│   │   ├── routes/     # auth.py, subdomains.py (all scanning endpoints)
│   │   ├── models/     # MongoDB helpers for users and scans
│   │   ├── services/   # chatbot (RAG) logic
│   │   └── utils/      # email and token helpers
│   ├── config/         # Gemini and Qdrant configuration
│   ├── embeddings/     # embedding model
│   ├── config.py       # Flask, MongoDB and mail settings (read from .env)
│   ├── .env.example    # template for your own .env
│   ├── requirement.txt
│   └── run.py          # entry point
└── frontend/           # React app
    └── src/
        ├── Pages/      # Dashboard, scanners, login/signup, etc.
        ├── Components/
        ├── features/   # Redux slices
        └── api/        # Axios clients
```

---

## 🚀 Getting Started

### Prerequisites

- **Python** 3.10+
- **Node.js** 18+ and npm
- **MongoDB** running locally on `mongodb://localhost:27017/`
- A **Kali Linux** machine (for example, a cloud VM) reachable over SSH, with `nmap`, `whois`, `whatweb`, `assetfinder`, `nikto` and `john` installed, and its SSH private key (`.pem`)
- A **Google Gemini API key** and a **Qdrant** instance (URL + API key) for the chatbot

### 1. Clone the repository

```bash
git clone <repository-url>
cd cyber-matrix
```

### 2. Set up the backend

```bash
cd backend
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate
pip install -r requirement.txt
pip install flask-cors python-dotenv langchain langchain-huggingface langchain-qdrant qdrant-client sentence-transformers
```

Create your environment file from the template and fill in your own values:

```bash
cp .env.example .env
```

`backend/.env` holds every secret the app needs: Flask and JWT secret keys, MongoDB URI, SMTP mail credentials (used for email verification and password reset), Gemini and Qdrant keys for the chatbot, and the Kali machine's IP, username and SSH key path. It is git-ignored, so never commit it. Keep your Kali `.pem` key outside the repository and restrict its permissions (`chmod 400 /path/to/kali.pem`).

Start the backend (runs on `http://127.0.0.1:5000`):

```bash
python run.py
```

### 3. Set up the frontend

Open a second terminal:

```bash
cd frontend
npm install
npm start
```

The app opens at **http://localhost:3000**. Sign up, verify your email, log in, and start scanning from the dashboard.

> **Note:** The frontend expects the backend at `http://127.0.0.1:5000` (see `frontend/src/api/`), and the backend only accepts requests from `http://localhost:3000` (CORS). Change both if you run on different hosts or ports.

---

## ⚠️ Disclaimer

Cyber Matrix was built for academic purposes. Only scan systems you own or have explicit written permission to test. The authors are not responsible for any misuse of this tool.
