# 📰 AI News Intelligence Assistant

An AI-powered application that transforms news articles into meaningful insights using **Large Language Models (LLMs), Natural Language Processing (NLP), and Retrieval-Augmented Generation (RAG)**.

Built with Python, Streamlit, LangChain, Google Gemini, and FAISS, this application enables users to analyze news articles from PDF documents and web URLs through an interactive interface.

## 📌 Overview

The AI News Intelligence Assistant simplifies the process of understanding lengthy news articles by providing multiple AI-powered analysis capabilities.

Users can upload a news article in PDF format or provide a URL. The application processes the content, generates embeddings, and uses Google Gemini to perform different analysis tasks.

It also enables users to ask questions about the loaded article and receive context-based answers through semantic search and retrieval.

## ✨ Key Features

### 1. News Article Loading
- Upload news articles in PDF format.
- Load news content directly from web URLs.
- Extract article content for further processing.

### 2. AI-Powered News Summarization
- Generate concise summaries of lengthy news articles.
- Understand the key information without reading the entire article.

### 3. Sentiment Analysis
- Analyze the overall sentiment of news content.
- Understand the sentiment expressed in an article.

### 4. Keyword Extraction
- Identify important keywords from news articles.
- Highlight the main topics and concepts.

### 5. Named Entity Recognition
- Extract named entities from article content.
- Identify relevant people, organizations, and other entities.

### 6. AI-Based Question Answering
- Ask questions related to the loaded news article.
- Retrieve relevant information using semantic similarity search.
- Generate context-based answers using Google Gemini.

## 🛠️ Technology Stack

| Technology | Usage |
|---|---|
| Python | Core application development |
| Streamlit | Interactive user interface |
| LangChain | LLM integration and document processing |
| Google Gemini 2.5 Flash | AI-powered text analysis |
| Hugging Face Embeddings | Text embedding generation |
| FAISS | Vector storage and similarity search |
| PyPDF | PDF document loading |
| BeautifulSoup | Web content processing |
| Python Dotenv | Environment variable management |

## 🏗️ Application Architecture

The application follows a document-processing and retrieval workflow:

1. **Input:** Users upload a PDF document or provide a news URL.
2. **Document Loading:** News content is extracted using document loaders.
3. **Text Splitting:** Documents are divided into smaller chunks.
4. **Embedding Generation:** Hugging Face models convert text chunks into vector embeddings.
5. **Vector Storage:** FAISS stores the embeddings for similarity-based retrieval.
6. **AI Processing:** Google Gemini performs summarization, sentiment analysis, keyword extraction, and entity extraction.
7. **Question Answering:** Relevant document chunks are retrieved and passed to Gemini to generate answers.

## 📂 Project Structure

```text
AI-News-Intelligence-Assistant/
│
├── app.py
├── requirements.txt
│
└── utils/
    ├── __init__.py
    ├── chains.py
    ├── embeddings.py
    ├── helper.py
    ├── llm.py
    ├── loader.py
    ├── prompts.py
    ├── splitter.py
    └── vectorstore.py
```

## ⚙️ Installation & Setup

Follow these steps to run the application locally.

### Prerequisites

- Python installed on your system.
- Google Gemini API key.
- Internet connection for downloading dependencies and accessing news URLs.

### Step 1: Clone the Repository

```bash
git clone https://github.com/aparna-147/AI-News-Intelligence-Assistant.git
```

### Step 2: Navigate to the Project Directory

```bash
cd AI-News-Intelligence-Assistant
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

### Step 4: Activate the Virtual Environment

**Windows:**

```bash
venv\Scripts\activate
```

### Step 5: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 6: Configure Environment Variables

Create a `.env` file in the root directory of the project.

Add your Google Gemini API key:

```env
GOOGLE_API_KEY=your_google_api_key
```

Replace `your_google_api_key` with your actual API key.

### Step 7: Run the Application

```bash
streamlit run app.py
```

The application will start locally and open in your web browser.

## 💡 Use Cases

- Quickly understand lengthy news articles.
- Analyze the sentiment and major topics of news content.
- Extract important information from news reports.
- Explore news articles through AI-powered question answering.
- Retrieve relevant information from PDF documents and web articles.

## 🔮 Future Enhancements

- Support for additional news sources.
- Advanced news categorization.
- Improved article comparison and analysis.
- Enhanced conversational capabilities.
- More interactive data visualization.
