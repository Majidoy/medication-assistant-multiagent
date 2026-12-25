# Medication Assistant — Multi-Agent AI System

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Artificial Intelligence](https://img.shields.io/badge/Artificial_Intelligence-412991?style=for-the-badge)
![YOLOv8](https://img.shields.io/badge/YOLOv8-Computer_Vision-00FFFF?style=for-the-badge)
![Machine Learning](https://img.shields.io/badge/Machine_Learning-F7931E?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

A modular multi-agent artificial intelligence system combining
data engineering, large language models, information retrieval
and computer vision.

Developed as an academic research project at **Hosei University,
Tokyo, Japan — December 2025**.

---

## Overview

The Medication Assistant is an AI research prototype designed
to explore the integration of multiple artificial intelligence
techniques within a unified software architecture.

The system collects pharmaceutical data from a public API,
enriches it using a Large Language Model (LLM), retrieves
relevant information based on textual queries and detects
medication packaging through computer vision.

Each processing task is handled by a dedicated agent,
promoting modularity, maintainability and extensibility.

> **Disclaimer:** This project is intended exclusively for
> academic and research purposes. It is not a medical device
> or a clinical decision-making system.

## Key Features

- Automated pharmaceutical data collection through OpenFDA.
- Data cleaning, normalization and JSON serialization.
- LLM-based semantic data enrichment.
- Information retrieval using TF-IDF and cosine similarity.
- YOLOv8-based medication packaging detection.
- Modular multi-agent software architecture.
- Desktop graphical user interface using Tkinter.
- Schema validation, retry mechanisms and error handling.

## System Architecture

The architecture consists of four specialized agents and
a graphical user interface.

```mermaid
flowchart TD
    A[OpenFDA API] --> B[Scraping Agent]
    B --> C[(Raw JSON Dataset)]
    C --> D[LLM Enrichment Agent]
    D --> E[(Enriched Dataset)]
    E --> F[Search Agent]

    G[User Text Input] --> F
    H[User Image Input] --> I[Vision Agent - YOLOv8]

    F --> J[Information Retrieval Results]
    I --> K[Packaging Detection Results]

    J --> L[Tkinter GUI]
    K --> L
```

## Multi-Agent Architecture

### 1. Scraping Agent

Responsible for collecting and preprocessing pharmaceutical
data from the OpenFDA public API.

Main responsibilities:

- Retrieve approximately 500 medication records.
- Handle API pagination.
- Normalize heterogeneous data fields.
- Process missing or inconsistent information.
- Export structured data into JSON format.

**Output:** `openfda_500.json`

### 2. LLM Enrichment Agent

Uses a Large Language Model to enrich and restructure
the collected pharmaceutical dataset.

Main responsibilities:

- Extract symptom-related information.
- Standardize medication descriptions.
- Generate semantic tags.
- Categorize medication information.
- Validate structured outputs.
- Handle processing failures through retries and fallbacks.

**Output:** `enriched_medications.json`

### 3. Search Agent

Implements a classical information retrieval pipeline based
on TF-IDF vectorization and cosine similarity.

Instead of relying exclusively on generative AI, this approach
provides deterministic and interpretable retrieval results.

Processing pipeline:

1. Build a TF-IDF representation of the enriched dataset.
2. Transform the user query into a numerical vector.
3. Compute cosine similarity scores.
4. Rank and return the most relevant records.

### 4. Vision Agent

Uses a YOLOv8s object detection model to detect medication
packaging in uploaded images.

Main responsibilities:

- Receive and process user-provided images.
- Perform object detection inference.
- Detect the presence of medication packaging.
- Return detection results to the graphical interface.

Due to dataset limitations, the model was trained using
a single object class. It does not identify individual
medications or verify their authenticity.

## Technology Stack

| Category | Technologies |
|----------|--------------|
| Programming language | Python |
| Artificial intelligence | Large Language Models |
| Machine learning | TF-IDF, Cosine Similarity |
| Computer vision | YOLOv8s, CNN-based Object Detection |
| Data collection | OpenFDA REST API |
| Data processing | JSON, Data Cleaning |
| Graphical interface | Tkinter |
| Architecture | Modular Multi-Agent System |
| Version control | Git, GitHub |

## Computer Vision Model Evaluation

The YOLOv8s model was evaluated using standard object
detection metrics.

| Metric | Score |
|--------|-------|
| Precision | 0.67 |
| Recall | 0.67 |
| mAP@50 | 0.70 |
| mAP@50-95 | 0.43 |

These results represent the experimental performance of
a single-class medication packaging detection model.

The model is an academic proof of concept and has not
been clinically validated.

## Project Structure

```text
medication-assistant-multiagent/
├── agents/              # Specialized AI agents
├── data/                # Raw and enriched datasets
├── tools/               # Supporting utilities
├── gui_app.py           # Graphical user interface
├── main.py              # Main entry point
├── search_engine.py     # Information retrieval
├── requirements.txt     # Python dependencies
├── setup.sh             # Setup script
├── .gitignore           # Git exclusion rules
├── LICENSE              # MIT License
└── README.md            # Project documentation
```

## Installation

### Prerequisites

- Python 3
- pip
- Git
- Internet connection to access external APIs
- LLM API credentials if required by the enrichment agent

### 1. Clone the Repository

```bash
git clone https://github.com/Majidoy/medication-assistant-multiagent.git
cd medication-assistant-multiagent
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the virtual environment.

**Linux / macOS:**

```bash
source venv/bin/activate
```

**Windows PowerShell:**

```powershell
.\venv\Scripts\Activate.ps1
```

**Windows Command Prompt:**

```cmd
venv\Scripts\activate.bat
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configuration

Configure the external API credentials required by the
LLM enrichment agent, if applicable.

Ensure that the required datasets and YOLOv8 model weights
are available at the paths expected by the application.

Never commit personal API keys or credentials to the repository.

## Usage

### Step 1 — Collect Pharmaceutical Data

```bash
python agents/scraping_agent.py
```

This step retrieves pharmaceutical records from OpenFDA
and generates the raw JSON dataset.

### Step 2 — Enrich the Dataset

```bash
python agents/enrich_agent.py
```

This step processes the collected dataset using an LLM
and generates structured and enriched medication information.

### Step 3 — Launch the Graphical Interface

```bash
python gui_app.py
```

The graphical interface provides access to:

- Text-based information retrieval.
- Medication packaging image upload.
- Computer vision detection results.

## Engineering Challenges

Several technical challenges were addressed during
the development of this project:

- Processing heterogeneous data from external APIs.
- Handling missing and inconsistent data.
- Validating LLM-generated structured outputs.
- Designing independent and reusable software components.
- Implementing interpretable information retrieval.
- Evaluating computer vision model performance.
- Integrating multiple AI components into a unified application.

## Limitations

- The computer vision model performs single-class object detection.
- Individual medication identification is not supported.
- Medication authenticity cannot be verified.
- Optical Character Recognition (OCR) is not implemented.
- Retrieval results depend on dataset quality and textual similarity.
- LLM-generated information may contain inaccuracies.
- The system has not been clinically validated.

## Future Improvements

- [ ] Multi-class medication packaging detection.
- [ ] OCR-based information extraction.
- [ ] Semantic search using sentence embeddings.
- [ ] Integration of a vector database.
- [ ] Advanced retrieval-augmented generation (RAG).
- [ ] REST API exposing the AI services.
- [ ] Web-based graphical interface.
- [ ] Automated unit and integration testing.
- [ ] Docker containerization.
- [ ] CI/CD pipeline.

## Academic Context

This project was developed as part of the
**Practical Machine Learning** course at Hosei University.

- **University:** Hosei University
- **School:** Graduate School of Computer and Information Sciences
- **Location:** Tokyo, Japan
- **Year:** 2025

The project explores the practical application of machine
learning, artificial intelligence, computer vision,
data engineering and modular software architecture.

## Author

**Abdelmajid Bouhamdane**

Software & Embedded Systems Engineer

GitHub: [@Majidoy](https://github.com/Majidoy)

## References

- [OpenFDA API](https://open.fda.gov/apis/)
- [Ultralytics YOLO](https://docs.ultralytics.com/)
- [Scikit-learn](https://scikit-learn.org/)
- [Python](https://www.python.org/)
- [Hosei University](https://www.hosei.ac.jp/english/)

## License

This project is distributed under the MIT License.

See the [LICENSE](LICENSE) file for more information.
