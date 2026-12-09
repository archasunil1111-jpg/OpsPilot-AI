# OpsPilot AI

### AI-Powered IT Incident Diagnosis and Troubleshooting Assistant

OpsPilot AI is a local AI-assisted application designed to help IT teams investigate technical incidents more efficiently. It organises incident information, retrieves relevant troubleshooting knowledge, identifies possible technical causes, and generates structured investigation guidance.

The application combines Retrieval-Augmented Generation (RAG) with a locally running Large Language Model (LLM) to generate context-aware troubleshooting suggestions based on available knowledge-base documents.

It is designed to support IT technicians during incident investigation, not replace human decision-making.

---

## Project Overview

- **Project:** OpsPilot AI
- **Version:** 2.2
- **Type:** Individual AI Project
- **Category:** Generative AI / IT Operations
- **Execution:** Local AI Workspace
- **Interface:** Streamlit
- **AI Runtime:** Ollama

## Key Features

- **AI-Powered Incident Analysis:** Analyses incident descriptions and generates structured troubleshooting guidance.
- **Retrieval-Augmented Generation (RAG):** Retrieves relevant information from the local knowledge base before generating a response.
- **Local LLM Integration:** Uses Ollama to run the language model locally.
- **Semantic Search:** Uses vector embeddings to identify relevant troubleshooting documents.
- **Incident Management:** Allows users to create and review incident records.
- **Incident History:** Stores previous investigations for later reference.
- **Knowledge Base Management:** Processes troubleshooting documents and makes their content available for retrieval.
- **Human Review:** Keeps troubleshooting recommendations subject to human verification.
- **Docker Support:** Packages and runs the application inside a Docker container.

---

## System Architecture

![OpsPilot AI System Architecture](Screenshots/opspilot_architecture.png.png)

### Architecture Components

| Component | Purpose |
|---|---|
| Streamlit | Interactive user interface |
| Python | Application logic and processing |
| Ollama | Local language model runtime |
| Qwen 2.5 3B | AI-assisted incident analysis |
| ChromaDB | Vector database for document retrieval |
| nomic-embed-text | Text embedding generation |
| RAG Pipeline | Retrieves relevant knowledge for AI responses |
| Docker | Application containerization |

### Application Workflow

1. The user enters an incident title, description, affected service, and business impact.
2. The application processes the incident information.
3. Relevant knowledge-base content is retrieved through semantic search.
4. Retrieved context is provided to the local language model.
5. Ollama generates structured troubleshooting guidance.
6. The application displays the analysis for human review.
7. Incident information can be retained in the incident history.

---

## Retrieval-Augmented Generation (RAG)

OpsPilot AI uses RAG to provide the language model with relevant troubleshooting information from its knowledge base.

### RAG Workflow

1. **Document Processing:** Troubleshooting documents are loaded and processed.
2. **Text Extraction:** Relevant text is extracted from the documents.
3. **Embedding Generation:** The `nomic-embed-text` model converts text into numerical vector representations.
4. **Vector Storage:** Embeddings are stored in ChromaDB.
5. **Similarity Search:** Relevant document chunks are retrieved based on the incident description.
6. **Contextual Generation:** Retrieved information is passed to the Qwen 2.5 3B model through Ollama.
7. **Response Generation:** The model generates incident analysis using the available context.

### Knowledge Base

The current knowledge base includes troubleshooting information covering:

- HTTP 503 Service Unavailable errors
- Database connection failures
- Authentication failures

The retrieved information helps provide context for incident investigation. AI-generated suggestions still require verification.

---

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Frontend | Streamlit |
| Generative AI | Qwen 2.5 3B |
| Local LLM Runtime | Ollama |
| AI Architecture | Retrieval-Augmented Generation |
| Vector Database | ChromaDB |
| Embeddings | nomic-embed-text |
| Containerization | Docker |
| Data Storage | JSON and ChromaDB |
| Version Control | Git and GitHub |

---

## Application Screenshots

### 1. Dashboard

The dashboard provides an overview of incident activity and application information.

![OpsPilot AI Dashboard](Screenshots/01-Dashboard/REPLACE_WITH_EXACT_DASHBOARD_FILENAME.png)

### 2. New Incident

Users can enter incident details, select the affected service, specify business impact, and initiate AI-assisted investigation.

![OpsPilot AI New Incident](Screenshots/02-New-Incident/REPLACE_WITH_EXACT_NEW_INCIDENT_FILENAME.png)

### 3. Incident History

Displays previously recorded incidents and allows users to review past investigations.

![OpsPilot AI Incident History](Screenshots/03-Incident-History/REPLACE_WITH_EXACT_INCIDENT_HISTORY_FILENAME.png)

### 4. Knowledge Base

Displays the troubleshooting knowledge used by the RAG pipeline.

![OpsPilot AI Knowledge Base](Screenshots/04-Knowledge-Base/REPLACE_WITH_EXACT_KNOWLEDGE_BASE_FILENAME.png)

### 5. About

Provides information about the application and project.

