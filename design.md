# System Design: Voice-First AI Platform for Small & Micro Businesses

## 1. System Architecture Overview

The system is designed as a **Microservices-based, Event-Driven Architecture**. It centers around a sophisticated **Voice Processing Pipeline** that ingests audio from multiple channels (Mobile App, WhatsApp, IVR), converts it to text, determines intent using an LLM-powered orchestration engine, fetches relevant data (Market, Schemes, Finance), and synthesizes a natural language voice response.

The architecture prioritizes **modularity** (to easily swap STT/TTS models for different languages) and **resilience** (to handle intermittent connectivity).

---

## 2. Architecture Diagram (Textual Description)

### A. Client Layer
1.  **Mobile App (Flutter/React Native):** Captures microphone input, caches data offline.
2.  **WhatsApp Business API:** Receives voice notes.
3.  **Twilio / IVR:** Handles traditional phone calls.

### B. API Gateway & Load Balancer
*   Central entry point (e.g., NGINX / AWS API Gateway) handling routing, rate limiting, and authentication.

### C. The Core AI Engine (The Brain)
1.  **Transcriber Service (STT):** Converts audio to text (using Bhashini / Whisper / Google STT).
2.  **Orchestrator (LangChain/Flowise):** The central logic unit that takes text, manages context, and routes to specific workers.
3.  **Synthesizer Service (TTS):** Converts text response back to audio.

### D. Intelligent Workers (Backend Services)
1.  **Intent Classifier:** specific model to determine if user wants 'Market Price', 'Scheme', or 'Bookkeeping'.
2.  **Market Intelligence Service:** Fetches prices from external APIs (e.g., e-NAM).
3.  **Scheme Recommendation Engine:** Matches user profile with scheme database (Vector Search).
4.  **Financial Ledger Service:** CRUD operations for income/expense data.

### E. Data Layer
1.  **PostgreSQL:** Structured user data, financial ledgers.
2.  **Vector Database (Pinecone/Milvus):** Embeddings for government schemes and semantic search.
3.  **Redis:** Caching session states and market prices.

### F. Human-in-the-Loop Node
*   Dashboard for NGOs/Volunteers to view escalated queries and respond via text (converted to speech for user).

---

## 3. Detailed Component Design

### 3.1 Voice Processing Flow
*   **Input:** User speaks "Mera aaj ka munafa kya hai?" (What is my profit today?).
*   **STT:** Service recognizes language (Hindi) and transcribes to text.
*   **Translation (Optional):** Translates to English for internal processing if the logic model is English-optimized.

### 3.2 NLP & Intent Detection
*   Uses a finetuned LLM (e.g., Llama 3 or GPT-4o-mini) with few-shot prompting.
*   **Context Management:** Maintains history (System: "You sold 10kg tomatoes." User: "Add 5kg more." -> System understands "Add 5kg tomatoes to sales").

### 3.3 Recommendation Engine (RAG - Retrieval Augmented Generation)
*   User Profile acts as a filter (Location: Punjab, Business: Farming).
*   **Query:** "Any subsidies for tractors?"
*   **Retrieval:** Vector DB searches scheme documents relevant to 'tractors' + 'Punjab'.
*   **Generation:** LLM synthesizes a simple explanation from the complex legal text of the scheme.

### 3.4 Personalization Strategy
*   **User Modeling:** Database stores 'Literacy Level', 'Preferred Language', 'Business Vertical'.
*   **Adaptive Response:** If literacy is low, responses are shorter and devoid of jargon.

---

## 4. User Flow / Use-Case Flow

**Scenario: A farmer checking market prices.**

1.  **Step 1 (Trigger):** User opens app and taps the big microphone button.
2.  **Step 2 (Input):** User speaks: "What is the rate of potatoes in the local mandi?"
3.  **Step 3 (Ingestion):** App uploads compressed audio blob to `/api/v1/voice-input`.
4.  **Step 4 (Processing):**
    *   STT converts to text.
    *   NLP identifies intent: `GET_MARKET_PRICE`.
    *   NLP extracts entities: `Commodity: Potato`, `Location: Local (mapped to user GPS)`.
5.  **Step 5 (Execution):** Backend APIs query the AgMarknet API for current potato prices in the user's district.
6.  **Step 6 (Synthesis):**
    *   Text Gen: "Potatoes are selling for 12 rupees per kg in [District Name] mandi. This is 2 rupees higher than yesterday."
    *   TTS: Generates audio in user's dialect.
7.  **Step 7 (Response):** App plays audio and shows a simple green "Up Arrow" icon (visual reinforcement).

---

## 5. Data Design

### User Profile (SQL)
```json
{
  "user_id": "uuid",
  "name": "Raju",
  "languages": ["hi-IN", "en-IN"],
  "location": {"lat": 28.7, "long": 77.1},
  "business_type": "Vegetable Vendor",
  "literacy_flag": "low"
}
```

### Schemes Data (Vector DB)
*   **Content:** Text chunks of official government scheme PDFs.
*   **Metadata:** Eligibility criteria, application deadline, benefits.

### Financial Ledger (SQL)
*   **Table:** `transactions`
*   **Columns:** `id`, `user_id`, `type` (credit/debit), `amount`, `category`, `timestamp`, `voice_note_ref`.

---

## 6. API Design (High-Level)

*   `POST /api/v1/interact/voice`
    *   **Input:** Audio file (multipart/form-data), UserID.
    *   **Output:** Audio file (speech response), Text transcript, Suggested Actions.
*   `GET /api/v1/market/prices?commodity={name}&location={pincode}`
    *   **Output:** Price min/max/modal for the day.
*   `POST /api/v1/ledger/entry`
    *   **Input:** Natural language string (e.g., "Spent 500 on transport").
    *   **Output:** Structured transaction object created.

---

## 7. Technology Stack

### Justification
*   **Voice AI:** **Bhashini (Government of India Stack)** or **OpenAI Whisper** for superior Indian accent handling.
    *   *Why:* Critical for accurate transcription of dialects.
*   **NLP/LLM:** **Llama 3 (via Groq for speed)** or **GPT-4o**.
    *   *Why:* Need low latency inference for real-time voice conversation.
*   **Backend:** **FastAPI (Python)**.
    *   *Why:* Native support for async behavior, excellent libraries for AI integration (LangChain, Pydantic).
*   **Frontend:** **Flutter**.
    *   *Why:* Build once for Android/iOS; excellent performance on low-end Android devices common in this demographic.
*   **Database:** **Supabase (PostgreSQL)** + **pgvector**.
    *   *Why:* Open source, combines relational and vector reliability.

---

## 8. Security & Privacy Design

*   **Trust:** Voice data is extremely sensitive. All voice logs are PII-masked before storage.
*   **Consent:** Audio prompts explicitly ask "Do you want to save this transaction?"
*   **Storage:** Encrypted at rest (AES-256).
*   **Vulnerability Protection:** Inputs sanitized to prevent prompt injection attacks on the LLM.

---

## 9. Scalability & Future Enhancements

*   **Regional Scaling:** Modular STT capability allows simply plugging in a new model (e.g., Kannada) to open the app to a new state without code changes.
*   **Advanced Financial Planning:** Analyzing ledger data to offer micro-credit scores for bank loans.
*   **Offline AI:** Investigating edge-AI models (TensorFlow Lite) to run STT/intent detection directly on the phone without internet.
