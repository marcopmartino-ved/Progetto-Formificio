<div align="center">

<img src="./res/images/icons/png/app_logo.png" alt="ShoeLastFactoryManager Logo" width="120">

# 👞 Progetto Formificio — ShoeLastFactoryManager

**Desktop ERP & Production Management System for a Shoe-Last Manufacturing Plant**

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyQt5](https://img.shields.io/badge/PyQt5-Fluent_UI-41CD52?style=for-the-badge&logo=qt&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Realtime_DB_%7C_Auth-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![PyInstaller](https://img.shields.io/badge/PyInstaller-Desktop_Packaging-2B5B84?style=for-the-badge)

</div>

---

## 📖 Overview

**Progetto Formificio** (*ShoeLastFactoryManager — v1.0.0 "Dima"*) is a standalone **Python / PyQt5** desktop management application tailored for an industrial **shoe-last factory** (*formificio*—a facility that manufactures plastic and metal-plated molds used in shoemaking).

Backed by **Firebase Authentication** and **Firebase Realtime Database** (with live Server-Sent Events streaming so multiple workstations stay synchronized in real time), it connects **customers**, **factory floor workers**, and **plant managers** in a single role-aware Fluent Design desktop interface.

---

## 🖥️ Interface Screenshots

### Authentication Window (Login & Company Sign-Up)
<div align="center">
  <img src="./docs/screenshots/login-window.png" alt="ShoeLastFactoryManager Login Window" width="85%">
</div>

### Manager Workspace — Order Tracking, Real-Time Cash Balance & Filtering
<div align="center">
  <img src="./docs/screenshots/manager-dashboard.png" alt="ShoeLastFactoryManager Dashboard" width="96%">
</div>

---

## ✨ Key Features

- **Role-Based Workspaces**:
  - **Customer (`Cliente`)**: Register company details (VAT/Partita IVA, delivery address), browse the dynamic price catalog, submit custom shoe-last orders, and monitor production status.
  - **Worker (`Dipendente / Operaio`)**: Inspect incoming orders, manage warehouse stock, operate and monitor factory machinery, and consult the article registry.
  - **Manager (`Manager`)**: Full access to orders, price catalogs, warehouse procurement, machinery, cash register transactions (with a live balance indicator pinned to the navigation sidebar), and employee management.
- **Domain-Accurate Shoe-Last Modeling (`ShoeLastVariety`)**: Models the full industrial lifecycle from raw blanks (*Abbozzo*) and rough-turned lasts (*Abbozzo sgrossato*) to finished (*Forma finita*) and stamped lasts (*Forma numerata*), accounting for gender, ankle height (*bassa* / *polacco*), plastic grade, mechanical joints (*cuneo*, *snodo alfa*, *snodo tendo*), metal bushings (*bussole*), sole plating (*ferratura*), and heel/lateral numbering.
- **3-Tab Warehouse & Supplier Trading**: Track **Lasts & Semi-Finished Goods**, **Hardware Materials**, and **Plastic Waste** (*Scarti*), with integrated supplier catalogs (*Centro Abbozzi* & *Ferramenta*) to purchase raw materials or sell recyclable waste.
- **Real-Time Synchronization**: Observer-driven MVC + Repository architecture streaming live updates from Firebase Realtime Database across threads safely via Qt signals.

---

## 🗂️ Project Structure

```text
Progetto-Formificio/
├── main.py                # Application entry point, High-DPI scaling & Fusion styling
├── main.spec              # PyInstaller configuration for standalone executable builds
├── lib/
│   ├── Application.py     # QApplication lifecycle & window routing
│   ├── firebaseData.py    # Firebase Admin + Pyrebase Auth & SSE Realtime DB streams
│   ├── model/             # Domain models (Order, Article, ShoeLastVariety, Machine, StoredItems...)
│   ├── repository/        # Observable in-memory caches synced with Firebase
│   ├── network/           # Firebase Realtime Database & Auth adapters
│   ├── controller/        # Business logic controllers per view
│   ├── view/              # PyQt5 + Fluent UI windows, sub-interfaces & dialogs
│   └── utility/           # Singleton, Observer, FormManager validation & custom widgets
├── res/                   # Colors, dimensions, localized strings, QSS styles & PNG/SVG icons
└── test/                  # Unit tests (FormManager, Observer, Singleton, ShoeLastVariety...)
```

---

## 🚀 Getting Started

### Prerequisites

- **Python 3.10+** (uses structural pattern matching `match` / `case`)
- A **Firebase Project** with **Authentication** (Email/Password) and **Realtime Database** enabled

### 1. Clone the Repository & Install Dependencies

```bash
git clone https://github.com/marcopmartino-ved/Progetto-Formificio.git
cd Progetto-Formificio

python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

pip install PyQt5 "PyQt-Fluent-Widgets" PyQt5-Frameless-Window firebase-admin Pyrebase4 requests
```

### 2. Configure Firebase Credentials

> ⚠️ **Important:** `lib/firebaseKey.json` and the web `apiKey` in `lib/firebaseData.py` are blanked out in version control to protect private credentials.

1. In the [Firebase Console](https://console.firebase.google.com/), go to **Project Settings → Service Accounts → Generate new private key**, and save the downloaded JSON file to:
   ```text
   lib/firebaseKey.json
   ```
2. Open `lib/firebaseData.py` and populate `firebaseConfig` (`apiKey`, `authDomain`, `databaseURL`, `projectId`, `storageBucket`, `messagingSenderId`, `appId`) with your Firebase web app configuration.

### 3. Run the Application

```bash
python main.py
```

---

## 🧪 Unit Tests & Desktop Packaging

```bash
# Run the unit test suite
python -m unittest discover -s test -p "*TestCase.py"

# Build a standalone executable using PyInstaller
pip install pyinstaller
pyinstaller main.spec
```
