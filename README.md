# datamind-ai-analytics-assistant
End-to-end Enterprise BI &amp; RAG AI Assistant combining a 5-page Power BI Executive Dashboard (HR &amp; Sales Analytics) with an automated n8n + OpenAI Retrieval-Augmented Generation (RAG) pipeline.
# DataMind AI: Enterprise BI Dashboard & RAG Analytics Assistant

---

An end-to-end **Business Intelligence** and **Retrieval-Augmented Generation (RAG)** assistant developed as the graduation capstone project for the **100-Hour Applied AI Engineering Program** at **CODERZ**.

DataMind AI bridges executive data visualization with conversational AI—combining a 5-page Power BI analytics suite with an automated n8n + OpenAI document ingestion and Q&A pipeline.

---

## System Architecture & Components

### 1. Multi-Department Power BI Suite (5 Interactive Pages)
Designed an interactive executive dashboard covering workforce, sales, and operational performance:
- **Workforce Overview:** Monitors total headcount, gender distribution, monthly hiring trends, and location filters.
- **HR Dashboard Analytics:** Tracks departmental salary allocation and workforce metrics across organizational units.
- **Regional Analysis:** Evaluates geographic performance and regional sales distribution.
- **Total Orders Per Category:** Breaks down order volume and demand trends across product categories.
- **Sales Dashboard:** Consolidates core revenue KPIs and overall commercial performance.

### 2. Automated RAG AI Pipeline (`DataMind_AI_Analytics_Assistant` in n8n)
Built an automated AI assistant capable of ingesting company documents and answering natural-language queries:
- **Automated Ingestion:** Watches Google Drive folders for new or updated files (`Watch New Drive Files` / `Watch Updated Drive Files`).
- **Document Processing & Vectorization:** Splits documents via `Character Text Splitter` and `Default Data Loader`, generating vector representations with `OpenAI Embeddings`.
- **Conversational AI Agent:** Uses an `OpenAI Chat Model` with persistent `Memory` and a vector retrieval tool (`Retrieve documents for AI Agent as Tool`) to deliver grounded, context-aware answers from enterprise files.

### 3. Data Analysis & Modeling (Python / Google Colab)
- Performed data cleaning, exploratory data analysis (EDA), and preprocessing on the Online Retail dataset using Python (`Pandas`, `NumPy`).
- **Google Colab Notebook:** [https://colab.research.google.com/drive/1TCoRnCBMrCBOjJrGNLjTA5vQzI95-yBH]
- **Dataset Reference:** Online Retail Dataset (`Online Retail.xlsx` / `.csv`) /content/OnlineRetail.csv

---

## Tech Stack
- **Business Intelligence:** Microsoft Power BI
- **AI & Workflow Automation:** n8n, OpenAI API (Embeddings & Chat Models), RAG Architecture
- **Programming & Data:** Python, SQL, Google Colab

---

## Dashboard & Workflow Previews

### Power BI Executive Dashboards
![Workforce Overview](./workforce_overview.png) <img width="1147" height="643" alt="Screenshot 2026-12-11 162753" src="https://github.com/user-attachments/assets/db92193f-9660-4494-b69c-c7ccf624bdb5" />

![HR Dashboard Analytics](./hr_dashboard.png) <img width="1146" height="642" alt="Screenshot 2026-12-11 162950" src="https://github.com/user-attachments/assets/421bcbe5-8048-46d7-8b34-91ce98bac0ed" />

![Regional Analysis](./regional_analysis.png) <img width="1160" height="643" alt="Screenshot 2026-12-11 162923" src="https://github.com/user-attachments/assets/872a59ee-4ac2-4eb0-8964-f768afb0df90" />

![Total Orders Per Category](./orders_per_category.png) <img width="1148" height="642" alt="Screenshot 2026-12-11 162938" src="https://github.com/user-attachments/assets/127943a8-925e-447a-bd84-5ddf8c9d533e" />

![Sales Dashboard](./sales_dashboard.png) <img width="1152" height="647" alt="Screenshot 2026-12-11 163006" src="https://github.com/user-attachments/assets/58bd689b-87ae-473a-8fac-327d1228712e" />

### n8n RAG Workflow (`DataMind_AI_Analytics_Assistant`)
![n8n RAG Workflow](./n8n_workflow.png) <img width="1857" height="578" alt="Screenshot 2026-12-11 163120" src="https://github.com/user-attachments/assets/dece83a9-1e2e-4f6e-92d2-231afd63dfd6" />

## Author
**Mazen Ayoub**  
Junior Applied AI Engineer & Data Analyst  
- **GitHub:** [mazenayoub4-jpg](https://github.com/mazenayoub4-jpg)
- **Certification Repo:** [Applied AI Engineering – CODERZ](https://github.com/mazenayoub4-jpg/applied-ai-engineering-coderz) <img width="1600" height="1075" alt="WhatsApp Image 2026-12-11 at 3 46 00 PM jpeg certificate of achivement ai enginering building deploying   operating ai service coderz dec 2026" src="https://github.com/user-attachments/assets/3a08de78-11fb-4ac1-949c-f5ebc65fbd55" />
