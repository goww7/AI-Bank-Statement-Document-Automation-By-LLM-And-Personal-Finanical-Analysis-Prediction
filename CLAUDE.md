# CLAUDE.md - AI Assistant Guide

## Project Overview

**AI Bank Statement Document Automation** is a sophisticated multi-tier system that uses Large Language Models (LLMs) and computer vision to automate bank statement processing. The system extracts transaction data from PDF documents, stores it in vector databases, and provides natural language query capabilities for personal financial analysis.

### Business Use Case
- Automate monthly bank statement processing
- Extract and structure transaction data from unstructured PDFs
- Enable natural language queries for financial data
- Generate statistical analysis of income vs expenses
- Support personal financial planning

### Core Capabilities
1. **Document Processing**: Multi-format extraction (text, tables, images) using OCR, computer vision, and layout analysis
2. **Vector Storage**: Embedding-based retrieval with FAISS, Chroma, or Qdrant
3. **RAG (Retrieval Augmented Generation)**: Context-aware question answering
4. **AI Agents**: CrewAI-based multi-agent orchestration
5. **LLM Evaluation**: DeepEval, W&B, Opik for performance monitoring

---

## Project Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                    BANK STATEMENT AUTOMATION                      │
├──────────────────────────────────────────────────────────────────┤
│                                                                    │
│  INPUT LAYER: PDF/Document Files                                 │
│      ↓                                                             │
│  PROCESSING: PyMuPDF, Tesseract OCR, YOLO Layout Detection       │
│      ↓                                                             │
│  EMBEDDINGS: HuggingFace Sentence Transformers, BAAI BGE         │
│      ↓                                                             │
│  VECTOR STORE: FAISS (primary), Chroma, Qdrant                   │
│      ↓                                                             │
│  RAG ENGINE: LangChain with MMR retrieval                         │
│      ↓                                                             │
│  LLM LAYER: Ollama (local), Gemini, OpenAI                        │
│      ↓                                                             │
│  AGENT LAYER: CrewAI multi-agent orchestration                    │
│      ↓                                                             │
│  EVALUATION: DeepEval, W&B, Opik, TruLens                         │
│      ↓                                                             │
│  UI LAYER: Streamlit web interface                                │
└──────────────────────────────────────────────────────────────────┘
```

---

## Codebase Structure

### Directory Layout

```
/
├── src/
│   ├── gemini-version/              # Streamlit app with Google Gemini API
│   │   ├── apps.py                  # Main application (162 lines)
│   │   ├── run-apps.sh              # Launch script
│   │   └── .env                     # API keys (not in git)
│   │
│   ├── local-multimodel-version/    # Local LLM with multiple models
│   │   ├── app.py                   # Main application (367 lines)
│   │   ├── faiss_index/             # Persisted vector store
│   │   └── run-apps.sh              # Launch script
│   │
│   ├── dev/                         # Development & experimentation
│   │   ├── ai_agent_dev.ipynb       # CrewAI agent development (68 cells)
│   │   ├── ai_bank_statement_dev.ipynb  # RAG flow testing
│   │   ├── RAG_algorthm_test.ipynb  # RAG algorithm benchmarks
│   │   ├── multimodal-rag-test.ipynb    # Multimodal testing
│   │   ├── pii_detection.ipynb      # PII detection experiments
│   │   ├── deepeval_framework.py    # Evaluation framework (117 lines)
│   │   ├── chroma_db/               # Chroma vector store
│   │   └── wandb/                   # Experiment tracking runs
│   │
│   ├── yolo-base-layout-analysis/   # Document layout detection
│   │   ├── dev/yolo_test.ipynb      # YOLO inference testing
│   │   ├── yoloTraining/yolov10/    # YOLOv10 training notebooks
│   │   ├── test-document/           # Test images
│   │   └── requirements.txt         # YOLO dependencies
│   │
│   ├── bank-statement-document/     # Sample bank statements (3.2 MB)
│   ├── test-document/               # Test documents (9 MB)
│   ├── faiss_index/                 # Shared FAISS vector store
│   └── requirements.txt             # Main dependencies
│
├── README.md                        # Project documentation
├── LICENSE                          # MIT License
└── .gitignore                       # Git ignore rules
```

### Application Versions

The project has **three main versions** at different development stages:

#### 1. **Gemini Version** (Production-Ready, Simplest)
- **Location**: `src/gemini-version/apps.py`
- **Stack**: Google Gemini API, FAISS, PyPDF2
- **Use Case**: Quick prototyping, API-based inference
- **Run**: `cd src/gemini-version && streamlit run apps.py`

#### 2. **Local Multimodel Version** (Production-Ready, Most Flexible)
- **Location**: `src/local-multimodel-version/app.py`
- **Stack**: Ollama/HuggingFace local models, FAISS/Chroma, PyMuPDF
- **Features**: Multi-format extraction, quantized models, privacy-focused
- **Run**: `cd src/local-multimodel-version && ./run-apps.sh`

#### 3. **Agent-Based Version** (Experimental)
- **Location**: `src/dev/ai_agent_dev.ipynb`
- **Stack**: CrewAI, LiteLLM, Opik, W&B, Qdrant
- **Features**: Multi-agent orchestration, comprehensive evaluation
- **Run**: Jupyter notebook development environment

---

## Technology Stack

### Core Dependencies

#### Document Processing
- **PyMuPDF (fitz)**: Primary PDF extraction (text, tables, images, metadata)
- **PyPDF2/pypdf**: Alternative PDF text extraction
- **langchain-docling**: Advanced document parsing with layout awareness
- **pytesseract/EasyOCR**: OCR for scanned documents
- **opencv-python**: Image preprocessing and manipulation

#### LLM & Inference
- **langchain**: LLM orchestration framework (chains, prompts, memory)
- **langchain-google-genai**: Google Gemini integration
- **langchain-ollama**: Local model inference via Ollama
- **langchain-openai**: OpenAI GPT integration
- **crewai** (v0.134.0): Multi-agent AI framework
- **transformers**: HuggingFace model loading
- **bitsandbytes**: 4-bit/8-bit quantization for GPU efficiency
- **litellm**: Unified interface for multiple LLM providers

#### Vector Databases & Embeddings
- **faiss-cpu**: Primary vector similarity search (fast, local)
- **chromadb**: Alternative vector database with persistence
- **qdrant-client**: Cloud-ready vector database with filtering
- **sentence-transformers**: SOTA embedding models
- **langchain-huggingface**: HuggingFace embeddings wrapper

#### Computer Vision & Detection
- **ultralytics**: YOLOv8/v10 for document layout detection
- **torch, torchvision**: PyTorch deep learning framework
- **Pillow (PIL)**: Image processing

#### LLM Evaluation & Monitoring
- **deepeval**: Comprehensive evaluation framework
  - RagasMetric, AnswerRelevancyMetric
  - ContextualPrecisionMetric, ContextualRecallMetric
- **ragas**: RAG-specific evaluation metrics
- **opik** (v1.7.26): LLM observability and tracing
- **wandb**: Experiment tracking and visualization
- **trulens_eval**: TruLens RAG evaluation

#### Data & Analytics
- **pandas**: Data manipulation
- **numpy**: Numerical computing
- **scikit-learn**: ML utilities
- **matplotlib, seaborn, plotly**: Data visualization

#### UI & Utilities
- **streamlit**: Web application framework
- **python-dotenv**: Environment variable management
- **PyYAML**: Configuration files
- **pydantic**: Data validation

---

## Key Patterns & Conventions

### 1. Configuration Management

All applications use a `CFG` class for centralized configuration:

```python
class CFG:
    # Feature Flags
    USE_OLLAMA = True          # Local inference
    USE_FAISS = True           # Vector store selection
    USE_RAG = True             # Enable RAG pipeline
    USE_WANDB = True           # Experiment tracking
    USE_OPIK = True            # LLM tracing

    # Model Selection
    model2 = "google/gemma-1.1-2b-it"
    embedModel3 = "BAAI/bge-base-en-v1.5"

    # Parameters
    maxToken = 512
    chunk_size = 600
    chunk_overlap = 50
