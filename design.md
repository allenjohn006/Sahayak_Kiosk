# Smart Form Kiosk - Design Document
## AI-Powered Bank Branch Self-Service System

---

## 1. System Overview

The Smart Form Kiosk is a comprehensive self-service solution consisting of two main components:

1. **Admin Portal** (Central HQ): Centralized template management system with AI-powered form field detection
2. **Branch Kiosk** (Distributed): Customer-facing self-service terminals with offline-first AI processing

### Design Principles
- **Offline-First**: Core functionality works without network connectivity
- **Privacy-First**: All customer voice data processed locally on-device
- **Voice-First**: Natural language interaction eliminates literacy barriers
- **Modular Architecture**: Easy to extend with new languages, forms, and features
- **Bank-Grade Security**: TLS encryption, session management, audit logging

---

## 2. High-Level Architecture

### Architecture Diagram

```
┌──────────────────────────────────────────────────────────────────────┐
│                    LAYER 1: ADMIN PORTAL (Central HQ)                 │
│                                                                        │
│  ┌─────────────────┐  ┌──────────────────┐  ┌──────────────────┐   │
│  │  Web Portal     │  │  Template Engine │  │  Cloud Storage   │   │
│  │  (React SPA)    │→ │  YOLOv8-nano +   │→ │  S3/MinIO        │   │
│  │  Admin UI       │  │  OpenCV Pipeline │  │  PostgreSQL      │   │
│  └─────────────────┘  └──────────────────┘  └──────────────────┘   │
│                                                                        │
│  Tools: React, AWS Lambda, YOLOv8, OpenCV, S3, PostgreSQL            │
└──────────────────────────────────────────────────────────────────────┘
                                    ↓ Template Sync (HTTPS)
┌──────────────────────────────────────────────────────────────────────┐
│                 LAYER 2: BRANCH KIOSK (Offline-First)                 │
│                                                                        │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │  HARDWARE LAYER                                              │    │
│  │  • 21" Touchscreen (1920x1080)                              │    │
│  │  • Microphone Array (Noise-canceling)                       │    │
│  │  • Speakers (Stereo)                                         │    │
│  │  • Thermal/Laser Printer (USB/LAN/Bluetooth)                │    │
│  │  • Industrial PC (4-8GB RAM, Intel i5/AMD Ryzen 5)          │    │
│  └─────────────────────────────────────────────────────────────┘    │
│                                    ↓                                   │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │  APPLICATION LAYER (Electron/Qt/Flutter)                     │    │
│  │  • IVR-Style UI (Touch + Voice Navigation)                   │    │
│  │  • Input Controller (Voice + Keypad Orchestration)           │    │
│  │  • Network Monitor (Online/Offline Detection)                │    │
│  └─────────────────────────────────────────────────────────────┘    │
│                                    ↓                                   │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │  AI PROCESSING STACK (Local, On-Device)                      │    │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │    │
│  │  │ Audio Prep   │→ │ Local STT    │→ │ NLU Engine   │      │    │
│  │  │ RNNoise+VAD  │  │ Whisper/Vosk │  │ LLaMA-3.2-1B │      │    │
│  │  │              │  │ (39MB)       │  │ INT4 (850MB) │      │    │
│  │  └──────────────┘  └──────────────┘  └──────────────┘      │    │
│  │                                    ↓                          │    │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │    │
│  │  │ Form Engine  │← │ Template Lib │  │ TTS Engine   │      │    │
│  │  │ PyMuPDF/     │  │ JSON + PDF   │  │ Coqui TTS    │      │    │
│  │  │ pdf-lib      │  │ Local Cache  │  │ On-Prem API  │      │    │
│  │  └──────────────┘  └──────────────┘  └──────────────┘      │    │
│  └─────────────────────────────────────────────────────────────┘    │
│                                    ↓                                   │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │  STORAGE LAYER                                               │    │
│  │  • SQLite Database (Session data, template metadata)         │    │
│  │  • Local Filesystem (Template JSON, PDF forms, AI models)    │    │
│  │  • Print Queue (Local spooler with retry logic)              │    │
│  └─────────────────────────────────────────────────────────────┘    │
│                                                                        │
│  Tools: Whisper, Vosk, LLaMA-3.2-1B, Coqui TTS, PyMuPDF, SQLite     │
└──────────────────────────────────────────────────────────────────────┘
                                    ↕ TLS 1.3 (When Online)
┌──────────────────────────────────────────────────────────────────────┐
│                    LAYER 3: BANK CORE SYSTEMS                         │
│                                                                        │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐  │
│  │  Authentication  │  │  Core Banking    │  │  SMS Gateway     │  │
│  │  API (OTP)       │  │  API (Balance)   │  │  (OTP Delivery)  │  │
│  │  Account+PIN     │  │  Transactions    │  │                  │  │
│  └──────────────────┘  └──────────────────┘  └──────────────────┘  │
│                                                                        │
│  Tools: REST APIs, JWT Tokens, TLS 1.3, Bank Internal Network        │
└──────────────────────────────────────────────────────────────────────┘
```

