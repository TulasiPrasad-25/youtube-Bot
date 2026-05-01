# 🎥 YouTube RAG Assistant

A Retrieval-Augmented Generation (RAG) pipeline that lets you ask natural language questions about any YouTube video — and get answers grounded strictly in the video's transcript.

Built with LangChain, OpenAI, and FAISS.

---

## 🧠 How It Works

```
YouTube Video
     ↓
Transcript Extraction (youtube-transcript-api)
     ↓
Text Chunking (RecursiveCharacterTextSplitter)
     ↓
Embedding Generation (OpenAI text-embedding-3-small)
     ↓
Vector Store Indexing (FAISS)
     ↓
User Query → Similarity Search → Top-k Chunks Retrieved
     ↓
Prompt Augmentation → GPT-4o-mini → Final Answer
```

---

## 🚀 Features

- Extracts transcripts from any public YouTube video
- Splits text into overlapping chunks for better context coverage
- Embeds and indexes chunks using FAISS for fast similarity search
- Answers questions strictly from retrieved transcript context — no hallucination
- Built as a clean LangChain LCEL chain using `RunnableParallel` and `StrOutputParser`

---

## 🛠️ Tech Stack

| Component | Tool |
|---|---|
| Transcript Extraction | `youtube-transcript-api` |
| Text Splitting | `RecursiveCharacterTextSplitter` |
| Embeddings | `OpenAI text-embedding-3-small` |
| Vector Store | `FAISS` |
| LLM | `GPT-4o-mini` |
| Orchestration | `LangChain LCEL` |

---

## 📦 Installation

```bash
pip install youtube-transcript-api langchain-community langchain-openai \
            faiss-cpu tiktoken python-dotenv
```

---

## ⚙️ Setup

1. Clone the repo
```bash
git clone https://github.com/TulasiPrasad-25/youtube-rag-assistant.git
cd youtube-rag-assistant
```

2. Set your OpenAI API key
```bash
export OPENAI_API_KEY="your-api-key-here"
```

Or create a `.env` file:
```
OPENAI_API_KEY=your-api-key-here
```

---

## 📝 Usage

Open `rag_using_langchain.ipynb` in Google Colab or Jupyter.

Set your target video ID:
```python
video_id = "Gfr50f6ZBvo"  # Replace with any YouTube video ID
```

Then run the full chain:
```python
main_chain.invoke("Can you summarize the video?")
```

---

## 🔍 RAG Pipeline — Step by Step

### Step 1 — Indexing
- Fetches the English transcript using `YouTubeTranscriptApi`
- Splits into chunks of **1000 tokens** with **200-token overlap**
- Generates dense embeddings and stores them in a FAISS index

### Step 2 — Retrieval
- Converts user query to an embedding
- Retrieves the **top 4 most similar** chunks from FAISS

### Step 3 — Augmentation
- Injects retrieved chunks into a structured prompt
- Instructs the LLM to answer **only from provided context**

### Step 4 — Generation
- `GPT-4o-mini` generates a concise, grounded answer

---

## 🧩 LangChain Chain

```python
main_chain = parallel_chain | prompt | llm | parser
```

- `RunnableParallel` — runs retrieval and passthrough simultaneously
- `PromptTemplate` — structures context + question
- `ChatOpenAI` — generates the answer
- `StrOutputParser` — extracts clean string output

---

## 📁 Project Structure

```
youtube-rag-assistant/
│
├── rag_using_langchain.ipynb   # Main notebook
├── rag_using_langchain.py      # Python script version
├── .env.example                # API key template
└── README.md
```

---

## 👤 Author

**D. Tulasi Prasad**  
[GitHub](https://github.com/TulasiPrasad-25) · [LinkedIn](https://linkedin.com/in/tulasi-prasad-077350284)
