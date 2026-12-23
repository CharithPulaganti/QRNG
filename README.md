QRNG — Quantum Random Number Generator
A web-based QRNG prototype that demonstrates quantum-circuit-based bit generation through a React dashboard and a FastAPI backend. The backend uses Qiskit and Qiskit Aer when available, and includes a Python secrets fallback so the API can still respond when the quantum dependencies are unavailable.

The project currently provides:
- Quantum-circuit construction using a single-qubit Hadamard gate followed by measurement.
- A FastAPI backend for bit generation, extraction, key generation, reports, and file downloads.
- A React/Vite dashboard for generating and viewing bit sequences.
- Von Neumann and SHA-256-based post-processing functions.
- Statistical test functions for selected properties of a bit sequence.
- TXT and BIN download endpoints.
Implementation and security note: This is a simulator-based software prototype, not a physical quantum random number generator. It has not been validated as a cryptographically secure entropy source. The generator implementation currently obtains measurement counts from Qiskit Aer and then constructs the returned ordered bit sequence using Python's secrets module, using the observed simulator proportion. Therefore, the returned sequence is not the original ordered per-shot measurement memory from Aer. Do not describe it as direct physical quantum entropy or as a production-ready cryptographic key source.

1. Project objective
The project explores how a quantum-circuit workflow can be exposed through a web application. A user can request a bit sequence from the React interface; the FastAPI backend invokes the generation module, which attempts to use Qiskit Aer and returns the resulting bit string and generation metadata.

The current confirmed scope is software-based generation and web presentation. Statistical evaluation functions and extraction routines exist in the source code, but some frontend/backend integration details still need alignment before the complete workflow can be described as fully integrated.
2. Technology stack
Technology	Role
Python	Backend implementation
Qiskit	Quantum circuit construction and transpilation
Qiskit Aer	Local quantum-circuit simulation
FastAPI	REST API backend
Pydantic	API request validation
React	User interface
Vite	Frontend development server and build tool
Axios / Fetch	Frontend API communication
Recharts	Charts in the dashboard and report interface
NumPy / SciPy	Numerical operations used by statistical tests


3. Architecture
User
  |
  v
React + Vite frontend
  |
  | HTTP requests (/api/...)
  v
FastAPI backend
  |
  +--> Bit generation router
  |       |
  |       v
  |    QRNG generator
  |       |
  |       +--> Qiskit / Qiskit Aer simulator, when available
  |       |
  |       +--> Python secrets fallback, when Qiskit is unavailable
  |
  +--> Extraction router --> Von Neumann / SHA-256 functions
  |
  +--> Key router --------> generation + SHA-256 processing
  |
  +--> Report router -----> statistical test functions
  |
  +--> Download router ---> TXT / BIN file storage
  |
  v
JSON response or downloadable file
  |
  v
React dashboard
Frontend
The frontend/ directory contains the React application. The main dashboard allows a user to:
- Choose a bit count.
- Request bit generation.
- Select an extraction option.
- View the generated-bit frequency trend.
- Request extracted output.
- Request a key through the backend API.
- Download raw or processed bit files.
- View a randomness report section.
The report component currently submits a fixed sample bit string when its Run Tests button is used. It is not currently connected to the latest bit sequence generated in the main dashboard.
Backend
The backend/ directory contains the FastAPI application and supporting modules:
- app.py creates the FastAPI application and registers routers.
- routers/ defines the API endpoints.
- qrng/generator.py implements generation and fallback handling.
- qrng/extractor.py contains the extraction functions.
- qrng/tests.py contains the statistical test functions.
- storage.py writes downloaded bit sequences to the output directory.
4. Quantum-circuit generation
The circuit implemented in backend/qrng/generator.py creates one qubit and one classical bit:
1. Prepare the qubit in the \(|0\rangle\) state.
2. Apply a Hadamard gate (H) to place the qubit into an equal superposition in the ideal circuit model.
3. Measure the qubit into the classical bit.
4. Execute the circuit using the Qiskit Aer simulator.
Conceptually:
|0> ---- H ---- Measure ---- classical bit
For an ideal Hadamard operation followed by measurement, the expected probabilities are:
- \(P(0) = 0.5\)
- \(P(1) = 0.5\)
These are theoretical probabilities for the ideal circuit model. A finite simulation run can produce a distribution that differs from exactly 50/50.
Important detail about the current generator
The current generator.py obtains measurement counts from Aer. Counts provide the number of zero and one outcomes, but not the original order of individual shots. The code then uses Python secrets to construct an ordered bit string based on the observed one-frequency. Consequently, the returned sequence is a simulator-informed, PRNG-constructed sequence rather than the raw ordered measurement memory from Aer.