### Key Technology Choices

| Layer | Component | Technology | Rationale |
|-------|-----------|-----------|-----------|
| **Admin** | Template Detection | YOLOv8-nano + OpenCV | 95%+ accuracy, fast inference |
| **Admin** | Storage | S3/MinIO + PostgreSQL | Scalable, reliable, cost-effective |
| **Kiosk** | STT | Whisper-tiny (39MB) / Vosk | Offline, multilingual, accurate |
| **Kiosk** | NLU | LLaMA-3.2-1B INT4 (850MB) | Small enough for on-device, powerful enough for intent extraction |
| **Kiosk** | TTS | Coqui TTS (on-prem) | Natural voices, privacy-preserving |
| **Kiosk** | PDF | PyMuPDF / pdf-lib | Coordinate-based filling, reliable |
| **Kiosk** | Storage | SQLite | Zero-config, embedded, fast |
| **Security** | Transport | TLS 1.3 | Bank-grade encryption |

---

## 3. End-to-End Workflow (Detailed)

### Step 1: Kiosk Access & IVR-Style Welcome

**Customer Action**: Taps "Start" on kiosk touchscreen

**System Flow**:
```
Customer → Touchscreen → Kiosk UI → TTS Engine → Speakers
```

**Technical Details**:
1. Kiosk displays welcome screen with bank branding and "Start" button
2. TTS engine (Coqui TTS via HTTP API) generates welcome message
3. Audio output: "Welcome to [Bank]. Please choose your language"
4. UI framework (Electron/Qt/Flutter) handles touch events

**Tools Used**:
- **TTS**: Coqui TTS or bank-hosted TTS engine (on-premises HTTP API)
- **UI**: Electron/Qt/Flutter desktop application
- **Audio**: System audio API for speaker output

---

### Step 2: Language Selection

**Customer Action**: Selects language (1=Tamil, 2=Hindi, 3=English)

**System Flow**:
```
Customer → Keypad/Touch → Language Selector → Config Manager
→ STT Model Switch + TTS Voice Switch + UI Language Switch
```

**Technical Details**:
1. IVR-style options displayed on screen and spoken
2. Customer selects via numeric keypad (1/2/3) or touch
3. System loads language-specific resources:
   - **STT Model**: Whisper/Vosk model for selected language
   - **TTS Voice**: Coqui TTS voice for selected language
   - **UI Text**: JSON language file for UI translations
4. Language preference stored in session context

**Tools Used**:
- **STT Models**: Whisper-tiny (multilingual) or Vosk (language-specific)
- **TTS Voices**: Coqui TTS with Tamil/Hindi/English voices
- **UI Localization**: JSON language files

---

### Step 3: Customer Authentication (Account + PIN + OTP)

**Customer Action**: Enters account number, PIN, and OTP

**System Flow**:
```
Customer → Keypad → Kiosk UI → Bank Auth API (TLS 1.3)
→ Core Banking System → SMS Gateway → Customer Mobile
→ Customer → Keypad → Bank Auth API → JWT Session Token
```

**Technical Details**:
1. **Account Number Entry**:
   - Kiosk prompts: "Please enter your account number"
   - Customer types 11-digit account number on keypad
   - Input masked on screen for privacy
   
2. **PIN Verification**:
   - Kiosk prompts: "Please enter your PIN"
   - Customer enters 4-6 digit PIN
   - Input fully masked (*****)
   
3. **API Call to Bank**:
   ```http
   
   Content-Type: json
   
   {
     "account_number": "12345678901",
     "pin": "encrypted_pin",
     "kiosk_id": "BRANCH_001_KIOSK_01"
   }
   ```
   
