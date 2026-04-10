# MedIQ - Medical Document Intelligence Platform

[![Python 3.12+](https://img.shields.io/badge/python-3.12+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Engine: Microsoft Presidio](https://img.shields.io/badge/Engine-Microsoft%20Presidio-brightgreen)](https://github.com/microsoft/presidio)
[![NLP: spaCy](https://img.shields.io/badge/NLP-spaCy-blueviolet)](https://spacy.io/)
[![Azure OpenAI](https://img.shields.io/badge/Azure-OpenAI%20GPT--4.1-0078D4)](https://azure.microsoft.com/en-us/products/ai-services/openai-service/)
[![Framework: FastAPI](https://img.shields.io/badge/Framework-FastAPI-009688)](https://fastapi.tiangolo.com/)
[![LangSmith](https://img.shields.io/badge/Observability-LangSmith-00d084)](https://smith.langchain.com/)

## Quick Overview

MedIQ (Medical Insight & Query) is an enterprise-grade, privacy-first medical document intelligence platform that transforms unstructured medical records into actionable insights through two primary capabilities:

1. **Automated Summarization** – Converts raw medical PDF documents into comprehensive, structured reports with medical indices and timelines
2. **Verifiable Q&A (RAG)** – Enables users to ask questions about document contents with retrieved, cited answers verified against source material

### Key Differentiators

- **Privacy-First Design** – Automatic PII redaction before any LLM processing
- **Hybrid AI Strategy** – Specialized models for specific tasks (OCR, summarization, routing, verification)
- **Hierarchical Intelligence** – Advanced document navigation with RAPTOR-style hierarchical indexing
- **Deep Reasoning (RLM)** – Optional recursive language model processing for complex analytical questions
- **Enterprise Ready** – Rate limiting, observability, and comprehensive security controls

---

## The Big Picture: 5-Step Pipeline

When you upload a medical PDF, it flows through 5 processing steps sequentially:

```mermaid
flowchart TD
    A["📄 User Uploads PDF"] --> B["🔍 Stage 1: Extract Text (OCR)"]
  B --> B1["🧹 Stage 1b: Clean & Normalize Text"]
  B1 --> C["🛡️ Stage 2: Remove Private Info (Redaction)"]
  C --> D["📚 Stage 3: Break into Chunks & Index (Ingestion)"]
  D --> E["📋 Stage 4: Generate Summary (Summarization)"]
    E --> F["✅ Summary appears in UI"]
    
    style A fill:#e1f5fe
    style F fill:#c8e6c9
```

Each stage takes output from the previous stage and adds its own value.

---

## Stage 1: Extract Text (OCR) 🔍

**What happens:**

- Your PDF file is sent to Azure Document Intelligence (Azure OCR service)
- Document Intelligence reads the PDF and extracts all text as markdown, page by page
- The system adds "page markers" to remember which text came from which page

**Why page markers matter:**

- Later, when you ask a question and get an answer, the system can say "this came from Page 3 of your document"
- Enables precise citations: "See page 5" is more useful than no reference

**If it fails:**

- Corrupted PDF, unsupported format, or file too large (>25MB)
- Pipeline stops and shows you an error

**Key insight:** This stage is about **raw data extraction with location tracking**.

---

## Stage 2: Remove Private Information (Redaction) 🛡️

**What happens:**

- The extracted text undergoes a **two-pass redaction process** using `Presidio` and `SpaCy` for advanced PII detection:
  1. **First Pass (Broad Detection):** Identifies common PII like emails, phone numbers, SSNs, and Canadian provincial health numbers using pattern-based and contextual recognizers.
  2. **Second Pass (Refinement):** Employs a `PatientNameRecognizer` to accurately detect patient names, distinguishing them from healthcare provider titles using contextual filtering and syntactic role analysis.
- Identified PII entities are replaced with generic placeholders (e.g., `[PATIENT_NAME_REDACTED]`, `[HEALTH_NUMBER_REDACTED]`).
- Redaction statistics are generated for transparency and auditing.

**Why this matters:**

- **Enhanced Accuracy & Compliance:** The multi-pass approach significantly improves the precision of PII detection, especially for complex entities, ensuring higher compliance with privacy regulations like those in Canadian healthcare.
- **Robust Privacy Protection:** Sensitive patient information is effectively removed *before* any data is processed by Large Language Models (LLMs), minimizing privacy risks.
- **Trust & Auditability:** Detailed redaction results confirm that sensitive data has been handled, building user trust and providing clear audit trails.

**Key insight:** This stage is about **privacy protection before any AI processing**.

---

## Stage 3: Break Into Chunks & Index (Ingestion) 📚

**What happens:**

1. **Recursive Hierarchical Chunking:**
   - The clean text is split into a "tree" structure (Chapters → Sections → Paragraphs)
   - Preserves the logical flow of the document (unlike standard "flat" chunking)
   - **Medical Annotation:** Scans for terms and cross-references (e.g., links "See Page 5" to the actual page)

2. **Semantic Summarization (Async):**
   - Each chunk/section is summarized by **GPT-4.1-Mini**
   - Creates a "Medical Index" that allows the system to search by *concept*, not just keyword
   - Processed in massive parallel batches for speed

3. **Table of Contents Generation:**
   - Creates a master map of the document to guide the AI Router

**Why hierarchy matters?**
- Medical documents are structured. A "flat" search might find a keyword in the wrong section (e.g., a "History" of cancer vs. "Current Diagnosis" of cancer). Hierarchy ensures context is preserved.

**Output:** A structured, annotated document index ready for smart routing

**Key insight:** This stage is about **structuring data for intelligent retrieval**.

---

## Stage 4: Generate Medical Summary 📋

... (remains similar)

---

## How Q&A Works 💬

When you ask a question in the chat interface, a different process kicks in:

```mermaid
sequenceDiagram
    participant User
    participant Router
    participant Generator
    participant Verifier
    participant Scorer
    
    User->>Router: "What medications is the patient on?"
    Router->>Router: Reasoning Pass (Think)
    Router->>Router: Selection Pass (Choose)
    Router->>Generator: Selected chunks
    Generator->>Generator: Write answer with citations
    Generator->>Verifier: Answer + source chunks
    Verifier->>Verifier: Check answer against sources
    Verifier->>Scorer: Verification result
    Scorer->>Scorer: Calculate confidence (0-100%)
    Scorer->>User: Answer with confidence badge
```

> **Note:** For complex queries, MedIQ supports **Deep Reasoning (RLM)**—an advanced mode that uses code generation and iterative analysis. See the [Deep Reasoning](#deep-reasoning-api-optional-feature) section for details.

### Step 1: Hierarchical Routing (The "GPS")

**What happens:**

MedIQ uses an advanced **Hierarchical Router** that goes beyond simple semantic search:

- **Query Classification:** First classifies the query complexity (simple, moderate, complex) to determine how many sections to examine
- **Reasoning Pass:** The AI looks at the Table of Contents and "thinks" about where the answer should be
  - *Example:* "The user asked about heart rate. I should check the 'Vitals' section and the 'Cardiology Consult' note."
- **Selection Pass:** It selects the specific chunks identified in the reasoning pass.
- **Drill-Down:** If a section is too broad, it "drills down" into sub-sections to find precise data.
- **Cross-Reference Resolution:** Automatically resolves references like "See Page 5" or "Pathology Report" to include those sections.

**Why this is better:**
- Standard RAG just guesses based on keywords.
- Hierarchical Routing acts like a human researcher: checks the index, finds the chapter, then reads the paragraph.
- RAPTOR-style hierarchical indexing groups chunks for better semantic understanding

**Result:** Extremely high precision, even for specific details buried in long documents.

### Step 2: Answer Generation

**What happens:**

- Selected chunks are combined into one context block
- Prompt enforces: "Answer using ONLY these chunks. Every claim must cite its source."
- AI generates answer with embedded citations

---

## Cost/Latency Optimization: CAG Prompt-Prefix Caching

MedIQ uses **CAG (Cache-Augmented Generation)** via **Azure OpenAI prompt-prefix caching**.

**What it means (simple):**

- We send large, stable document context first.
- We send the changing question last.
- Azure can cache the shared prefix and report cached token usage.

**Implementation detail:** LLM calls in routing and answer generation use a two-user-message pattern:

1. User message (static): document context / chunk summaries / ToC
2. User message (dynamic): question + per-call task instructions

**What you’ll see in logs (when Azure reports cached tokens):**

```text
[cache] CAG HIT (LLM): 1024/2090 prompt tokens cached (49%)
```

**Example answer:**
"The patient has cardiomyopathy [medical_report.pdf - Page 2] with an ejection fraction of 25-30% [echo_report.pdf - Page 3]. Current medications include Metoprolol and Perindopril [physician_note.pdf - Page 5]."

---

## Approximate Cost Example (CAD)

Assumptions (example workload):

- **50-page OCR (Read + Add-On):** $0.65 CAD
- **Summary (gpt-4.1-mini):** 20K input, 3K output = $0.030 CAD per summary
- **Standard Q (gpt-4.1-mini):** 4K input, 800 output = $0.0040 CAD × 10 questions
- **Deep Reasoning Q (gpt-4.1):** 6K input, 1K output = $0.030 CAD × 5 questions

Estimated total for the above workload:

- **$0.87 CAD**

Notes:

- CAD values are approximate and depend on your Azure pricing tier and region.
- These numbers use the exchange rate of 1 USD = 1.36 CAD.
- Actual token usage varies with prompt length and response size.

### Step 3: Verification

**What happens:**

- Independent LLM reads the answer and source chunks
- Checks: Does the answer match the chunks? Is anything made up?
- Returns: "accurate" or "inaccurate" with explanation

**Why this matters:**

- LLMs sometimes "hallucinate" facts not in the source
- Medical domain requires trust
- Verification catches these mistakes

### Step 4: Quality Scoring

**What happens:**

- System calculates confidence based on:
  - Was answer verified? (40 points)
  - How many citations? (40 points max)
  - How many chunks used? (20 points max)
- Final score 0-100%

**Example scoring:**

- Answer is verified: +40%
- Has 3 citations: +40%
- Uses 2 chunks: +20%
- **Total: 100% confidence** ✅

**User sees:** "Confidence: 85% (verified, 2 citations)"

---

## The Central Brain: Pipeline Context

Imagine a data folder that flows through the pipeline and collects information:

```mermaid
flowchart TD
    A["📁 Empty Context"] --> B["Stage 1: +raw_text"]
    B --> C["Stage 2: +clean_text, +redaction_stats"]
    C --> D["Stage 3: +chunks, +chunk_summaries"]
    D --> E["Stage 4: +summary_result"]
    E --> F["📁 Full Context → Ready for Q&A"]
    
    style A fill:#fff3e0
    style F fill:#c8e6c9
```

This "folder" is called `PipelineContext`. Every stage reads what came before and adds to it. This design means:

- All data is preserved (useful for debugging)
- Downstream stages have access to everything
- Easy to see the entire processing history

---

## Configuration: The Settings Hub

All external services are configured in one place (`core/config.py` and `core/settings.py`):

### Azure OpenAI Configuration

| Variable | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `AZURE_OPENAI_API_KEY` | Yes | - | Azure OpenAI API key |
| `AZURE_OPENAI_ENDPOINT` | Yes | - | Azure OpenAI endpoint URL |
| `AZURE_OPENAI_API_VERSION` | No | `2024-08-01-preview` | API version |
| `AZURE_OPENAI_DEPLOYMENT_MAIN` | No | `gpt-4.1` | Main deployment for deep reasoning |
| `AZURE_OPENAI_DEPLOYMENT_MINI` | No | `gpt-4.1-mini` | Mini deployment for generation/verification |
| `AZURE_OPENAI_DEPLOYMENT_NANO` | No | `gpt-4.1-nano` | Nano deployment for routing |
| `AZURE_OPENAI_TIMEOUT_SECONDS` | No | `60` | Request timeout (5-300) |
| `AZURE_OPENAI_MAX_RETRIES` | No | `3` | Maximum retry attempts (1-10) |

### Document Intelligence Configuration

| Variable | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `DOCINT_API_KEY` | Yes | - | Document Intelligence API key |
| `DOCINT_API_ENDPOINT` | Yes | - | Document Intelligence endpoint URL |
| `DOCINT_MODEL_ID` | No | `prebuilt-layout` | Model identifier |

### Application Settings

| Variable | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `LOG_LEVEL` | No | `INFO` | Logging level |
| `RAG_CHUNK_SIZE` | No | `14` | Sentences per chunk |
| `RAG_CHUNK_OVERLAP_PERCENT` | No | `30` | Chunk overlap percentage |
| `RAG_TOP_K` | No | `5` | Number of chunks to retrieve |
| `SESSION_TIMEOUT_MINUTES` | No | `30` | Session timeout |

### Routing Configuration

| Variable | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `ROUTING_MAX_ROUTING_RETRIES` | No | `2` | Max routing retries |
| `ROUTING_MIN_SELECTED_CHUNKS` | No | `2` | Minimum chunks to select |
| `ROUTING_MAX_SELECTED_CHUNKS` | No | `5` | Maximum chunks to select |
| `ROUTING_CONFIDENCE_THRESHOLD` | No | `0.5` | Relevance cutoff (0.0-1.0) |

### Hierarchical Navigation Configuration

| Variable | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `HIERARCHY_RAPTOR_GROUP_SIZE` | No | `5` | Chunks per RAPTOR summary group |
| `HIERARCHY_MAX_ROUTING_DEPTH` | No | `2` | Maximum tree drill-down levels |
| `HIERARCHY_MAX_CROSS_REFERENCE_HOPS` | No | `1` | Reference jump limit |
| `HIERARCHY_MAX_CROSS_REFERENCE_ADDITIONS` | No | `3` | Auto-included sections cap |

### Deep Reasoning (RLM) Configuration

| Variable | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `RLM_ENABLED` | No | `true` | Enable/disable Deep Reasoning |
| `RLM_MAX_RECURSION_DEPTH` | No | `1` | Max recursion depth |
| `RLM_MAX_SUB_QUERIES` | No | `10` | Max sub-queries per request |
| `RLM_TIMEOUT_SECONDS` | No | `120` | Hard timeout (30-300) |
| `RLM_MAX_SUB_CONTEXT_CHARS` | No | `12000` | Sub-query context truncation |
| `RLM_REPL_EXECUTION_TIMEOUT` | No | `30.0` | REPL timeout (5-120) |
| `RLM_SUB_QUERY_TIMEOUT` | No | `20.0` | Sub-LLM call timeout |
| `RLM_MAX_BATCH_WORKERS` | No | `5` | Parallel workers for batch |

### Rate Limiting Configuration

| Variable | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `RATELIMIT_QUERY_PER_MINUTE` | No | `10` | Queries allowed per minute |
| `RATELIMIT_PROCESS_PER_HOUR` | No | `5` | Processes allowed per hour |

### Optimization Settings

| Variable | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `OPTIMIZATION_ENABLE_ADAPTIVE_OVERLAP` | No | `true` | Enable adaptive chunking |
| `OPTIMIZATION_MAX_ROUTING_CHUNKS` | No | `4` | Max chunks for routing |
| `OPTIMIZATION_CHUNK_SUMMARY_MAX_WORDS` | No | `15` | Words per chunk summary |

### Optional Configuration

| Variable | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `LANGCHAIN_API_KEY` | No | - | LangSmith tracing key |
| `API_URL` | No | `http://localhost:8000` | FastAPI URL |

---

## LLM Prompts: The Instructions

All prompts are stored in one YAML file (`core/prompts.yaml`):

- **Medical Summary Prompt:** "Extract diagnoses, medications, timeline..."
- **Chunk Summarizer Prompt:** "Summarize this paragraph in 1-2 sentences..."
- **Router Prompt:** "Which chunks relate to this question?"
- **Answer Generator Prompt:** "Answer using only these chunks with citations..."
- **Verification Prompt:** "Is this answer grounded in the source text?"

Non-developers can modify these prompts to improve quality without touching code.

---

## Error Handling: Graceful Degradation

**What happens if something fails:**

1. **OCR fails** → Show error, stop pipeline
2. **Redaction fails** → Log error, continue anyway (unlikely)
3. **Ingestion fails** → Show error, stop pipeline
4. **Summarization fails** → Show error, no summary displayed
5. **Q&A routing fails** → Return "no relevant information found"
6. **Q&A verification fails** → Return answer with low confidence

The system tries to recover when possible, but stops gracefully if critical stages fail.

---

## Performance Considerations

**What's fast:**

- Redaction (regex pattern matching, instant)
- Routing (one LLM call)
- Verification (one LLM call)

**What's slow:**

- OCR (calls external API, 30-60 seconds for large PDF)
- Summarization (complex LLM reasoning, 20-40 seconds)
- Chunk summarization (1 LLM call per chunk, processed asynchronously in batches)

**Async Processing:**

- Chunk summarization uses `asyncio` with `AsyncAzureOpenAI` client
- Batched async/await pattern for efficient I/O-bound operations
- Multiple PDFs can be processed simultaneously
- Overall pipeline latency: ~2-3 minutes for typical medical document

### Optimization & Efficiency ⚡

**Adaptive Overlap:**

- `TextChunker` dynamically calculates overlap using `_calculate_adaptive_overlap()`
- Intelligently overlaps when necessary (mid-sentence/mid-concept)
- Reduces total chunk count by ~15-20% without losing context

**Prompt Optimization:**

- Concise prompts reduce token usage by ~15-20%
- Router limits chunk selection to max 4 items for focused answers
- Chunk summaries capped at 15 words for density

**Progress Feedback:**

- Detailed UI status updates (e.g., "Summarizing 20/85 chunks...")
- Keeps user informed during processing steps

---

## Observability & Metrics

**Step-Level Tracking:**

- `MetricsCollector` singleton tracks performance across all pipeline steps
- Structured logging with duration, status, and metadata for each operation
- `measure_step` context manager for easy instrumentation of any code block

**LangSmith Integration:**

- All LLM calls traced via LangSmith for debugging and optimization
- Full audit trail of prompts, responses, and latencies

**Performance Logging:**

- Detailed timing for each pipeline stage (OCR, redaction, ingestion, summary)
- Step-level latency metrics for identifying bottlenecks

---

## Startup Validation

**Fail-Fast Design:**

Before processing any documents, MedIQ validates:

- ✅ Azure OpenAI connectivity (makes lightweight API call)
- ✅ Document Intelligence configuration presence
- ✅ SpaCy model availability (`en_core_web_lg`)

**Why This Matters:**

- Catches configuration errors immediately, not mid-pipeline
- Provides clear error messages for missing dependencies
- Ensures predictable behavior before user uploads documents

---

## Security & Privacy

### PII Redaction

- Two-pass redaction using Presidio and SpaCy for enhanced accuracy
- Removes emails, phones, SSNs, health numbers before any LLM processing
- Custom `PatientNameRecognizer` for context-aware name detection
- Canadian healthcare compliance (provincial health number patterns)

### Secure Logging

- `SecureLogger` wrapper automatically sanitizes logs for PII/PHI
- SSNs, emails, and phone numbers redacted from all log output
- Prevents accidental exposure in debug logs or error traces

### Input Validation

- Strict allow-list character validation for user questions
- Prompt injection prevention (removes dangerous patterns like `ignore previous instructions`)
- Control character filtering and length limits

### Error Handling

- Custom exception hierarchy (`MedIQException`, `ValidationError`, `ProcessingError`, `SecurityError`)
- Centralized `handle_error` function with correlation IDs for secure user-facing messages
- Internal details never exposed to end users

### No Persistent Storage

- System processes entirely in memory
- Nothing saved to database
- Data disappears when browser session ends

### External API Security

- Only clean, redacted text sent to Azure OpenAI
- Only extracted text sent to Document Intelligence OCR
- No full PDF transmitted outside secure channels

---

## Key Architectural Decisions Explained

### Why This Design?

1. **Linear Pipeline:** Each stage has one job, making it easy to debug and modify
2. **Context Propagation:** All data flows through one object, preserving history
3. **Service Interfaces:** Each service is loosely coupled, so you could swap providers
4. **Retry Logic:** LLM calls have exponential backoff for reliability
5. **Two-Stage Verification:** Independent verification catches AI mistakes

### What Problems Does It Solve?

- **Privacy:** PII removed before LLM processing
- **Accuracy:** Verification prevents hallucinations
- **Citations:** Page markers enable source attribution
- **Maintainability:** Clear separation of concerns
- **Extensibility:** Easy to add new processing steps

---

## The User Journey (Complete Example)

1. **Upload:** User selects `patient_report.pdf`
2. **OCR:** System extracts 50 pages of medical text with page markers
3. **Redaction:** Strips out 8 email addresses, 2 phone numbers, 1 SSN
4. **Ingestion:** Creates 120 chunks with 120 semantic summaries
5. **Summarization:** Generates 3-section medical summary with validation
6. **Display:** User sees summary in "Summary" tab
7. **Ask Question:** User types "What procedures were done?"
8. **Routing:** System selects 3 relevant chunks about procedures
9. **Generation:** AI writes answer citing the 3 chunks
10. **Verification:** Independent AI confirms answer is accurate
11. **Scoring:** Calculates 92% confidence
12. **Display:** User sees answer with confidence badge and citations

Total time: ~2-3 minutes

---

## Summary: How The Pieces Fit Together

| Component | Purpose | Input | Output |
| :--- | :--- | :--- | :--- |
| **OCR Service** | Extract text from PDF | `UploadedFile` | `OCRResult` |
| **Text Cleaning Service** | Normalize and filter extracted text | Raw text | Cleaned text |
| **Redaction Service** | Remove PII | Raw text | `RedactionResult` |
| **Ingestion Engine** (`modules/rag/_internal/ingestion`) | Create hierarchical sections + summaries | Clean text | `DocumentStructure` |
| **Summary Service** | Generate medical summary | Clean text | `SummaryResult` |
| **Routing Orchestrator** (`modules/rag/_internal/query`) | Find relevant sections | Question + structure | `RoutingResult` |
| **Query Engine** (`modules/rag/_internal/query`) | Answer questions | Question + structure | `QAResult` |
| **Quality Scorer** | Calculate answer reliability | Answer + verification | Confidence metrics |
| **Pipeline Manager** | Orchestrate entire flow | `List[UploadedFile]` | `PipelineContext` |

---

## The Brain of the System

> **PipelineManager** is the orchestrator that:
>
> 1. Runs OCRStep → gets raw text
> 2. Runs TextCleaningStep → normalizes/filter text
> 3. Runs RedactionStep → gets redacted clean text
> 4. Runs IngestionStep → builds hierarchical `DocumentStructure`
> 5. Runs SummaryStep → gets summary
> 6. Returns everything to the UI
>
> **QueryEngine** is the Q&A brain that:
>
> 1. Routes questions to relevant chunks (Semantic Routing)
> 2. Generates answers with citations (Answer Generation)
> 3. Verifies answers against sources (Verification)
> 4. Calculates confidence scores (Quality Scoring)

---

## Deployment & Running MedIQ

### Architecture Overview

MedIQ uses a **unified FastAPI architecture** that serves both the REST API and static frontend:

- **FastAPI Server** (Port 8000): Handles API endpoints, document processing, Q&A logic, AND serves the static HTML/JS frontend
- **Static Frontend** (`/static/*`): Modern HTML + Tailwind CSS + Vanilla JavaScript UI
- **Single Process**: Uvicorn serves everything from one container

### Local Development (Single Terminal)

```powershell
cd c:\GitHub\Medical-Document-Assistant
uv run uvicorn api.main:app --reload --port 8000
```

Access at: <http://localhost:8000>

### Quality Checks (Local)

```powershell
# Tests
uv run pytest -q

# Lint/format/security hooks
uv run pre-commit run --all-files

# Type checking
uv run mypy .
```

### Docker Deployment

```powershell
# Build image
docker build -t mediq:latest .

# Run with environment variables
docker run -p 8000:8000 --env-file .env mediq:latest
```

### Azure Container Apps Deployment

 For detailed deployment instructions, see [ContainerApp.md](ContainerApp.md).

 1. **Image Source:** Use the official Docker Hub image: `kbsolutions/mediq-app:v2.0.0`
 2. **Authentication:** Requires Docker Hub Personal Access Token (PAT)
 3. **Configuration:** Set environment variables for Azure OpenAI and Document Intelligence
 4. **Scale:** Configure scale-to-zero for cost optimization

### API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| GET | `/health` | Health check for Azure probes |
| POST | `/api/v1/process` | Upload PDFs, returns chunks + summary |
| POST | `/api/v1/query` | Q&A with context (supports Deep Reasoning) |
| GET | `/docs` | OpenAPI documentation |

### Deep Reasoning API (Optional Feature)

MediQ supports an optional **Deep Reasoning** mode for more thorough analysis of complex medical questions. When enabled, the system uses recursive language model processing for deeper document analysis through code generation and execution.

**When to use Deep Reasoning:**

- ✅ Complex multi-step questions requiring analysis
- ✅ Questions requiring data aggregation across sections
- ✅ Cross-referencing between multiple parts of documents
- ❌ Simple factual lookups (standard Q&A is faster)

#### Query Request with Deep Reasoning

```json
POST /api/v1/query
Content-Type: application/json

{
  "question": "What medications were prescribed and are there any interactions?",
  "chunks": [...],
  "chunk_summaries": [...],
  "deep_reasoning": true
}
```

| Field | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `question` | string | Yes | - | User's question (1-500 characters) |
| `chunks` | array | Yes | - | Document chunks from processing |
| `chunk_summaries` | array | Yes | - | Chunk summaries from processing |
| `deep_reasoning` | boolean | No | `false` | Enable Deep Reasoning mode |

#### Query Response with Metadata

```json
{
  "success": true,
  "answer": "Based on the medical records...",
  "metadata": {
    "mode": "deep_reasoning",
    "recursion_depth": 1,
    "iterations": 3,
    "processing_time_ms": 5200,
    "fallback_used": false,
    "fallback_reason": null
  },
  "error": null
}
```

#### Response Metadata Fields

| Field | Type | Description |
| :--- | :--- | :--- |
| `mode` | string | Processing mode: `"standard"` or `"deep_reasoning"` |
| `recursion_depth` | int/null | Depth of recursive reasoning (deep reasoning only) |
| `sub_queries` | int/null | Number of sub-queries executed (deep reasoning only) |
| `processing_time_ms` | int | Total processing time in milliseconds |
| `fallback_used` | boolean | Whether fallback to standard Q&A was used |
| `fallback_reason` | string/null | Reason for fallback (e.g., `"feature_unavailable"`, `"timeout"`) |

#### Fallback Behavior

When Deep Reasoning is requested but unavailable or fails, the system automatically falls back to standard Q&A:

```json
{
  "success": true,
  "answer": "Based on the medical records...",
  "metadata": {
    "mode": "standard",
    "fallback_used": true,
    "fallback_reason": "timeout"
  }
}
```

#### Deep Reasoning Configuration

Deep Reasoning can be configured via environment variables:

| Variable | Default | Description |
| :--- | :--- | :--- |
| `RLM_ENABLED` | `true` | Enable/disable Deep Reasoning feature |
| `RLM_MAX_RECURSION_DEPTH` | `1` | Maximum recursion depth for nested reasoning |
| `RLM_MAX_SUB_QUERIES` | `10` | Maximum sub-LLM queries per request |
| `RLM_TIMEOUT_SECONDS` | `120` | Hard timeout for Deep Reasoning (seconds) |
| `RLM_LOGGING_LEVEL` | `INFO` | Verbosity of terminal reasoning logs |

#### Observability & Tracing

MedIQ provides high-fidelity tracking for Deep Reasoning:

- **LangSmith Traces**: Every reasoning step, sub-query, and REPL execution is traced with full input/output details.
- **Terminal Insights**: Real-time progress logs with standardized status indicators (🧠, ⚙️, 📡, ✅).
- **Execution Metrics**: Detailed breakdown of code generation time, REPL performance, and sub-query latency.

---

## Environment Variables

| Variable | Required | Description |
| :--- | :--- | :--- |
| `AZURE_OPENAI_API_KEY` | Yes | Azure OpenAI API key |
| `AZURE_OPENAI_ENDPOINT` | Yes | Azure OpenAI endpoint URL |
| `DOCINT_API_KEY` | Yes | Document Intelligence API key |
| `DOCINT_API_ENDPOINT` | Yes | Document Intelligence endpoint URL |
| `LANGCHAIN_API_KEY` | No | LangSmith tracing key |
| `API_URL` | No | FastAPI URL (default: <http://localhost:8000>) |