```

**Convention**: Always check `CFG` class at the top of files to understand feature toggles and model choices.

### 2. RAG Pipeline Pattern

All RAG implementations follow this standard flow:

```python
# 1. Document Loading
text = getPDFData(pdf_files)

# 2. Text Chunking
chunks = getTextChunks(text, chunk_size=600, overlap=50)

# 3. Embedding & Vector Store
embeddings = embeddingModelInit(model_name)
vector_store = FAISS.from_texts(chunks, embeddings)
vector_store.save_local("faiss_index")

# 4. Retrieval
retriever = vector_store.as_retriever(
    search_type="mmr",  # Maximum Marginal Relevance for diversity
    search_kwargs={"k": 3}
)
docs = retriever.invoke(user_question)

# 5. Context Assembly
context = "\n\n".join([doc.page_content for doc in docs])

# 6. Prompt Construction
prompt = PromptTemplate.format(question=user_question, context=context)

# 7. LLM Generation
response = llm.invoke(prompt)
```

**Convention**: Always use MMR (Maximum Marginal Relevance) for retrieval to balance relevance and diversity.

### 3. Multi-Format Document Extraction

Use PyMuPDF for comprehensive extraction:

```python
def getPDFData(pdf_files):
    full_text = ""
    for pdf in pdf_files:
        pdf_bytes = pdf.getvalue()
        pdf_reader = pymupdf.open(stream=pdf_bytes)

        for page in pdf_reader:
            # Extract text
            text = extractTextFromPage(page)

            # Extract tables
            tables = extractTableFromPage(page)

            # Extract images (optional)
            images = extractImageFromPage(page)

            full_text += text

    return full_text
