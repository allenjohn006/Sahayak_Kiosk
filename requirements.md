# Sahayak Kiosk - Requirements Document
## AI-Powered Banking Self-Service System

---

## 1. Executive Summary

### Problem Statement
Bank customers, particularly in rural and semi-urban areas, face significant challenges:
- **Literacy barriers**: Complex forms require reading and writing skills
- **Language barriers**: Forms typically available only in English/Hindi
- **Time consumption**: Manual form filling takes 10-15 minutes per customer
- **Staff dependency**: Requires teller assistance, creating operational bottlenecks
- **Error rates**: Manual entry leads to 15-20% rejection rates

### Solution Overview
**Smart Form Kiosk** is an AI-powered, offline-first self-service system that enables customers to complete banking forms through natural voice interaction in their preferred regional language. The system combines IVR-style navigation, advanced speech recognition, and intelligent form filling to transform branch operations.

### Key Innovation
- **Voice-first interface**: Eliminates literacy barriers completely
- **Offline-first architecture**: Works without internet connectivity
- **Local AI processing**: Ensures data privacy and low latency
- **Multi-language support**: Tamil, Hindi, English, and extensible to other regional languages
- **Automated form filling**: AI-powered template detection and PDF generation

---

## 2. Technology Stack Overview

### AI Models & Tools
| Component | Technology | Purpose | Deployment |
|-----------|-----------|---------|------------|
| **Speech-to-Text** | OpenAI Whisper (local) / Vosk offline STT | Convert customer voice to text | On-device |
| **Text-to-Speech** | Coqui TTS / Bank-hosted TTS engine | Voice prompts and verification | On-premises HTTP API |
| **Natural Language Understanding** | Local Small Language Model (SLM) | Intent mapping and field parsing | On-device |
| **Template Detection** | YOLOv8 + OpenCV | Form field detection and coordinate extraction | Admin server |
| **PDF Processing** | PyMuPDF / pdf-lib | Form filling and document generation | Kiosk/Server |
| **Bank Integration** | Secure REST APIs | Authentication, balance enquiry, core banking | TLS over bank network |

### Storage Architecture
| Layer | Technology | Data Stored | Location |
|-------|-----------|-------------|----------|
| **Kiosk Local** | SQLite/PostgreSQL | Session data, cached templates | On-device |
| **Kiosk Files** | Local filesystem | Template JSON, PDF forms, AI models | On-device |
| **Admin Backend** | PostgreSQL/MySQL | Template metadata, audit logs | Central server |
| **Admin Storage** | S3/MinIO | PDF templates, Template JSON files | Central server |

---

## 3. Functional Requirements

### 3.1 Kiosk Access & IVR-Style Welcome

**User Story**: As a bank customer, I want to use the kiosk in my preferred language so I can understand and complete forms easily.

**Workflow**:
1. Customer taps "Start" on kiosk touchscreen
2. Kiosk plays IVR-style welcome message: "Welcome to [Bank]. Please choose your language"
3. Language options displayed on screen and spoken via TTS

**Acceptance Criteria**:
- Welcome screen displays "Start" button with bank branding
- IVR-style voice prompt plays automatically
- Language options presented: "Press 1 for Tamil, 2 for Hindi, 3 for English"
- Customer selects via touch or numeric keypad
- System switches UI text, STT model, and TTS voice to selected language
- Language selection persists throughout entire session
- Response time: <1 second for language switch

**Technology Used**:
- **TTS Engine**: On-premises TTS (Coqui TTS or bank-hosted) via HTTP API
- **UI Framework**: Touch-enabled kiosk interface (Electron/Qt/Flutter)
- **Audio Output**: Speakers with clear voice quality

### 3.2 Customer Authentication (Account + PIN + OTP)

**User Story**: As a bank customer, I want to securely authenticate myself so I can access my account information and complete transactions.

**Workflow**:
1. Kiosk asks (in chosen language): "Please enter your account number"
2. Customer types account number on keypad
3. Kiosk asks for PIN (or DOB as per bank policy)
4. Kiosk calls bank server over secure API to verify credentials
5. Bank server sends OTP to registered mobile number
6. Customer enters OTP on kiosk
7. Bank server confirms authentication and returns session token

