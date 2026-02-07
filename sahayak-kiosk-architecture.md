# SAHAYAK KIOSK - Hackathon Architecture Diagram
## Bank-Owned Offline-First AI Kiosk for Form Filling

```mermaid
graph TB
    %% Layer 1: Bank Admin Portal (Central/HQ)
    subgraph "LAYER 1: BANK ADMIN PORTAL (CENTRAL HQ)"
        subgraph "Admin Web Portal"
            AdminUI[React SPA<br/>Form & Template Management]
            AdminAuth[AWS Cognito<br/>Bank SSO Authentication]
            AdminAPI[REST/GraphQL API<br/>Template CRUD Operations]
        end
        
        subgraph "Template Engine (AI)"
            YOLOv8[YOLOv8-nano<br/>Field Detection]
            OpenCV[OpenCV<br/>Box Refinement]
            TemplateAI[Template Engine<br/>PDF→JSON Converter]
        end
        
        subgraph "AWS Backend Services"
            S3Storage[Amazon S3<br/>Forms & Templates Storage]
            Lambda[AWS Lambda<br/>API Processing]
            ECS[Amazon ECS<br/>Template Engine Runtime]
        end
    end

    %% Layer 2: Branch Kiosk System
    subgraph "LAYER 2: BRANCH KIOSK SYSTEM (OFFLINE-FIRST)"
        subgraph "Kiosk Hardware"
            TouchScreen[Touchscreen Display<br/>Customer Interface]
            Microphone[Microphone Array<br/>Voice Input]
            Speakers[Speakers<br/>Audio Output]
            Printer[Thermal/Laser Printer<br/>USB/LAN/Bluetooth]
            IndustrialPC[Industrial PC<br/>4-8GB RAM, CPU+NPU]
        end
        
        subgraph "Core Kiosk Software"
            NetworkMonitor[Network Monitor<br/>Online/Offline Detection]
            KioskUI[Kiosk UI Layer<br/>IVR-Style Interface]
            InputController[Input Controller<br/>Voice + Touch Orchestration]
            AudioPreprocessor[Audio Preprocessor<br/>RNNoise + AGC + VAD]
        end
        
        subgraph "AI Processing Stack"
            LocalSTT[Local STT Engine<br/>Whisper-tiny + Vosk]
            NLUEngine[NLU Engine<br/>LLaMA-3.2-1B INT4]
            FormEngine[Form Filling Engine<br/>Template JSON Processor]
            TTSEngine[TTS Engine<br/>Local Voices + Polly]
        end
        
        subgraph "Local Storage & Templates"
            LocalDB[SQLite Database<br/>Templates & Logs]
            TemplateLib[Template Library<br/>JSON + PDF Storage]
            ModelStorage[Model Storage<br/>STT/LLM/TTS Models]
        end
    end

    %% Authentication & Core Banking
    subgraph "BANK CORE SYSTEMS"
        BankAuth[Bank Authentication API<br/>Account + PIN + OTP]
        CoreBanking[Core Banking System<br/>Balance/Statement APIs]
        SMSGateway[SMS Gateway<br/>OTP Delivery]
    end

    %% Data Flow Connections
    AdminUI --> AdminAuth
    AdminAuth --> AdminAPI
    AdminAPI --> Lambda
    Lambda --> S3Storage
    AdminAPI --> TemplateAI
    TemplateAI --> YOLOv8
    YOLOv8 --> OpenCV
    OpenCV --> S3Storage
    TemplateAI --> ECS

    %% Sync Connection (Dotted for Optional)
    S3Storage -.->|Template Sync<br/>When Online| TemplateLib
    Lambda -.->|Config Updates<br/>When Online| LocalDB

    %% Kiosk Internal Flow
    TouchScreen --> KioskUI
    Microphone --> AudioPreprocessor
    AudioPreprocessor --> LocalSTT
    LocalSTT --> NLUEngine
    NLUEngine --> FormEngine
    FormEngine --> TemplateLib
    TemplateLib --> FormEngine
    FormEngine --> TTSEngine
    TTSEngine --> Speakers
    FormEngine --> Printer

    %% Network-dependent connections (only for auth and template sync)
    NetworkMonitor --> KioskUI

    %% Authentication Flow
    KioskUI --> BankAuth
    BankAuth --> SMSGateway
    BankAuth --> CoreBanking
    CoreBanking --> KioskUI

    %% Styling
    classDef adminLayer fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    classDef kioskLayer fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    classDef bankCore fill:#e8f5e8,stroke:#1b5e20,stroke-width:2px
    classDef aiComponent fill:#fff3e0,stroke:#e65100,stroke-width:2px
    classDef storage fill:#fce4ec,stroke:#880e4f,stroke-width:2px

    class AdminUI,AdminAuth,AdminAPI adminLayer
    class YOLOv8,OpenCV,TemplateAI,LocalSTT,NLUEngine,FormEngine,TTSEngine aiComponent
    class S3Storage,LocalDB,TemplateLib,ModelStorage storage
    class TouchScreen,Microphone,Speakers,Printer,IndustrialPC,KioskUI,InputController,NetworkMonitor,AudioPreprocessor kioskLayer
    class BankAuth,CoreBanking,SMSGateway bankCore
```

