<div align="center">

<img src="logo.png" alt="Internationnella School logo" width="220" />

# Internationnella School — AI Agent System

**Student Performance Analysis with Contextual News and Local AI**

**May 2025 – June 2025** · Academic Project

**Developed by Amar Masalkhi Farshoukh**

</div>

## Overview

Internationnella School is a completed academic web application that combines student exam results with news published around the exam date. It uses a locally hosted **Phi-3** language model to generate brief contextual commentary that may help educators interpret student performance. The project demonstrates an end-to-end workflow across data preparation, API integration, a browser dashboard, and local AI inference.

> **Scope:** The generated commentary provides context only. It does not establish that external events caused an individual student's grade. This repository documents a 2025 academic prototype, not a production student-information system.

## Features

- **Student lookup:** Retrieve exam date and country from an indexed SQLite database using a student ID.
- **Grade evaluation:** Display grade-based feedback in the web dashboard.
- **Contextual news:** Retrieve English-language news from a seven-day window centered on the exam date using NewsAPI.
- **AI-assisted analysis:** For grades below 16/20, pass relevant news summaries to a local Phi-3 model through Ollama.
- **Streaming chatbot:** Interact with a Phi-3-powered assistant through the browser interface.
- **Data preparation:** Process CSV files in chunks, add demonstration exam dates, and import records into SQLite.
- **Demo login:** Separate Flask authentication endpoints for the original academic demonstration.

## Technology Stack

| Area            | Technologies                  |
| --------------- | ----------------------------- |
| Backend         | Python, Flask, REST APIs      |
| Data processing | pandas, NumPy                 |
| Database        | SQLite                        |
| AI              | Phi-3 (`phi3:mini`), Ollama   |
| External data   | NewsAPI                       |
| Frontend        | HTML, CSS, JavaScript         |
| Deployment      | Docker, Docker Compose, Nginx |

## How It Works

```text
Student ID entered in dashboard
              |
              v
      Student record lookup
       (CSV / SQLite)
              |
              v
       Grade evaluation
              |
       Grade below 16/20?
              |
             Yes
              v
 NewsAPI: news around exam date
              |
              v
   Local Phi-3 via Ollama
              |
              v
  Contextual analysis displayed
```

The chatbot is a separate interactive feature that streams responses from the locally hosted model.

## Demonstration

The original demonstration shows the login page, student result evaluation, and the AI assistant.

[▶ Watch the original project demonstration](media/demo.mp4)

The recording demonstrates the login interface, student grade evaluation, contextual analysis, and Phi-3 chatbot. The student records used in this academic demonstration were described as anonymized in the project report.

## Project Files

| File                               | Role                                           |
| ---------------------------------- | ---------------------------------------------- |
| `app.py`                           | Student lookup, analysis, and chatbot API      |
| `student_pipeline.py`              | CSV lookup, news retrieval, and Phi-3 analysis |
| `login_backend.py`                 | Demo authentication endpoints                  |
| `csv_to_sqlite.py`                 | Chunked CSV-to-SQLite importer                 |
| `updatedata.py`                    | Demonstration exam-date generation             |
| `index.html`                       | Login interface                                |
| `main.html`                        | Student evaluation dashboard and chatbot       |
| `Dockerfile`, `docker-compose.yml` | Container configuration                        |

## Running the Local Demo

1. Install Docker with Docker Compose and Ollama.
2. Download the local model: `ollama pull phi3:mini`.
3. Copy `.env.example` to `.env` and fill in the required local configuration. Never commit `.env`.
4. Supply a **synthetic or anonymized** student CSV and SQLite database in the locally configured data directory.
5. Start the containers with `docker compose up --build`.
6. Open `http://localhost:8080`.

The original project depends on a locally available dataset, a running Ollama service, and a valid NewsAPI key. These are intentionally not included in the repository.

## Privacy and Security

This public portfolio version does not include the original student dataset, API credentials, or private account information. The academic report describes the student records as anonymized. The original academic prototype is intended for local demonstration, not public deployment with real student information.

## Author

**Amar Masalkhi Farshoukh**  
Computer & Telecommunications Engineering · AI & Data Engineering