**Acceptance Criteria**:
- Kiosk prompts for account number via voice and screen display
- Customer enters account number using numeric keypad (masked display)
- System prompts for PIN or DOB as secondary authentication factor
- Kiosk calls bank authentication API over TLS-encrypted connection
- Bank server validates credentials against core banking system
- OTP sent to customer's registered mobile number via SMS gateway
- Customer enters 6-digit OTP within 3 minutes
- System validates OTP and receives JWT session token
- Session expires after 15 minutes of inactivity
- Failed authentication attempts logged for security audit
- Maximum 3 failed attempts before account temporary lock

**Technology Used**:
- **Bank Integration**: Secure internal REST APIs to bank's core/LOS/CRM over TLS 1.3
- **Authentication Flow**: Account validation → PIN verification → OTP generation → Session token
- **Storage**: Local SQLite/PostgreSQL for temporary session data (auto-purged after session)
- **Security**: TLS encryption, JWT tokens, session timeout, audit logging

### 3.3 Form Category Selection (IVR-Style Menu)

**User Story**: As a customer, I want to easily navigate form categories so I can find the service I need without confusion.

**Workflow**:
1. Kiosk shows and speaks main categories
2. Customer chooses a category via touch or keypad

**Acceptance Criteria**:
- IVR-style menu displays 9 main categories:
  1. Account Opening Forms
  2. Transaction Forms (Deposit / Withdraw)
  3. Loan Application Forms
  4. KYC (Know Your Customer) Forms
  5. Service Request Forms
  6. Transfer & Remittance Forms
  7. Investment & Wealth Management
  8. Enquiry & Dispute Forms
  9. Closure & Nomination Forms
- Categories shown on screen with large, readable icons and color-coded backgrounds
- TTS speaks each category option in selected language
- Customer selects via touchscreen tap or numeric keypad (1-9)
- System navigates to selected category submenu
- "Back" button available to return to main menu
- Visual and audio confirmation of selection

**Technology Used**:
- **TTS Engine**: On-premises TTS for voice prompts in selected language
- **UI**: Touch-optimized interface with keypad input fallback
- **Navigation**: IVR-style hierarchical menu system

### 3.4 Form Selection via Voice (STT-Assisted Search)

**User Story**: As a customer, I want to speak what form I need so I don't have to search through long lists or read complex menu options.

**Workflow**:
1. Kiosk prompts: "Speak what you need" in selected language
2. Customer speaks form name (e.g., "Deposit slip", "Demand draft request", "Balance enquiry")
3. Audio goes through preprocessing pipeline
4. STT converts speech to text
5. NLU engine maps text to specific form template
6. System confirms form selection

**Acceptance Criteria**:
- Kiosk displays "Speak Now" indicator with microphone icon
- Customer speaks form name naturally in their language
- Audio preprocessing pipeline:
  - **Noise reduction**: Removes background branch noise
  - **Voice Activity Detection (VAD)**: Detects start/end of speech
  - **Audio normalization**: Adjusts volume levels
- STT converts speech to text with >90% accuracy
- Recognized text displayed on screen for customer verification
- NLU engine maps text to specific form:
  - Example: "Deposit slip" → "Deposit Slip Form (Retail)"
  - Example: "Demand draft" → "Demand Draft Request Form"
  - Example: "Balance check" → "Balance Enquiry"
- System shows matched form with confidence score
- Customer can confirm or retry if incorrect match
- Fallback to manual selection if voice recognition fails after 3 attempts

**Technology Used**:
- **STT Engine**: 
  - Primary: OpenAI Whisper (local, tiny model ~39MB)
  - Fallback: Vosk offline STT for regional languages
- **Audio Preprocessing**: 
  - Noise reduction (RNNoise)
  - Voice Activity Detection (WebRTC VAD)
  - Automatic Gain Control (AGC)
- **NLU Engine**: Local Small Language Model (SLM) for intent mapping and field parsing
  - Model: LLaMA-3.2-1B quantized to INT4 (~850MB)
  - Purpose: Map natural language to form templates
  - Runs entirely on-device for privacy
- **Microphone**: Noise-canceling microphone array

### 3.5 Template Management & Library

**User Story**: As a bank admin, I want to create and manage form templates easily so kiosks can fill any bank form accurately without manual programming.

**Workflow (Admin Side)**:
1. Admin uploads blank form PDF/image to admin portal
2. YOLOv8 + OpenCV pipeline detects fillable fields automatically
3. System generates Template JSON with field coordinates
4. Admin reviews and adjusts field mappings in interactive editor
5. Template saved and synced to kiosk template library