## Detailed Component Architecture

### 1. LAYER 1: Bank Admin Portal Components

#### Admin Web Portal Stack
```yaml
Frontend:
  - Framework: React.js SPA
  - UI Library: Material-UI/Ant Design
  - State Management: Redux Toolkit
  - Authentication: AWS Cognito SDK

Backend API:
  - Runtime: AWS Lambda (Node.js/Python)
  - API Gateway: REST + GraphQL endpoints
  - Database: DynamoDB for metadata
  - Storage: S3 for form templates

Template Engine:
  - Computer Vision: YOLOv8-nano + OpenCV
  - Runtime: Amazon ECS containers
  - Processing: PDF→JSON conversion
  - Output: Template JSON with coordinates
```

#### Template Creation Workflow
```mermaid
sequenceDiagram
    participant Admin as Bank Admin
    participant UI as Admin Portal
    participant Engine as Template Engine
    participant S3 as S3 Storage

    Admin->>UI: Upload Form PDF/Image
    UI->>Engine: Process Form
    Engine->>Engine: YOLOv8 Field Detection
    Engine->>Engine: OpenCV Box Refinement
    Engine->>UI: Return Draft Template JSON
    UI->>Admin: Show Interactive Editor
    Admin->>UI: Adjust Fields & Validate
    UI->>S3: Save Final Template
    S3->>UI: Confirm Storage
    UI->>Admin: Template Ready for Sync
```

### 2. LAYER 2: Branch Kiosk System Components

#### Hardware Specifications
```yaml
Industrial PC:
  - CPU: Intel i5/ARM Cortex-A78 equivalent
  - RAM: 4-8GB DDR4
  - Storage: 256GB SSD
  - GPU/NPU: Optional for AI acceleration
  - OS: Ubuntu/Windows IoT

Peripherals:
  - Display: 21" Touchscreen (1920x1080)
  - Audio: Microphone array + Speakers
  - Printer: Thermal/Laser (USB/LAN/Bluetooth)
  - Connectivity: WiFi + Ethernet + 4G (backup)
```

#### Software Architecture Stack
```yaml
Kiosk Application:
  - Framework: Electron/Qt/Flutter Desktop
  - UI: Touch-optimized interface
  - Audio: WebRTC/Native audio APIs
  - Printing: CUPS/Windows Print Spooler

AI Models (Local):
  - STT: Whisper-tiny (39MB), Vosk models
  - LLM: LLaMA-3.2-1B INT4 quantized (850MB)
  - TTS: eSpeak-NG/Festival voices
  - CV: OpenCV for form processing

Storage:
  - Database: SQLite for templates/logs
  - Templates: JSON files + PDF forms
  - Models: ONNX/TensorFlow Lite format (optimized for embedded systems)
```

### 3. End-to-End User Workflow Architecture

```mermaid
sequenceDiagram
    participant Customer as Customer
    participant Kiosk as Kiosk UI
    participant Auth as Bank Auth API
    participant AI as Local AI Stack
    participant Bank as Core Banking
    participant Printer as Printer

    %% Step 1-2: Welcome & Language
    Customer->>Kiosk: Tap "Start"
    Kiosk->>Customer: IVR Welcome + Language Options
    Customer->>Kiosk: Select Language (1/2/3)
    Kiosk->>Kiosk: Switch UI/STT/TTS Language

    %% Step 3: Authentication
    Kiosk->>Customer: "Enter Account Number"
    Customer->>Kiosk: Input Account Number
    Kiosk->>Customer: "Enter PIN/DOB"
    Customer->>Kiosk: Input PIN
    Kiosk->>Auth: Verify Credentials
    Auth->>Customer: Send OTP to Mobile
    Customer->>Kiosk: Enter OTP
    Auth->>Kiosk: Return Session Token

    %% Step 4-5: Form Selection
    Kiosk->>Customer: Show Categories (1-5)
    Customer->>Kiosk: Select Category
    Kiosk->>Customer: "Speak what you need"
    Customer->>AI: Voice Input (e.g., "Deposit slip")
    AI->>AI: STT → NLU → Form Mapping
    AI->>Kiosk: Return Form Type

    %% Step 6-7: Form Filling
    Kiosk->>AI: Load Template JSON
    Kiosk->>Customer: "How much to deposit?"
    Customer->>AI: Voice Response
    AI->>AI: STT → Parse → Validate
    AI->>Kiosk: Structured Field Data
    Kiosk->>AI: Generate PDF Overlay

    %% Step 8: Verification
    AI->>Customer: TTS Readback
    Kiosk->>Customer: Show Form Preview
    Customer->>Kiosk: Confirm/Edit
    
    %% Step 9: Print
    Kiosk->>AI: Generate Final PDF
    AI->>Printer: Send Print Job
    Printer->>Customer: Physical Form Output
```

### 4. AI Processing Pipeline Details