```

**Convention**: Use PyMuPDF (`pymupdf`) over PyPDF2 for multi-modal extraction needs.

### 4. AI Agent Pattern (CrewAI)

CrewAI agents follow this structure:

```python
# 1. Define Tools
@tool
def pdf_search_tool(query: str) -> str:
    """Search PDF documents"""
    return results

# 2. Define Agents
agent = Agent(
    role="Document Analyzer",
    goal="Extract structured data from bank statements",
    backstory="Expert financial document analyst",
    tools=[pdf_search_tool, rag_tool],
    llm=llm_instance,
    verbose=True
)

# 3. Define Tasks
task = Task(
    description="Parse bank statement and extract transactions",
    agent=agent,
    expected_output="JSON with transaction details"
)

# 4. Create Crew
crew = Crew(
    agents=[agent1, agent2],
    tasks=[task1, task2],
    process=Process.sequential  # or Process.hierarchical
)

# 5. Execute
result = crew.kickoff()
```

**Convention**: Always define clear roles, goals, and expected outputs for agents.

### 5. Evaluation Pattern

Use DeepEval for comprehensive LLM evaluation:

```python
from deepeval import evaluate
from deepeval.metrics import ContextualRelevancyMetric, AnswerRelevancyMetric

# Define test cases
test_case = LLMTestCase(
    input="What was my total spending in January?",
    actual_output=response,
    retrieval_context=retrieved_docs,
    expected_output=ground_truth  # optional
)

# Configure metrics
metrics = [
    ContextualRelevancyMetric(threshold=0.7),
    AnswerRelevancyMetric(threshold=0.7)
]

# Run evaluation
results = evaluate([test_case], metrics)
```

**Convention**: Set threshold at 0.7 for production-grade quality.

### 6. Environment Variables

Always use `.env` files for sensitive data:

```bash
# .env file
GOOGLE_API_KEY=your_gemini_api_key
OPENAI_API_KEY=your_openai_key
WANDB_API_KEY=your_wandb_key
OPIK_API_KEY=your_opik_key
```

**Convention**: Never commit `.env` files. Use `.env.example` templates.

### 7. Vector Store Persistence

Always persist vector stores for reuse:

```python
# Save
vector_store.save_local("faiss_index")

# Load
embeddings = embeddingModelInit(model_name)
vector_store = FAISS.load_local(
    "faiss_index",
    embeddings,
    allow_dangerous_deserialization=True  # only if you trust the source
)
```

**Convention**: Keep vector indices in dedicated directories (`faiss_index/`, `chroma_db/`).

---

## Development Workflows

### Setting Up Development Environment

```bash
# 1. Clone repository
git clone <repo-url>
cd AI-Bank-Statement-Document-Automation-By-LLM-And-Personal-Finanical-Analysis-Prediction