**Workflow (Kiosk Side)**:
1. Kiosk loads correct Template JSON + form PDF for selected form
2. Template JSON contains all field coordinates and metadata

**Acceptance Criteria (Admin)**:
- Admin portal accepts PDF/image uploads (max 10MB)
- Template detection system identifies fillable fields with >95% accuracy
- YOLOv8 detects field bounding boxes
- OpenCV refines box coordinates and classifies field types
- System generates Template JSON with:
  - Field names and coordinates (x, y, width, height)
  - Field types (text, numeric, date, checkbox)
  - Validation rules (regex patterns, min/max values)
  - Font size and styling
- Interactive editor allows admin to:
  - Adjust field boundaries by drag-and-drop
  - Rename fields
  - Set validation rules
  - Mark mandatory/optional fields
- Templates versioned and stored in S3/MinIO
- Metadata stored in PostgreSQL/MySQL
- Templates synced to kiosks when online

**Acceptance Criteria (Kiosk)**:
- Kiosk maintains local template library
- Templates cached in local filesystem
- Template loading time: <1 second
- Offline-first: Works without network connectivity
- Automatic sync when network available
- Template updates downloaded incrementally

**Technology Used**:
- **Template Detection (Admin)**:
  - **YOLOv8-nano**: Object detection for form field identification
  - **OpenCV**: Image processing, box refinement, field classification
  - **Pipeline**: PDF → Image conversion → YOLOv8 detection → OpenCV refinement → JSON generation
- **Storage (Admin)**:
  - **Database**: PostgreSQL/MySQL for template metadata
  - **Object Storage**: S3/MinIO for PDF files and Template JSON
  - **API**: REST endpoints for template CRUD operations
- **Storage (Kiosk)**:
  - **Local Files**: Template JSON and PDF forms cached locally
  - **Database**: SQLite for template metadata and version tracking
  - **Sync**: Background sync when network available

### 3.6 Data Capture for Transaction Forms (Voice-Guided Filling)

**User Story**: As a customer, I want to provide form information by voice so I can complete forms without typing or writing.

**Workflow**:
1. Kiosk starts guided voice+screen interaction to collect required data
2. For each field, kiosk asks specific question
3. Customer responds via voice or keypad
4. Each answer processed through STT → SLM → validation
5. Form filling engine maps values to template coordinates
6. Draft filled form (PDF overlay) prepared

**Acceptance Criteria**:
- Kiosk asks guided questions for each required field in sequence
- Example questions:
  - "How much do you want to deposit?" (for deposit amount)
  - "In which account?" (for account number)
  - "In favour of whom?" (for demand draft payee name)
  - "What is the purpose?" (for transaction purpose)
- Customer responds via:
  - **Voice input**: Natural speech in selected language
  - **Keypad input**: Numeric/text entry as fallback
- Voice processing pipeline:
  - Audio captured via microphone
  - STT converts speech to text
  - SLM parses and extracts field values
  - Validation rules applied (regex, range checks)
- Field validation:
  - Account numbers: 11-digit numeric validation
  - Amounts: Numeric with decimal support, min/max limits
  - Names: Alphabetic characters only
  - Dates: Valid date format (DD/MM/YYYY)
- Invalid inputs trigger re-prompt with helpful error message
- Form filling engine:
  - Maps validated values to template JSON coordinates
  - Overlays text on PDF at specified (x, y) positions
  - Applies correct font size and styling
  - Generates draft filled form for preview
- Customer can edit any field before final confirmation
- System handles corrections and re-entry seamlessly

**Technology Used**:
- **STT Engine**: OpenAI Whisper (local) or Vosk offline STT
- **NLU/Parsing**: Local SLM (LLaMA-3.2-1B INT4) for:
  - Intent extraction from natural speech
  - Field value parsing (e.g., "five thousand rupees" → 5000)
  - Entity recognition (account numbers, names, amounts)
- **PDF Filling**: 
  - **Server-side option**: PyMuPDF (Python library)
  - **Kiosk-side option**: pdf-lib (JavaScript library)
  - Coordinate-based text overlay on PDF templates
- **Validation**: Regex patterns and business rules from Template JSON

### 3.7 Data Capture for Enquiry Requests (Direct API Integration)

