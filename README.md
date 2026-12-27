# SwiftValet — AI-Powered Valet Parking System

SwiftValet is a valet parking management project that combines a Python backend, a relational database, optical character recognition (OCR), and WhatsApp automation to simplify vehicle registration, parking operations, and driver coordination.

## Features

- **Vehicle registration and tracking:** Manage vehicle records and parking sessions.
- **Parking and driver management:** Support the operational workflow for valet parking.
- **Number plate recognition:** Use EasyOCR and OpenCV to extract vehicle registration numbers from images.
- **OTP verification:** Support authentication and verification workflows.
- **WhatsApp automation:** Handle vehicle-related communication through a WhatsApp bot.
- **AI-assisted workflows:** Integrate Ollama for intelligent automation.
- **REST API integration:** Connect application components through FastAPI.
- **Database management:** Store and retrieve structured vehicle and parking data using PostgreSQL.

## Technology Stack

| Component | Technology |
| --- | --- |
| Backend | Python, FastAPI |
| Database | PostgreSQL |
| Computer vision | OpenCV, EasyOCR |
| Messaging | Node.js, whatsapp-web.js |
| AI automation | Ollama |
| API testing | Postman |

## System Overview

```mermaid
flowchart TD
    A[Vehicle or parking request] --> B[Application / REST API]
    W[WhatsApp interface] --> C[WhatsApp bot]
    C --> B
    B --> D[OCR and image processing]
    B --> E[OTP verification]
    B --> F[(PostgreSQL)]
    B --> G[Ollama AI workflows]
    D --> B
```

The diagram presents the project's conceptual components; individual operations depend on the implemented API routes and bot configuration.

## Repository Structure

```text
swiftvalet1/
├── api/                 # Backend API components
├── wa-bot/              # WhatsApp automation components
├── requirements.txt     # Python dependencies
├── .gitignore           # Git ignore configuration
└── README.md
```

Other files in the repository include image-processing samples and implementation artifacts.

## Getting Started

### Prerequisites

- Python (use a version compatible with the project's dependencies)
- Node.js and npm
- PostgreSQL
- Git
- Ollama (for AI functionality, if enabled)
- A WhatsApp account for testing the messaging workflow

### 1. Clone the repository

```bash
git clone https://github.com/EADALARAMYA31/swiftvalet1.git
cd swiftvalet1
```

### 2. Set up the Python environment

On Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

On macOS or Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 3. Configure PostgreSQL and other services

- Create a local development database, for example `swiftvalet`.
- Configure the database connection using the settings expected by the backend source.
- Initialize any required tables using the project's database setup or migration process.
- Configure the WhatsApp bot's backend API URL to match the port used by FastAPI.
- If AI functionality is enabled, start Ollama and configure the model expected by the implementation.

Keep database passwords, API keys, OTP provider credentials (if used), and WhatsApp session data outside version control. Use local environment variables or an ignored configuration file where supported.

### 4. Run the FastAPI backend

Locate the Python module containing the FastAPI application in the `api/` directory.

For example, **if** `api/main.py` defines `app = FastAPI()`, start the API from the repository root:

```bash
python -m uvicorn api.main:app --reload --port 8001
```

Adjust the module path, application variable, working directory, and port to match the actual backend configuration.

If the default FastAPI documentation is enabled, open:

- API documentation: http://localhost:8001/docs

### 5. Run the WhatsApp bot

In a separate terminal:

```bash
cd wa-bot
npm install
```

Check the available start scripts:

```bash
npm run
```

If a `start` script is configured, run:

```bash
npm start
```

Otherwise, use the entry point specified in the bot's configuration. Complete WhatsApp authentication using the displayed QR code if requested. Use a test account and avoid committing local authentication or session files.

### 6. Test the workflow

Use FastAPI's interactive API documentation or Postman with synthetic test data:

1. Submit a vehicle registration request.
2. Test number plate extraction using a permitted sample image.
3. Verify the OTP workflow where configured.
4. Create and retrieve a parking session.
5. Check database integration and API responses.
6. Test WhatsApp communication with an authorized test account.
7. Validate AI-assisted workflows when Ollama is running.

Exact API routes, environment-variable names, and startup scripts depend on the repository's implementation. Check the corresponding source files before running these commands.

## Development and Testing

The project demonstrates:

- REST API design and backend integration
- Relational database operations
- OCR and image processing
- Messaging service integration
- Functional and integration testing
- API debugging and application workflow automation

## Future Enhancements

- Role-based access control and audit logging
- Real-time parking availability dashboard
- Automated unit and integration tests
- Improved OCR accuracy under varied lighting conditions
- Containerized deployment and CI/CD

## Author

**Eadala Ramya**  
B.Tech, Computer Science and Engineering — ANITS  
[GitHub](https://github.com/EADALARAMYA31) · [LinkedIn](https://www.linkedin.com/in/ramya-eadala-9046b4320) · [LeetCode](https://leetcode.com/u/EADALARAMYA/)

---

This project is shared for learning and portfolio demonstration. Use only authorized test data and protect credentials and personal information.
