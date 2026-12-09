# OpsPilot AI

### AI-Powered IT Incident Diagnosis and Troubleshooting Assistant

OpsPilot AI is a local AI-assisted application designed to help IT teams organise incident information, retrieve relevant troubleshooting knowledge, explore possible technical causes, and plan structured investigation steps.

It combines a locally running Large Language Model (LLM) with Retrieval-Augmented Generation (RAG) to generate evidence-aware incident analysis and support human-led troubleshooting.

## Problem Statement

IT teams often receive incident reports containing incomplete or unstructured information. Understanding possible causes and identifying the next investigation steps can take time.

OpsPilot AI aims to assist technicians by organising incident details, retrieving relevant technical knowledge, and generating structured investigation recommendations.

## Key Features

- Incident submission through a Streamlit interface.
- Initial incident classification based on incident details and affected service.
- AI-generated incident summaries and possible technical causes.
- Local knowledge retrieval using Retrieval-Augmented Generation (RAG).
- Evidence references from troubleshooting documents.
- Structured investigation and troubleshooting recommendations.
- Initial severity based on reported business impact.
- Dashboard with incident statistics and visualisations.
- Incident history with saved analysis records.
- Downloadable Markdown incident reports.
- Local AI inference without a paid external LLM API.
- Human review emphasis before production-changing actions.
- Docker-based application deployment.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Application development |
| Streamlit | User interface |
| Ollama | Local LLM execution |
| Qwen 2.5 3B | Incident analysis |
| ChromaDB | Vector database |
| nomic-embed-text | Text embeddings |
| PyMuPDF | PDF text extraction |
| Pandas | Data handling |
| Plotly | Dashboard visualisations |
| Docker | Application containerisation |
| Git and GitHub | Version control |

## System Architecture

The following infographic illustrates the system architecture, RAG workflow, and Docker deployment setup.

![OpsPilot AI System Architecture](Screenshots/opspilot_architecture.png)

## How It Works

1. **Capture:** A technician enters the incident title, description, affected service, and business impact.
2. **Classify:** Python identifies an initial incident category.
3. **Retrieve:** ChromaDB retrieves relevant troubleshooting information from the local knowledge base.
4. **Analyse:** The local Qwen model generates possible causes and investigation recommendations using the incident details and retrieved context.
5. **Review:** The generated report is presented for qualified human review.
6. **Record:** The analysis is saved in local incident history for later reference.

## Project Structure

```text
OpsPilot-AI/
|
|-- app.py
|-- knowledge_base.py
|-- incident_storage.py
|-- requirements.txt
|-- Dockerfile
|-- .dockerignore
|-- .gitignore
|-- README.md
|
|-- .streamlit/
|   |-- config.toml
|
|-- Screenshots/
|   |-- opspilot_architecture.png
|   |-- 01-dashboard-overview.png
|   |-- 02-dashboard-activity-and-recent-incidents.png
|   |-- 01-new-incident-input.png
|   |-- 02-new-incident-analysis-report.png
|   |-- incident-history.png
|   |-- knowledge_base.png
|   |-- about_project.png
|
|-- data/
|   |-- authentication_troubleshooting_guide.md
|   |-- database_troubleshooting_guide.md
|   |-- incident_troubleshooting_guide.md
```

The ChromaDB database and incident records are stored locally as runtime data and are excluded from version control.

## Installation and Setup

### Prerequisites

- Python 3.11 or compatible version.
- Git.
- Ollama.
- Required Ollama models.

### 1. Clone the Repository

```bash
git clone https://github.com/archasunil1111-jpg/OpsPilot-AI.git
cd OpsPilot-AI
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it on Windows Command Prompt:

```cmd
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Install Ollama

Install Ollama from:

https://ollama.com/

Pull the required models:

```bash
ollama pull qwen2.5:3b
ollama pull nomic-embed-text
```

Ensure Ollama is running before starting the application.

### 5. Prepare the Knowledge Base

```bash
python knowledge_base.py
```

This processes supported Markdown and PDF documents from the local `data/` directory and prepares the ChromaDB collection for retrieval.

### 6. Run the Application

```bash
streamlit run app.py
```

Open the application at:

http://localhost:8501

## Run with Docker

OpsPilot AI can also run inside a Docker container. The Streamlit application runs in Docker, while Ollama runs on the host machine and provides local LLM inference.

### Prerequisites

- Docker Desktop with the WSL 2 backend.
- Ollama installed and running on the host machine.
- Required Ollama models downloaded.
- Python installed for initial knowledge-base preparation.

### 1. Install Ollama Models

```bash
ollama pull qwen2.5:3b
ollama pull nomic-embed-text
```

### 2. Clone the Repository

```bash
git clone https://github.com/archasunil1111-jpg/OpsPilot-AI.git
cd OpsPilot-AI
```

### 3. Prepare the Knowledge Base

Install the Python dependencies:

```bash
pip install -r requirements.txt
```

Initialize the knowledge base:

```bash
python knowledge_base.py
```

Create an empty incident history file if it does not already exist.

On Windows Command Prompt:

```cmd
if not exist incident_history.json echo []>incident_history.json
```

### 4. Build the Docker Image

```bash
docker build -t opspilot-ai .
```

### 5. Run the Container

On Windows Command Prompt:

