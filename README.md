 RAG-Based Document Q&A Chatbot
A Retrieval-Augmented Generation (RAG) chatbot that enables users to ask questions about PDF documents and receive context-aware answers with source citations.

Project Overview
-------------------
Traditional LLMs may generate incorrect or unsupported answers when asked about specific documents.
This project addresses that problem by retrieving relevant information from a document before generating an answer using an LLM.
An employee handbook is used as the sample knowledge base.

 Key Features
---------------
- PDF document ingestion and text extraction
- Document chunking and embeddings
- Semantic similarity search
- Qdrant vector storage
- Top-K retrieval
- Gemini-powered answer generation
- Page-level source citations
- Prompt engineering and guardrails
- Fallback responses for unsupported questions
- Retrieval evaluation and failure analysis
- Interactive Gradio interface

Tech Stack
---------------
| Technology | Purpose |
|------------|---------|
| Python     | Application development |
| Google Gemini | Answer generation |
| Google GenAI SDK | Gemini integration |
| Qdrant     | Vector storage and retrieval |
| Gradio     | Chatbot interface |
| Google Colab | Development environment |

System Architecture
-----------------------
```mermaid
flowchart TD
    A[PDF Document] --> B[Text Extraction]
    B --> C[Document Chunking]
    C --> D[Embedding Generation]
    D --> E[Qdrant Vector Database]
    F[User Question] --> G[Query Embedding]
    G --> H[Similarity Search]
    E --> H
    H --> I[Top-K Retrieved Chunks]
    I --> J[Context and Prompt Construction]
    J --> K[Gemini LLM]
    K --> L[Response Validation]
    L --> M[Answer with Citations or Fallback]
    M --> N[Gradio Interface]
```
 How It Works
-----------------
1. Extract text from the uploaded PDF.
2. Split the extracted text into smaller chunks.
3. Convert chunks into numerical embeddings.
4. Store embeddings with document metadata in Qdrant.
5. Convert the user's question into an embedding.
6. Retrieve the most relevant document chunks.
7. Construct a prompt using the retrieved context.
8. Generate an answer using Gemini.
9. Validate citations and apply guardrails.
10. Display the response through Gradio.

Example Interaction
-------------------
Question:
Where should employees submit annual leave requests?

Answer:
Employees should submit annual leave requests through
the HR portal at least five working days before the
first day off. [p. 1]

Prompt Engineering and Guardrails
---------------------------------
The chatbot uses structured prompts to guide the LLM
towards document-grounded answers.

Implemented safeguards include:
----------------------------------
- Context-based answer generation
- Citation validation
- Basic prompt injection detection
- Empty input handling
- Fallback responses for missing information
- Secure API key management using Colab Secrets

Evaluation
-----------
The retrieval pipeline was evaluated using a preliminary
set of five questions.
The evaluation compares:
- Top-1 retrieval
- Top-2 retrieval
- Top-3 retrieval
- Relevance of retrieved chunks
- Availability of supporting context
Additional evaluation is planned to measure answer
correctness, relevance and groundedness.

Limitations
-----------
- Retrieval quality depends on chunking and embeddings.
- Relevant information may be split across chunks.
- Incorrect retrieval can lead to unsupported answers.
- Citation validation alone cannot guarantee factual accuracy.
- Basic prompt injection safeguards are not comprehensive.
- The application depends on Gemini API availability.

 Future Improvements
---------------------
- Expand evaluation to at least 20 questions.
- Implement hybrid search and reranking.
- Experiment with different chunk sizes.
- Improve hallucination detection.
- Measure response latency.
- Support multiple PDF documents.
- Improve scalability and deployment readiness.

How to Run
-----------
1. Open the project notebook in Google Colab.
2. Install the required dependencies.
3. Create a Gemini API key.
4. Add GEMINI_API_KEY to Colab Secrets.
5. Enable notebook access to the secret.
6. Upload the sample PDF document.
7. Execute the notebook cells sequentially.
8. Launch the Gradio interface.

Security
---------
API credentials are managed through Google Colab Secrets.
No API keys should be hardcoded in the notebook.

Author,
Ashritha Tingirikari
Software Engineer | AI/ML | Generative AI


Built as a practical project to explore RAG architectures,
vector search, LLM integration and AI application evaluation.
