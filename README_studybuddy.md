# 📚 Study Buddy — AI-Powered PDF Q&A Assistant

A Retrieval-Augmented Generation (RAG) app that lets you upload any PDF and ask questions about it. Powered by **OpenAI GPT-3.5-turbo**, **LangChain**, and **FAISS** vector search — your personal AI study assistant.

---

## 🚀 Demo

> Upload any PDF (textbook, research paper, notes) → Ask questions → Get instant, accurate answers!

![LangChain](https://img.shields.io/badge/Framework-LangChain-green?style=flat-square)
![OpenAI](https://img.shields.io/badge/Model-GPT--3.5--turbo-412991?style=flat-square&logo=openai)
![FAISS](https://img.shields.io/badge/VectorStore-FAISS-blue?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Google%20Colab-yellow?style=flat-square)

---

## 📌 Features

- **PDF Upload** — Upload any PDF directly in Google Colab
- **Smart Chunking** — Splits documents into 1000-token chunks with 100-token overlap for better context
- **Semantic Search** — Uses OpenAI Embeddings + FAISS for fast, accurate document retrieval
- **RAG Pipeline** — Retrieves relevant chunks before answering, reducing hallucinations
- **GPT-3.5-turbo** — Answers questions in natural language based strictly on your document
- **Multi-Question Support** — Run a batch of questions against your PDF in one go

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Core language |
| LangChain | RAG pipeline orchestration |
| OpenAI GPT-3.5-turbo | Language model for answering |
| OpenAI Embeddings | Converting text chunks to vectors |
| FAISS | Vector similarity search |
| PyPDF | PDF loading and parsing |
| Google Colab | Cloud execution environment |

---

## ⚙️ How It Works

```
PDF Upload
    ↓
PyPDFLoader (parse pages)
    ↓
RecursiveCharacterTextSplitter (chunk_size=1000, overlap=100)
    ↓
OpenAI Embeddings → FAISS Vector Store
    ↓
User Question → Retrieve Top Chunks → GPT-3.5-turbo → Answer
```

---

## 🏃 How to Run

### Step 1 — Set up OpenAI API Key
Get your API key from [platform.openai.com](https://platform.openai.com/api-keys) and replace it in the notebook:
```python
os.environ["OPENAI_API_KEY"] = "your-api-key-here"
```

> ⚠️ **Never share your API key publicly.** Use Colab Secrets (`userdata.get`) for safer storage.

### Step 2 — Open in Google Colab
1. Upload `studdy_buddy.ipynb` to [Google Colab](https://colab.research.google.com/)
2. Run all cells (`Runtime → Run All`)
3. Upload your PDF when prompted
4. Ask your questions!

### Step 3 — Run Locally (Optional)
```bash
pip install langchain==0.1.16 langchain-community==0.0.36 langchain-openai==0.1.7 faiss-cpu pypdf

jupyter notebook studdy_buddy.ipynb
```

---

## 📂 Project Structure

```
study-buddy/
│
├── studdy_buddy.ipynb    # Main Colab notebook
└── README.md             # Project documentation
```

---

## 🧪 Example Questions You Can Ask

```python
questions = [
    "What is this PDF about?",
    "Summarize the document",
    "Explain the main concepts",
    "What is Generative AI according to the PDF?"
]
```

The Q&A chain answers each one by retrieving the most relevant chunks from your uploaded PDF before generating a response.

---

## 📖 Architecture Details

- **Chunk Size:** 1000 tokens | **Overlap:** 100 tokens — balances context retention with retrieval precision
- **Vector Store:** FAISS (Facebook AI Similarity Search) — in-memory, no database needed
- **Retriever:** Cosine similarity search over embedded chunks
- **LLM Temperature:** `0` — deterministic, factual answers ideal for studying

---

## 🔮 Future Improvements

- [ ] Add Gradio UI for a friendlier chat interface
- [ ] Support multiple PDF uploads at once
- [ ] Add conversation memory for follow-up questions
- [ ] Deploy on Hugging Face Spaces or Streamlit Cloud
- [ ] Switch to a free/open-source LLM (e.g., LLaMA, Mistral)

---

## ⚠️ Important Note

This project requires an **OpenAI API key** which may incur usage costs. Make sure to:
- Store your key securely using Colab Secrets
- Monitor usage at [platform.openai.com/usage](https://platform.openai.com/usage)
- Never commit your API key to a public repository

---

## 👤 Author

**Shreekara M**  
[![GitHub](https://img.shields.io/badge/GitHub-Profile-black?style=flat-square&logo=github)](https://github.com)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