```cmd
docker run --name opspilot-container -p 8501:8501 -e OLLAMA_HOST=http://host.docker.internal:11434 -v "%cd%\chroma_db:/app/chroma_db" -v "%cd%\incident_history.json:/app/incident_history.json" -v "%cd%\data:/app/data" opspilot-ai
```

Open the application at:

http://localhost:8501

### 6. Stop and Restart the Container

Stop the running container:

```bash
docker stop opspilot-container
```

Start it again:

```bash
docker start opspilot-container
```

To remove the container after stopping it:

```bash
docker rm opspilot-container
```

## Persistent Storage

Docker bind mounts preserve the application's runtime data on the host machine.

| Directory or File | Purpose |
|---|---|
| `chroma_db/` | ChromaDB vector database |
| `incident_history.json` | Saved incident analyses |
| `data/` | Technical knowledge documents |

The data remains on the host machine when the container is stopped or removed.

## Important Docker Notes

- Ollama and its models are not included in the Docker image.
- Ollama must be running on the host machine.
- Docker connects to the host Ollama service through `host.docker.internal`.
- The Docker image contains the application and its Python dependencies.
- The application is accessible locally through port `8501`.
- The Windows Command Prompt command above is intended for Docker Desktop on Windows.

## Streamlit Cloud Demo

The Streamlit Cloud deployment provides access to the application's user interface.

However, the current cloud deployment is not configured with an independently hosted Ollama inference service or a separately hosted ChromaDB knowledge base.

Therefore:

- The hosted link can be used to view the application interface.
- Full AI incident analysis is intended to run using the local setup or Docker environment.
- The hosted deployment should not be considered a fully independent online AI service.

## Current Knowledge Base

The prototype includes three troubleshooting documents:

1. **HTTP 503 Service Unavailable:** Application availability and upstream service troubleshooting.
2. **Database Troubleshooting:** Database connectivity and connection failure investigation.
3. **Authentication Troubleshooting:** Login failures, authentication services, SSO, MFA, and token validation.

## Application Pages

- **Dashboard:** Displays incident statistics, severity distribution, affected services, and recent incident activity.
- **New Incident:** Accepts incident information and generates a structured investigation report.
- **Incident History:** Displays previously saved incident analyses.
- **Knowledge Base:** Provides access to the local troubleshooting documents.
- **About:** Explains the project workflow, technologies, and limitations.

## Project Screenshots

### 1. Dashboard

**Dashboard Overview**

![OpsPilot Dashboard Overview](Screenshots/01-dashboard-overview.png)

**Dashboard Activity and Recent Incidents**

![OpsPilot Dashboard Activity](Screenshots/02-dashboard-activity-and-recent-incidents.png)

### 2. New Incident

**New Incident Input**

![OpsPilot New Incident Input](Screenshots/01-new-incident-input.png)

**Incident Analysis Report**

![OpsPilot Incident Analysis](Screenshots/02-new-incident-analysis-report.png)

### 3. Incident History

![OpsPilot Incident History](Screenshots/incident-history.png)

### 4. Knowledge Base

![OpsPilot Knowledge Base](Screenshots/knowledge_base.png)

### 5. About

![About OpsPilot AI](Screenshots/about_project.png)

## Testing

The prototype has been tested using sample incident scenarios.

### 1. Database Connection Failure

- Database connectivity incident classification.
- Retrieval of database troubleshooting information.
- Generation of possible causes and investigation steps.

### 2. HTTP 503 Service Unavailable

- Application availability incident classification.
- Retrieval of HTTP 503 troubleshooting information.
- Generation of possible causes and investigation recommendations.

### 3. User Authentication Failure

- Authentication and login incident classification.
- Retrieval of authentication troubleshooting information.
- Generation of relevant investigation recommendations.

Docker execution was also tested locally, including AI-generated incident analysis, incident-history persistence, and ChromaDB persistence.

These tests demonstrate the prototype's incident analysis, knowledge retrieval, report generation, and incident history workflow.

## Limitations

- This is a local AI prototype, not a production IT monitoring platform.
- It does not monitor live company infrastructure or real-time server health.
- Its analysis depends on the information supplied by users and the available knowledge documents.
- AI-generated causes are hypotheses, not confirmed root-cause diagnoses.
- It does not automatically execute repairs or modify production systems.
- AI-generated recommendations require qualified technician verification.
- The safety filter is a basic prototype safeguard, not a complete production safety system.
- Model response speed depends on available hardware resources.
- Docker containerisation does not automatically provide public internet hosting.
- The current Streamlit Cloud deployment does not include an independently hosted Ollama inference service.

## Future Improvements

- Support for additional incident categories and technical knowledge sources.
- Improved retrieval relevance and source-level filtering.
- More comprehensive validation and safety controls.
- Automated evaluation of diagnosis quality.
- Integration with authorised IT service management platforms.
- Further deployment and infrastructure improvements.

## Responsible AI and Human Oversight

OpsPilot AI is designed as an incident investigation decision-support assistant.

Its output should not be treated as a confirmed root-cause diagnosis. Technicians must validate evidence, review recommendations, and approve production-changing actions.

---

**Project:** OpsPilot AI  
**Version:** 2.2  
**Type:** Individual AI Project  
**Execution:** Local AI Workspace with Docker Support