![OpsPilot AI About](Screenshots/05-About/REPLACE_WITH_EXACT_ABOUT_FILENAME.png)

---

## Docker Integration

OpsPilot AI supports Docker-based execution to package the application and its Python dependencies in a consistent environment.

### Dockerfile

The Docker image uses Python 3.11 Slim as its base image.

The Dockerfile:

1. Sets the working directory.
2. Copies the dependency file.
3. Installs the required Python packages.
4. Copies the application files.
5. Exposes Streamlit's application port.
6. Starts the Streamlit application.

### Build the Docker Image

```bash
docker build -t opspilot-ai .
```

### Run the Container

```bash
docker run -d --name opspilot-container -p 8501:8501 opspilot-ai
```

Open the application at:

```text
http://localhost:8501
```

### Ollama Connectivity

The application uses Ollama running on the host machine for local LLM inference.

When running the application inside Docker, the container must be configured to access the host's Ollama service.

For Windows Docker Desktop, the host service can be accessed using:

```text
http://host.docker.internal:11434
```

The Ollama service and required models must be available on the host.

### Persistent Storage

Docker containers have their own filesystem. Application data that needs to survive container recreation should be stored using persistent storage or bind mounts.

OpsPilot AI uses local storage for its ChromaDB data and incident history.

---

## Installation and Setup

### Prerequisites

- Python 3.11
- Git
- Ollama
- Docker Desktop (optional)

### 1. Clone the Repository

```bash
git clone https://github.com/archasunil1111-jpg/OpsPilot-AI.git
```

### 2. Navigate to the Project

```bash
cd OpsPilot-AI
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Environment

Windows:

```bash
venv\Scripts\activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Install and Start Ollama

Download Ollama:

https://ollama.com/

Pull the required language model:

```bash
ollama pull qwen2.5:3b
```

Pull the embedding model:

```bash
ollama pull nomic-embed-text
```

### 7. Run the Application

```bash
streamlit run app.py
```

Open:

```text
http://localhost:8501
```

---

## Project Structure

```text
OpsPilot-AI/
│
├── .streamlit/
│   └── config.toml
│
├── Screenshots/
│   ├── 01-Dashboard/
│   │   └── dashboard screenshot files
│   │
│   ├── 02-New-Incident/
│   │   └── new incident screenshot files
│   │
│   ├── 03-Incident-History/
│   │   └── incident history screenshot files
│   │
│   ├── 04-Knowledge-Base/
│   │   └── knowledge base screenshot files
│   │
│   ├── 05-About/
│   │   └── about screenshot files
│   │
│   └── opspilot_architecture.png.png
│
├── data/
│
├── app.py
├── incident_storage.py
├── knowledge_base.py
│
├── requirements.txt
├── Dockerfile
├── .dockerignore
├── .gitignore
└── README.md
```

Local runtime data, including the ChromaDB database and incident history, is excluded from version control.

---

## Testing and Verification

The application was tested through local execution and Docker-based execution.

Verification included:

- Starting the Streamlit application locally.
- Connecting to the locally running Ollama service.
- Retrieving relevant knowledge-base information.
- Generating AI-assisted incident analysis.
- Creating and reviewing incident records.
- Building the Docker image successfully.
- Running the application inside a Docker container.
- Accessing the containerized application through a browser.
- Verifying communication between the containerized application and host Ollama.

---

## Deployment Notes

The project includes a Streamlit Cloud interface:

https://opspilot-ai-assistant.streamlit.app/

**Important:** The Streamlit Cloud interface does not independently host the local Ollama model or local ChromaDB database. Full AI incident analysis requires the local execution environment and its supporting services to be available.

The complete AI workflow is intended to run locally or through the Docker-based setup with access to the required host services.

---

## Limitations

- AI response time depends on available hardware and the selected language model.
- Local LLM inference can be slower on CPU-only systems.
- Analysis quality depends on incident information and available knowledge-base content.
- The current knowledge base covers a limited set of troubleshooting scenarios.
- AI-generated findings are suggestions and require human verification.
- The Streamlit Cloud interface does not provide an independently hosted Ollama backend.

---

## Future Improvements

- Expand the troubleshooting knowledge base.
- Support additional incident categories and document formats.
- Improve response speed and retrieval quality.
- Add more comprehensive automated tests.
- Improve monitoring and error handling.
- Explore additional local language models.
- Extend incident reporting and investigation capabilities.

---

## Responsible AI

OpsPilot AI is designed as a decision-support tool for IT incident investigation.

It provides evidence-informed troubleshooting suggestions based on retrieved knowledge and available incident details. It does not guarantee that an identified cause is correct and does not replace the judgement of IT professionals.

Human review is required before acting on AI-generated recommendations.

---

## Author

**Archa Sunil**

AI/ML Graduate | Python | Generative AI | Machine Learning

- GitHub: https://github.com/archasunil1111-jpg
- Project Repository: https://github.com/archasunil1111-jpg/OpsPilot-AI

---

*OpsPilot AI: Evidence-led diagnosis. Human-approved resolution.*
