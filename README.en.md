
<div align="right">

🌐[🇫🇷 Français](README.md) | [🇬🇧 English](README.en.md)

</div>

<div align="center">
    

# HelpDesk AI

**Intelligent ticket management and customer support platform**


![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![AI](https://img.shields.io/badge/AI-RAG%20%26%20Machine%20Learning-8B5CF6)

## Overview

HelpDesk AI is a multi-organization customer support platform that combines ticket management, Machine Learning, and generative artificial intelligence to assist agents in handling customer requests.

The application enables organizations to centralize their document-based knowledge, automatically classify tickets, and generate contextualized response suggestions based on their own documents.

Unlike a fully autonomous chatbot, HelpDesk AI follows a **Human-in-the-Loop** approach: the human agent retains final control over the responses suggested by artificial intelligence.

## Project objectives

- Centralize and organize customer support requests.
- Reduce the time spent analyzing tickets.
- Automate request classification.
- Leverage organizations' document-based knowledge.
- Generate contextualized response suggestions.
- Ensure traceability of sources and human decisions.
- Guarantee data isolation between organizations.

## Main features

### User and organization management

- Secure authentication using JWT.
- Role and permission management.
- Organization creation requests.
- Administrative approval of requests.
- Secure member invitations and registration.
- Organization membership management.
- Controlled account deactivation and reactivation.
- Email notifications.

### Free and Pro subscriptions

| Limit | Free | Pro |
| --- | ---: | ---: |
| Fictional monthly price | 0 MAD | 99 MAD |
| Tickets per month (UTC) | 200 | 10,000 |
| Operational documents | 20 | 500 |
| Owner | 1 | 1 |
| Operational admins | 1 | 5 |
| Operational agents | 1 | 20 |
| Classification, RAG, and assisted answers | Included | Included |
| Dashboard capacity | Standard | Advanced |

All organizations start with the Free plan. Pro payment is an academic simulation. Renewal is manual, and excess resources may be suspended at the end of the subscription period. The maintenance configuration and checks are documented in the [Phase 11 report](docs/mission-5-abonnements.md).

### Ticket management

- Ticket creation and viewing.
- Ticket assignment to agents.
- Category, priority, and status management.
- Request processing tracking.
- Recording of final responses.
- Ticket isolation between organizations.

### Knowledge base and RAG

- Importing PDF and Markdown documents.
- Automatic text content extraction.
- Document splitting into chunks.
- Multilingual embedding generation with MiniLM.
- Vector storage using PostgreSQL and pgvector.
- Document search based on cosine similarity.
- Identification of relevant passages.
- Preservation of document references.
- Asynchronous indexing with Redis and RQ.

### Automatic classification

- Ticket category prediction.
- Customer intent identification.
- Urgency level estimation.
- Automatic language detection.
- Training on the Bitext Customer Support dataset.
- Use of Machine Learning models.
- Retention of corrections made by agents.

### AI-assisted response generation

- Use of a local language model through Ollama.
- Response generation based on document passages.
- Structural validation of generated outputs.
- Verification of source references.
- Abstention mechanism.
- Acceptance, correction, or rejection of suggestions.
- Preservation of response and validation history.

## Functional architecture

```mermaid
flowchart TD
    A[Ticket creation] --> B[FastAPI API]
    B --> C[PostgreSQL]
    B --> D[Redis / RQ]
    D --> E[Automatic classification]
    E --> F[Document retrieval]
    F --> G[MiniLM and pgvector]
    G --> H[Document context]
    H --> I[Ollama - Qwen2.5]
    I --> J[Suggested response]
    J --> K{Human validation}
    K -->|Accept| L[Final response]
    K -->|Edit| L
    K -->|Reject| M[Manual response or new suggestion]
    L --> C
```

This diagram represents the target workflow of the intelligent ticket-processing pipeline.

## Technical architecture

The backend is based on a layered architecture that separates responsibilities and makes maintenance easier.

| Layer | Responsibility |
|---|---|
| Controllers | Expose REST endpoints |
| Services | Handle business logic |
| Repositories | Access data |
| Models | SQLAlchemy ORM models |
| Schemas | Validate and serialize data |
| Core | Configuration and security |
| AI | Retrieval, classification, and generation |
| Database | Connection and session management |
| Workers | Asynchronous processing |

## Technologies used

| Area | Technologies |
|---|---|
| Language | Python 3.13 |
| Backend | FastAPI, Uvicorn |
| Database | PostgreSQL 16 |
| ORM | SQLAlchemy |
| Migrations | Alembic |
| Validation | Pydantic |
| Authentication | JWT, Argon2 |
| Machine Learning | Scikit-learn, Pandas, NumPy |
| Classification | TF-IDF, Linear SVM, Multinomial Naive Bayes |
| Embeddings | Sentence Transformers, MiniLM |
| Vector search | pgvector |
| Generative AI | Ollama, Qwen2.5:1.5b |
| Asynchronous processing | Redis, RQ |
| Document extraction | pypdf |
| Development email service | Mailpit |
| Testing | Pytest, HTTPX |
| Containerization | Docker, Docker Compose |
| Version control | Git, GitHub |

</div>

## Project structure

```text
HelpDesk-IA/
├── alembic/
│   └── versions/
├── app/
│   ├── ai/
│   │   ├── classification/
│   │   ├── generation/
│   │   └── retrieval/
│   ├── controllers/
│   ├── core/
│   ├── models/
│   ├── repositories/
│   ├── schemas/
│   ├── services/
│   ├── database.py
│   └── main.py
├── data/
├── docs/
├── evaluation/
├── scripts/
├── tests/
├── .env.example
├── .gitignore
├── alembic.ini
├── compose.yaml
├── compose.knowledge.yaml
├── compose.test.yaml
├── Dockerfile.knowledge
├── requirements.txt
├── requirements-ai.txt
└── README.md
```

<div align="center">

## Installation and configuration

### Prerequisites

- Python 3.13
- Git
- Docker Desktop with Docker Compose
- Ollama
- Visual Studio Code (recommended)
- Internet connection for the initial download of dependencies and models

### 1. Clone the repository

```powershell
git clone https://github.com/SafaaM1234/HelpDesk-Ai.git
cd HelpDesk-Ai
```

### 2. Create a virtual environment

```powershell
py -3.13 -m venv .venv
```

### 3. Activate the virtual environment

On Windows:

```powershell
.\.venv\Scripts\Activate.ps1
```

On Linux or macOS:

```bash
source .venv/bin/activate
```

### 4. Install dependencies

```powershell
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Install PyTorch for CPU execution:

```powershell
python -m pip install torch --index-url https://download.pytorch.org/whl/cpu
```

Install the artificial intelligence dependencies:

```powershell
python -m pip install -r requirements-ai.txt
```

Verify the installation:

```powershell
python -m pip check
```

### 5. Configure environment variables

Create the local configuration file:

```powershell
Copy-Item .env.example .env
```

Set the required parameters in `.env`:

- PostgreSQL connection.
- Authentication configuration.
- SMTP configuration.
- Redis connection.
- Artificial intelligence model paths.
- Ollama configuration.

The `.env` file contains sensitive information and must never be published on GitHub.

### 6. Download the artificial intelligence models

Download the MiniLM embedding model:

```powershell
python -m scripts.download_minilm
```

Download the Bitext dataset:

```powershell
python -m scripts.download_bitext
```

Train the classification models:

```powershell
python -m scripts.train_classifiers
```

Download the generative model with Ollama:

```powershell
ollama pull qwen2.5:1.5b
```

Check its availability:

```powershell
ollama list
```

Downloaded models, large datasets, and private documents are not versioned in the Git repository.

### 7. Start Docker services

```powershell
docker compose -f compose.yaml -f compose.knowledge.yaml up -d --build
```

Check their status:

```powershell
docker compose -f compose.yaml -f compose.knowledge.yaml ps
```

| Service | Local port | Purpose |
|---|---:|---|
| PostgreSQL | 5432 | Data storage |
| Redis | 6379 | Asynchronous task queues |
| Mailpit SMTP | 1025 | Development emails |
| Mailpit Web | 8025 | Email viewing |
| Ollama | 11434 | Local generation |
| FastAPI | 8000 | REST API |

Ollama runs on the host machine, not inside the project's Docker containers.

### 8. Apply database migrations

```powershell
python -m alembic upgrade head
```

Check the current revision:

```powershell
python -m alembic current
```

For an existing installation, back up the database before applying any new migration.

### 9. Run the application

```powershell
python -m uvicorn app.main:app --reload
```

## Application access

| Interface | Address |
|---|---|
| Main API | http://127.0.0.1:8000 |
| Swagger documentation | http://127.0.0.1:8000/docs |
| ReDoc documentation | http://127.0.0.1:8000/redoc |
| Health check | http://127.0.0.1:8000/health |
| Mailpit interface | http://127.0.0.1:8025 |

## Artificial intelligence

HelpDesk AI combines three complementary approaches.

### Machine Learning

Supervised models use ticket text data to predict ticket categories and customer intent.

Training is based on the Bitext Customer Support dataset and TF-IDF text representations.

### Retrieval-Augmented Generation (RAG)

Document retrieval finds relevant chunks from the organization's knowledge base.

These chunks provide the context sent to the generative model.

### Large Language Model (LLM)

Qwen2.5:1.5b runs locally through Ollama to generate structured response suggestions.

This approach reduces reliance on external artificial intelligence services and keeps document processing local.

Generated suggestions remain subject to human validation.

## Experimental evaluation

### Document retrieval

Results obtained on a set of 40 evaluation questions:

| Metric | MiniLM | TF-IDF |
|---|---:|---:|
| Hit@1 | 45% | 60% |
| Hit@3 | 47.5% | 72.5% |
| Hit@5 | 47.5% | 75% |
| MRR@5 | 0.4625 | 0.66875 |

The TF-IDF baseline currently outperforms MiniLM on the experimental corpus. Improving semantic search remains an area for future work.

### Automatic classification

The classification models were trained and evaluated on the Bitext dataset.

Detailed metrics and charts are available in the `evaluation/` directory.

### Assisted generation

Results obtained with Qwen2.5:1.5b and the `helpdesk-rag-v2` prompt:

| Indicator | Result |
|---|---:|
| Evaluated scenarios | 8 |
| Valid JSON outputs | 8/8 |
| Satisfactory results | 3/8 |
| Partially satisfactory results | 3/8 |
| Unsatisfactory results | 2/8 |
| Technical errors | 0 |

This evaluation demonstrates the technical feasibility of local generation, but does not guarantee the general reliability of the responses.

## Testing and software quality

Targeted checks performed during the four missions produced the following results:

| Module | Successful tests |
|---|---:|
| Registration and security | 86 |
| Document retrieval | 10 |
| Automatic classification | 8 |
| Assisted generation | 4 |
| Total | 108 |

### Targeted tests for AI components

```powershell
python -m pytest -q tests/test_knowledge_extraction.py tests/test_knowledge_indexing.py
python -m pytest -q tests/test_ticket_classification.py
python -m pytest -q tests/test_ticket_answers.py
```

### Experimental evaluations

```powershell
python -m scripts.evaluate_retrieval
python -m scripts.evaluate_generation
```

### Integration tests

The `compose.test.yaml` file is intended for the future setup of an isolated PostgreSQL environment.

Concurrency tests and the full test suite requiring PostgreSQL must not be run against the main database without an appropriate test configuration.

The 108 successful tests correspond to targeted checks, not to a complete execution of the test suite.

## Security and privacy

The project includes several protection mechanisms:

- JWT authentication.
- Secure password hashing.
- Role-based access control.
- Data isolation between organizations.
- Validation of incoming data.
- Secure invitation management.
- Protection of sensitive information in `.env`.
- Private storage of imported documents.
- Verification of document references.
- Human validation of generated suggestions.

These mechanisms provide an initial security foundation. A full audit is still required before any production deployment.

## Technical documentation

| Document | Description |
|---|---|
| [Mission 1 — Registration and security](docs/mission-1-inscription.md) | Accounts, organizations, and invitations |
| [Mission 2 — Document retrieval](docs/mission-2-recherche.md) | Knowledge base and RAG |
| [Mission 3 — Classification](docs/mission-3-classification.md) | Machine Learning models |
| [Mission 4 — Response generation](docs/mission-4-reponses.md) | Ollama and human validation |
| [Mission 5 — Free and Pro subscriptions](docs/mission-5-abonnements.md) | Simulated payments, quotas, deadlines, and notifications |
| [Technical integration](docs/integration-phases-7-10.md) | Architecture, results, and limitations |

## Project progress

| Phase | Feature | Status |
|---|---|---|
| 1 to 6 | Backend foundations | Implemented |
| 7 | Registration and security | Implemented |
| 8 | Knowledge base and RAG | Implemented |
| 9 | Automatic classification | Implemented |
| 10 | Assisted response generation | Implemented |
| 11 | Free and Pro subscriptions | Backend implemented; PostgreSQL and Mailpit validation still to be completed |
| 12 | Frontend and user interfaces | Upcoming |
| 13 | Testing, security, and quality | Upcoming |
| 14 | Documentation and final deliverable | Upcoming |

Full end-to-end validation of the backend is still pending.

## Current limitations

- Category and intent classification is primarily suited to English-language requests.
- Semantic search requires further optimization.
- Ambiguities and contradictions in documents are not always detected correctly.
- Generated responses may be incomplete or insufficiently grounded in sources.
- Concurrency tests and the integrated demonstration are not yet finalized.
- Frontend interfaces remain future work.

## Future improvements

- Develop a modern user interface.
- Create dashboards adapted to different roles.
- Improve document retrieval performance.
- Strengthen multilingual classification.
- Compare different language models.
- Optimize security and performance.
- Prepare the application for deployment.

## Development team

| Member |
|---|
| Marwa Maqsoudi |
| Safaa Mounkid |
| Hafssa Bouam |

## Academic context

**Institution:** ENSAM Casablanca — Hassan II University of Casablanca

**Program:** Master's in Immersive Technologies

**Course:** Advanced Python Programming

**Academic year:** 2026–2027

---

HelpDesk AI — An intelligent, collaborative, and responsible approach to customer support.
