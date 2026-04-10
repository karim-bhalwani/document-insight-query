# MedIQ System Architecture

## Executive Summary

MedIQ (Medical Insight & Query) is a privacy-first, enterprise-grade document intelligence platform designed to transform unstructured medical records into actionable insights. It distinguishes itself by employing a **Hybrid AI Strategy**, orchestrating specialized models for specific tasks—using **Azure Document Intelligence** for high-fidelity OCR and the **Azure OpenAI GPT-4.1 Family** for complex clinical reasoning.

The system is built on a "Privacy-by-Design" foundation, featuring a rigorous **Two-Pass Redaction Engine** that sanitizes PII locally before cloud processing. Furthermore, it introduces **RLM (Recursive Language Models)**, an advanced inference strategy where a "Root LM" recursively interacts with unbounded document context through a Python REPL environment to solve "Context Rot" in massive medical records.

### Core Capabilities

1. **Automated Summarization** – Converts raw medical PDF documents into comprehensive, structured reports
2. **Verifiable Q&A (RAG)** – Enables users to ask questions with retrieved, cited answers
3. **Hierarchical Intelligence** – Advanced RAPTOR-style document navigation
4. **Deep Reasoning (RLM)** – Optional recursive language model processing for complex analysis
5. **Enterprise Ready** – Rate limiting, observability, and comprehensive security controls

## Core Design Principles

### 1. Privacy-First: The Two-Pass Redaction Engine

Security is the gateway to the system. MedIQ does not rely on simple regex; it employs a sophisticated, multi-stage redaction pipeline:

- **Pass 1 (Detection):** Utilizes **Presidio** combined with **SpaCy** NLP for deep syntactic analysis. It identifies entities based strictly on patterns (e.g., Canadian Health Numbers) and grammatical context (e.g., distinguishing "Dr. Smith" from "Patient Smith").
- **Pass 2 (Refinement):** A custom `PatientNameRecognizer` caches entities found in Pass 1 and re-scans the document to catch subtle references (e.g., first names appearing in isolation), ensuring effectively zero PII leakage.

### 2. Multi-Model Hybrid Intelligence

The architecture avoids "one model fits all." Instead, it treats model selection as an implementation detail of the protocol:

- **Vision Layer:** Uses **Azure Document Intelligence** with high-resolution OCR for extracting text from complex, handwritten medical forms where standard OCR fails.
- **Reasoning Layer:** Uses a tiered approach within the **Azure OpenAI GPT-4.1 Family** to optimize for cost and latency:
  - **GPT-4.1 (Main):** The heavy-lifter ("Root LM") for **Deep Reasoning** and **RLM Orchestration**.
  - **GPT-4.1-Mini:** The workhorse for **Report Generation**, **Answer Generation**, **Verification**, **Chunk Summarization**, and **RLM Sub-queries**.
  - **GPT-4.1-Nano:** A hyper-efficient model used for high-volume tasks: **Semantic Routing** and **Section Labeling**.
- **Abstraction:** The system uses interface-based dependency injection meant for "Hot Swapping." The application logic knows only `IOCRService` or `IGenerator`, making it vendor-agnostic.

### 3. Deep Reasoning: Recursive Language Models (RLM)

For analyzing massive patient histories (100+ pages) without performance degradation ("Context Rot"), MedIQ adopts the **Recursive Language Model** pattern:

1. **Context Decomposition:** The "Root LM" (**GPT-4.1 Main**) never sees the full context text. Instead, the context exists as a variable in a secure **Python REPL** environment.
2. **Recursive Interaction:** The Root LM acts as a programmer, writing Python code to slice, regex-match, or filter the context.
3. **Spawned Sub-Queries:** It dispatches specific, smaller chunks of text to "Recursive LM" calls (**GPT-4.1-Mini**) to answer sub-problems. It supports **Parallel Batching** (`ask_llm_batch`) for high-throughput analysis.
4. **Tool-Augmented Analysis**: The Root LM has access to specialized strategies (e.g., `grep`, `partition`, `peek`) to filter and process massive datasets efficiently within the REPL.
5. **Synthesis:** The Root LM aggregates the results from the REPL environment to form a final, verified answer.

### 4. Stateless & Scalable Architecture

MedIQ is designed for horizontal scalability under high concurrency:

- **Stateless Backend:** The interaction API is purely stateless. No user session data is held in API memory, allowing the application to be deployed across **N** containers behind a Load Balancer.
- **Async Batch Processing:** Heavy compute tasks (like Ingestion and Summarization) utilize Python's `asyncio` to process chunks in massive parallel batches (via `gpt-4.1-nano`), ensuring the main thread never blocks.
- **Decoupled Frontend:** The `static/` presentation layer is a standalone SPA (Single Page Application). It can be hosted separately (e.g., S3/CDN) from the API, communicating strictly via REST.