**User Story**: As a customer, I want to check my balance or statement without filling a physical form, getting instant results.

**Workflow**:
1. Customer selects "Enquiry" category
2. System uses authenticated session to call bank core APIs
3. Fetches balance, mini-statement, or other requested data
4. Data displayed on screen and spoken via TTS
5. Optional: Generate enquiry slip if bank requires printed record

**Acceptance Criteria**:
- Customer selects "Enquiry" category from main menu
- Enquiry options presented:
  - Balance enquiry
  - Mini-statement (last 5 transactions)
  - Account details
  - Cheque status
- System uses authenticated session token for API calls
- Direct API calls to bank core banking system:
  - GET /api/accounts/{account_id}/balance
  - GET /api/accounts/{account_id}/transactions?limit=5
  - GET /api/accounts/{account_id}/details
- No PDF form filled for enquiry (data-only response)
- Results displayed on screen:
  - Balance: Large font, clear formatting
  - Transactions: Table format with date, description, amount
- TTS reads results aloud in selected language
- Optional printed slip:
  - If bank policy requires printed record
  - Simple text-based slip with enquiry results
  - QR code for verification
- Otherwise: Screen-only display with option to SMS results
- Response time: <3 seconds for balance, <5 seconds for statement

**Technology Used**:
- **Bank Integration**: Direct REST API calls to core banking system
  - Endpoints: Balance, transactions, account details
  - Authentication: JWT session token from login
  - Protocol: HTTPS/TLS 1.3 over bank internal network
- **TTS Engine**: On-premises TTS for reading results in selected language
- **Display**: Clear, large-font UI for easy reading
- **Optional Printing**: Simple text-based slip generation (no complex PDF)

### 3.8 Voice & Visual Verification

**User Story**: As a customer, I want to review my form details before printing so I can ensure accuracy and avoid errors.

**Workflow**:
1. TTS reads back key details in selected language
2. Screen shows filled form preview or enquiry summary
3. Customer confirms or edits specific fields
4. System re-validates after edits

**Acceptance Criteria**:
- TTS reads back all key details in customer's selected language
- Example readback for deposit:
  - "You are depositing 5,000 rupees into account ending 1234 at Ooty branch"
  - "Depositor name: Rajesh Kumar"
  - "Date: 15th January 2026"
- Example readback for enquiry:
  - "Your current balance is 5,340 rupees"
  - "Last transaction: Withdrawal of 1,000 rupees on 10th January"
- Screen displays:
  - **For forms**: Filled form preview showing all entered data overlaid on template
  - **For enquiries**: Summary card with balance/statement details
- Visual preview features:
  - Zoom capability for better readability
  - Highlight each field as TTS reads it
  - Clear, large fonts
- Customer interaction options:
  - **Confirm**: Touch "Confirm" button or say "Yes"/"Correct"
  - **Edit**: Touch specific field to modify or say "Change [field name]"
  - **Cancel**: Start over or go back
- Edit workflow:
  - Customer taps field to edit
  - Kiosk re-prompts for that specific field
  - Voice or keypad input accepted
  - System re-validates edited value
  - Updated preview shown
  - TTS reads back changed field
- Confirmation required before proceeding to print
- No printing without explicit customer confirmation

**Technology Used**:
- **TTS Engine**: On-premises TTS (Coqui TTS or bank-hosted) via HTTP API
  - Natural-sounding voices in Tamil, Hindi, English
  - Adjustable speed for clarity
- **UI Display**: 
  - High-resolution form preview rendering
  - Touch-enabled field editing
  - Visual feedback for selected fields
- **Validation**: Re-run validation rules after any edit

### 3.9 Form Printing to Bank Printer

**User Story**: As a customer, I want to receive a printed form instantly so I can submit it to the teller without waiting.

**Workflow**:
1. Printing only occurs after customer confirmation
2. System generates final PDF with all fields overlaid
3. PDF sent to branch printer (USB/LAN/Bluetooth)
4. Customer collects printed document
5. System provides next steps guidance

**Acceptance Criteria**:
- Printing triggered ONLY after customer voice + visual confirmation
- Final PDF generation:
  - All validated field values overlaid on official form template
  - Correct font sizes and positioning per Template JSON
  - QR code added for verification (optional)
  - Timestamp and kiosk ID watermark
