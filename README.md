# ⚛️ Quantum Random Number Generator (QRNG)

<p align="center">
  <strong>A Web-Based Quantum Random Number Generation Prototype</strong>
  <br />
  Exploring quantum-circuit-based random bit generation using Qiskit, FastAPI, and React.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-Backend-blue?logo=python" />
  <img src="https://img.shields.io/badge/React-Frontend-61DAFB?logo=react" />
  <img src="https://img.shields.io/badge/FastAPI-API-009688?logo=fastapi" />
  <img src="https://img.shields.io/badge/Qiskit-Quantum%20Computing-6929C4?logo=ibm" />
  <img src="https://img.shields.io/badge/Status-Prototype-orange" />
</p>

---

## 📌 Table of Contents

- [About the Project](#-about-the-project)
- [Project Objectives](#-project-objectives)
- [Key Features](#-key-features)
- [System Architecture](#-system-architecture)
- [QRNG Workflow](#-qrng-workflow)
- [Technologies Used](#-technologies-used)
- [Project Structure](#-project-structure)
- [Installation and Setup](#-installation-and-setup)
- [How It Works](#-how-it-works)
- [API Endpoints](#-api-endpoints)
- [Screenshots](#-screenshots)
- [Demo](#-demo)
- [Current Limitations](#-current-limitations)
- [Future Enhancements](#-future-enhancements)
- [Contributors](#-contributors)

---

## 🌌 About the Project

The **Quantum Random Number Generator (QRNG)** is a web-based prototype that explores random bit generation using quantum circuit simulation.

Traditional pseudorandom number generators use mathematical algorithms to produce sequences that appear random. Quantum random number generation explores a different approach by using quantum phenomena, such as superposition and measurement, as a source of randomness.

This project uses **Qiskit** to construct quantum circuits, **FastAPI** to manage backend operations, and **React** to provide an interactive web interface.

The current prototype demonstrates simulation-based random bit generation and presents the generated output through a web application. It uses the Qiskit Aer simulator and does not access physical quantum hardware.

## 🎯 Project Objectives

- Explore quantum computing concepts through practical implementation.
- Construct quantum circuits using Qiskit.
- Demonstrate superposition and measurement operations.
- Generate and present random bit sequences through a web application.
- Integrate quantum circuit simulation with a backend API.
- Establish a foundation for future statistical randomness evaluation.

## 🚀 Key Features

| Feature | Description |
|---|---|
| Quantum Circuit Simulation | Constructs quantum circuits using Qiskit. |
| Hadamard Gate | Applies Hadamard gates to create superposition. |
| Quantum Measurement | Measures qubits and obtains classical measurement outcomes. |
| Random Bit Generation | Demonstrates simulation-based bit generation. |
| FastAPI Backend | Handles frontend requests and backend processing. |
| React Interface | Provides a web-based interface for interacting with the prototype. |
| Output Presentation | Displays generated bit sequences through the dashboard. |

---

## 🏗️ System Architecture

The project follows a frontend-backend architecture with quantum circuit simulation integrated into the backend.

```mermaid
flowchart TD
    A[User] --> B[React Frontend]
    B --> C[FastAPI Backend]
    C --> D[QRNG Processing Module]
    D --> E[Qiskit Quantum Circuit]
    E --> F[Hadamard Gate]
    F --> G[Measurement]
    G --> H[Qiskit Aer Simulator]
    H --> I[Backend Output Processing]
    I --> C
    C --> B
    B --> J[Display Generated Output]
```

### Architecture Components

**1. React Frontend**

Provides the user interface and allows users to interact with the QRNG application.

**2. FastAPI Backend**

Receives frontend requests, coordinates backend processing, and returns responses.

**3. QRNG Processing Module**

Manages the random generation workflow and quantum circuit operations.

**4. Qiskit and Aer Simulator**

Constructs and executes quantum circuits in a simulated environment.

**5. Output Interface**

Displays the generated output to the user through the web application.

---

## 🔄 QRNG Workflow

The following diagram illustrates the general workflow of the prototype.

```mermaid
flowchart TD
    A([Start]) --> B[User Requests Random Bits]
    B --> C[Frontend Sends API Request]
    C --> D[FastAPI Receives Request]
    D --> E[Construct Quantum Circuit]
    E --> F[Apply Hadamard Gate]
    F --> G[Perform Measurement]
    G --> H[Execute Using Aer Simulator]
    H --> I[Process Measurement Output]
    I --> J[Return Response]
    J --> K[Display Output in React]
    K --> L([End])
```

---

## 🧰 Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Qiskit | Quantum circuit construction |
| Qiskit Aer | Quantum circuit simulation |
| FastAPI | Backend API development |
| React.js | Frontend development |
| JavaScript | Frontend application logic |
| HTML5 | Webpage structure |
| CSS3 | User interface styling |
| Vite | Frontend development and build tooling |

---

## 📁 Project Structure

```text
QRNG_Working/
│
├── backend/
│   ├── app.py
│   ├── requirements.txt
│   ├── storage.py
│   │
│   ├── routers/
│   │   ├── bits.py
│   │   ├── extract.py
│   │   ├── key.py
│   │   ├── report.py
│   │   └── download.py
│   │
│   ├── qrng/
│   │   ├── generator.py
│   │   ├── extractor.py
│   │   ├── tests.py
│   │   └── report.py
│   │
│   └── Dockerfile
│
├── frontend/
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js
│   │
│   └── src/
│       ├── App.jsx
│       ├── main.jsx
│       │
│       ├── components/
│       │   ├── Dashboard.jsx
│       │   ├── PValueTable.jsx
│       │   ├── RandomnessReport.jsx
│       │   └── TokenGenerator.jsx
│       │
│       └── services/
│           └── api.js
│
└── README.md
```

---

## ⚙️ Installation and Setup

### Prerequisites

Make sure the following tools are installed:

- Python 3.10 or later
- Node.js
- npm
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/CharithPulaganti/QRNG.git
```

```bash
cd QRNG
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate the environment on Windows:

```powershell
.venv\Scripts\Activate.ps1
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

If Qiskit and Qiskit Aer are not included in the requirements file, install them separately:

```bash
pip install qiskit qiskit-aer
```

Start the backend server:

```bash
python -m uvicorn app:app --reload
```

Backend URL:

```text
http://127.0.0.1:8000
```

### 3. Frontend Setup

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the frontend development server:

```bash
npm run dev
```

Open the local URL displayed in your terminal, usually:

```text
http://localhost:5173
```

---

## 🧠 How It Works

### 1. Quantum Superposition

The Hadamard gate is applied to a qubit to place it into an equal superposition of the computational basis states.

Mathematically:

\[
H|0\rangle = \frac{|0\rangle + |1\rangle}{\sqrt{2}}
\]

This represents an equal probability of obtaining either 0 or 1 when measured.

### 2. Quantum Measurement

The measurement operation converts the qubit's quantum state into a classical measurement outcome.

The possible outcomes are:

- `0`
- `1`

### 3. Quantum Circuit Simulation

The circuit is executed using Qiskit Aer Simulator. This allows the project to demonstrate quantum circuit operations without requiring access to physical quantum hardware.

### 4. Output Processing

The backend processes the simulator output and provides the generated result to the frontend for presentation.

> **Important:** Simulator-based output is not equivalent to entropy collected from a physical quantum device. The prototype has not yet undergone statistical randomness or cryptographic security validation.

---

## 🔌 API Endpoints

The backend exposes the following API routes:

| Endpoint | Purpose |
|---|---|
| `/` | Root endpoint |
| `/api/health` | Backend health check |
| `/api/bits` | Random bit generation |
| `/api/extract` | Extraction operation |
| `/api/key` | Key generation endpoint |
| `/api/report` | Randomness report endpoint |
| `/api/download/raw/txt` | Download raw output as text |
| `/api/download/final/txt` | Download final output as text |
| `/api/download/final/bin` | Download final output as binary |

Refer to the backend source code for the exact request parameters and response formats.

---

## 🖥️ Screenshots

Add actual screenshots of your running application in the following locations.

Create a folder named `screenshots` in the project root.

```text
QRNG_Working/
│
├── screenshots/
│   ├── dashboard.png
│   ├── generation-output.png
│   └── api-response.png
│
└── README.md
```

### Main Dashboard

![QRNG Dashboard](screenshots/dashboard.png)

### Random Bit Generation Output

![QRNG Generation Output](screenshots/generation-output.png)

### API Response

![QRNG API Response](screenshots/api-response.png)

---

## 🎥 Demo

Explore the QRNG project demonstration:

**[View QRNG Project Demo](https://drive.google.com/drive/folders/1cXsXRG9KKBr2b7blT94wPSydSLUXLL6J?usp=sharing)**

**GitHub Repository:**  
[CharithPulaganti/QRNG](https://github.com/CharithPulaganti/QRNG)

---

## ⚠️ Current Limitations

The current project is a prototype intended to demonstrate quantum circuit simulation and web-based output presentation.

- Execution is performed using the Qiskit Aer simulator, not physical quantum hardware.
- The prototype does not establish that its output contains physical quantum entropy.
- Statistical randomness tests have not been integrated and validated end-to-end.
- Cryptographic security and suitability for production key generation have not been established.
- Further evaluation is required before using the output in security-critical applications.

---

## 🔮 Future Enhancements

The following improvements are planned for future development:

- Integration of statistical randomness tests.
- Frequency, runs, chi-square, and entropy evaluation.
- Randomness test results and visualization dashboard.
- Configurable bit lengths and generation parameters.
- Comparison with conventional pseudorandom number generators.
- Execution on physical quantum hardware.
- Performance evaluation and scalability improvements.
- Further cryptographic security analysis.

---

## 👨‍💻 Contributors

**SKY HIGH CODERS**

**Project Lead & Developer:**  
Charith Pulaganti

**Project Guide:**  
Dr. Mooramreddy Sreedevi

Sri Venkateswara University College of Commerce, Management and Computer Science  
Tirupati, Andhra Pradesh, India

---

## 📜 Acknowledgements

- IBM Quantum and the Qiskit development community for quantum computing tools and resources.
- The FastAPI and React communities for backend and frontend development resources.
- Our project guide and institution for their guidance and support.

---

<p align="center">
  <strong>⚛️ Exploring the possibilities of quantum computing through practical implementation.</strong>
  <br />
  <sub>Built by CHARITH PULAGANTI</sub>
</p>