When Qiskit is unavailable, the generator instead creates the sequence directly using Python secrets and sets quantum to false with a warning note.

For a future implementation that returns the actual ordered simulator shots, configure Aer to retain shot memory and retrieve the individual measurement outcomes rather than reconstructing a sequence from counts.
5. Post-processing functions
The source contains two functions in backend/qrng/extractor.py.
Von Neumann extractor
The function processes input bits in non-overlapping pairs:
Input pair	Output
01	0
10	1
00	Discard
11	Discard


This method can remove certain forms of bias under assumptions such as independent input bits and a stable probability distribution. It does not by itself establish that the output is cryptographically secure.
SHA-256-based processing
The SHA-256 function converts input bit blocks to bytes, hashes each block, and concatenates the 256-bit digests. SHA-256 is a cryptographic hash function; hashing alone does not prove that the input contains sufficient entropy or that the output is a formally secure randomness extraction.

Integration note: The extraction API checks for the method name von_neumann. The current dashboard sends vn for its Von Neumann selection. These names do not match, so the dashboard's vn selection currently falls through to the SHA-256 branch. Align the method names before claiming that both extraction choices work end-to-end from the dashboard.
6. Key-generation endpoint
The backend includes a /api/key endpoint. It requests generated bits, applies the SHA-256 processing function, takes the requested number of bits, and returns:
- Key length.
- Hexadecimal representation.
- A shortened SHA-256 checksum.
- Generation metadata, including the quantum/fallback flag and note.
The endpoint's query parameter is named length in the backend. The frontend currently sends len; FastAPI therefore uses the backend default length of 256. Use length for explicit requests.

The presence of this endpoint does not establish that its output is suitable for production cryptography. Entropy-source assessment, conditioning analysis, key-management controls, and security testing would be required.
7. Statistical test functions
The backend source contains the following test functions in backend/qrng/tests.py:
Test	Purpose
Monobit / Frequency	Examines the overall balance of zeros and ones
Runs	Examines the number of uninterrupted runs of equal bits
Block Frequency	Examines the proportion of ones in fixed-size blocks
Serial	Examines the frequency of two-bit patterns
Approximate Entropy	Examines the frequency of patterns of length \(m\) and \(m+1\)
Autocorrelation	Examines correlations between bits separated by selected lags


The tests return statistics and, where implemented, p-values and pass flags. The code uses a 0.01 p-value threshold for several tests. A pass result means that the particular test did not reject its null hypothesis at that threshold; it does not prove that the sequence is random.

These implementations are a selected set of project-level tests. They should not be described as a complete NIST SP 800-22 test suite or as NIST certification.
Current report integration limitations
- The report API returns a top-level object containing n, frequency_test, runs_test, block_frequency, serial_test, entropy, and autocorrelation.
- The PValueTable component expects a different response shape (report.tests and report.all_pass). The current API response and table component therefore need to be reconciled.
- The standalone RandomnessReport component submits a hard-coded example bit string rather than the newly generated dashboard sequence.
- The displayed report should not be presented as a live evaluation of generated output until these connections and response fields are aligned.
8. API reference
The FastAPI application registers these routes under /api, except for the root and health routes.
Method	Endpoint	Purpose
GET	/	Backend welcome response and documentation path
GET	/api/health	Health check
GET	/api/bits?n=100000	Generate a bit sequence
POST	/api/extract	Apply an extraction function
GET	/api/key?length=256&method=sha256	Generate and return a key representation
POST	/api/report	Run the statistical test functions on supplied bits
GET	/api/download/raw/txt?n=1024	Download raw bits as TXT
GET	/api/download/final/txt?n=1024&method=sha256	Download processed bits as TXT
GET	/api/download/final/bin?n=1024&method=sha256	Download processed bits as BIN


Example requests
Generate bits:
GET /api/bits?n=1000
The response includes bits, count, quantum, and note when applicable.

