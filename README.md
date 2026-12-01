# Mariana Gasparotto Palácios

**Software Engineering Undergraduate | Bioinformatics & Scientific Computing | Undergraduate Researcher**

Cornélio Procópio, Paraná, Brazil · Federal University of Technology – Paraná (UTFPR)

[LinkedIn](https://www.linkedin.com/in/mariana-gasparotto-pal%C3%A1cios-8190012ba/) · [Lattes CV](http://lattes.cnpq.br/7007127332359292) · [Email](mailto:marianagp294@gmail.com)

## About me

I am a Software Engineering undergraduate at UTFPR, Brazil, interested in the intersection of computer science, biology, data science, and scientific research. My current research explores computational representations of biological sequences, including traditional descriptors, biological language model embeddings, and hybrid approaches.

Alongside my academic research, I work on the development and maintenance of institutional web systems at UTFPR. I also build personal and collaborative projects to apply software engineering principles to scientific computing, data engineering, and educational technology.

My long-term goal is to pursue an academic research career in bioinformatics and scientific computing, particularly in applications of computational methods to biology, biodiversity, and environmental conservation. I value reproducibility, data provenance, careful experimental evaluation, interdisciplinary collaboration, and continuous learning.

## Research interests

- Bioinformatics and computational biology
- Biological sequence analysis and representation
- Biological language models and machine learning
- Scientific software and reproducible computational research
- Data science, statistics, and data engineering
- Computational approaches to biodiversity and environmental conservation
- Software engineering for research applications

## Research experience

### Anhuma - Undergraduate thesis

**UTFPR | 2026–present**  
**Supervisor:** Prof. Dr. Robson Parmezan Bonidia

Working title: *Comparative Evaluation of Feature Engineering Techniques Using Language Models for Biological Sequences*.

My undergraduate thesis investigates computational representations of DNA, RNA, and protein sequences, comparing three approaches:

- Traditional sequence descriptors: explicitly computed features.
- Language model embeddings: learned vector representations of biological sequences.
- Hybrid representations: combinations of traditional descriptors and embeddings.

The study aims to evaluate predictive performance and computational cost through a reproducible experimental methodology. Anhuma is the proposed software tool intended to support this comparative evaluation.

Current activities include literature review, bibliometric analysis, investigation of feature engineering methods and biological language models, and experimental planning.

**Status:** Research and methodological planning in progress. The complete tool implementation and experimental evaluation have not yet been completed.

### Undergraduate research - Bioinformatics

**2026–present | Scholarship associated with the University of São Paulo (USP)**  
**Supervision:** Prof. Dr. Robson Parmezan Bonidia, UTFPR  
**Commitment:** 20 hours per week

Research on computational methods for representing DNA, RNA, and protein sequences, related to the Anhuma research initiative.

- Structured literature review and collaborative planning of a systematic literature review.
- Investigation of traditional feature extraction methods and biological language models.
- Study of embedding generation and hybrid sequence representations.
- Preliminary assessment of computational feasibility and experimental design.
- Documentation of methodological decisions and reproducibility requirements.

**Status:** Ongoing research; comprehensive experimental validation remains to be completed.

### Undergraduate research - Computer vision and machine learning

**PIBIT/CNPq, UTFPR | 2024–2025 | Completed**

Investigated artificial neural networks (ANNs) and convolutional neural networks (CNNs) for recognizing personal protective equipment in images.

My activities included data preparation, model implementation, training, validation, architecture comparison, and analysis of evaluation metrics and confusion matrices using Python, TensorFlow/Keras, and OpenCV.

The best evaluated CNN achieved **97.22% accuracy in the experimental validation setting**. Practical limitations remained, including recognition of transparent protective glasses; this result should not be interpreted as evidence of production readiness.

The research resulted in a conference abstract presented at SICITE 2025.

[Research repository](https://github.com/marianagpalacios/Sistema-De-Visao-Computacional-Para-Reconhecimento-Inteligente-De-Objetos)

### Intelligent computational systems

**UTFPR | 2024**

Participated in the research project *Sistemas Computacionais Inteligentes — controle avançado com ênfase em Mapas Cognitivos Fuzzy Dinâmicos* (Intelligent Computational Systems — advanced control with an emphasis on dynamic fuzzy cognitive maps), as part of my initial research training.

## Selected projects

### BioTrace - Biological sequence analysis

Personal, educational scientific software project for reproducible analysis of biological sequences from FASTA and FASTQ files.

- Sequence validation, FASTQ quality assessment, trimming, and length filtering.
- Forward and reverse-complement handling, pairwise alignment, and local BLAST integration.
- Identity and coverage metrics, result ranking, and reference-based classification.
- JSON, CSV, and Markdown reports; provenance records, caching, and versioned reference data.
- Streamlit interface, automated tests, and continuous integration.

**Focus:** Computational reproducibility, traceability, and explicit scientific limitations.

**Technologies:** Python, Biopython, Streamlit, NCBI BLAST+, pytest, GitHub Actions.

> The bundled reference database is limited and intended for educational and experimental use. Results should not be used in isolation to draw taxonomic, ecological, clinical, or environmental conclusions.

[Repository](https://github.com/marianagpalacios/BioTrace)

### DataLake - Data engineering and traceability

Personal educational data engineering project using synthetic healthcare data to simulate ingestion, validation, transformation, persistence, and controlled data access.

- CSV ingestion, raw data preservation, and SHA-256 file identification.
- ETL pipeline, structural and row-level validation, rejected records, and data quality metrics.
- PostgreSQL staging, data lineage, idempotency, and controlled reprocessing.
- REST API with pagination and filters, database migrations, automated testing, and CI.
- Docker-based development environment.

**Focus:** Data quality, provenance, separation of concerns, testability, and reproducibility.

**Technologies:** Python, PostgreSQL, Pandas, FastAPI, Pydantic, SQLAlchemy, Alembic, Docker, pytest, GitHub Actions.

[Repository](https://github.com/marianagpalacios/DataLake)

### Japiim Educadores - AI literacy platform

**Collaborative academic software engineering project, UTFPR | August–December 2026 | Completed MVP**

A web platform designed to support critical, ethical, and responsible AI literacy among educators. Developed by a five-member team in the Software Engineering Integration Project course, in collaboration with the InteliGente/Japiim ecosystem.

**Implemented features**

- Reusable learning micromodules, diagnostic and final assessments, and learning activities with feedback.
- Learning progress tracking and resumption.
- Certificate issuance and public verification, including QR codes.
- User, learning content, and course management.
- Pseudonymized educational data exports in CSV and JSON to support future research.

**My contributions**

- Requirements elicitation and analysis, MVP definition, and project planning.
- Initial architecture and development environment setup, including frontend, backend, and PostgreSQL configuration.
- UI prototyping and frontend development with React and TypeScript, including user management interfaces.
- Pilot educational content development, technical and academic documentation, and software validation.
- Git-based collaboration and final release documentation.

**Team validation results**

- 197 automated tests passed: 40 frontend and 157 backend.
- Successful continuous integration and 10 version-controlled database migrations.
- Local load testing with 50 concurrent participants under a staggered-arrival scenario.
- Learning and certification workflows validated locally.

**Technologies:** React, TypeScript, Vite, Node.js, Express, PostgreSQL, Prisma, Docker Compose, GitHub Actions.

**Status:** The academic MVP was completed and delivered on December 1, 2026. Institutional deployment and further production validation remain future stages.

[Repository](https://github.com/Bonidia/JapiimEscola) · [Final MVP release — v1.0.0-mvp](https://github.com/Bonidia/JapiimEscola/releases/tag/v1.0.0-mvp) · [Validation report](https://github.com/Bonidia/JapiimEscola/blob/v1.0.0-mvp/docs/validacao-final.md)

### Computer vision for personal protective equipment recognition

Scientific research software developed during the PIBIT/CNPq undergraduate research project described above. Includes model implementation, experimental comparisons, and research documentation.

**Technologies:** Python, TensorFlow, Keras, OpenCV, NumPy.

[Repository](https://github.com/marianagpalacios/Sistema-De-Visao-Computacional-Para-Reconhecimento-Inteligente-De-Objetos)

## Professional experience

### Information Technology Intern - COGETI, UTFPR

**UTFPR, Cornélio Procópio campus | 2025–present**

**Current focus: institutional software development and maintenance (DIPROSI)**

- Development and maintenance of institutional web applications and existing codebases.
- PHP, JavaScript, HTML/CSS, PostgreSQL/SQL, and Propel ORM.
- Git/GitLab collaboration, Docker-based development environments, and staging environments.
- Debugging, code analysis, and investigation of system behavior.

**Previous focus: IT infrastructure and networking**

- Technical support for the academic community.
- Network connectivity, computational infrastructure, equipment, and service support.
- Monitoring with Zabbix and exposure to institutional information security practices.

## Outreach and mentoring

### Meninas Digitais UTFPR-CP

**University outreach initiative, UTFPR | April 2026–present**

Member of an initiative affiliated with the Brazilian Computer Society's Meninas Digitais program, supporting the participation of girls and women in science, technology, engineering, and mathematics (STEM).

My activities include developing educational materials, mentoring students, planning and supporting robotics workshops, and participating in Technovation Girls-related mentoring activities.

### Robótica para Meninas (RPM)

During the October 10, 2026 workshops, I mentored middle school students building LEGO robotic vehicles with ultrasonic sensors for obstacle avoidance and taught an introductory Arduino and programming workshop for high school students, including a practical traffic-light circuit.

These activities combine mentoring, programming education, educational material development, and university outreach.

## Technical skills

The following tools and methods reflect experience across research, professional work, coursework, and personal projects; they do not imply equal proficiency in every technology.

| Area | Tools and methods |
| --- | --- |
| Programming | Python, PHP, JavaScript, TypeScript, Java, C, SQL, R |
| Bioinformatics | Biopython, NCBI BLAST+, FASTA/FASTQ processing, sequence analysis, sequence descriptors and embeddings |
| Data science and AI | Pandas, NumPy, TensorFlow/Keras, OpenCV, machine learning, model evaluation, bibliometric analysis |
| Web development | React, Vite, HTML, CSS, Node.js, Express, FastAPI, REST APIs |
| Databases and data engineering | PostgreSQL, Prisma, Propel ORM, SQLAlchemy, Alembic, Pydantic, ETL, data quality and lineage |
| Software engineering | Git, GitHub, GitLab, requirements analysis, architecture, automated testing, pytest, CI, GitHub Actions, documentation |
| Infrastructure | Docker, Docker Compose, Linux, networking, Zabbix |
| Research and development tools | JupyterLab, VS Code, PhpStorm, Overleaf/LaTeX, Parsifal |

## Education

**Bachelor's degree in Software Engineering — in progress**  
Federal University of Technology – Paraná (UTFPR), Brazil | 2024–present

Academic training complemented by studies in algorithms, databases, software architecture and testing, statistics, data science, artificial intelligence, bioinformatics, scientific computing, and research methodology.

## Publications

Publication titles are kept in their original language for bibliographic accuracy.

### Journal article

**Avaliação de desempenho entre modelos neurais convolucionais para classificação do Oxford-IIIT Pet Dataset**

Giacon, H. D.; Palácios, R. H. C.; Palácios, M. G.; Mendonça, M.; Ortoncelli, A. R. *SODEBRÁS*, vol. 20, no. 223, 2025.

[DOI: 10.29367/sbkzwh08](https://doi.org/10.29367/sbkzwh08)

### Conference proceedings abstract

**Sistema de Visão Computacional para Reconhecimento Inteligente de Objetos**

Mariana Palácios and Marcio Mendonça. Published in the proceedings of the XXX Seminário de Iniciação Científica e Tecnológica da UTFPR (SICITE 2025) and presented at the event.

Proceedings ISBN: 978-65-272-1846-3.

## Awards and recognition

- Bronze medal — I FITEC (2022)
- Second place — MoFICA (2021)
- First place — FEBIC (2021)
- Finalist — MOSTRATEC (2021)
- Outstanding student recognition — Rotary Club / Colégio Águia Master (2016, 2020, 2023)
- Artistic recognition in a Lions Club student competition

## Languages

- Portuguese — native language.
- English — advanced/fluent; Wizard language education and Pearson English Benchmark assessment. Regular use of English-language technical documentation and scientific literature.

## Contact

- [LinkedIn](https://www.linkedin.com/in/mariana-gasparotto-pal%C3%A1cios-8190012ba/)
- [Lattes CV](http://lattes.cnpq.br/7007127332359292)
- [GitHub](https://github.com/marianagpalacios)
- [Email](mailto:marianagp294@gmail.com)
