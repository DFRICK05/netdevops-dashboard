# Network Automation Dashboard (NetDevOps)

A Full-Stack Network Automation Dashboard designed to monitor and provision Mikrotik RouterOS devices using Python, FastAPI, and the Mikrotik REST API.

## 🚀 Features
- **Real-Time Monitoring**: Automatically fetches device hostname, connection status, and active interfaces.
- **Auto-Provisioning (Config Push)**: Web-based form to remotely push configurations (e.g., assigning new IP addresses to specific interfaces).
- **Modern UI**: Clean and premium dashboard built with HTML, CSS (Glassmorphism), and Vanilla JavaScript.
- **REST API Integration**: Uses standard HTTP requests to communicate with RouterOS v7, eliminating the need for complex CLI/SSH scraping.

## 🛠️ Technology Stack
- **Backend:** Python 3, FastAPI, Uvicorn, Requests
- **Frontend:** HTML5, CSS3, JavaScript
- **Networking:** Mikrotik RouterOS v7 (tested via GNS3)

## 📋 Prerequisites
- Python 3.8+
- Mikrotik RouterOS v7 with `www` service enabled (port 80).

## ⚙️ How to Run
1. Clone this repository.
2. Install the required Python libraries:
   ```bash
   pip install fastapi uvicorn requests
   ```
3. Update the `ROUTERS`, `USERNAME`, and `PASSWORD` variables in `main.py` to match your network environment.
4. Start the backend API server:
   ```bash
   uvicorn main:app --reload
   ```
5. Open `frontend/index.html` in your favorite web browser.

## 📸 Screenshots

> **[GANTI TEKS INI]** Paste (Ctrl+V) Screenshot tampilan depan Web Dashboard kamu di sini.

> **[GANTI TEKS INI]** Paste (Ctrl+V) Screenshot saat pesan sukses Push Config berwarna hijau muncul di sini.

---
*Developed by **famsenberg** as a personal portfolio project demonstrating NetDevOps capabilities.*
