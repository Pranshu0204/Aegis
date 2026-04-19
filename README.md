# AEGIS — Clinical AI Assistant

> **Clinician-supervised, non-diagnostic AI agent for overloaded clinics**

AEGIS is a multimodal clinical intelligence platform built on the Gemini API. It processes voice, documents, and text simultaneously to assist healthcare providers with triage assessment, patient intake, discharge simplification, and caregiver support — all in real time, across nine languages.

---

## Live Demo

**[View on AI Studio →](https://ai.studio/apps/drive/16aWVDls4HWuMPOTpgWehZdC2rYauD3nP)**

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        AEGIS Frontend                           │
│                    React + TypeScript + Vite                    │
├──────────────┬──────────────┬──────────────┬────────────────────┤
│  Voice Input │  File Upload │  Text Input  │  Live Voice Stream │
│  (Web Speech │  (PDF, IMG,  │  (Clinical   │  (LiveClient ↔     │
│   API)       │   docs etc.) │   Notes)     │   Gemini Live API) │
└──────┬───────┴──────┬───────┴──────┬───────┴────────┬───────────┘
       │              │              │                │
       └──────────────┴──────────────┘                │
                      │                               │
              ┌───────▼────────┐             ┌────────▼────────┐
              │  geminiService │             │   LiveClient    │
              │  - System      │             │  - WebSocket    │
              │    Prompts     │             │    connection   │
              │  - Multimodal  │             │  - Real-time    │
              │    Payload     │             │    audio stream │
              │  - JSON Schema │             └─────────────────┘
              └───────┬────────┘
                      │
              ┌───────▼────────┐
              │   Gemini API   │
              │  gemini-2.0    │
              └───────┬────────┘
                      │
       ┌──────────────┴──────────────┐
       │      Structured Output      │
       │  application/json (Triage)  │
       │  text/plain (all others)    │
       └─────────────────────────────┘
```

---

## Modules

AEGIS is built around six independent clinical modules, each with its own system prompt, input handling logic, and output schema.

### 1. Triage Assessment
The core diagnostic support module. Takes unstructured patient descriptions — text, voice, or attached documents — and returns a structured JSON assessment.

**Output schema:**
```json
{
  "urgency_level": "Emergency | Urgent | Same-Day | Routine | Self-Care",
  "red_flags": ["symptom 1", "symptom 2"],
  "recommended_action": "string",
  "confidence": 0.0,
  "reasoning": "string",
  "differential_considerations": ["string"]
}
```

The UI renders `urgency_level` with colour-coded severity indicators (red for Emergency, orange for Urgent, teal for Routine) and surfaces `red_flags` in a dedicated warning card. JSON keys are always in English; values are localised to the selected language, keeping the schema stable for downstream parsing regardless of language setting.

### 2. Patient Intake
Processes initial patient intake forms, uploaded documents, or spoken descriptions and extracts structured intake summaries. Designed to reduce the administrative burden on clinical staff during high-volume periods.

### 3. Discharge Simplifier
Translates complex medical discharge instructions and clinical jargon into patient-friendly language at an appropriate reading level. Supports multilingual output so patients receive instructions in the language they understand.

### 4. Caregiver Support
Provides context-aware guidance for caregivers managing patients at home. The system prompt and vocabulary complexity adjust based on the active user role — clinician, patient, or caregiver — so the same module serves different audiences without code duplication.

### 5. Gemini Chat
A persistent multi-turn chat interface backed by a stateful `Chat` session (via `createChatSession`). The full conversation history is maintained in memory across turns, enabling follow-up questions, case summarisation, and complex multi-step clinical reasoning.

### 6. Live Voice Session
A real-time bidirectional voice interface powered by the Gemini Live API. The `LiveClient` maintains a persistent WebSocket connection and streams audio continuously. The session is role- and language-aware — system instructions are injected at connection time so the model behaves consistently with the rest of the application.

---

## Multimodal Input Pipeline

Every module (except Live) accepts three input modalities simultaneously:

| Modality | Implementation | How it's handled |
|---|---|---|
| **Text** | Direct textarea input | Passed as prompt string |
| **Voice** | Web Speech API via `VoiceInput` component | Transcribed in real time and appended to the text input field |
| **Files** | Drag-and-drop via `FileUploader` component | Converted to base64 with MIME type, sent as multimodal parts alongside the text prompt |

File attachments carry `{ file, base64, mimeType, previewUrl }`. The base64 and MIME type are passed directly to the Gemini API as document or image parts, enabling the model to reason over clinical documents, scan images, lab reports, and prescription photos without any external preprocessing pipeline.

---

## Structured Output and JSON Schema Design

The Triage module enforces `responseMimeType: 'application/json'` on every API call. The system prompt specifies the exact schema and validation rules. The `ResultView` component then:

1. Attempts `JSON.parse()` on the response
2. Routes each key to a purpose-built UI card
3. Applies severity-based colour theming to `urgency_level`
4. Renders `red_flags` arrays in a dedicated warning section with visual indicators
5. Falls back gracefully to Markdown rendering if parsing fails

This mirrors production LLM evaluation pipelines where output schema validation and graceful degradation are first-class concerns.

---

## Prompt Engineering

Each module has a dedicated system prompt in `geminiService.ts`. All prompts are extended at runtime with a contextual instruction block:

```
CONTEXTUAL INSTRUCTIONS:
1. Current User Role: {CLINICIAN | PATIENT | CAREGIVER}
   Adjust tone and vocabulary complexity accordingly.
2. Output Language: {language}
   Translate strictly, ensuring medical accuracy.
3. Output Format: If JSON is requested, ensure keys remain in English
   but values are localized to {language}.
```

This dynamic prompt construction means the same underlying model and schema handles nine languages and three user roles without separate model instances or post-processing translation layers.

---

## Multilingual Support

AEGIS supports nine languages via a translations utility (`utils/translations.ts`) that covers all UI strings. Language selection affects the system prompt sent to Gemini, all UI labels and placeholders, and output values — while keeping JSON keys in English for schema stability.

**Supported languages:** English · Hindi · Spanish · French · Arabic · Mandarin · German · Italian · Portuguese

---

## Role-Based Context

Three roles shape how the model responds across every module:

| Role | Model behaviour |
|---|---|
| **Clinician** | Technical vocabulary, clinical terminology, differential diagnoses |
| **Patient** | Plain language, empathetic tone, avoids jargon |
| **Caregiver** | Instructional tone, practical action steps, simplified medical context |

Role is injected into every system prompt at request time, not hardcoded per module.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend framework | React 18, TypeScript, Vite |
| Styling | Tailwind CSS, custom CSS variables, glassmorphism design system |
| AI | Google Gemini API (`@google/genai`) |
| Markdown rendering | `marked` |
| Voice input | Web Speech API |
| Voice streaming | Gemini Live API over WebSocket |
| File handling | FileReader API → base64 encoding |
| State management | React `useState` / `useRef` (no external state library) |

---

## Project Structure

```
Aegis/
├── App.tsx                  # Main application — state machine, module routing, all UIs
├── types.ts                 # TypeScript enums and interfaces
│                            #   Role, ModuleId, AppState, FileAttachment, ChatMessage
├── index.tsx                # Entry point
├── index.html
├── components/
│   ├── ModuleCard.tsx       # Sidebar navigation cards
│   ├── FileUploader.tsx     # Drag-and-drop multimodal file input
│   └── VoiceInput.tsx       # Web Speech API voice transcription component
├── services/
│   └── geminiService.ts     # API calls, system prompts, LiveClient, chat session factory
├── utils/
│   └── translations.ts      # i18n strings for all 9 languages
├── metadata.json
├── package.json
└── vite.config.ts
```

---

## Running Locally

**Prerequisites:** Node.js 18+

```bash
# 1. Clone the repository
git clone https://github.com/Pranshu0204/Aegis.git
cd Aegis

# 2. Install dependencies
npm install

# 3. Set your Gemini API key
echo "VITE_GEMINI_API_KEY=your_key_here" > .env.local

# 4. Start the dev server
npm run dev
```


## Clinical and Ethical Scope

AEGIS is designed as a **clinician-supervised, non-diagnostic assistant**. It is not a medical device, does not make diagnoses, and all outputs require review by a qualified healthcare professional before any clinical decision is made. This disclaimer is present in the application footer and embedded in all system prompts.