# 2. Create virtual environment
python -m venv venv
source venv/bin/activate  # Linux/Mac
# or
venv\Scripts\activate  # Windows

# 3. Install dependencies
pip install -r src/requirements.txt

# 4. For YOLO development
pip install -r src/yolo-base-layout-analysis/requirements.txt

# 5. Install Tesseract OCR (Linux)
chmod +x install-pytesseract-for-linux.sh
./install-pytesseract-for-linux.sh

# 6. Setup environment variables
cp src/gemini-version/.env.example src/gemini-version/.env
# Edit .env and add your API keys

# 7. Install Ollama (for local models)
# Visit: https://ollama.ai/download
ollama pull llama3.2
ollama pull gemma2
```

### Running Applications

#### Gemini Version (API-based)
```bash
cd src/gemini-version
streamlit run apps.py
# Access at: http://localhost:8501
```

#### Local Multimodel Version
```bash
cd src/local-multimodel-version
./run-apps.sh
# Access at: http://localhost:8501
```

#### Development Notebooks
```bash
cd src/dev
jupyter notebook

# Open any notebook:
# - ai_agent_dev.ipynb (CrewAI agents)
# - ai_bank_statement_dev.ipynb (RAG testing)
# - RAG_algorthm_test.ipynb (Algorithm benchmarks)
```

### Common Development Tasks

#### Adding a New Embedding Model

1. Add model to `CFG` class:
```python
class CFG:
    embedModel4 = "sentence-transformers/all-mpnet-base-v2"
```

2. Update initialization:
```python
def embeddingModelInit(model_name):
    return HuggingFaceEmbeddings(
        model_name=model_name,
        model_kwargs={'device': 'cpu'},  # or 'cuda'
        encode_kwargs={'normalize_embeddings': False}
    )
```

#### Adding a New LLM Provider

1. Update `CFG` flags:
```python
class CFG:
    USE_ANTHROPIC = True
```

2. Initialize in LLM setup:
```python
if CFG.USE_ANTHROPIC:
    from langchain_anthropic import ChatAnthropic
    llm = ChatAnthropic(model="claude-3-sonnet-20240229")
```

#### Creating a New CrewAI Tool

```python
from crewai_tools import BaseTool

class CustomSearchTool(BaseTool):
    name: str = "Custom Search"
    description: str = "Searches custom database"

    def _run(self, query: str) -> str:
        # Implementation
        return results
```

#### Adding Evaluation Metrics

```python
from deepeval.metrics import FaithfulnessMetric

# Add to evaluation pipeline
metrics = [
    ContextualRelevancyMetric(threshold=0.7),
    AnswerRelevancyMetric(threshold=0.7),
    FaithfulnessMetric(threshold=0.7)  # New metric
]
```

### Testing Workflow

1. **Unit Testing**: Test individual functions
```bash
pytest tests/  # (create tests/ directory)
```

2. **Integration Testing**: Test RAG pipeline end-to-end
```bash
# Run notebooks in src/dev/
jupyter notebook ai_bank_statement_dev.ipynb
```

3. **LLM Evaluation**: Use DeepEval or W&B
```python
# In notebooks or deepeval_framework.py
results = evaluate(test_cases, metrics)
```

### Git Workflow

Current branch: `claude/add-claude-documentation-Qb3d3`

```bash
# Always work on feature branches starting with claude/
git checkout -b claude/feature-name

# Commit with clear messages
git add .
git commit -m "feat: Add new embedding model support"

# Push to remote
git push -u origin claude/feature-name