Apply SHA-256 processing:
{
  "bits": "010101101001",
  "method": "sha256"
}
Apply the Von Neumann extractor through the API:
{
  "bits": "01011010",
  "method": "von_neumann"
}
Run the report:
{
  "bits": "0101011010010101",
  "block_size": 128
}
The report request requires a sufficiently long input for some tests to produce meaningful results. Short inputs may cause tests to return a non-pass result because their minimum input requirements are not met.

Interactive API documentation is available at http://localhost:8000/docs while the backend is running.
9. Installation and local execution
Requirements
- Python 3.11 recommended for the current environment.
- Node.js and npm.
- Qiskit and Qiskit Aer for the simulator path.
Backend setup — Windows PowerShell
cd backend
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
pip install qiskit==2.6.2 qiskit-aer==0.18.2
python -m uvicorn app:app --reload
The current backend/requirements.txt does not list Qiskit or Qiskit Aer, so the explicit installation command above is needed in a fresh environment to enable the simulator path.

Backend URLs:
- API: http://localhost:8000
- Interactive documentation: http://localhost:8000/docs
- Health check: http://localhost:8000/api/health
Frontend setup
Open a second terminal:
cd frontend
npm install
npm run dev
Open http://localhost:5173.

The Vite configuration proxies /api requests to http://localhost:8000.
10. Docker files
The repository contains separate Dockerfiles for the backend and frontend. A docker-compose.yml file is not present in the supplied project folder, so the README does not claim that docker compose up --build is currently supported. The containers would need to be built and run individually, or a Compose configuration must be added.
11. Downloaded output
The download router uses the backend storage module to write generated or processed bit sequences into backend/outputs/ and return them as files.
- TXT output stores the bit string as text.
- BIN output packs the bit string into bytes.
The output folder may contain generated files from previous runs. Treat these files as sensitive if they contain key material; do not commit private generated keys or secrets to a public repository.
12. Current scope and future work
Current source-code capabilities
- Hadamard-and-measure circuit construction with Qiskit Aer integration.
- A Python secrets fallback when Qiskit is unavailable.
- FastAPI endpoints for generation, extraction, key response, reports, and downloads.
- React dashboard for generation controls and output presentation.
- Source implementations of Von Neumann and SHA-256 processing.
- Source implementations of six selected statistical test functions.
Items to complete or validate
1. Return actual ordered Aer shot outcomes instead of reconstructing the sequence from counts.
2. Align the Von Neumann method name between the frontend and backend.
3. Align the report API response schema with the React report components.
4. Connect the report component to the bit sequence generated in the dashboard.
5. Add Qiskit and Qiskit Aer to the backend dependency file for reproducible setup.
6. Validate test implementations with suitable test vectors and larger input sequences.
7. Conduct entropy-source and cryptographic evaluation before making security claims.
8. Consider physical quantum hardware execution as a separate future extension.
13. Responsible claims
This project is a learning, demonstration, and prototype implementation. It demonstrates a quantum-circuit workflow using a simulator and a web application. It does not currently establish:
- Randomness originating from a physical quantum device.
- A certified or formally validated entropy source.
- NIST SP 800-22 certification.
- Production-grade cryptographic key security.
Describe the output as simulator-based or fallback-generated according to the quantum metadata returned by the API.
Repository structure
QRNG_Working/
├── backend/
│   ├── app.py
│   ├── requirements.txt
│   ├── storage.py
│   ├── routers/
│   │   ├── bits.py
│   │   ├── extract.py
│   │   ├── key.py
│   │   ├── report.py
│   │   └── download.py
│   ├── qrng/
│   │   ├── generator.py
│   │   ├── extractor.py
│   │   ├── tests.py
│   │   └── report.py
│   ├── outputs/
│   └── Dockerfile
└── frontend/
    ├── index.html
    ├── package.json
    ├── vite.config.js
    ├── src/
    │   ├── App.jsx
    │   ├── main.jsx
    │   ├── components/
    │   │   ├── Dashboard.jsx
    │   │   ├── PValueTable.jsx
    │   │   ├── RandomnessReport.jsx
    │   │   └── TokenGenerator.jsx
    │   └── services/
    │       └── api.js
    └── Dockerfile