- Print job sent to configured branch printer:
  - **USB connection**: Direct USB printer
  - **LAN connection**: Network printer via IP address
  - **Bluetooth connection**: Wireless thermal printer
- Print settings:
  - Paper size: A4 or as per template
  - Quality: High resolution (300 DPI minimum)
  - Color: Grayscale or color as per bank policy
- For transaction forms:
  - Prints official bank form with filled details
  - Customer hands to teller for processing
- For enquiry slips (if enabled):
  - Simple text-based slip with balance/statement
  - QR code for verification
  - Customer keeps as record
- Print status feedback:
  - "Printing..." indicator on screen
  - "Print complete. Please collect your form" message
  - Audio confirmation via TTS
- Next steps guidance:
  - "Please hand this form to the teller"
  - "Your token number is [X]"
- Error handling:
  - Printer offline: "Printer unavailable. Please contact staff"
  - Paper jam: "Printer error. Please contact staff"
  - Retry option available
- Print job timeout: 30 seconds
- Audit logging: All print jobs logged with timestamp, customer ID, form type

**Technology Used**:
- **PDF Generation**:
  - **PyMuPDF** (Python): Server-side or kiosk-side PDF processing
  - **pdf-lib** (JavaScript): Alternative for kiosk-side generation
  - Coordinate-based text overlay on templates
  - QR code generation for verification
- **Printer Connectivity**:
  - **USB**: Direct connection via USB protocol
  - **LAN**: Network printing via CUPS (Linux) or Windows Print Spooler
  - **Bluetooth**: Wireless connection for thermal printers
- **Print Queue Management**: Local print spooler with retry logic

### 3.10 Offline-First Operation

**User Story**: As a bank, I want the kiosk to work without internet connectivity so customers can use it during network outages and data remains private.

**Workflow**:
1. All core functionality works offline
2. Network required ONLY for:
   - Authentication (account verification, fetching registered mobile number, sending OTP)
   - Fetching account details from bank server
   - Template sync from admin portal (background process)
3. Graceful degradation when network unavailable

**Acceptance Criteria**:
- Core offline functionality (works without network):
  - Language selection
  - Form category navigation
  - Voice input and STT processing (Whisper/Vosk run locally)
  - NLU processing (LLaMA runs locally)
  - TTS voice output (local or on-premises server)
  - Form filling and PDF generation
  - Printing
- Local AI models run entirely on-device:
  - STT: Whisper/Vosk models cached locally (no cloud calls)
  - NLU: LLaMA-3.2-1B INT4 runs on kiosk CPU (no cloud calls)
  - TTS: Local voice models or on-premises TTS server (not internet-dependent)
- Template library cached locally:
  - All form templates stored in local filesystem
  - Template JSON files loaded from local storage
  - No network required for template access
- Network-dependent features (ONLY these require network):
  - **Authentication**: 
    - Verify account number and PIN with bank server
    - Fetch registered mobile number for account
    - Send OTP via SMS gateway
    - Validate OTP and get session token
  - **Account Details**: 
    - Fetch balance, transactions, account info from core banking
  - **Template Sync**: 
    - Background sync of new/updated templates from admin portal
    - Happens automatically when network available
- Graceful degradation:
  - Network status indicator on screen
  - "Offline Mode" badge displayed when disconnected
  - Authentication unavailable: "Authentication requires network connection. Please try again later or contact staff"
  - Account enquiry unavailable: "Balance check requires network connection"
  - Form filling continues to work offline (no impact)
- Network monitoring:
  - Connectivity checks before authentication attempts
  - Background template sync when network becomes available
  - No automatic mode switching for AI processing (always local)
- Transaction queuing:
  - Audit logs queued for sync when online
  - Template updates downloaded in background
  - No customer data queued (privacy policy)

**Technology Used**:
- **Local Storage**:
  - **SQLite/PostgreSQL**: Session data, template metadata, audit logs
  - **Filesystem**: Template JSON, PDF forms, AI models
- **Local AI Models (Always Offline)**:
  - **STT**: Whisper-tiny (39MB) or Vosk models - run on kiosk CPU
  - **NLU**: LLaMA-3.2-1B INT4 quantized (850MB) - run on kiosk CPU
  - **TTS**: Local voice models or on-premises TTS server (not internet-dependent)
- **Network Management**:
  - Connectivity monitoring for auth and sync only
  - No network dependency for AI processing
  - Background template sync when available