#### Local STT Architecture (Fully Offline)
```python
class LocalSTTEngine:
    def __init__(self):
        # All models run locally on kiosk
        self.whisper = WhisperTiny()  # 39MB model
        self.vosk = VoskModel()       # Regional languages
    
    def transcribe(self, audio, language):
        # Always use local models - no cloud calls
        if language in ['en', 'hi', 'ta']:
            return self.whisper.process(audio)
        else:
            return self.vosk.process(audio, language)
```

#### NLU Engine (Fully Offline)
```python
class NLUEngine:
    def __init__(self):
        # Local LLM only - no cloud dependency
        self.local_llm = LLaMA32_1B_INT4()  # 850MB, runs on kiosk CPU
    
    def extract_intent(self, transcript, context):
        prompt = self.build_prompt(transcript, context)
        # All processing happens locally
        return self.local_llm.generate(prompt)
```

### 5. Template Processing System

#### Template JSON Structure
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
  },
  "print_settings": {
    "paper_size": "A4",
    "orientation": "portrait",
    "margins": {"top": 20, "bottom": 20, "left": 20, "right": 20}
  }
}
```

#### Form Filling Engine
```python
class FormFillingEngine:
    def __init__(self, template_library):
        self.templates = template_library
        self.pdf_generator = PDFGenerator()
    
    def fill_form(self, form_type, field_data):
        template = self.templates.get(form_type)
        
        # Create PDF overlay
        pdf = self.pdf_generator.create_from_template(template)
        
        # Fill each field
        for field_name, value in field_data.items():
            if field_name in template['fields']:
                coords = template['fields'][field_name]['coordinates']
                font_size = template['fields'][field_name]['font_size']
                
                pdf.add_text(
                    text=str(value),
                    x=coords['x'],
                    y=coords['y'],
                    font_size=font_size
                )
        
        return pdf.generate()
```

### 6. Network & Sync Architecture

#### Network Monitor Implementation
```python
class NetworkMonitor:
    """
    Monitors network connectivity for:
    1. Authentication (account verification, OTP)
    2. Template sync from admin portal
    3. Fetching account details from bank server
    
    Note: All AI processing (STT, NLU, TTS) runs offline
    """
    def __init__(self, bank_api_endpoint):
        self.endpoint = bank_api_endpoint
        self.status = "offline"
    
    def check_connectivity(self):
        """Check if bank server is reachable for auth/sync"""
        try:
            response = requests.head(self.endpoint, timeout=2)
            if response.status_code == 200:
                self.status = "online"
                return True
            else:
                self.status = "offline"
                return False
        except:
            self.status = "offline"
            return False
    
    def is_available_for_auth(self):
        """Check if authentication is possible"""
        return self.check_connectivity()
    
    def is_available_for_sync(self):
        """Check if template sync is possible"""
        return self.check_connectivity()
```

#### Template Sync Mechanism
```python
class TemplateSyncManager:
    def __init__(self, bank_api, local_storage):
        self.api = bank_api
        self.storage = local_storage
    
    def sync_templates(self, branch_id):
        if not self.is_online():
            return False
        
        # Get current versions
        local_versions = self.storage.get_template_versions()
        
        # Check for updates
        updates = self.api.check_template_updates(branch_id, local_versions)
        
        # Download new templates
        for template_id in updates:
            template_data = self.api.download_template(template_id)
            self.storage.save_template(template_id, template_data)
        
        return True
```

### 7. Security & Authentication

#### Bank Authentication Flow
```mermaid
sequenceDiagram
    participant Kiosk as Kiosk
    participant BankAPI as Bank Auth API
    participant CoreBank as Core Banking
    participant SMS as SMS Gateway

    Kiosk->>BankAPI: POST /auth/validate
    Note over Kiosk,BankAPI: {account: "12345", pin: "****"}
    
    BankAPI->>CoreBank: Validate Account+PIN
    CoreBank->>BankAPI: Account Valid
    
    BankAPI->>SMS: Send OTP
    SMS->>BankAPI: OTP Sent
    BankAPI->>Kiosk: OTP Required
    
    Kiosk->>BankAPI: POST /auth/verify-otp
    Note over Kiosk,BankAPI: {account: "12345", otp: "123456"}
    
    BankAPI->>CoreBank: Verify OTP
    CoreBank->>BankAPI: OTP Valid
    BankAPI->>Kiosk: Session Token
    Note over Kiosk,BankAPI: {token: "jwt_token", expires: 1800}
```

### 8. Deployment & Infrastructure

#### Kiosk Deployment Package
```yaml
Kiosk Software Bundle:
  - Application: sahayak-kiosk.exe/AppImage
  - AI Models: models/ (whisper, llama, vosk)
  - Templates: templates/ (JSON + PDF files)
  - Configuration: config.json
  - Installation: setup.sh/installer.exe

Auto-Update Mechanism:
  - Version Check: Daily when online
  - Incremental Updates: Delta downloads
  - Rollback: Previous version backup
  - Zero-Downtime: Background updates
```

This comprehensive architecture provides a complete hackathon-ready blueprint for the Sahayak Kiosk system, with clear component definitions, data flows, and implementation details for both online and offline operations.