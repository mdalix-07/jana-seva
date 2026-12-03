
# JANASEVA – Conversational AI Assistant & VoiceStudio Technical Audit

**Document Version:** 1.0.0  
**Classification:** Technical Architecture & System Audit  
**Auditor:** Senior AI Architect & Full-Stack Engineer  
**Date:** November 2026  
**Status:** Audit Complete — Ready for Production Execution  

---

## 1. Executive Summary

This technical audit provides an exhaustive evaluation of the conversational AI capabilities within the **JANASEVA** Civic Welfare & Scheme Discovery platform and its integration with **VoiceStudio** ([https://github.com/debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio)), an on-device local AI voice studio powering speech synthesis (OmniVoice, Kokoro), transcription (Whisper), and voice cloning across 646 languages.


### Audit Objective

Evaluate the end-to-end conversational pipeline (Speech-to-Text $\rightarrow$ Natural Language Understanding $\rightarrow$ Retrieval-Augmented Generation $\rightarrow$ Text-to-Speech $\rightarrow$ Audio Playback $\rightarrow$ Session Persistence) to establish what is currently implemented, partially implemented, broken, or missing.

### Key High-Level Findings

1. **Backend Modular Architecture is High Quality:** The backend has undergone substantial modularization (`backend/src/modules/ai`, `voice`, `assistant`, `knowledge`), featuring WebSocket streaming (`/ws/assistant`), dynamic VoiceStudio model discovery, multi-provider LLM orchestration with offline fallback, and persistent conversation storage in `janaseva_db.json`. E2E backend test suite passes 25/25 tests (`node scripts/test-voice-assistant.mjs`).
2. **Major Frontend-to-Backend Disconnection:** The frontend assistant component ([frontend/src/components/JanasevaAssistant.tsx](file:///c:/Users/kalin/.gemini/antigravity-ide/scratch/Jana-Seva/frontend/src/components/JanasevaAssistant.tsx)) has **not been updated to consume the new modular backend APIs**. It still interacts with the legacy monolithic `/assistant/chat` endpoint, stores conversation turns in volatile client-side React `useState` rather than the database, does not connect to the real-time WebSocket gateway (`/ws/assistant`), does not stream TTS sentences, and lacks the full-screen conversational voice UI.
3. **VoiceStudio Integration Architecture:** VoiceStudio repository exists locally at `.agents/voice-studio`. A launcher script ([scripts/start-voice-studio.mjs](file:///c:/Users/kalin/.gemini/antigravity-ide/scratch/Jana-Seva/scripts/start-voice-studio.mjs)) provides dual execution modes: spawning the full OmniVoice Python FastAPI backend or running a lightweight mock server on port 3900 for dev/testing. However, when VoiceStudio is offline, backend `/api/voice/tts` returns HTTP 503 instead of falling back smoothly to browser Web Speech API.
4. **Dead Code & Duplication:** Legacy monolithic services ([backend/src/services/assistantService.ts](file:///c:/Users/kalin/.gemini/antigravity-ide/scratch/Jana-Seva/backend/src/services/assistantService.ts) and [backend/src/services/voiceStudioService.ts](file:///c:/Users/kalin/.gemini/antigravity-ide/scratch/Jana-Seva/backend/src/services/voiceStudioService.ts)) still exist in the repository but are unreferenced by `server.ts`.

---


## 2. System Architecture & Multi-Tier Topology


```mermaid
flowchart TD
    subgraph Frontend [Citizen Browser Client - React 19 + Vite]
        UI[JanasevaAssistant.tsx UI Widget]
        Mic[Microphone / Web Audio API]
        AudioQueue[Audio Playback Engine]
        WebSpeechSTT[Browser WebSpeech STT Fallback]
        WebSpeechTTS[Browser SpeechSynthesis Fallback]
    end

    subgraph Gateway [Express.js Backend Gateway :5000]
        WSGateway["VoiceStreamGateway (/ws/assistant)"]
        RouterAssistant["Assistant Controller (/api/v1/assistant)"]
        RouterVoice["Voice Controller (/api/v1/voice)"]
        RouterAI["AI Controller (/api/v1/ai)"]
    end

    subgraph CoreAI [Backend Intelligence & RAG Modules]
        AIService[AI Service & Provider Factory]
        NLUService[NLU & Intent Resolver]
        RAG[Knowledge Retrieval & Grounding]
        SpeechChunker[Phonetic Normalizer & Sentence Chunker]
        OpenRouter[OpenRouter Cloud LLM]
        OfflineRule[Offline Deterministic Engine]
    end

    subgraph VoiceStudioLocal [VoiceStudio Engine :3900 (.agents/voice-studio)]
        FastAPI[FastAPI Server /v1]
        OmniVoice[OmniVoice / Kokoro Neural TTS]
        WhisperSTT[Whisper Large v3 STT]
        Profiles[Indian Female Profiles: Kavya, Priya, Neerja, Nova]
    end

    subgraph Persistence [Database Store]
        DB[(janaseva_db.json - 63 Schemes & Conversations)]
    end

    %% Client Interactions
    Mic -->|Live Audio / Speech| WebSpeechSTT
    Mic -.->|WebSocket PCM Stream (Unwired)| WSGateway
    UI -->|Legacy HTTP POST /assistant/chat| RouterAssistant
    UI -.->|Persistent Session (Unwired)| RouterAssistant

    %% Gateway to Services
    RouterAssistant --> AIService
    WSGateway --> AIService
    RouterVoice --> VoiceStudioLocal

    %% Intelligence Layer
    AIService --> NLUService
    AIService --> RAG
    RAG --> DB
    AIService --> OpenRouter
    AIService -.->|Fallback| OfflineRule
    AIService --> SpeechChunker

    %% Speech Synthesis Flow
    SpeechChunker -->|Phonetic Text Chunks| RouterVoice
    RouterVoice -->|POST /v1/audio/speech| OmniVoice
    OmniVoice -->|WAV Audio Chunks| AudioQueue
    RouterVoice -.->|Offline Fallback Signal| WebSpeechTTS
```

---


## 3. Comprehensive 10-Point Technical Inspection

### 3.1 Existing Assistant UI

* **Location:** [frontend/src/components/JanasevaAssistant.tsx](file:///c:/Users/kalin/.gemini/antigravity-ide/scratch/Jana-Seva/frontend/src/components/JanasevaAssistant.tsx)
- **Current State:**
  - Floating modal widget triggered via circular bottom-right launcher button.
  - Standard chat bubble interface with message history (`user` vs `assistant`), quick-start chips (e.g., "Gruha Lakshmi documents", "PM-KISAN eligibility"), copy button, clear chat, and text download.
  - Contains basic microphone button that toggles browser `SpeechRecognition` or `MediaRecorder`.
  - Audio playback button on assistant messages triggers full-audio playback via `new Audio(objectUrl)`.
- **Identified Defects & Technical Gaps:**
  - **No Dedicated Voice Interaction Mode:** Lacks the hands-free conversational voice experience (e.g. ChatGPT Voice / Claude Voice) with full-screen immersive layout.
  - **No Live Audio Visualizer:** Does not instantiate `AudioContext` or `AnalyserNode`. There is no visual feedback (waveform, spectrum bars, or glowing pulsing orb) while citizen is speaking or assistant is talking.
  - **No Real-Time State Machine:** UI has only a binary `loading` spinner. It cannot reflect granular assistant states (`idle`, `connecting`, `listening`, `transcribing`, `thinking`, `retrieving`, `speaking`, `interrupted`).
  - **No Sentence-Level Streaming Playback:** The UI waits for the complete LLM response and the complete audio synthesis file before playing. For a 150-word answer, this results in 3 to 6 seconds of dead silence.
  - **No Real-Time Barge-In (Interruption):** If the assistant is speaking and the citizen begins talking or taps an interrupt button, active audio continues playing.
  - **Language Locked to Portal Context:** Assistant language is strictly inherited from `LanguageContext` (`en`, `kn`, `hi`), preventing citizens from switching dynamically to Telugu, Tamil, Malayalam, Marathi, Bengali, or Gujarati.

---


### 3.2 Existing AI API Integration

* **Location:**
  - [backend/src/modules/ai/ai.service.ts](file:///c:/Users/kalin/.gemini/antigravity-ide/scratch/Jana-Seva/backend/src/modules/ai/ai.service.ts)
  - [backend/src/modules/ai/provider.factory.ts](file:///c:/Users/kalin/.gemini/antigravity-ide/scratch/Jana-Seva/backend/src/modules/ai/provider.factory.ts)
  - [backend/src/modules/ai/nlu.service.ts](file:///c:/Users/kalin/.gemini/antigravity-ide/scratch/Jana-Seva/backend/src/modules/ai/nlu.service.ts)
  - [backend/src/modules/ai/providers/openrouter.provider.ts](file:///c:/Users/kalin/.gemini/antigravity-ide/scratch/Jana-Seva/backend/src/modules/ai/providers/openrouter.provider.ts)
  - [backend/src/modules/ai/providers/offline-deterministic.provider.ts](file:///c:/Users/kalin/.gemini/antigravity-ide/scratch/Jana-Seva/backend/src/modules/ai/providers/offline-deterministic.provider.ts)
  - [backend/src/modules/assistant/assistant.controller.ts](file:///c:/Users/kalin/.gemini/antigravity-ide/scratch/Jana-Seva/backend/src/modules/assistant/assistant.controller.ts)
- **Current State:**
  - Modern decoupled provider pattern with automatic health checking.
  - Primary provider: OpenRouter API (`nvidia/nemotron-3.5-lightning:free` or `openrouter/auto`).
  - Fallback provider: `offline-deterministic.provider.ts`, which generates verified, rule-grounded scheme guidance without any external API dependencies.
  - `nlu.service.ts` accurately detects language across 11 Indic scripts, recognizes user intents (`scheme_details`, `eligibility_check`, `document_checklist`, `application_process`), and resolves conversational follow-ups (e.g., "What documents are needed?" $\rightarrow$ resolves to active scheme from previous turn).
  - `response-formatter.ts` formats text for clean UI rendering and produces a `speechText` version that removes markdown asterisks, expands abbreviations, and formats currency ("₹2,000" $\rightarrow$ "2000 rupees" or "2000 ರೂಪಾಯಿಗಳು").
- **Identified Defects & Technical Gaps:**
  - Token streaming via Server-Sent Events (`POST /api/assistant/conversations/:id/messages/stream` and `POST /api/ai/stream`) is fully implemented in the backend, but the frontend still calls the blocking JSON endpoint `/assistant/chat`.
  - Frontend client lacks EventSource / Fetch ReadableStream reader implementation for real-time token rendering.

---


### 3.3 VoiceStudio Integration and Available APIs

* **Location:**
  - VoiceStudio Source: `.agents/voice-studio` (Git repository clone of `https://github.com/debpalash/VoiceStudio`)
  - Integration Client: [backend/src/modules/voice/voicestudio.client.ts](file:///c:/Users/kalin/.gemini/antigravity-ide/scratch/Jana-Seva/backend/src/modules/voice/voicestudio.client.ts)
  - Voice Controller: [backend/src/modules/voice/voice.controller.ts](file:///c:/Users/kalin/.gemini/antigravity-ide/scratch/Jana-Seva/backend/src/modules/voice/voice.controller.ts)
  - Launcher Script: [scripts/start-voice-studio.mjs](file:///c:/Users/kalin/.gemini/antigravity-ide/scratch/Jana-Seva/scripts/start-voice-studio.mjs)
- **VoiceStudio API Capabilities (from `.agents/voice-studio/backend`):**
  - `POST /v1/audio/speech`: Generates audio (WAV/MP3/Opus) from input text using OmniVoice/Kokoro.
  - `POST /v1/audio/transcriptions`: Transcribes audio via Whisper/WhisperX.
  - `GET /v1/models`: Discovers available and ready neural models.
  - `GET /v1/audio/voices`: Lists available voice profiles.
  - `POST /v1/tts/stream`: Real-time chunked audio streaming.
  - `WS /ws/tts` & `WS /ws/transcribe`: Bidirectional WebSocket audio streaming.
  - `GET /.well-known/voicestudio-speech` & `GET /health`: Health and engine discovery.
- **Current State in JANASEVA:**
  - `voicestudio.client.ts` targets `http://localhost:3900` with cached health checks (TTL 8s) and model discovery (TTL 30s).
  - `scripts/start-voice-studio.mjs` checks port 3900; if inactive, it starts the local Python uvicorn server or falls back to a dev mock HTTP server generating PCM WAV audio tones.
- **Identified Defects & Technical Gaps:**
  - **No Graceful Degradation on Backend TTS:** When VoiceStudio on port 3900 is offline, `backend/src/modules/voice/voice.controller.ts` returns HTTP 503 rather than sending a structured fallback response that instructs the frontend to use high-quality browser Web Speech API.
  - **WebSocket Client Missing in Backend Adapter:** VoiceStudio exposes `/ws/tts` and `/ws/transcribe`, but `voicestudio.client.ts` only implements HTTP POST requests. It does not establish a persistent WebSocket connection to VoiceStudio for sub-200ms audio streaming.
  - **Dev Server Audio Limitation:** The mock mode in `start-voice-studio.mjs` generates synthetic sine-wave tones for testing audio transport, which cannot be used for actual voice comprehension demonstrations.

---


### 3.4 Speech-to-Text (STT) Implementation

* **Location:**
  - Backend: [backend/src/modules/voice/speech-recognition.service.ts](file:///c:/Users/kalin/.gemini/antigravity-ide/scratch/Jana-Seva/backend/src/modules/voice/speech-recognition.service.ts)
  - Frontend: [frontend/src/components/JanasevaAssistant.tsx](file:///c:/Users/kalin/.gemini/antigravity-ide/scratch/Jana-Seva/frontend/src/components/JanasevaAssistant.tsx)
- **Current State:**
  - Frontend attempts browser `webkitSpeechRecognition` with continuous listening and a 2.5-second silence detection timer.
  - Fallback captures microphone audio via `MediaRecorder` into a WebM blob, encodes to base64, and posts to `/voice/stt`.
  - Backend `speech-recognition.service.ts` passes audio to VoiceStudio Whisper and applies an extensive dictionary of 35+ phonetic regex replacements for civic terminology:
    - `"grammar panchayat"` $\rightarrow$ `"Gram Panchayat"`
    - `"griha laxmi"` $\rightarrow$ `"Gruha Lakshmi"`
    - `"bhoomi rtc"` $\rightarrow$ `"Bhoomi RTC"`
    - `"pm kissan"` $\rightarrow$ `"PM-KISAN"`
- **Identified Defects & Technical Gaps:**
  - **Cross-Browser Incompatibility:** `webkitSpeechRecognition` is non-standard and fails silently on Firefox and certain Safari builds.
  - **Base64 String Overflow Risk:** In `frontend/src/services/api.ts` (`transcribeSpeechVoiceStudio`), binary string concatenation uses a `for` loop over `Uint8Array`. For large audio files (>5 seconds), this causes UI freezes or memory thrashing.
  - **No Real-Time Audio Streaming:** The frontend records the entire utterance before sending. There is no chunked streaming of audio frames to the backend or Whisper STT while the citizen is actively speaking.

---


### 3.5 Text-to-Speech (TTS) Implementation

* **Location:**
  - Backend: [backend/src/modules/voice/speech-synthesis.service.ts](file:///c:/Users/kalin/.gemini/antigravity-ide/scratch/Jana-Seva/backend/src/modules/voice/speech-synthesis.service.ts)
  - Frontend: [frontend/src/components/JanasevaAssistant.tsx](file:///c:/Users/kalin/.gemini/antigravity-ide/scratch/Jana-Seva/frontend/src/components/JanasevaAssistant.tsx)
- **Current State:**
  - Backend implements `splitIntoSentences()` splitting text on sentence boundaries (`.`, `!`, `?`, Indic danda `।`), generating instruction prompts tuned for Indian female delivery (warm, respectful, clear numbers).
  - Frontend checks if VoiceStudio is online; if so, downloads the entire audio blob from `/voice/tts` and creates `new Audio(url)`. If offline, falls back to `window.speechSynthesis`.
  - Helper `getIndianFemaleVoice()` searches browser voices for Indian female voice names (`heera`, `neerja`, `swara`, `priya`, `kavya`).
- **Identified Defects & Technical Gaps:**
  - **Monolithic Download Bottleneck:** The frontend does not consume the backend sentence chunks or streaming endpoint. It requests TTS for the entire response in a single request.
  - **No Audio Playback Queue:** There is no queue manager to play Sentence 1 while Sentence 2 is being synthesized by VoiceStudio.
  - **Browser Voice Limitations:** On Windows systems without regional language packs installed, `window.speechSynthesis` only has English voices ("Microsoft Heera" / "Microsoft David"), causing Kannada and Hindi text to be read with broken English phonemes.

---

### 3.6 Available Voice Models and Languages

* **Voice Profiles Configured:**
  - **`kavya-indic` (Default):** Warm, respectful, conversational Indian female voice. Supports all 9 Indic languages.
  - **`priya-in`:** Professional, articulate public administration female voice.
  - **`neerja-in`:** Gentle, patient tone optimized for rural citizens and senior pensioners.
  - **`nova-in`:** Dynamic, modern pan-Indian expressive female voice.
- **Supported Languages in Engine:**
  - Kannada (`kn`), Indian English (`en`), Hindi (`hi`), Telugu (`te`), Tamil (`ta`), Malayalam (`ml`), Marathi (`mr`), Bengali (`bn`), Gujarati (`gu`).
- **Identified Defects & Technical Gaps:**
  - **UI Exposure Gap:** The frontend assistant UI exposes only English, Kannada, and Hindi. The other 6 supported Indic languages cannot be selected by the citizen.
  - **Voice Profile Switcher Missing:** The citizen cannot choose between Kavya, Priya, Neerja, and Nova in the UI. `kavya-indic` is hardcoded.

---

### 3.7 Existing Conversation History

* **Database Schema:**
  - Located in `backend/src/database/db.ts` and `janaseva_db.json`.
  - Schema defines `conversations` array with `id`, `userId`, `title`, `language`, `messages` (`role`, `content`, `speechText`, `audioUrl`, `language`, `suggestedSchemes`, `modelUsed`, `timestamp`), `createdAt`, `updatedAt`.
  - DB methods implemented: `getConversations(userId)`, `getConversationById(id)`, `createConversation(data)`, `addMessageToConversation(id, message)`, `deleteConversation(id, userId)`, `clearConversationMessages(id, userId)`.
  - Account deletion cascade properly purges all user conversations in compliance with DPDP Act 2023 § 12.
- **Identified Defects & Technical Gaps:**
  - **CRITICAL DISCONNECTION:** `JanasevaAssistant.tsx` **completely ignores the database conversation API**.
  - All chat turns exist solely in local React component state `useState<Message[]>`.
  - When the user refreshes the browser, closes the dialog, or logs in from another device, their conversation history is permanently lost.
  - Follow-up context across page reloads is impossible.

---

### 3.8 Scheme Database & Knowledge Sources

* **Location:**
  - Scheme Store: `janaseva_db.json` (63 verified schemes).
  - Retrieval Service: [backend/src/modules/knowledge/scheme-retrieval.service.ts](file:///c:/Users/kalin/.gemini/antigravity-ide/scratch/Jana-Seva/backend/src/modules/knowledge/scheme-retrieval.service.ts)
  - Verification Service: [backend/src/modules/knowledge/source-verification.service.ts](file:///c:/Users/kalin/.gemini/antigravity-ide/scratch/Jana-Seva/backend/src/modules/knowledge/source-verification.service.ts)
- **Current State:**
  - Structured data with multilingual titles (`name`, `name_kn`, `name_hi`), departments, eligibility rules, document lists, and official links.
  - `scheme-retrieval.service.ts` implements multi-field scoring with colloquial alias dictionary (`SCHEME_ALIASES`) mapping colloquial nicknames (e.g., "women 2000", "free bus", "farmer 6000") to canonical schemes.
- **Identified Defects & Technical Gaps:**
  - **Archived Schemes Not Excluded:** `scheme-retrieval.service.ts` filters for `scheme.isPublished`, but does not filter out `scheme.isArchived`, meaning archived/deprecated schemes can still be retrieved in AI responses.
  - **Lexical Limitations:** Retrieval is purely token and alias based; lacks vector embeddings or BM25 semantic ranking for complex, descriptive civic queries.

---

### 3.9 Backend Architecture & Routes
* **Current Mounting in `server.ts`:**
  - `/api/assistant`, `/api/v1/assistant` $\rightarrow$ `assistantRoutes.ts` $\rightarrow$ `assistant.controller.ts` & `voice.controller.ts`
  - `/api/voice`, `/api/v1/voice` $\rightarrow$ `voice.controller.ts`
  - `/api/ai`, `/api/v1/ai` $\rightarrow$ `ai.controller.ts`
  - `/ws/assistant` $\rightarrow$ `voiceStreamGateway` (WebSocket Server)
* **Identified Defects & Technical Gaps:**
  - **Dead Code:** `backend/src/services/assistantService.ts` (565 lines) and `backend/src/services/voiceStudioService.ts` (282 lines) are orphaned legacy files that create confusion and maintenance burden.
  - **Route Redundancy:** Voice routes are mounted at both `/api/voice/*` and `/api/assistant/voice/*`, creating ambiguity in API client consumers.

---

### 3.10 Frontend Audio Handling

* **Location:** [frontend/src/components/JanasevaAssistant.tsx](file:///c:/Users/kalin/.gemini/antigravity-ide/scratch/Jana-Seva/frontend/src/components/JanasevaAssistant.tsx)
- **Current State:**
  - Relies on HTML5 `new Audio(blobUrl)` and `window.speechSynthesis`.
- **Identified Defects & Technical Gaps:**
  - **No Web Audio API Graph:** No `AudioContext`, `MediaStreamAudioSourceNode`, or `AnalyserNode`.
  - **Memory Leaks:** Object URLs created via `URL.createObjectURL(blob)` are revoked on `ended` or `error`, but when audio is interrupted or stopped midway via `stopAllAudio()`, the active blob URL is not revoked.
  - **No Seamless Transition:** When playing multiple audio clips, creating separate `new Audio()` instances produces audible clicks and gaps between sentences.

---

## 4. Implementation Status Matrix

| Component / Feature | Current Status | Primary Location | Technical Defect / Gap |
| :--- | :--- | :--- | :--- |
| **Assistant UI Widget** | Implemented | `frontend/.../JanasevaAssistant.tsx` | Text chat only; lacks hands-free voice mode and waveform visualizer. |
| **Conversational Voice Mode** | **Missing** | `frontend/.../JanasevaAssistant.tsx` | No full-screen immersive voice UI (ChatGPT Voice style). |
| **Live Audio Visualizer** | **Missing** | `frontend/.../JanasevaAssistant.tsx` | No `AudioContext` or `AnalyserNode` frequency spectrum canvas. |
| **WebSocket Audio Streaming** | **Partially Implemented** | `backend/.../voice-stream.gateway.ts` | Backend gateway is tested & working; frontend is **completely unwired**. |
| **Sentence-Level Streaming TTS** | **Partially Implemented** | `backend/.../speech-synthesis.service.ts` | Backend sentence chunker ready; frontend requests monolithic audio blob. |
| **Real-Time Barge-In / Interrupt** | **Partially Implemented** | `backend/.../voice-stream.gateway.ts` | Backend supports interrupt event; frontend lacks audio abort signal. |
| **Persistent Conversation DB** | **Partially Implemented** | `backend/.../conversation.service.ts` | Backend endpoints & DB methods ready; frontend stores messages in `useState`. |
| **OpenRouter LLM Integration** | Implemented | `backend/.../openrouter.provider.ts` | Working with `nemotron-3.5-lightning:free` / `openrouter/auto`. |
| **Offline Deterministic Fallback** | Implemented | `backend/.../offline-deterministic.provider.ts` | 100% verified offline rule engine from database records. |
| **RAG Knowledge Retrieval** | Implemented | `backend/.../scheme-retrieval.service.ts` | Multi-field scoring & aliases; needs `isArchived` filter. |
| **Phonetic Speech Normalizer** | Implemented | `backend/.../speech-recognition.service.ts` | 35+ Indian civic term regex replacements working. |
| **VoiceStudio Client & Discovery** | Implemented | `backend/.../voicestudio.client.ts` | Dynamic health and model discovery working on port 3900. |
| **VoiceStudio Launcher** | Implemented | `scripts/start-voice-studio.mjs` | Spawns OmniVoice Python uvicorn or lightweight dev mock server. |
| **Indian Female Voices (4 Profiles)** | Implemented | `backend/.../speech-synthesis.service.ts` | Kavya, Priya, Neerja, and Nova configured and verified. |
| **9 Indic Languages Support** | **Partially Implemented** | `backend/.../voice.types.ts` | Engine supports 9 languages; frontend UI exposes only 3 (kn, en, hi). |
| **DPDP Right to Erasure** | Implemented | `backend/.../db.ts` | Cascade deletion removes all user conversations and messages. |
| **Legacy Code Cleanup** | **Broken / Redundant** | `backend/src/services/assistantService.ts` | 840+ lines of dead legacy services duplicate modular code. |

---

## 5. Identified Technical Problems & Root Cause Analysis

### Issue 1: Frontend State Disconnect from Persistent Database

* **Root Cause:** `JanasevaAssistant.tsx` initializes `const [messages, setMessages] = useState<Message[]>([welcomeMsg])`. It posts to `/assistant/chat` without sending or storing a `conversationId`.
- **Impact:** Citizens lose all consultation history upon navigating or refreshing. Returning citizens must re-explain their demographic background and questions from scratch.
- **Fix Required:** Wire `JanasevaAssistant.tsx` to `api.createConversation()`, `api.getConversations()`, and `api.addConversationMessage()`. Restore conversation ID and history on mount.

### Issue 2: High Latency from Monolithic Audio Generation

* **Root Cause:** When `handleSpeak()` is triggered, it requests the full response text from `/voice/tts`. For a detailed scheme response (3-4 paragraphs), VoiceStudio takes 3 to 5 seconds to synthesize the entire WAV file.
- **Impact:** Unacceptable lag for interactive voice conversations.
- **Fix Required:** Implement sentence-level audio queue. Request sentence 1 immediately ($<400\text{ms}$), start playback, and concurrently buffer subsequent sentences in the background.

### Issue 3: Missing Full-Screen Immersive Voice UI

* **Root Cause:** Current UI is strictly a text chat popup box. There is no dedicated voice view tab.
- **Impact:** Inaccessible or uncomfortable for citizens who prefer speaking or who have lower text literacy.
- **Fix Required:** Build a dual-mode interface in `JanasevaAssistant.tsx`: **Chat Mode** (text bubbles, scheme cards, quick prompts) and **Voice Mode** (immersive full-screen/modal with animated audio visualizer, live interim transcript, microphone state, and instant barge-in control).

### Issue 4: VoiceStudio Hard Failure without Frontend Signal

* **Root Cause:** When VoiceStudio local server is offline, `backend/src/modules/voice/voice.controller.ts` returns HTTP 503 error text.
- **Impact:** Frontend console logs errors and speech playback fails unless manually handled.
- **Fix Required:** Return structured fallback metadata (`{ success: false, fallback: 'webspeech' }`) or automatically stream fallback speech text, allowing the frontend audio engine to smoothly switch to browser SpeechSynthesis.

### Issue 5: Dead Legacy Services in Backend

* **Root Cause:** `backend/src/services/assistantService.ts` and `backend/src/services/voiceStudioService.ts` were preserved during modular refactoring.
- **Impact:** High risk of confusion for developers and duplicate maintenance.
- **Fix Required:** Safely delete orphaned files in `backend/src/services/` after verifying zero imports.

---

## 6. Recommended Execution Plan

To upgrade the JANASEVA AI Voice Assistant and VoiceStudio integration to production grade, execute the following phased plan:

```mermaid
flowchart LR
    P1[Phase 1: Backend Cleanup & Hardening] --> P2[Phase 2: Frontend Audio & Queue Engine]
    P2 --> P3[Phase 3: Conversational Voice UI Revamp]
    P3 --> P4[Phase 4: Persistence & Multi-Language Wireup]
    P4 --> P5[Phase 5: E2E Verification & Test Coverage]
```

### Phase 1: Backend Cleanup & Hardening

1. Safely remove orphaned files `backend/src/services/assistantService.ts` and `backend/src/services/voiceStudioService.ts`.
2. Update `backend/src/modules/knowledge/scheme-retrieval.service.ts` to filter out schemes with `isArchived === true`.
3. Harden `backend/src/modules/voice/voice.controller.ts` to return graceful fallback instructions when VoiceStudio is offline.

### Phase 2: Frontend Audio & Streaming Queue Engine

1. Implement a Web Audio API manager (`frontend/src/services/audioEngine.ts`):
   - `AudioContext` with `AnalyserNode` for real-time waveform and decibel level extraction.
   - Gapless sentence audio queue that plays incoming audio chunks sequentially.
   - Clean object URL disposal to prevent memory leaks.
   - Global interruption / barge-in method (`stopAudioQueue()`).

### Phase 3: Conversational Voice UI Revamp

1. Refactor `frontend/src/components/JanasevaAssistant.tsx`:
   - Dual-mode switcher: **Voice Mode** (hands-free conversational interface) vs **Chat Mode** (traditional text interface).
   - Dynamic animated audio visualizer (canvas-based frequency waveform and pulsing glow ring).
   - Real-time assistant state indicator (`Connecting`, `Listening`, `Thinking`, `Retrieving`, `Speaking`, `Interrupted`).
   - Live interim transcription display while the citizen speaks.
   - Prominent "Tap to Interrupt" / Barge-In button.

### Phase 4: Persistence & Multi-Language Wireup

1. Connect `JanasevaAssistant.tsx` to backend persistent conversation APIs:
   - Auto-create or load active conversation on dialog open.
   - Load and render historical messages.
   - Persist citizen and assistant turns to `janaseva_db.json`.
2. Add language selector supporting all 9 Indic languages (Kannada, English, Hindi, Telugu, Tamil, Malayalam, Marathi, Bengali, Gujarati).
3. Add voice profile selector (Kavya, Priya, Neerja, Nova).

### Phase 5: End-to-End Verification & Testing

1. Verify TypeScript builds: `npm run build --prefix backend` and `npm run build --prefix frontend`.
2. Execute existing unit and integration suites (`node scripts/test-voice-assistant.mjs`, `node scripts/test-eligibility-engine.mjs`, `node scripts/run-integration-tests.mjs`).
3. Document completed upgrades in `docs/AI_ASSISTANT_IMPROVEMENTS.md`.