- **Privacy**: All customer voice data processed locally, never sent to cloud

---

## 4. Technical Requirements

### 4.1 Performance Targets
| Metric | Target | Measurement |
|--------|--------|-------------|
| **STT Response Time** | <2 seconds | Time from speech end to text output |
| **Form Filling** | <3 seconds | Time to overlay all fields on PDF |
| **TTS Playback** | Real-time | <500ms latency from text to audio |
| **Template Loading** | <1 second | Time to load Template JSON + PDF |
| **Print Job** | <10 seconds | Time from confirmation to printed output |
| **Session Timeout** | 15 minutes | Inactivity timeout for security |
| **Network Failover** | <5 seconds | Time to detect offline and switch mode |

### 4.2 Accuracy Requirements
| Component | Target Accuracy | Notes |
|-----------|----------------|-------|
| **STT Accuracy** | >90% | For supported languages (Tamil, Hindi, English) |
| **NLU Intent Mapping** | >85% | Correct form identification from voice |
| **Field Validation** | 100% | All mandatory fields validated before print |
| **Template Detection** | >95% | Field identification accuracy (admin side) |
| **Print Success Rate** | >98% | Successful print jobs without errors |

### 4.3 Hardware Specifications

#### Kiosk Hardware
```yaml
Industrial PC:
  CPU: Intel i5 / AMD Ryzen 5 or equivalent (4+ cores)
  RAM: 4-8GB DDR4
  Storage: 256GB SSD (for OS, apps, models, templates)
  GPU/NPU: Optional for AI acceleration (Intel OpenVINO, NVIDIA Jetson)
  OS: Ubuntu 22.04 LTS / Windows 10 IoT Enterprise

Touchscreen Display:
  Size: 21" minimum (24" recommended)
  Resolution: 1920x1080 (Full HD)
  Touch Technology: Capacitive multi-touch
  Brightness: 300 nits minimum (for branch lighting)

Audio System:
  Microphone: Noise-canceling microphone array (2-4 mics)
  Speakers: Stereo speakers with clear voice reproduction
  Audio Processing: Hardware echo cancellation

Printer:
  Type: Thermal or laser printer
  Connectivity: USB / LAN / Bluetooth
  Paper: A4 size support
  Speed: 10+ pages per minute

Network:
  Primary: Ethernet (1 Gbps)
  Backup: WiFi 802.11ac
  Failover: 4G LTE modem (optional)

Physical Security:
  Enclosure: Locked metal cabinet
  Tamper Detection: Sensors for unauthorized access
  Camera: Optional surveillance camera
```

### 4.4 Software Architecture
```yaml
Operating System:
  - Ubuntu 22.04 LTS (recommended for stability)
  - Windows 10 IoT Enterprise (alternative)

Application Framework:
  - Electron (cross-platform desktop app)
  - Qt (alternative for native performance)
  - Flutter Desktop (alternative for modern UI)

AI Model Runtime:
  - ONNX Runtime (for Whisper, LLaMA models)
  - TensorFlow Lite (alternative for embedded deployment)
  - PyTorch (alternative)

Database:
  - SQLite (embedded, zero-config)
  - PostgreSQL (alternative for advanced features)

Web Server (for TTS API):
  - Flask/FastAPI (Python)
  - Express.js (Node.js alternative)
```

### 4.5 Security Requirements

#### Data Security
- **Encryption**: TLS 1.3 for all bank API communications
- **Session Management**: JWT tokens with 15-minute expiration
- **Data Retention**: No persistent storage of customer PII
- **Audit Logging**: All transactions logged with timestamp, user ID, action
- **Voice Data**: Processed locally, auto-deleted after session (30 seconds)

#### Physical Security
- **Kiosk Enclosure**: Locked metal cabinet with tamper detection
- **Screen Privacy**: Anti-glare, privacy filter optional
- **Camera Surveillance**: Optional camera for security monitoring
- **Access Control**: Admin panel requires authentication

#### Network Security
- **Firewall**: Kiosk behind bank firewall, only whitelisted IPs
- **VPN**: Optional VPN for admin portal access
- **Intrusion Detection**: Monitor for suspicious activity
- **Updates**: Automatic security patches when online

### 4.6 Multilingual Support