### 5. Token & Cost Efficiency: CAG Prompt-Prefix Caching

MedIQ uses **CAG (Cache-Augmented Generation)** via **Azure OpenAI prompt-prefix caching**.

- Large, stable document context is sent first.
- The changing question/task is sent last.
- Azure can cache the shared prompt prefix and report cached prompt tokens.

Operational visibility is provided via cache-hit logs like:

```text
[cache] CAG HIT (LLM): 1024/2090 prompt tokens cached (49%)
```

### 5. Advanced RAG with Hierarchical Intelligence

Standard RAG relies on flat vector proximity, which fails with complex medical context. MedIQ improves this via **Hierarchical Routing**:

- **Two-Pass Navigation:** A "GPS" for documents.
  1. **Reasoning Pass:** The router first writes a scratchpad explaining *where* to look based on the Table of Contents and section headers.
  2. **Selection Pass:** It then selects specific section IDs based on that reasoning.
- **Recursive Drill-Down:** If a selected section is too broad (a parent node), the router recursively "drills down" into its children to find precise information.
- **Cross-Reference Resolution:** If a section mentions "see Page 5" or "Pathology Report", the system automatically resolves and includes those referenced sections in the context.
- **Answer Verification:** A dedicated **Verifier (GPT-4.1-Mini)** double-checks every generated response against its cited sources to prevent hallucinations.

### 6. Token Efficiency: TOON vs JSON

For high-frequency internal tasks like Semantic Routing, the system uses **TOON (Token-Optimized Object Notation)**. By stripping verbose JSON syntax (brackets, quotes) while maintaining structure, TOON reduces output token usage by ~20%, significantly lowering latency and API costs at scale.

### 7. Enterprise Readiness & Quality Assurance

MedIQ is built for mission-critical deployments where reliability and governance are paramount:

### A. Observability & Governance

- **LangSmith Integration:** Every LLM call (Reasoning, Routing, Verification) is traced end-to-end, providing a full audit trail of the system's "thought process" for compliance.
- **Structured Metrics:** The `MetricsCollector` records latency and success rates for every pipeline step, enabling granular performance monitoring.

### B. Defense-in-Depth Security

- **Input Sanitization:** A strict validation layer scrubs user prompts for injection attacks before they reach any LLM.
- **Secure Logging:** A custom `SecureLogger` automatically masks PII (e.g., SSNs, Emails) in application logs, ensuring sensitive data never leaks into monitoring tools.

### C. System Resilience

- **Fail-Fast Protocols:** On startup, the system probes all external dependencies (Azure OpenAI, Document Intelligence, SpaCy). If any critical service is unreachable, it halts immediately, preventing "Zombie" deployments.
- **Circuit Breaking:** External API calls use exponential backoff and retry logic to handle transient networkjitters gracefully without crashing user requests.

## High-Level Architecture

The system follows a clean Layered Architecture pattern, separating presentation, orchestration, and domain services.

```text
    [ User / Browser ]
          │
          │ (REST API)
          ▼
+---------------------+     +-------------------------------+
|  Load Balancer      |     |      Hybrid AI Cloud          |
+----------+----------+     |                               |
           │                |  [ Azure OpenAI GPT-4.1 ]     |
   (Stateless Request)      |    • Main: Reasoning/RLM      |
           ▼                |    • Mini: Verify/Sub-Query   |
+---------------------+     |    • Nano: Route/Summarize    |
|  MedIQ Container(s) |<--->|                               |
| (FastAPI + AsyncIO) |     |  [ Azure Document Intelligence ]      |
+----------+----------+     +---------------+---------------+
           │                                ^
           ▼                                |
+---------------------+     +---------------+---------------+
| Orchestration Layer |---->|       Service Layer           |
| (Pipeline Manager)  |     |   (Domain Logic Modules)      |
|  - State Mgmt       |     |                               |
|  - RLM Controller   |     |  1. OCR Service (Doc Intelligence) |
|  - Error Handling   |<----|  2. Redaction (SpaCy/Local)   |
+---------------------+     |  3. Ingestion (Async Batch)   |
                            |  4. Deep Reasoning & Query    |
                            |  5. Summary Generator         |
                            +-------------------------------+
```

## Data Processing Pipeline

The data flows through a linear, state-preserving pipeline. Each step receives an immutable context and returns an updated one.

