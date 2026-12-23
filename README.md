QRNG — Quantum Random Number Generator
A web-based Quantum Random Number Generator (QRNG) prototype that demonstrates quantum-circuit-based random bit generation using Qiskit and Qiskit Aer, with a FastAPI backend and React frontend.

The project provides a platform for generating random bit sequences, processing outputs, and presenting results through a web dashboard.
Note: The current implementation uses a Qiskit simulator rather than physical quantum hardware. Statistical and cryptographic validation are required before considering the generated outputs suitable for security-critical applications.


1. Project Overview
The main objective of this project is to explore quantum-circuit-based random bit generation through a web application.

Unlike conventional pseudorandom number generators (PRNGs), which use deterministic algorithms, QRNG explores quantum measurement outcomes as a source of randomness.

The system uses Hadamard gates to create quantum superposition and measurement operations to obtain classical binary outcomes. These outcomes are processed by the backend and displayed through the web interface.
2. Technology Stack
Technology	Purpose
Python	Backend programming
Qiskit	Quantum circuit construction
Qiskit Aer	Quantum circuit simulation
FastAPI	Backend API development
React.js	Frontend development
Vite	Frontend development environment
Recharts	Data visualization
NumPy / SciPy	Numerical and statistical operations

3. System Architecture
The QRNG application follows a three-layer architecture.
A. Frontend – React
The frontend provides an interactive dashboard that allows users to:
- Generate random bit sequences.
- Configure generation parameters.
- View generated binary outputs.
- Visualize available generation information.
- Interact with backend services.
B. Backend – FastAPI
The backend manages communication between the frontend and quantum generation module. It handles API requests, coordinates generation operations, processes outputs, and returns responses.
C. Quantum Generation – Qiskit
Qiskit is used to construct quantum circuits, apply Hadamard gates, perform measurements, and execute circuits using the Qiskit Aer simulator.
System Workflow
       User
        |
        v
 React Frontend
        |
        v
  FastAPI Backend
        |
        v
 Qiskit Quantum Circuit
        |
        v
    Hadamard Gate
        |
        v
     Measurement
        |
        v
 Qiskit Aer Simulator
        |
        v
 Generated Bit Sequence
        |
        v
   React Dashboard


4. Quantum Circuit Generation
The system uses the Hadamard gate and measurement operations to generate binary outcomes.

Hadamard Gate:

The Hadamard gate transforms an initial qubit state into an equal superposition of two computational basis states.
\[
H|0\rangle = \frac{|0\rangle+|1\rangle}{\sqrt{2}}
\]

In the ideal circuit model, the measurement probabilities are:
- Probability of 0 = 50%.
- Probability of 1 = 50%.
Measurement:

The measurement operation converts the quantum state into a classical binary outcome (0 or 1). Multiple outcomes are combined to form a random bit sequence.

The quantum circuits are executed using Qiskit Aer, providing a simulation-based demonstration without requiring physical quantum hardware.
5. Randomness Extraction Methods
The backend contains two post-processing methods.
A. Von Neumann Extractor
The Von Neumann method processes binary sequences in pairs to remove certain types of statistical bias.
Input	Output
00	Discard
11	Discard
01	0
10	1

This method relies on assumptions about the input bits, including independence and consistent probabilities.
B. SHA-256 Processing
SHA-256 is a cryptographic hash function that converts input data into a fixed-length 256-bit digest.

It can be used to process generated binary data into a fixed-length hash output. However, hashing alone does not establish sufficient entropy or guarantee cryptographic security.
6. Statistical Randomness Evaluation
The backend contains implementations of selected statistical tests for examining different properties of binary sequences.
Test	Purpose
Monobit Test	Examines the balance between zeros and ones.
Runs Test	Examines consecutive sequences of identical bits.
Block Frequency Test	Evaluates the frequency distribution within blocks.
Serial Test	Examines the frequency of binary patterns.
Approximate Entropy	Evaluates the occurrence of repeated patterns.
Autocorrelation Test	Examines relationships between bits at different positions.

These tests are inspired by selected methods from NIST SP 800-22. They do not constitute a complete NIST test suite or certification.

Current status: Statistical testing and integrated result visualization require further integration and validation. No experimentally validated randomness or cryptographic security claims are made.
7. Key Generation and Processing
The backend includes an API for generating key outputs using SHA-256-based processing.

The documented functionality includes:
- Configurable key length.
- Binary and hexadecimal representations.
- SHA-256 processing.
- Checksum generation.
The generated outputs should not be considered production-ready cryptographic keys without appropriate entropy assessment and security validation.
8. API Endpoints
The FastAPI backend provides the following endpoints:
Method	Endpoint	Description
GET	/api/health	Checks backend availability.
GET	/api/bits	Generates random bit sequences.
POST	/api/extract	Processes binary sequences.
GET	/api/key	Generates key outputs.
POST	/api/report	Executes statistical test functions.
GET	/api/download/raw/txt	Downloads raw binary output.
GET	/api/download/final/txt	Downloads processed output as TXT.
GET	/api/download/final/bin	Downloads processed output as BIN.

Interactive API documentation is available through:

http://localhost:8000/docs
9. Installation and Execution
Backend Setup
Open PowerShell:
cd backend


Create a virtual environment:
py -3.11 -m venv .venv


Activate it:
.\.venv\Scripts\Activate.ps1


Install dependencies:
python -m pip install --upgrade pip
pip install -r requirements.txt
pip install qiskit==2.6.2 qiskit-aer==0.18.2


Start the backend:
python -m uvicorn app:app --reload


Backend URL:

http://localhost:8000
Frontend Setup
Open another terminal:
cd frontend


Install dependencies:
npm install


Start the frontend:
npm run dev


Open the application:

http://localhost:5173
10. Security Considerations
The project explores quantum-circuit-based random bit generation and selected post-processing techniques.

Important considerations include:
- Simulator-generated outputs are not direct physical quantum entropy.
- Statistical randomness does not automatically establish cryptographic security.
- SHA-256 processing does not independently guarantee randomness.
- Entropy assessment is necessary before using generated outputs for cryptographic applications.
- Generated key material should be handled securely and should not be exposed through application logs.
11. Current Implementation and Future Enhancements
Current Implementation
- Quantum circuit construction using Qiskit.
- Hadamard gate and measurement operations.
- Qiskit Aer simulator execution.
- FastAPI backend integration.
- React-based web dashboard.
- Random bit generation and output presentation.
- Backend source implementations for extraction and statistical testing.
Future Enhancements
1. Integrate and validate statistical randomness testing within the dashboard.
2. Display statistical results, p-values, and evaluation reports.
3. Improve extraction methods and evaluate their effectiveness.
4. Compare QRNG outputs with conventional PRNG outputs.
5. Evaluate entropy and cryptographic suitability.
6. Explore execution using physical quantum hardware.
7. Improve scalability and generation performance.
12. Conclusion
The Quantum Random Number Generator project demonstrates the integration of quantum-circuit-based bit generation with modern web technologies. By combining Qiskit, FastAPI, and React, the prototype provides an accessible platform for generating and presenting binary sequences through quantum circuit simulation.

The project establishes a foundation for further research into quantum-based random number generation, statistical evaluation, and potential applications in cybersecurity and other computing domains.