4. **OTP Generation**:
   - Bank server validates account+PIN
   - Generates 6-digit OTP
   - Sends OTP to registered mobile via SMS gateway
   
5. **OTP Verification**:
   - Customer enters OTP within 3 minutes
   - Kiosk sends OTP to bank API
   ```
   Content-Type: json
   
   {
     "account_number": "12345678901",
     "otp": "123456",
     "session_id": "temp_session_id"
   }
   ```
   
6. **Session Token**:
   - Bank returns JWT token with 15-minute expiration
   - Token stored in memory (not persisted to disk)
   - Used for subsequent API calls

**Tools Used**:
- **Bank Integration**: REST APIs over TLS 1.3
- **Authentication**: JWT tokens, OTP via SMS
- **Security**: TLS encryption, session timeout, audit logging
- **Storage**: In-memory session storage (auto-purged)

---

### Step 4: Form Category Selection (IVR-Style Menu)

**Customer Action**: Chooses category via touch or keypad

**System Flow**:
```
Customer → Touch/Keypad → Category Menu → TTS Readout
```

**Technical Details**:
1. Kiosk displays 9 main categories with icons and color-coded backgrounds:
   1. Account Opening Forms (blue background)
   2. Transaction Forms - Deposit / Withdraw (green background)
   3. Loan Application Forms (purple background)
   4. KYC (Know Your Customer) Forms (orange background)
   5. Service Request Forms (teal background)
   6. Transfer & Remittance Forms (light blue background)
   7. Investment & Wealth Management (pink background)
   8. Enquiry & Dispute Forms (yellow background)
   9. Closure & Nomination Forms (peach background)
   
2. TTS speaks each option in selected language
3. Customer selects via touch or numeric keypad (1-9)
4. System navigates to category submenu

**Tools Used**:
- **TTS**: Coqui TTS for voice prompts
- **UI**: Touch-optimized interface with large buttons
- **Navigation**: IVR-style hierarchical menu

---

### Step 5: Form Selection via Voice (STT-Assisted Search)

**Customer Action**: Speaks form name (e.g., "Deposit slip")

**System Flow**:
```
Customer → Microphone → Audio Preprocessing (RNNoise + VAD)
→ STT Engine (Whisper/Vosk) → Text Output
→ NLU Engine (LLaMA-3.2-1B) → Intent Mapping
→ Template Library → Form Selection
```

**Technical Details**:
1. **Audio Capture**:
   - Kiosk displays "Speak Now" with microphone icon
   - Microphone array captures audio (16kHz, mono)
   
2. **Audio Preprocessing**:
   - **Noise Reduction**: RNNoise removes background branch noise
   - **Voice Activity Detection (VAD)**: WebRTC VAD detects speech start/end
   - **Automatic Gain Control (AGC)**: Normalizes volume levels
   
3. **Speech-to-Text**:
   - Preprocessed audio sent to STT engine
   - **Whisper-tiny** (39MB model) for Tamil/Hindi/English
   - **Vosk** for additional regional languages
   - Output: Transcript text with confidence score
   
4. **Intent Extraction**:
   - Transcript sent to NLU engine (LLaMA-3.2-1B INT4 quantized)
   - Prompt: "Map this request to a bank form: '{transcript}'"
   - LLaMA extracts intent and maps to form template
   - Example mappings:
     - "Deposit slip" → "SBI_DEPOSIT_SLIP_V2"
     - "Demand draft" → "SBI_DD_REQUEST_FORM"
     - "Balance check" → "BALANCE_ENQUIRY"
   
5. **Form Confirmation**:
   - Kiosk displays matched form with confidence score
   - TTS reads: "I found: Deposit Slip Form. Is this correct?"
   - Customer confirms or retries

**Tools Used**:
- **STT**: OpenAI Whisper-tiny (39MB) or Vosk offline STT
- **Audio Processing**: RNNoise, WebRTC VAD, AGC
- **NLU**: LLaMA-3.2-1B INT4 quantized (850MB) running on-device
- **Microphone**: Noise-canceling microphone array

---

### Step 6: Template Fetch from Template Library

**System Flow**:
```
Form ID → Template Library (Local Filesystem)
→ Load Template JSON + PDF Form
```