```text
Input (PDF)
  │
  ▼
[ 1. Intelligent OCR (Document Intelligence) ]
  │ Uses Vision models to extract text from handwriting/scans.
  ▼
[ 1b. Text Cleaning & Normalization ]
  │ Filters/normalizes extracted text before downstream steps.
  ▼
[ 2. Two-Pass Redaction ] <=== CRITICAL PRIVACY BARRIER
  │ Pass 1: Syntax & Regex (Presidio/SpaCy)
  │ Pass 2: Contextual Name Propagation
  ▼
[ 3. Ingestion & Chunking ]
  │ • Async Batch Processing for high throughput.
  │ • Hierarchical structuing of document sections.
  ▼
[ 4. Clinical Summarization ]
  │ Generates clinical abstracts & medical timelines via GPT-4.1-Mini.
  ▼
[ 5. Adaptive Query Engine ]
  │ HIERARCHICAL ROUTER (GPT-4.1-Nano):
  │  • Reasoning Pass -> Selection Pass
  │  • Cross-Reference Resolution
  │ ROUTER DECISION:
  ├──> [ Standard RAG ]: Generator (Main) + Verifier (Mini).
  └──> [ Deep Reasoning ]: Recursive Analysis + Sub-Queries.
  ▼
Output (Verified Report/Answer)
```

## Project Structure

The codebase is organized to reflect the architectural layers, promoting specialized maintenance and ease of navigation.

```text
/
├── api/             # API Layer: FastAPI routes (Stateless).
│
├── core/            # Cross-Cutting: TOON Parser, Configuration,
│                    # Data Models, Observability, and Interfaces.
│
├── modules/         # Service Layer: Domain-specific logic.
│   ├── ocr/         # Adapter for Azure Document Intelligence.
│   ├── redaction/   # Custom Presidio + SpaCy two-pass logic.
│   ├── rag/         # Consolidated RAG module (Ingestion & Query).
│   │   └── _internal/  # Implementation details.
│   │       ├── ingestion/ # Async batching, chunking, annotation.
│   │       └── query/     # Routing, answer generation, verification, deep reasoning.
│   └── summarization/ # Medical summarization logic.
│
├── orchestration/   # Business Logic: Pipeline managers that coordinate
│                    # the flow of data between modules.
│
├── static/          # Presentation: Standalone HTML/JS SPA.
│                    # Decoupled from backend (S3/CDN ready).
│
├── tests/           # Comprehensive test suite (Unit & Integration).
│
└── TECH-ARCHITECTURE.md # Deep-dive technical reference documentation.
```

## Technology Stack

| Component | Technology | Rationale |
| :--- | :--- | :--- |
| **Backend** | Python, FastAPI | **Stateless**, **AsyncIO** support for high-concurrency batching. |
| **Frontend** | Vanilla JS, Tailwind | **Decoupled**, zero-build-step SPA, easy maintenance. |
| **Scaling** | Docker, Azure Container Apps | **Horizontally Scalable** containers behind load balancers. |
| **Reasoning** | Azure OpenAI (GPT-4.1 Family) | **Main** (Deep Reasoning), **Mini** (Gen/Summ/Verify), **Nano** (Route/Label). |
| **OCR/Vision** | Azure Document Intelligence | High-res OCR with native markdown output, table preservation, and form field extraction. |
| **Privacy** | SpaCy, Presidio | On-device NLP for identifying PII before cloud egress. |
| **Observability** | LangSmith, MetricsCollector | End-to-end tracing and step-level performance monitoring. |
| **Rate Limiting** | FastAPI Limiter | Per-endpoint rate limiting for enterprise deployments. |

## API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| GET | `/health` | Health check for Azure probes with service status |
| POST | `/api/v1/process` | Upload PDFs, returns DocumentStructure + summary |
| POST | `/api/v1/query` | Q&A with context (supports Deep Reasoning) |
| GET | `/docs` | OpenAPI documentation |

## Data Models

The system uses Pydantic models for type-safe data exchange:

| Model | Purpose |
| :--- | :--- |
| `PipelineContext` | Shared state through the pipeline |
| `DocumentStructure` | Hierarchical document representation |
| `HierarchicalSection` | Individual document sections with metadata |
| `OCRResult` | Text extraction results |
| `RedactionResult` | PII detection and redaction results |
| `SummaryResult` | Medical summary with validation |
| `QAResult` | Question answering results with verification |

---
*For detailed implementation specifics, class diagrams, and maintenance guides, please refer to `TECH-ARCHITECTURE.md`.*
