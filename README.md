# 🌸 LunaCare – AI-Powered Female Health & Wellness Assistant

LunaCare is an AI-powered female health and wellness chatbot designed to make reliable health information more accessible through a friendly, supportive and interactive platform.

Built using Python and Streamlit, LunaCare combines generative AI with Retrieval-Augmented Generation (RAG) to provide informative responses to women's health-related questions.

> **Disclaimer:** LunaCare is an educational and informational tool. It does not provide medical diagnoses, replace professional medical advice, or substitute for consultation with a qualified healthcare professional.

## ✨ Features

- **AI Health Chatbot:** Conversational assistance for female health and wellness questions.
- **Retrieval-Augmented Generation (RAG):** Uses a curated health knowledge base to support responses with relevant information.
- **Menstrual Cycle Calculator:** Helps users estimate menstrual cycle dates.
- **Health Topics:** Explore educational information about women's health.
- **Symptom Guide:** Provides general information about common symptoms.
- **Wellness Centre:** Offers general wellness and self-care resources.
- **Mood Tracker:** Provides a space to reflect on mood and emotional well-being.
- **Interactive Interface:** A responsive Streamlit interface with a soft muted-rose visual theme.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Frontend and application framework |
| Google Gemini | Generative AI responses |
| Gemini Embeddings | Text embedding generation |
| ChromaDB | Vector database |
| LangChain | Text processing and retrieval components |
| PyPDF | PDF document processing |

## 📁 Project Structure

```text
LunaCare/
├── app.py
├── config.py
├── requirements.txt
├── ingest.py
├── eval_prompts.py
├── components/
├── pages_content/
├── prompts/
├── services/
├── tools/
├── styles/
├── tests/
├── data/
│   └── knowledge_base/
├── vector_store/          # Generated locally
├── .env.example
├── .gitignore
└── README.md
```

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/prakshi-bot/LunaCare.git
cd LunaCare
```

### 2. Create a virtual environment

Windows:

```powershell
python -m venv venv
```

### 3. Activate the environment

```powershell
.\venv\Scripts\Activate.ps1
```

If using Command Prompt:

```cmd
venv\Scripts\activate
```

### 4. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 5. Configure the Gemini API key

Create a `.env` file in the project root using `.env.example` as a reference.

Add your own Gemini API key:

```env
GEMINI_API_KEY=your_gemini_api_key_here
```

Never upload your actual `.env` file or expose API credentials publicly.
The .env.example file contains the environment-variable template. Copy it to .env and provide your own Gemini API key. Never commit .env to version control.

### 6. Prepare the knowledge base

Obtain the health documents you are permitted to use and place supported PDF or TXT files in the appropriate directories under:

```text
data/knowledge_base/
```

Generate the local vector database:

```bash
python ingest.py
```

The ingestion process reads the available documents, splits their text into chunks, generates embeddings and indexes the content in ChromaDB.

### 7. Run LunaCare

```bash
streamlit run app.py
```

The application will open in your browser.

## 🧪 Testing

Run the project's test suite using:

```bash
python -m pytest tests/
```

## 🔐 Privacy and Security

- API credentials should be stored in environment variables.
- `.env` files and generated local databases are excluded from version control.
- Do not enter highly sensitive personal or medical information into the chatbot.
- Review the privacy practices of any external AI service used by the application.

## ⚕️ Medical Disclaimer

LunaCare is intended for educational and general informational purposes only. Its responses should not be treated as medical advice or a diagnosis.

For persistent, severe or concerning symptoms, users should consult a qualified healthcare professional. Emergency symptoms require immediate medical attention.

## 👩‍💻 Author

**Prakshi**

Developed as a Python-based AI and female health & wellness project.

---

*Making female health information more accessible, one conversation at a time. 🌸*