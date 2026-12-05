# 🧪 LLM Data Pipeline Quality Agent

An advanced Python-based data quality assurance agent designed to validate, inspect, profile, and monitor datasets before they enter Large Language Model (LLM), embedding, and Retrieval-Augmented Generation (RAG) pipelines.

## 🚀 Key Features

- 🔍 Automated Data Validation
- 🧹 Text Quality Inspection
- ♻️ Duplicate Document Detection
- 📊 Data Quality Scoring
- 🧠 LLM Dataset Preparation
- 🛡️ Suspicious Content Detection
- 📈 Dataset Drift Monitoring
- 📑 Automated Quality Reports
- ⚙️ Configurable Quality Rules
- 🐍 Python Object-Oriented Architecture

## 🏗️ Architecture

```text
        Document Dataset
               |
               v
        Dataset Profiler
               |
               v
       LLM Data Quality Agent
               |
       +-------+--------+
       |       |        |
       v       v        v
     Schema  Text    Duplicate
    Validation Rules  Detection
       |       |        |
       +-------+--------+
               |
               v
        Quality Scoring
               |
        +------+------+ 
        |      |      |
        v      v      v
      ACCEPT REVIEW REJECT
               |
               v
       Batch Drift Monitor
               |
               v
        Quality Report
               |
               v
          JSON Export
```

## 🛠️ Technologies Used

- Python
- Object-Oriented Programming
- Jupyter Notebook
- Pandas
- Matplotlib
- Regular Expressions
- Data Quality Engineering
- LLM & RAG Concepts

## 📂 Project Structure

```text
llm-data-pipeline-quality-agent/
│
├── llm_data_pipeline_quality_agent.ipynb
├── README.md
└── requirements.txt
```

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/<your-username>/llm-data-pipeline-quality-agent.git
```

Navigate into the project:

```bash
cd llm-data-pipeline-quality-agent
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `llm_data_pipeline_quality_agent.ipynb` and execute the cells.

## 🧩 Core Modules

| Module | Description |
|---|---|
| DocumentRecord | Represents individual documents |
| QualityPolicy | Defines validation rules and thresholds |
| SchemaRule | Validates document structure and metadata |
| TextRule | Checks text quality |
| SuspiciousTextRule | Flags selected instruction-like content |
| DuplicateDetector | Identifies exact duplicate documents |
| DataQualityAgent | Executes quality checks |
| DatasetProfiler | Generates dataset statistics |
| BatchDriftMonitor | Monitors changes between batches |
| QualityReportExporter | Generates JSON reports |

## 📊 Example Workflow

1. Load documents from a dataset.
2. Validate document fields and metadata.
3. Inspect text quality and missing content.
4. Identify exact duplicate documents.
5. Flag suspicious instruction-like content for review.
6. Calculate document-level quality scores.
7. Classify documents as ACCEPT, REVIEW, or REJECT.
8. Monitor batch-level changes.
9. Export a comprehensive quality report.

## 📈 Expected Outcomes

- Improve dataset consistency before LLM ingestion.
- Identify low-quality and incomplete documents.
- Reduce duplicate content in knowledge bases.
- Monitor changes in incoming document batches.
- Improve the reliability of RAG data preparation.
- Generate auditable quality metrics.

## 🔮 Future Enhancements

- Integrate OpenAI-compatible LLM APIs.
- Implement semantic duplicate detection.
- Add PDF, DOCX, HTML, and OCR validation.
- Implement PII detection and governed redaction.
- Add exact model-specific token counting.
- Integrate embedding quality monitoring.
- Add vector database consistency checks.
- Implement RAG retrieval evaluation.
- Build a Streamlit data quality dashboard.
- Add automated data pipeline monitoring.

## ⚠️ Limitations

This is an educational prototype using synthetic data and rule-based validation. It does not connect to production databases or call an LLM. Its suspicious-content checks are heuristic and are not a prompt-injection security defense. Human review and domain-specific validation are necessary before production use.

## 👨‍💻 Author

Generative AI & AI Engineering Portfolio Project

## 📄 License

Add a LICENSE file before distributing this repository under an open-source license.