# Create PR when ready
gh pr create --title "Add feature" --body "Description"
```

---

## Entry Points & Key Files

### Application Entry Points

| Entry Point | Type | Purpose | Command |
|-------------|------|---------|---------|
| `src/gemini-version/apps.py` | Streamlit | Gemini API app | `streamlit run apps.py` |
| `src/local-multimodel-version/app.py` | Streamlit | Local model app | `./run-apps.sh` |
| `src/dev/ai_agent_dev.ipynb` | Jupyter | CrewAI development | `jupyter notebook` |
| `src/dev/ai_bank_statement_dev.ipynb` | Jupyter | RAG testing | `jupyter notebook` |

### Critical Files for AI Assistants

#### Configuration Files
- `src/requirements.txt` - Core dependencies (59 packages)
- `src/gemini-version/.env` - API keys
- `CFG` class in each app - Feature flags and model selection

#### Core Application Files
- `src/gemini-version/apps.py:162` - Gemini app implementation
- `src/local-multimodel-version/app.py:367` - Local model app
- `src/dev/deepeval_framework.py:117` - Evaluation framework

#### Development Notebooks
- `src/dev/ai_agent_dev.ipynb` - CrewAI agent patterns (68 cells)
- `src/dev/ai_bank_statement_dev.ipynb` - Document processing flow
- `src/dev/RAG_algorthm_test.ipynb` - RAG benchmarking

### Key Functions Reference

| Function | File | Purpose |
|----------|------|---------|
| `getPDFText()` | gemini-version/apps.py | Extract text from PDFs |
| `getPDFData()` | local-multimodel-version/app.py | Multi-modal extraction |
| `getTextChunks()` | Both apps | Text chunking |
| `embeddingModelInit()` | Both apps | Load embedding model |
| `getVectorStore()` | Both apps | Create FAISS index |
| `userQuery()` | local-multimodel-version/app.py | RAG query handler |
| `generateResponse()` | local-multimodel-version/app.py | Direct LLM inference |

---

## Data Flow

### Complete RAG Pipeline

```
PDF Upload
    ↓
[Multi-Modal Extraction]
├─ Text: PyMuPDF native extraction
├─ Tables: PyMuPDF table detection
├─ Images: PNG/JPEG extraction
└─ Metadata: Page numbers, source
    ↓
[Text Preprocessing]
├─ Remove extra whitespace
├─ Normalize encoding
└─ Optional PII masking
    ↓
[Semantic Chunking]
├─ RecursiveCharacterTextSplitter
├─ chunk_size: 600 tokens
├─ chunk_overlap: 50 tokens
└─ Preserve sentence boundaries
    ↓
[Embedding Generation]
├─ Model: BAAI/bge-base-en-v1.5 (default)
├─ Dimension: 768
├─ Device: CPU/CUDA auto-detect
└─ Batch processing for efficiency
    ↓
[Vector Store Creation]
├─ FAISS index creation
├─ Add embeddings + metadata
├─ Persist to disk (faiss_index/)
└─ Ready for retrieval
    ↓
[User Query]
    ↓
[Query Embedding]
├─ Same embedding model
└─ Single vector generation
    ↓
[Retrieval (MMR)]
├─ Similarity search
├─ Diversity filtering
├─ Top-k=3 documents
└─ Return with metadata
    ↓
[Context Assembly]
├─ Concatenate retrieved chunks
├─ Add source attribution
└─ Limit total context size
    ↓
[Prompt Construction]
├─ System prompt
├─ Context injection
├─ User question
└─ Output format specification
    ↓
[LLM Generation]
├─ Model: Gemma-2B, Llama3, or API model
├─ Parameters: temp=0.3, max_tokens=512
└─ Safety filters applied
    ↓
[Post-Processing]
├─ Parse output
├─ Format response
└─ Add citations
    ↓