**Technical Details**:
1. System retrieves Template JSON for selected form
2. Template JSON structure:
```json
{
  "form_id": "SBI_DEPOSIT_V2",
  "bank": "SBI",
  "form_type": "deposit_slip",
  "version": "2.0",
  "fields": {
    "account_number": {
      "coordinates": {"x": 120, "y": 200, "width": 200, "height": 30},
      "font_size": 12,
      "validation": "^[0-9]{11}$",
      "mandatory": true,
      "input_type": "numeric"
    },
    "amount": {
      "coordinates": {"x": 120, "y": 250, "width": 150, "height": 30},
      "font_size": 12,
      "validation": "^[0-9]+$",
      "mandatory": true,
      "input_type": "numeric"
    },
    "depositor_name": {
      "coordinates": {"x": 120, "y": 300, "width": 250, "height": 30},
      "font_size": 12,
      "validation": "^[a-zA-Z\\s]+$",
      "mandatory": true,
      "input_type": "text"
    }
  }
}
```
3. Blank PDF form loaded from local cache
4. Template ready for field filling

**Tools Used**:
- **Storage**: Local filesystem for Template JSON and PDF files
- **Database**: SQLite for template metadata and version tracking

---

### Step 7A: Data Capture for Transaction Forms (Voice-Guided Filling)

**Customer Action**: Responds to guided questions via voice or keypad

**System Flow**:
```
For each field in template:
  Kiosk → TTS Question → Customer → Voice/Keypad Input
  → STT (if voice) → NLU Parsing → Validation
  → Form Engine → PDF Overlay
```

**Technical Details**:
1. **Guided Questions**:
   - Kiosk asks field-specific questions in sequence
   - Example for deposit slip:
     - "How much do you want to deposit?" (amount field)
     - "In which account?" (account number field)
     - "What is your name?" (depositor name field)
   
2. **Voice Input Processing**:
   - Customer speaks answer (e.g., "Five thousand rupees")
   - Audio → Preprocessing → STT → Text: "five thousand rupees"
   - NLU parses text → Extracts value: 5000
   - Validation: Check if numeric, within limits
   
3. **Keypad Input (Fallback)**:
   - Customer can type directly on keypad
   - Useful for account numbers, PINs
   
4. **Field Validation**:
   - Regex validation from Template JSON
   - Business rules (min/max amounts, valid account format)
   - Invalid input triggers re-prompt with error message
   
5. **Form Filling**:
   - Validated values mapped to template coordinates
   - PDF overlay engine places text at (x, y) positions
   - Draft PDF generated for preview

**Tools Used**:
- **STT**: Whisper/Vosk for voice input
- **NLU**: LLaMA-3.2-1B for parsing natural language to structured data
- **PDF Filling**: PyMuPDF (Python) or pdf-lib (JavaScript)
- **Validation**: Regex patterns from Template JSON

---

### Step 7B: Data Capture for Enquiry Requests (Direct API Integration)

**Customer Action**: Selects enquiry type (balance, statement, etc.)

**System Flow**:
```
Customer → Enquiry Selection → Bank Core API (TLS 1.3)
→ Fetch Data → Display on Screen + TTS Readout
```

**Technical Details**:
1. **Enquiry Options**:
   - Balance enquiry
   - Mini-statement (last 5 transactions)
   - Account details
   - Cheque status
   
2. **API Calls**:
   ```http
   GET https://bank-api.internal/api/accounts/{account_id}/balance
   Authorization: Bearer {jwt_token}
   ```
   
   Response:
   ```json
   {
     "account_number": "12345678901",
     "balance": 5340.50,
     "currency": "INR",
     "last_updated": "2026-02-06T10:30:00Z"
   }
   ```
   
3. **Display Results**:
   - Balance shown in large font on screen
   - TTS reads: "Your current balance is 5,340 rupees and 50 paise"
   
4. **Optional Printed Slip**:
   - If bank policy requires, generate simple text slip
   - No complex PDF form needed
   - QR code for verification

**Tools Used**:
- **Bank Integration**: REST APIs to core banking system
- **Authentication**: JWT session token
- **TTS**: Coqui TTS for reading results
- **Display**: Clear, large-font UI

---

### Step 8: Voice & Visual Verification

**Customer Action**: Reviews form and confirms or edits

