---
layout: default
title: Aashir Hussain — Portfolio
---

<style>
.page-header { padding: 3rem 0; }
.project-tagline { font-size: 1.05rem; opacity: .9; }
.meta { font-size: .95rem; opacity: .9; }
.hr{height:1px;background:linear-gradient(90deg,transparent,#d0d7de,transparent);border:0;margin:2rem 0 1.5rem;}
.container-lg { max-width: 980px; }
ul { line-height: 1.6; }
.badges a{display:inline-block;padding:.35rem .8rem;margin:.2rem .35rem;font-size:.85rem;border:1px solid #d0d7de;border-radius:999px;text-decoration:none}
.badges a:hover{border-color:#24292f}
.profile { display:flex; gap:1.5rem; align-items:center; flex-wrap:wrap; }
.profile img { width:112px; height:112px; object-fit:cover; border-radius:50%; border: 1px solid #eaecef; }
</style>

<div class="profile">
  <div>
    <h1 style="margin-bottom:.25rem;">Aashir Hussain</h1>
    <div class="meta">
      Mississauga, ON · (226) 886-0412 · <a href="mailto:aashir.hussain97@outlook.com">aashir.hussain97@outlook.com</a> ·
      <a href="https://www.linkedin.com/in/aashirhussain">LinkedIn</a> · <a href="https://github.com/ash1497">GitHub</a>
    </div>
    <p class="project-tagline" style="margin-top:.75rem;">
      Software Developer with strength across <strong>full-stack apps</strong>, <strong>AI/ML & data pipelines</strong>, and <strong>embedded/hardware</strong>.
    </p>
  </div>
</div>

<hr class="hr"/>

## Education
- <strong>Honours Bachelor of Computer Science (Mobile Computing)</strong> — Sheridan College  

<hr class="hr"/>

## About Me
I thrive at the intersection of <strong>applications, data, and hardware systems</strong>. I’ve built and shipped mobile and web apps, production-ready AI pipelines, and validated embedded systems on real hardware lines. I like turning ambiguous problems into maintainable solutions—whether that’s a Flutter app with a FastAPI backend, a retrieval-augmented generation (RAG) service on cloud, or a validated harness test with clean logs.

<hr class="hr"/>

## Core Skills
- 💻 <strong>Software & Full-Stack</strong>: <strong>Flutter</strong>, <strong>React</strong>, <strong>Node.js</strong>, <strong>FastAPI</strong>, <strong>REST APIs</strong>, <strong>SQL</strong>, <strong>Docker</strong>, <strong>Git</strong>, <strong>Firebase</strong>  
- 🤖 <strong>AI/ML & Data</strong>: <strong>BERT</strong>, <strong>RoBERTa</strong>, <strong>Mistral7B</strong>, <strong>LLaMA</strong>, <strong>PyTorch</strong>, <strong>TensorFlow</strong>, <strong>LangChain</strong>, <strong>RAG</strong>, <strong>Data Cleaning</strong>, <strong>Quantization</strong>  
- ☁️ <strong>Cloud & DevOps</strong>: <strong>AWS</strong>, <strong>Azure</strong>, <strong>GCP</strong> (Cloud Run), <strong>DynamoDB</strong>, <strong>Azure Blob</strong>, <strong>CI/CD</strong>, Postman  
- 🔌 <strong>Hardware & Embedded</strong>: <strong>C</strong>, <strong>Python</strong>, <strong>Raspberry Pi</strong>, <strong>Arduino</strong>, <strong>SPI/I²C/UART</strong>, <strong>IPC harness assembly</strong>, <strong>hi-pot/continuity testing</strong>

<hr class="hr"/>

## Experience
### Vector Institute — Data Specialist <span class="meta">Nov 2025 – Present</span>
- Leading data procurement for the Use Case Catalog Project, consolidating AI initiatives into a unified reference system for internal and external stakeholders; providing weekly updates to the Director of Innovation.
- Developing LLM-powered extraction pipelines to convert unstructured project documentation into standardized formats, and analyzing use cases to ensure data consistency, completeness, and validity.
- Contributing to the refinement of templates, taxonomies, and ingestion workflows, and supporting the planning of the catalog’s database architecture and web-interface design.

### KPM Power Inc. — Systems Validation Technician <span class="meta">Mar 2022 – Oct 2025</span>
- Conduct software validation on embedded monitoring systems, identifying and resolving over 7 critical defects prior to deployment, significantly improving reliability and reducing failure rates.
- Oversee daily production line operations, including workforce coordination, quality assurance, and machine upkeep to maintain high output and operational efficiency.
- Collaborate with software engineers to resolve system-level technical issues and work closely with process engineers to streamline manufacturing workflows and reduce bottlenecks.

### STYLA — Mobile Application Developer <span class="meta">Nov 2024 – Apr 2025</span>
- Shipped a cross-platform app (iOS/Android) with <strong>Flutter</strong> (MVVM), released to app stores.
- Implemented secure auth/media with <strong>AWS Cognito</strong>, <strong>CloudFront</strong>, and <strong>API Gateway</strong>.
- Reduced API calls ~<strong>45%</strong> via <strong>SQLite</strong> caching & optimized state management.

### Sheridan College — AI Developer <span class="meta">Apr 2024 – Nov 2024</span>
- Fine-tuned <strong>BERT/RoBERTa/MobileBERT</strong> and <strong>Mistral7B</strong>, achieving ~<strong>95% accuracy</strong>.
- Quantized <strong>Mistral7B</strong> for low-end deployment; optimized training on multi-GPU (<strong>A6000</strong>) rigs.
- Automated CSV pipelines with <strong>Python</strong> (<strong>Pandas</strong>), cutting ~<strong>10+ hrs/semester</strong>.

### DiGY4 — Application Developer <span class="meta">Jan 2024 – Apr 2024</span>
- Designed <strong>RAG pipeline</strong> with <strong>Azure AI Search</strong> + <strong>OpenAI</strong> → ~<strong>80% faster retrieval</strong>.
- Benchmarked OpenAI models for latency, cost, and accuracy.
- Built open-source semantic search PoC with <strong>LangChain</strong> + <strong>Weaviate</strong>.

### LUSENS — Software Developer <span class="meta">May 2023 – Aug 2023</span>
- Built unit tests for a voice cloning/translation service (<strong>Node.js</strong>).
- Curated datasets; trained classifiers with ~<strong>98.6% accuracy</strong>.
- Integrated synthetic voice workflows to reduce costs.

### Canada Computers — Computer Technician <span class="meta">2017 – 2022</span>
- Built custom desktops and performed diagnostics/repairs for clients.
- Installed OS/software and provided technical support.

<hr class="hr"/>

## Selected Projects
### ExpenseSnap
GenAI-powered mobile app that extracts receipt data via OCR/LLMs and outputs Excel-ready formats.  
<strong>Tech:</strong> <em>Flutter</em>, <em>FastAPI</em>, <em>OpenAI</em>, <em>Firebase</em>, <em>GCP Cloud Run</em>  
<div class="badges">
  <a href="https://github.com/ash1497/expensesnap" target="_blank">Repo</a>
</div>

### Vesta
Android logistics app with <strong>Jetpack Compose</strong> UI, <strong>Spring Boot</strong> backend, <strong>PostgreSQL</strong>, <strong>Kafka</strong>, and <strong>ARCore</strong>.  
<strong>Tech:</strong> <em>Android (Compose)</em>, <em>Spring Boot</em>, <em>PostgreSQL</em>, <em>Kafka</em>, <em>ARCore</em>  

<hr class="hr"/>