[Streamlit Display]
└─ Show to user
```

---

## Best Practices for AI Assistants

### When Modifying Code

1. **Read Before Editing**: Always read existing files before making changes
   ```python
   # Good: Read first
   Read("src/local-multimodel-version/app.py")
   # Then: Edit specific sections
   ```

2. **Preserve Configuration Patterns**: Maintain the `CFG` class structure
   - Add new flags, don't remove existing ones
   - Keep feature toggles at the top
   - Document new options

3. **Follow RAG Conventions**:
   - Use MMR retrieval for diversity
   - Default k=3 for retrieved documents
   - Chunk size 600, overlap 50
   - Always persist vector stores

4. **Maintain Evaluation**:
   - Add test cases for new features
   - Use DeepEval metrics (threshold=0.7)
   - Log experiments to W&B
   - Trace with Opik for production

5. **Vector Store Management**:
   - Save indices after creation: `vector_store.save_local()`
   - Use consistent directory names: `faiss_index/`, `chroma_db/`
   - Include embeddings model info in metadata

6. **Error Handling**:
   - Wrap LLM calls in try-except
   - Validate PDF uploads before processing
   - Check vector store existence before loading
   - Handle API rate limits gracefully

### When Adding New Features

1. **Update CFG First**: Add feature flags to configuration
2. **Create Development Notebook**: Test in `src/dev/` first
3. **Add to Existing App**: Integrate into appropriate version
4. **Update Requirements**: Add new dependencies to `requirements.txt`
5. **Document Changes**: Update this CLAUDE.md

### When Debugging

1. **Check CFG Settings**: Verify feature flags are enabled
2. **Verify API Keys**: Ensure `.env` file has correct keys
3. **Check Vector Store**: Confirm `faiss_index/` exists and is valid
4. **Model Loading**: Verify models are downloaded (Ollama) or accessible (API)
5. **Use Verbose Mode**: Enable `verbose=True` in LangChain/CrewAI
6. **Check Logs**: Review W&B or Opik traces for LLM behavior

### Code Style Conventions

1. **Imports**: Group by standard lib, third-party, local
2. **Functions**: Use descriptive names (e.g., `getPDFData`, not `get_data`)
3. **Classes**: PascalCase for classes (`CFG`, `DeepEvalFramework`)
4. **Variables**: camelCase for variables (`maxToken`, `embedModel`)
5. **Constants**: UPPER_CASE for constants (`USE_OLLAMA`, `USE_FAISS`)

### Performance Optimization

1. **Use FAISS for Speed**: Primary vector store for production
2. **Enable Quantization**: Use BitsAndBytes for local LLMs (4-bit)
3. **Batch Processing**: Process multiple documents together
4. **Cache Embeddings**: Persist and reuse vector stores
5. **MMR vs Similarity**: MMR for diverse results, similarity for precise matches
6. **Token Limits**: Respect `maxToken` settings to avoid OOM

---

## Common Issues & Solutions

### Issue: "Model not found" with Ollama

**Solution**:
```bash
# Pull the model first
ollama pull llama3.2
ollama pull gemma2

# Verify available models
ollama list
```

### Issue: FAISS "allow_dangerous_deserialization" error

**Solution**:
```python
vector_store = FAISS.load_local(
    "faiss_index",
    embeddings,
    allow_dangerous_deserialization=True  # Add this parameter
)
```

### Issue: CUDA out of memory

**Solution**:
```python
# Use 4-bit quantization
CFG.USE_4BIT = True

# Or switch to CPU
CFG.DEVICE = "cpu"

# Reduce batch size
CFG.maxToken = 256  # from 512
```

### Issue: Poor retrieval results

**Solution**:
```python
# 1. Increase k value
retriever = vector_store.as_retriever(
    search_kwargs={"k": 5}  # from 3
)

# 2. Try different embedding models
embeddings = embeddingModelInit("BAAI/bge-m3")  # Multilingual

# 3. Adjust chunk size
chunks = getTextChunks(text, chunk_size=800)  # from 600
```

### Issue: API rate limits

**Solution**:
```python
# Add retry logic
from tenacity import retry, stop_after_attempt, wait_exponential

@retry(stop=stop_after_attempt(3), wait=wait_exponential(multiplier=1, min=2, max=10))
def call_llm_with_retry(prompt):
    return llm.invoke(prompt)