#### Supported Languages (Phase 1)
| Language | STT Model | TTS Voice | UI Translation |
|----------|-----------|-----------|----------------|
| **Tamil** | Whisper/Vosk | Coqui TTS (Tamil voice) | Complete |
| **Hindi** | Whisper/Vosk | Coqui TTS (Hindi voice) | Complete |
| **English** | Whisper/Vosk | Coqui TTS (English voice) | Complete |

#### Extensibility (Phase 2)
- Telugu, Kannada, Malayalam, Bengali, Marathi
- Additional STT/TTS models can be added
- UI translations via JSON language files

---

## 5. Success Metrics

### 5.1 Customer Experience Metrics
| Metric | Target | Measurement Method |
|--------|--------|-------------------|
| **Form Completion Time** | <5 minutes average | Time from start to print |
| **First-Attempt Success Rate** | >80% | Forms completed without staff help |
| **Customer Satisfaction** | >4/5 rating | Post-transaction survey |
| **Reduced Teller Queue Time** | 30% reduction | Compare before/after deployment |
| **Literacy Barrier Elimination** | 100% | Voice-only completion rate |

### 5.2 Technical Performance Metrics
| Metric | Target | Measurement Method |
|--------|--------|-------------------|
| **System Uptime** | >99% | Monitoring service |
| **STT Accuracy** | >90% | Manual verification of transcripts |
| **Template Match Accuracy** | >95% | Admin review of auto-detected fields |
| **Print Success Rate** | >98% | Print job completion rate |
| **Offline Availability** | 100% | Core features work without network |

### 5.3 Business Impact Metrics
| Metric | Target | Measurement Method |
|--------|--------|-------------------|
| **Forms Processed Per Day** | 50+ per kiosk | Transaction logs |
| **Staff Time Saved** | 2 hours per day per branch | Time tracking |
| **Customer Complaints** | <5% of transactions | Complaint tracking system |
| **ROI Timeline** | 12 months | Cost-benefit analysis |
| **Branch Efficiency** | 30% improvement | Throughput measurement |

---

## 6. Slide Summary for Hackathon Presentation

### One-Line Bullets for PPT

**Problem & Solution**:
- Voice-first IVR interface eliminates literacy barriers for rural bank customers
- Offline-first architecture ensures 24/7 availability even during network outages

**AI Technology Stack**:
- Local AI processing: Whisper STT (39MB) + LLaMA-3.2-1B NLU (850MB) protects customer privacy
- YOLOv8 + OpenCV automates template creation, reducing admin effort by 90%
- On-premises Coqui TTS provides natural voice prompts in Tamil, Hindi, English

**Security & Integration**:
- Secure bank integration via TLS 1.3 for authentication and real-time enquiries
- Zero cloud dependency: All customer data processed on-device
- JWT session tokens with 15-minute timeout for security

**Form Processing**:
- Coordinate-based PDF filling using PyMuPDF/pdf-lib for pixel-perfect accuracy
- Template JSON system supports any bank form without code changes
- Direct printer integration (USB/LAN/Bluetooth) for instant form output

**Business Impact**:
- Reduces branch workload by 30% while improving customer experience
- <5 minute average form completion time (vs 15 minutes manual)
- 50+ forms processed per kiosk per day
- 12-month ROI with 2 hours staff time saved per branch daily

**Technical Highlights**:
- Multi-language support with extensible architecture for regional languages
- Offline-first architecture with network only for authentication and template sync
- Admin portal with AI-powered template detection (>95% accuracy)
- Industrial-grade hardware with tamper-proof enclosure

---

## 7. End-to-End Workflow Summary

### Complete Customer Journey (Condensed for Slides)

1. **Login & Language** → IVR UI, account+PIN+OTP → authenticated session
2. **Choose Category** → 9 main categories (Account Opening, Transactions, Loans, KYC, Service Requests, Transfers, Investments, Enquiry/Disputes, Closure/Nomination) via keypad/touch
3. **Speak Form Name** → STT (Whisper/Vosk) → SLM (LLaMA) → select template
4. **Fill Details by Voice** → STT + SLM → Template JSON → PDF overlay
5. **Enquiry Path** → Direct bank server fetch for balance/statement (no form)
6. **Verify by Voice + Screen** → TTS readback + visual preview
7. **Print** → Final PDF to branch printer (USB/LAN/Bluetooth)

**Time**: <5 minutes | **Accuracy**: >90% | **Offline**: Yes (except auth/enquiry)


