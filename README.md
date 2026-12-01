# 🎓 AI StudyMate – Adaptive RAG Learning Copilot

<p align="center">
  **Your Personal AI-Powered Learning Assistant**
</p>

<p align="center">
  Learn smarter. Identify knowledge gaps. Generate personalized study plans.
</p>

---

## 📌 Project Overview

AI StudyMate is an adaptive learning application that uses Retrieval-Augmented Generation (RAG) and a locally running Large Language Model (LLM) to create personalized learning experiences.

Students can upload their study materials, ask questions, generate quizzes, evaluate their understanding and identify topics that require additional attention.

Unlike traditional AI chatbots, AI StudyMate connects document-based learning with assessment results and personalized study recommendations.

The application uses a pretrained Hugging Face model locally, eliminating the need for OpenAI or Gemini API keys.

## 🎯 Problem Statement

Students often struggle to identify their weak topics, organize revision schedules and evaluate their understanding of lengthy study materials.

Traditional learning tools generally provide static notes or generic quizzes without adapting to individual learning performance.

AI StudyMate addresses this challenge by integrating document-based AI assistance, automated assessments, knowledge-gap detection and personalized study planning into a unified learning platform.

## ✨ Key Features

### 📄 1. Smart Document Upload
- Upload PDF, TXT and Markdown study materials.
- Extract text and page information.
- Split documents into searchable chunks.
- Generate vector embeddings for semantic retrieval.

### 💬 2. AI-Powered Tutor
- Ask questions based on uploaded study materials.
- Retrieve relevant document context using RAG.
- Generate contextual answers using a local LLM.
- Display confidence scores and supporting source references.

### 📝 3. AI Quiz Generator
- Generate quizzes from uploaded learning materials.
- Select topics and difficulty levels.
- Choose the number of questions.
- Submit answers and calculate assessment scores.
- Save quiz attempts for learning analytics.

### 🧠 4. Knowledge Gap Detection
- Analyze quiz performance across topics.
- Identify strong and weak learning areas.
- Display topic mastery information.
- Highlight areas requiring additional practice.

### 🎯 5. Personalized Study Plans
- Generate adaptive study plans based on topic mastery.
- Prioritize weaker topics.
- Organize revision activities into daily tasks.
- Track completed study activities.

### 📚 6. Smart Notes Generator
Generate different learning resources from uploaded documents:
- Summaries
- Revision notes
- Flashcards
- Formula sheets
- Cheat sheets

### 📊 7. Learning Analytics Dashboard
- Track uploaded documents.
- Monitor questions and quiz attempts.
- View average quiz performance.
- Calculate exam readiness.
- Visualize topic-wise mastery.

## 🔄 System Workflow

```text
       Upload Study Materials
                |
                v
       Document Processing
                |
                v
      Text Extraction & Chunking
                |
                v
       Generate Embeddings
                |
                v
         FAISS Vector Store
                |
                v
         AI Learning Tutor
                |
        +-------+-------+
        |               |
        v               v
   AI Quiz          Smart Notes
   Generator        Generator
        |
        v
   Quiz Assessment
        |
        v
  Knowledge Gap Analysis
        |
        v
  Personalized Study Plan
        |
        v
   Learning Analytics
```

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core application development |
| Streamlit | Interactive web application |
| Hugging Face Transformers | Local LLM integration |
| Qwen2.5-1.5B-Instruct | Pretrained instruction-following model |
| Sentence Transformers | Text embedding generation |
| all-MiniLM-L6-v2 | Embedding model |
| FAISS | Vector similarity search |
| PyMuPDF | PDF text extraction |
| SQLite | Learning history and assessment storage |
| Pandas | Learning analytics |
| Plotly | Data visualization |
| PyTorch | Model execution |

## 🧠 AI Models and Techniques

**Language Model**

Qwen/Qwen2.5-1.5B-Instruct

A pretrained instruction-following model downloaded from Hugging Face and used for local text generation.

**Embedding Model**

sentence-transformers/all-MiniLM-L6-v2

Used to convert document chunks into vector representations for semantic search.

**Retrieval-Augmented Generation (RAG)**

The system retrieves relevant passages from uploaded study materials and provides them as context to the language model when answering questions.

**Knowledge Gap Analysis**

Uses quiz performance and topic mastery information to identify learning areas that need improvement.

## 🏗️ Project Structure

```text
AI-StudyMate/
│
├── app.py
│
├── requirements.txt
│
├── data/
│   └── sample_materials/
│       └── machine_learning_trial.md
│
├── src/
│   ├── chatbot.py
│   ├── database.py
│   ├── knowledge_gap.py
│   ├── learning_analytics.py
│   ├── notes_generator.py
│   ├── pdf_loader.py
│   ├── quiz_generator.py
│   ├── study_plan.py
│   └── vector_store.py
│
└── tests/
    └── test_basic.py
```

## 🚀 Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/anu-2024/Studymate.git
```

### 2. Navigate to the project directory

```bash
cd Studymate/AI-StudyMate
```

### 3. Create a virtual environment

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the application

```bash
streamlit run app.py
```

The application will open at:

```text
http://localhost:8501
```

**Note:** The first model initialization downloads the pretrained model and embedding weights. CPU inference is supported, but generation can be slow on systems with limited RAM or processing power. No OpenAI or Gemini API key is required.

## 🧪 Try the Demo

Use the included sample material:

```text
data/sample_materials/machine_learning_trial.md
```

Follow this workflow:

1. Upload the sample study material.
2. Ask a question in the AI Tutor.
3. Generate a quiz on Machine Learning.
4. Submit your answers.
5. Explore Knowledge Gaps.
6. View your Personalized Study Plan.
7. Check the Learning Analytics Dashboard.

## 🔐 Key Innovation

The core innovation of AI StudyMate is its adaptive learning workflow:

**RAG → Assessment → Knowledge Gap Detection → Personalized Study Plan → Practice → Updated Learning Progress**

Instead of treating AI as just a question-answering tool, the project explores how AI can support a continuous, personalized learning process.

## 🔮 Future Enhancements

- Multi-user authentication and personalized learner accounts.
- Support for additional document formats.
- Multilingual learning assistance.
- Voice-based AI tutoring.
- More advanced adaptive difficulty adjustment.
- Improved exam-readiness prediction.
- Exportable notes and personalized study reports.
- Cloud-based model inference for faster responses.

## 👩‍💻 Developer

**Anu A**

MCA Student | AI/ML Developer | Python Developer

- GitHub: https://github.com/anu-2024
- Project: https://github.com/anu-2024/Studymate

---

<p align="center">
  **Making learning intelligent, personalized and adaptive with AI.**
</p>