```

---

## Model Selection Guide

### Embedding Models

| Model | Size | Language | Use Case |
|-------|------|----------|----------|
| `BAAI/bge-base-en-v1.5` | 109M | English | General purpose (default) |
| `BAAI/bge-m3` | 567M | Multilingual | International documents |
| `intfloat/multilingual-e5-small` | 118M | Multilingual | Lightweight multilingual |
| `sentence-transformers/all-mpnet-base-v2` | 109M | English | High quality retrieval |

**Recommendation**: Use `BAAI/bge-base-en-v1.5` for English-only, `BAAI/bge-m3` for multilingual.

### LLM Models

| Model | Size | Type | Use Case |
|-------|------|------|----------|
| Google Gemini Pro | API | Commercial | Production, high quality |
| Gemma-2-9B | 9B | Local | Local inference, good quality |
| Llama3.2-8B | 8B | Local | General purpose, fast |
| Qwen-2.5-7B | 7B | Local | Multilingual, coding |
| DeepSeek-R1-1.5B | 1.5B | Local | Reasoning, lightweight |

**Recommendation**:
- **Development**: Gemma-2B or Llama3.2-3B (fast iteration)
- **Production (Local)**: Gemma-2-9B or Llama3.2-8B (quality)
- **Production (API)**: Google Gemini Pro or Claude (best quality)

### Vector Databases

| Database | Storage | Features | Use Case |
|----------|---------|----------|----------|
| FAISS | Local | Fast, efficient | Default choice, local apps |
| Chroma | Local/Cloud | Metadata filtering | Persistent storage needed |
| Qdrant | Cloud | Advanced filtering | Production, scalability |
| Pinecone | Cloud | Managed | Enterprise, high traffic |

**Recommendation**: Start with FAISS, move to Qdrant for production scale.

---

## Evaluation Metrics

### DeepEval Metrics

| Metric | Description | Threshold | Priority |
|--------|-------------|-----------|----------|
| ContextualRelevancy | Context matches query | 0.7 | High |
| AnswerRelevancy | Answer addresses question | 0.7 | High |
| ContextualPrecision | Relevant info ratio | 0.7 | Medium |
| ContextualRecall | Coverage of context | 0.7 | Medium |
| Faithfulness | Answer grounded in context | 0.8 | High |

### RAGAS Metrics

- **Context Precision**: Relevant context ranking
- **Context Recall**: Retrieved context completeness
- **Answer Relevancy**: Answer-query alignment
- **Faithfulness**: Factual consistency

**Recommendation**: Use DeepEval for development, RAGAS for production monitoring.

---

## Roadmap & Future Enhancements

Based on code analysis, planned improvements include:

1. **Advanced RAG Techniques**
   - Query rewriting
   - Re-ranking with cross-encoders
   - Auto-merging retrieval
   - Hypothetical document embeddings (HyDE)

2. **Enhanced Document Processing**
   - Improved table extraction
   - Chart/graph understanding with vision models
   - Better layout analysis with LayoutLM
   - Multi-page document coherence

3. **Agent Improvements**
   - Hierarchical agent structures
   - Tool learning and creation
   - Memory persistence across sessions
   - Multi-agent collaboration patterns

4. **Production Features**
   - REST API backend (FastAPI)
   - User authentication
   - Document versioning
   - SQL database for structured data
   - Batch processing pipelines

5. **Evaluation & Monitoring**
   - Real-time performance dashboards
   - A/B testing framework
   - User feedback loop
   - Cost optimization

---

## Resources & References

### Documentation
- **LangChain**: https://python.langchain.com/docs/
- **CrewAI**: https://docs.crewai.com/
- **DeepEval**: https://docs.confident-ai.com/
- **Streamlit**: https://docs.streamlit.io/
- **FAISS**: https://faiss.ai/

### Related Projects
- **YOLO Document Layout**: https://github.com/johnsonhk88/yolo-base-doc-layout-detection

### Key Papers
- **RAG**: "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks"
- **BGE Embeddings**: "C-Pack: Packaged Resources To Advance General Chinese Embedding"
- **YOLO**: "You Only Look Once: Unified, Real-Time Object Detection"

---

## Quick Reference Commands

```bash
# Setup
python -m venv venv && source venv/bin/activate
pip install -r src/requirements.txt

# Run Gemini version
cd src/gemini-version && streamlit run apps.py

# Run Local version
cd src/local-multimodel-version && ./run-apps.sh

# Development
cd src/dev && jupyter notebook

# Install Ollama models
ollama pull llama3.2 && ollama pull gemma2

# Git workflow
git checkout -b claude/feature-name
git add . && git commit -m "feat: description"
git push -u origin claude/feature-name
```

---

## Contact & Support

- **Issues**: Create GitHub issues for bugs or feature requests
- **Documentation**: Update this CLAUDE.md for major changes
- **Experiments**: Use W&B/Opik for tracking and sharing results

---

**Last Updated**: 2026-01-08
**Version**: 1.0.0
**Maintained By**: AI Development Team