**System Flow**:
```
Form Data → TTS Readback + Screen Preview
→ Customer Confirmation/Edit → Re-validation (if edited)
```

**Technical Details**:
1. **TTS Readback**:
   - System reads all key details in selected language
   - Example: "You are depositing 5,000 rupees into account ending 1234 at Ooty branch. Depositor name: Rajesh Kumar. Is this correct?"
   
2. **Visual Preview**:
   - Screen shows filled form with all data overlaid
   - Zoom capability for better readability
   - Each field highlighted as TTS reads it
   
3. **Customer Options**:
   - **Confirm**: Touch "Confirm" button or say "Yes"
   - **Edit**: Touch specific field to modify
   - **Cancel**: Start over
   
4. **Edit Workflow**:
   - Customer taps field to edit
   - Kiosk re-prompts for that field only
   - Voice or keypad input accepted
   - Re-validation applied
   - Updated preview shown

**Tools Used**:
- **TTS**: Coqui TTS for natural readback
- **UI**: High-resolution form preview with touch editing
- **Validation**: Re-run validation rules after edits

---

### Step 9: Form Printing to Bank Printer

**Customer Action**: Collects printed form

**System Flow**:
```
Customer Confirmation → Final PDF Generation
→ Print Queue → Printer (USB/LAN/Bluetooth)
→ Physical Form Output
```

**Technical Details**:
1. **Final PDF Generation**:
   - All validated fields overlaid on official template
   - QR code added for verification (optional)
   - Timestamp and kiosk ID watermark
   
2. **Print Job**:
   - PDF sent to configured printer
   - **USB**: Direct USB connection
   - **LAN**: Network printer via IP address
   - **Bluetooth**: Wireless thermal printer
   
3. **Print Settings**:
   - Paper: A4 or as per template
   - Quality: 300 DPI minimum
   - Color: Grayscale or color
   
4. **Status Feedback**:
   - "Printing..." indicator on screen
   - "Print complete. Please collect your form" message
   - TTS confirmation
   
5. **Next Steps**:
   - "Please hand this form to the teller"
   - "Your token number is [X]"

**Tools Used**:
- **PDF Generation**: PyMuPDF (Python) or pdf-lib (JavaScript)
- **Printer**: USB/LAN/Bluetooth connectivity via CUPS (Linux) or Windows Print Spooler
- **Print Queue**: Local spooler with retry logic

---

## 4. AI Model Details

### 4.1 Speech-to-Text (STT)

**Primary: OpenAI Whisper-tiny**
- **Model Size**: 39MB
- **Languages**: Multilingual (Tamil, Hindi, English, 90+ languages)
- **Accuracy**: >90% for supported languages
- **Inference Time**: <2 seconds on CPU
- **Deployment**: ONNX Runtime for cross-platform compatibility
- **Privacy**: Runs entirely on-device, no cloud calls

**Fallback: Vosk**
- **Model Size**: 50-200MB per language
- **Languages**: Language-specific models
- **Accuracy**: >85% for regional languages
- **Use Case**: When Whisper accuracy insufficient for specific dialect

**Audio Preprocessing Pipeline**:
1. **RNNoise**: Deep learning-based noise suppression
2. **WebRTC VAD**: Voice activity detection (speech vs silence)
3. **AGC**: Automatic gain control for volume normalization

---

### 4.2 Natural Language Understanding (NLU)

**Model: LLaMA-3.2-1B INT4 Quantized**
- **Original Size**: 4.2GB (FP32)
- **Quantized Size**: 850MB (INT4)
- **Inference Time**: <3 seconds on CPU
- **Deployment**: ONNX Runtime with INT4 quantization
- **Use Cases**:
  - Intent extraction from voice input
  - Field value parsing (e.g., "five thousand" → 5000)
  - Entity recognition (account numbers, names, amounts)
  - Form template mapping

**Quantization Process**:
```python
# Pseudo-code for quantization
model = LlamaForCausalLM.from_pretrained("meta-llama/Llama-3.2-1B")
quantized_model = torch.quantization.quantize_dynamic(
    model, {torch.nn.Linear}, dtype=torch.qint8
)
# Further compress to INT4
int4_model = compress_to_int4(quantized_model)
```

**Prompt Engineering**:
```
System: You are a banking assistant. Extract structured data from customer speech.

User: "I want to deposit five thousand rupees in my account"