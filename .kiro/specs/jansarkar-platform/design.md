# Design Document: JanSarkar Platform

## Overview

JanSarkar is a unified AI-powered digital platform that simplifies citizen access to government schemes and public services. The system follows a modular, microservice-oriented architecture designed to provide seamless access through multiple channels: web interface, WhatsApp, voice calls, and browser extensions.

The platform combines modern web technologies with AI services to deliver intelligent scheme discovery, multilingual support, voice assistance, and automated form filling. The architecture prioritizes security, scalability, and accessibility to serve both urban and rural users with varying levels of digital literacy.

### Key Design Principles

1. **Modularity**: Independent services that can be developed, deployed, and scaled separately
2. **AI-Centric**: Intelligent processing at the core for semantic search, recommendations, and natural language understanding
3. **Multi-Channel**: Consistent experience across web, mobile, WhatsApp, and voice interfaces
4. **Security-First**: End-to-end encryption, role-based access control, and comprehensive audit logging
5. **Accessibility**: Voice interfaces and multilingual support to bridge the digital divide

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        WEB[Web App - React]
        EXT[Browser Extension]
        WA[WhatsApp]
        VOICE[Voice - Twilio]
    end

    subgraph "API Gateway Layer"
        BACKEND[Backend API - Node.js/Express]
    end

    subgraph "Service Layer"
        AI[AI Services - FastAPI]
        AUTH[Authentication Service]
        SCHEME[Scheme Service]
        DOC[Document Service]
    end

    subgraph "Data Layer"
        DB[(MongoDB Atlas)]
        VECTOR[(Vector Search)]
        STORAGE[Document Storage]
    end

    WEB --> BACKEND
    EXT --> BACKEND
    WA --> BACKEND
    VOICE --> BACKEND

    BACKEND --> AUTH
    BACKEND --> SCHEME
    BACKEND --> DOC
    BACKEND --> AI

    AUTH --> DB
    SCHEME --> DB
    SCHEME --> VECTOR
    DOC --> DB
    DOC --> STORAGE
    AI --> VECTOR
```

### Technology Stack

**Frontend**

- React 18+ for component-based UI
- Tailwind CSS for responsive design
- React Router for navigation
- Axios for API communication
- i18next for internationalization

**Backend**

- Node.js 18+ with Express framework
- JWT for authentication
- Mongoose for MongoDB ODM
- Express-validator for input validation
- Winston for logging

**AI Services**

- FastAPI for high-performance Python API
- OpenAI API for embeddings and language models
- Tesseract OCR for document text extraction
- spaCy for Named Entity Recognition
- LangChain for AI orchestration

**Database & Storage**

- MongoDB Atlas for primary data storage
- MongoDB Vector Search for semantic search
- AWS S3 for document storage

**External Integrations**

- Twilio for voice calls and SMS
- WhatsApp Business API for messaging
- OpenAI API for AI capabilities

## Components and Interfaces

### 1. Frontend Application (React + Tailwind CSS)

**Responsibilities:**

- Render user interface for citizens and administrators
- Handle user interactions and form submissions
- Manage client-side state and routing
- Display scheme information and search results
- Provide document upload and management UI
- Support multilingual interface rendering

**Key Components:**

- `AuthModule`: Login, registration, password reset
- `DashboardModule`: User dashboard with personalized recommendations
- `SchemeDiscoveryModule`: Browse, search, and filter schemes
- `DocumentVaultModule`: Upload, view, and manage documents
- `AdminDashboardModule`: Scheme management for administrators
- `ProfileModule`: User profile creation and editing

**API Interactions:**

- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User authentication
- `GET /api/schemes` - Fetch schemes with filters
- `POST /api/schemes/search` - Semantic search
- `GET /api/schemes/recommendations` - Personalized recommendations
- `POST /api/documents/upload` - Upload documents
- `GET /api/documents` - Retrieve user documents
- `PUT /api/profile` - Update user profile

### 2. Backend API (Node.js + Express)

**Responsibilities:**

- Central orchestration layer for all services
- Authentication and authorization
- Request validation and routing
- Business logic execution
- API rate limiting and security
- Session management
- Logging and monitoring

**Key Modules:**

**Authentication Module**

```javascript
// Handles user authentication and JWT token management
class AuthService {
  async register(userData)
  async login(email, password)
  async verifyToken(token)
  async refreshToken(refreshToken)
  async logout(userId)
}
```

**Scheme Module**

```javascript
// Manages scheme data and coordinates with AI service
class SchemeService {
  async getAllSchemes(filters)
  async getSchemeById(schemeId)
  async searchSchemes(query, userId)
  async getRecommendations(userId)
  async createScheme(schemeData) // Admin only
  async updateScheme(schemeId, updates) // Admin only
}
```

**Document Module**

```javascript
// Handles document storage and OCR processing
class DocumentService {
  async uploadDocument(userId, file)
  async getDocuments(userId)
  async getDocumentById(documentId)
  async deleteDocument(documentId)
  async extractDocumentData(documentId)
}
```

**Profile Module**

```javascript
// Manages user profile data
class ProfileService {
  async createProfile(userId, profileData)
  async getProfile(userId)
  async updateProfile(userId, updates)
  async deleteProfile(userId)
}
```

**API Endpoints:**

Authentication:

- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Authenticate user
- `POST /api/auth/refresh` - Refresh JWT token
- `POST /api/auth/logout` - Logout user

Schemes:

- `GET /api/schemes` - List schemes with pagination and filters
- `GET /api/schemes/:id` - Get scheme details
- `POST /api/schemes/search` - Semantic search
- `GET /api/schemes/recommendations` - Get personalized recommendations
- `POST /api/schemes` - Create scheme (admin)
- `PUT /api/schemes/:id` - Update scheme (admin)
- `DELETE /api/schemes/:id` - Deactivate scheme (admin)

Documents:

- `POST /api/documents/upload` - Upload document
- `GET /api/documents` - List user documents
- `GET /api/documents/:id` - Get document
- `DELETE /api/documents/:id` - Delete document
- `GET /api/documents/:id/data` - Get extracted data

Profile:

- `GET /api/profile` - Get user profile
- `PUT /api/profile` - Update profile
- `POST /api/profile` - Create profile

### 3. AI Services (FastAPI)

**Responsibilities:**

- Semantic search using vector embeddings
- AI-powered eligibility analysis
- Natural language query processing
- OCR and document understanding
- Language translation
- Voice query processing
- Scheme recommendations

**Key Components:**

**Embedding Service**

```python
class EmbeddingService:
    def generate_embedding(self, text: str) -> List[float]
    def batch_generate_embeddings(self, texts: List[str]) -> List[List[float]]
```

**Search Service**

```python
class SearchService:
    def semantic_search(self, query: str, user_profile: dict, limit: int) -> List[dict]
    def filter_by_eligibility(self, schemes: List[dict], user_profile: dict) -> List[dict]
    def rank_results(self, schemes: List[dict], query_embedding: List[float]) -> List[dict]
```

**OCR Service**

```python
class OCRService:
    def extract_text(self, image_path: str) -> str
    def extract_structured_data(self, text: str) -> dict
    def identify_document_type(self, text: str) -> str
```

**Translation Service**

```python
class TranslationService:
    def translate(self, text: str, source_lang: str, target_lang: str) -> str
    def detect_language(self, text: str) -> str
    def batch_translate(self, texts: List[str], target_lang: str) -> List[str]
```

**Recommendation Engine**

```python
class RecommendationEngine:
    def generate_recommendations(self, user_profile: dict, all_schemes: List[dict]) -> List[dict]
    def calculate_eligibility_score(self, scheme: dict, user_profile: dict) -> float
    def explain_recommendation(self, scheme: dict, user_profile: dict) -> str
```

**API Endpoints:**

- `POST /ai/embed` - Generate embeddings
- `POST /ai/search` - Semantic search
- `POST /ai/recommend` - Generate recommendations
- `POST /ai/ocr` - Extract text from document
- `POST /ai/translate` - Translate text
- `POST /ai/analyze-eligibility` - Analyze eligibility

### 4. WhatsApp Integration

**Responsibilities:**

- Receive and send WhatsApp messages
- Maintain conversation context
- Format responses for WhatsApp
- Handle document uploads via WhatsApp
- Provide interactive buttons and menus

**Implementation:**

```javascript
class WhatsAppService {
  async handleIncomingMessage(message)
  async sendMessage(phoneNumber, text)
  async sendInteractiveButtons(phoneNumber, text, buttons)
  async handleDocumentUpload(message)
  async maintainContext(sessionId, message)
}
```

**Message Flow:**

1. User sends message to WhatsApp Business number
2. Webhook receives message and extracts content
3. Backend processes message and routes to appropriate service
4. AI Service processes query if needed
5. Response formatted for WhatsApp (1600 char limit)
6. Message sent back to user via WhatsApp API

### 5. Voice Assistant (Twilio Integration)

**Responsibilities:**

- Handle incoming voice calls
- Convert speech to text
- Process voice queries through AI
- Convert responses to speech
- Manage call flow and navigation

**Implementation:**

```javascript
class VoiceService {
  async handleIncomingCall(callSid)
  async processVoiceInput(audioUrl)
  async generateVoiceResponse(text)
  async handleCallFlow(callSid, userInput)
}
```

**Call Flow:**

```mermaid
graph TD
    START[Incoming Call] --> WELCOME[Play Welcome Message]
    WELCOME --> MENU[Present Main Menu]
    MENU --> LISTEN[Listen for User Input]
    LISTEN --> STT[Speech to Text]
    STT --> PROCESS[Process Query via AI]
    PROCESS --> TTS[Text to Speech]
    TTS --> RESPOND[Play Response]
    RESPOND --> CONTINUE{Continue?}
    CONTINUE -->|Yes| MENU
    CONTINUE -->|No| END[End Call]
```

### 6. Browser Extension

**Responsibilities:**

- Detect form fields on government portals
- Request user data from backend
- Auto-fill form fields
- Highlight filled fields
- Handle field mapping uncertainties

**Architecture:**

```javascript
// Content Script - Runs on government portal pages
class FormDetector {
  detectFormFields()
  mapFieldsToUserData(fields, userData)
  fillFields(fieldMappings)
  highlightFilledFields()
}

// Background Script - Communicates with backend
class ExtensionBackend {
  async fetchUserData(token)
  async logAutoFillOperation(formUrl, fields)
}

// Popup - User interface for extension
class ExtensionUI {
  showStatus()
  requestPermissions()
  configureSettings()
}
```

**Auto-Fill Process:**

1. User navigates to government portal
2. Content script detects form fields
3. Extension requests user data from backend API
4. Backend validates JWT token and returns data
5. Extension maps data to form fields
6. Fields are auto-filled and highlighted
7. User reviews and submits form

### 7. Database Schema (MongoDB)

**Users Collection:**

```javascript
{
  _id: ObjectId,
  email: String (unique, indexed),
  passwordHash: String,
  role: String (enum: ['citizen', 'admin', 'system_admin']),
  profile: {
    name: String,
    age: Number,
    location: String,
    income: Number,
    occupation: String,
    language: String
  },
  createdAt: Date,
  updatedAt: Date,
  lastLogin: Date
}
```

**Schemes Collection:**

```javascript
{
  _id: ObjectId,
  title: String (indexed),
  description: String,
  eligibility: {
    minAge: Number,
    maxAge: Number,
    minIncome: Number,
    maxIncome: Number,
    locations: [String],
    occupations: [String],
    otherCriteria: [String]
  },
  requiredDocuments: [String],
  applicationDeadline: Date,
  benefits: String,
  applicationProcess: String,
  contactInfo: String,
  embedding: [Number] (vector for semantic search),
  isActive: Boolean,
  createdBy: ObjectId (ref: Users),
  createdAt: Date,
  updatedAt: Date,
  viewCount: Number,
  applicationCount: Number
}
```

**Documents Collection:**

```javascript
{
  _id: ObjectId,
  userId: ObjectId (ref: Users, indexed),
  fileName: String,
  fileType: String,
  fileSize: Number,
  storageUrl: String,
  encryptionKey: String,
  documentType: String (enum: ['aadhar', 'pan', 'income', 'other']),
  extractedData: {
    // Structured data from OCR
    fields: Map<String, String>
  },
  ocrStatus: String (enum: ['pending', 'processing', 'completed', 'failed']),
  uploadedAt: Date,
  lastAccessedAt: Date
}
```

**Sessions Collection:**

```javascript
{
  _id: ObjectId,
  userId: ObjectId (ref: Users),
  channel: String (enum: ['web', 'whatsapp', 'voice']),
  context: {
    // Conversation context for multi-turn interactions
    messages: [{ role: String, content: String, timestamp: Date }],
    currentIntent: String,
    entities: Map<String, Any>
  },
  expiresAt: Date (TTL index)
}
```

**AuditLogs Collection:**

```javascript
{
  _id: ObjectId,
  userId: ObjectId (ref: Users),
  action: String,
  resource: String,
  details: Object,
  ipAddress: String,
  userAgent: String,
  timestamp: Date (indexed)
}
```

## Data Models

### User Profile Model

```typescript
interface UserProfile {
  userId: string;
  name: string;
  email: string;
  phone?: string;
  age: number;
  location: string;
  state: string;
  district?: string;
  income: number;
  occupation: string;
  category?: "General" | "OBC" | "SC" | "ST" | "EWS";
  language: string;
  disabilities?: string[];
  familySize?: number;
  createdAt: Date;
  updatedAt: Date;
}
```

### Scheme Model

```typescript
interface Scheme {
  id: string;
  title: string;
  description: string;
  category: string;
  eligibility: EligibilityCriteria;
  requiredDocuments: string[];
  benefits: string;
  applicationDeadline?: Date;
  applicationProcess: string;
  contactInfo: ContactInfo;
  embedding: number[]; // Vector embedding for semantic search
  isActive: boolean;
  createdBy: string;
  createdAt: Date;
  updatedAt: Date;
  metadata: {
    viewCount: number;
    applicationCount: number;
    successRate?: number;
  };
}

interface EligibilityCriteria {
  minAge?: number;
  maxAge?: number;
  minIncome?: number;
  maxIncome?: number;
  locations?: string[];
  states?: string[];
  occupations?: string[];
  categories?: string[];
  gender?: "Male" | "Female" | "Other" | "Any";
  otherCriteria?: string[];
}

interface ContactInfo {
  department: string;
  phone?: string;
  email?: string;
  website?: string;
  address?: string;
}
```

### Document Model

```typescript
interface Document {
  id: string;
  userId: string;
  fileName: string;
  fileType: string;
  fileSize: number;
  storageUrl: string;
  encryptionKey: string;
  documentType: DocumentType;
  extractedData: ExtractedData;
  ocrStatus: "pending" | "processing" | "completed" | "failed";
  uploadedAt: Date;
  lastAccessedAt: Date;
}

type DocumentType =
  | "aadhar"
  | "pan"
  | "income_certificate"
  | "caste_certificate"
  | "domicile"
  | "other";

interface ExtractedData {
  fields: Record<string, string>;
  confidence: number;
  documentNumber?: string;
  issueDate?: Date;
  expiryDate?: Date;
}
```

### Search Request/Response Models

```typescript
interface SearchRequest {
  query: string;
  userId: string;
  filters?: {
    category?: string;
    location?: string;
    maxAge?: number;
    minIncome?: number;
  };
  limit?: number;
  offset?: number;
}

interface SearchResponse {
  results: SchemeResult[];
  totalCount: number;
  query: string;
  processingTime: number;
}

interface SchemeResult {
  scheme: Scheme;
  relevanceScore: number;
  eligibilityScore: number;
  matchedCriteria: string[];
  explanation: string;
}
```

### Conversation Context Model

```typescript
interface ConversationContext {
  sessionId: string;
  userId: string;
  channel: "web" | "whatsapp" | "voice";
  messages: Message[];
  currentIntent?: string;
  entities: Record<string, any>;
  expiresAt: Date;
}

interface Message {
  role: "user" | "assistant" | "system";
  content: string;
  timestamp: Date;
  metadata?: Record<string, any>;
}
```

## Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Authentication and Authorization Properties

**Property 1: User Registration Creates Encrypted Accounts**
_For any_ valid user registration data (email, password, profile information), when a user registers, the system should create a new account with encrypted password credentials and return a success confirmation.
**Validates: Requirements 1.1**

**Property 2: Valid Login Issues JWT Token**
_For any_ registered user with valid credentials, when the user logs in, the system should authenticate successfully and issue a valid JWT token that can be used for subsequent requests.
**Validates: Requirements 1.3**

**Property 3: Invalid Credentials Rejected**
_For any_ login attempt with invalid credentials (wrong password or non-existent email), the system should reject the authentication and log the failed attempt without issuing a token.
**Validates: Requirements 1.4**

**Property 4: Password Complexity Enforcement**
_For any_ password that violates complexity requirements (less than 8 characters, missing uppercase, lowercase, or number), the system should reject the registration or password change attempt.
**Validates: Requirements 1.5**

**Property 5: Role-Based Access Control**
_For any_ user attempting to access a resource, the system should verify the user's role matches the required role for that resource before granting access.
**Validates: Requirements 2.4, 10.1, 11.4**

**Property 6: JWT Token Validation on Protected Resources**
_For any_ request to a protected resource, the system should validate the JWT token and reject requests with expired, invalid, or missing tokens.
**Validates: Requirements 1.6, 9.3, 11.3**

### Profile Management Properties

**Property 7: Profile Data Round-Trip Consistency**
_For any_ user profile, creating or updating the profile then immediately retrieving it should return the same data that was submitted (excluding system-generated fields like timestamps).
**Validates: Requirements 2.1, 2.2, 2.3**

**Property 8: Profile Modifications Generate Audit Logs**
_For any_ profile modification (create, update, delete), the system should create a corresponding audit log entry with timestamp, user ID, and action details.
**Validates: Requirements 2.5**

### Scheme Discovery and Search Properties

**Property 9: Browse Returns All Active Schemes**
_For any_ set of active schemes in the database, browsing schemes should return all active schemes with their basic information (title, description, eligibility).
**Validates: Requirements 3.1**

**Property 10: Search Results Ranked by Relevance**
_For any_ search query that returns multiple results, the results should be ordered by relevance score in descending order (highest relevance first).
**Validates: Requirements 3.3**

**Property 11: Eligibility Filters Applied Correctly**
_For any_ eligibility filter criteria (age, income, location), all returned schemes should match the specified criteria—no scheme should be returned that violates the filter.
**Validates: Requirements 3.4**

**Property 12: Scheme Display Completeness**
_For any_ scheme displayed to a user, the display should include all required fields: title, description, eligibility criteria, required documents, and application deadline (if applicable).
**Validates: Requirements 3.6**

**Property 13: Semantic Search Consistency**
_For any_ two semantically similar queries (e.g., "education help" and "scholarship for students"), the top search results should have significant overlap, demonstrating semantic understanding rather than keyword matching.
**Validates: Requirements 3.5**

### Recommendation Properties

**Property 14: Recommendations Match Eligibility**
_For any_ scheme recommended to a user, the user's profile should satisfy the scheme's eligibility criteria (age, income, location, occupation).
**Validates: Requirements 4.2**

**Property 15: Recommendations Sorted by Score**
_For any_ set of recommendations returned to a user, they should be sorted by relevance and eligibility match score in descending order.
**Validates: Requirements 4.3**

**Property 16: Recommendations Include Explanations**
_For any_ recommended scheme, the system should provide an explanation containing the specific matching criteria that made the scheme relevant to the user.
**Validates: Requirements 4.5**

### Multilingual Support Properties

**Property 17: Language Preference Persistence**
_For any_ user who sets a language preference, logging out and logging back in should preserve the language preference across sessions.
**Validates: Requirements 5.5**

**Property 18: UI Translation Completeness**
_For any_ supported language, all UI elements should be translated—no UI element should remain in a different language when a language preference is set.
**Validates: Requirements 5.2**

**Property 19: Query-Response Language Consistency**
_For any_ query submitted in a supported language, the response should be in the same language as the query.
**Validates: Requirements 5.4**

**Property 20: Scheme Translation**
_For any_ scheme and any supported language, requesting the scheme in that language should return a translated description in the target language.
**Validates: Requirements 5.3**

### Voice and WhatsApp Integration Properties

**Property 21: Voice Input Processing**
_For any_ voice input received by the Voice_Assistant, the system should convert it to text, process the query through the AI service, and generate a text response that is converted back to speech.
**Validates: Requirements 6.2, 6.3, 6.4**

**Property 22: WhatsApp Message Processing**
_For any_ message sent to the WhatsApp integration, the system should receive, process, and respond to the message within the WhatsApp conversation thread.
**Validates: Requirements 7.1, 7.2**

**Property 23: WhatsApp Response Length Constraint**
_For any_ response sent via WhatsApp, the message length should not exceed 1600 characters—longer responses should be split into multiple messages.
**Validates: Requirements 7.5**

**Property 24: WhatsApp Conversation Context Maintained**
_For any_ multi-message conversation within a session, the system should maintain context such that follow-up messages can reference previous messages in the conversation.
**Validates: Requirements 7.6**

**Property 25: WhatsApp Document Upload and Processing**
_For any_ document uploaded via WhatsApp, the system should store it in the Document_Vault, process it with OCR, and confirm successful upload to the user.
**Validates: Requirements 7.4**

**Property 26: Unsupported Command Guidance**
_For any_ unsupported or unrecognized command sent via WhatsApp or voice, the system should respond with helpful guidance on available commands rather than an error.
**Validates: Requirements 7.7**

**Property 27: WhatsApp Welcome Message**
_For any_ new WhatsApp conversation initiated by a user, the system should send a welcome message with available options and commands.
**Validates: Requirements 7.9**

**Property 28: Multilingual WhatsApp Support**
_For any_ supported language, WhatsApp interactions should support that language for both queries and responses.
**Validates: Requirements 7.10**

### Document Vault and OCR Properties

**Property 29: Document Encryption at Rest**
_For any_ document uploaded to the Document_Vault, the stored document should be encrypted using AES-256 encryption.
**Validates: Requirements 8.1, 11.1**

**Property 30: OCR Text Extraction**
_For any_ document uploaded in a supported format (PDF, JPG, PNG), the OCR_Pipeline should extract text from the document.
**Validates: Requirements 8.2**

**Property 31: Document Metadata Linkage**
_For any_ document with extracted data, the structured metadata should be linked to the document such that retrieving the document also retrieves its extracted data.
**Validates: Requirements 8.4**

**Property 32: Document Access Authorization**
_For any_ document access request, the system should verify that the requesting user is authorized (either the document owner or an admin) before allowing access.
**Validates: Requirements 8.5**

**Property 33: NER Field Extraction**
_For any_ text extracted from a document, the AI_Service should apply Named Entity Recognition to identify and structure key fields (names, dates, numbers, addresses).
**Validates: Requirements 8.3**

### Browser Extension Properties

**Property 34: Form Field Detection**
_For any_ web page containing form elements, the Browser_Extension should detect and identify form fields (input, select, textarea elements).
**Validates: Requirements 9.1**

**Property 35: Auto-Fill Data Mapping**
_For any_ detected form fields and retrieved user data, the Browser_Extension should map user data fields to form fields based on field names, labels, and types.
**Validates: Requirements 9.4**

**Property 36: Auto-Fill Highlighting**
_For any_ form field that is auto-filled, the Browser_Extension should highlight the field to indicate it was automatically filled.
**Validates: Requirements 9.5**

**Property 37: Auto-Fill Audit Logging**
_For any_ auto-fill operation performed by the Browser_Extension, the system should create an audit log entry with timestamp, user ID, form URL, and fields filled.
**Validates: Requirements 9.7**

**Property 38: Extension Token Verification**
_For any_ auto-fill request from the Browser_Extension, the backend should verify the JWT token before providing user data.
**Validates: Requirements 9.3**

### Admin Dashboard Properties

**Property 39: Admin Role Verification**
_For any_ attempt to access the admin dashboard, the system should verify the user has an admin or system_admin role before granting access.
**Validates: Requirements 10.1**

**Property 40: Scheme Creation Validation**
_For any_ scheme creation attempt, the system should validate that all required fields are present and valid before saving the scheme.
**Validates: Requirements 10.3**

**Property 41: Scheme Modification Updates Embeddings**
_For any_ scheme modification (title, description, or eligibility changes), the system should regenerate and update the vector embeddings for that scheme.
**Validates: Requirements 10.5**

**Property 42: Scheme Modification Audit Logging**
_For any_ scheme modification (create, update, deactivate), the system should create an audit log entry with admin ID, timestamp, and change details.
**Validates: Requirements 10.7**

**Property 43: Scheme CRUD Operations**
_For any_ valid scheme data, admins should be able to create, read, update, and deactivate schemes through the admin dashboard.
**Validates: Requirements 10.2, 10.4, 10.6**

### Security and Error Handling Properties

**Property 44: User-Friendly Error Messages**
_For any_ error or exception that occurs, the system should return a user-friendly error message that does not expose technical details, stack traces, or internal system information.
**Validates: Requirements 13.1**

**Property 45: Database Retry Logic**
_For any_ database operation that fails, the system should retry the operation up to 3 times with exponential backoff before returning an error.
**Validates: Requirements 13.3**

**Property 46: Error Logging with Context**
_For any_ error that occurs, the system should log the error with full context including timestamp, user ID (if applicable), request details, and stack trace for debugging.
**Validates: Requirements 13.5**

**Property 47: Security Event Logging**
_For any_ security-related event (failed login, unauthorized access attempt, token validation failure), the system should create a security log entry with timestamp, user ID, IP address, and event details.
**Validates: Requirements 11.5**

**Property 48: Sensitive Data Masking in Logs**
_For any_ log entry that contains sensitive data (passwords, tokens, personal information), the system should mask or redact the sensitive portions before writing to logs.
**Validates: Requirements 11.7**

**Property 49: External Service Request Queuing**
_For any_ request to an external service (Twilio, WhatsApp) that fails due to service unavailability, the system should queue the request and retry when the service is restored.
**Validates: Requirements 13.6**

## Error Handling

### Error Categories

The system handles errors in the following categories:

1. **Validation Errors**: Invalid input data, missing required fields, format violations
2. **Authentication Errors**: Invalid credentials, expired tokens, unauthorized access
3. **Authorization Errors**: Insufficient permissions, role violations
4. **Business Logic Errors**: Eligibility mismatches, duplicate registrations, invalid state transitions
5. **External Service Errors**: AI service failures, Twilio failures, WhatsApp API failures
6. **Database Errors**: Connection failures, query timeouts, constraint violations
7. **System Errors**: Unexpected exceptions, resource exhaustion, configuration errors

### Error Handling Strategies

**Validation Errors**

- Return 400 Bad Request with specific field-level error messages
- Do not process the request further
- Log validation failures for monitoring

**Authentication/Authorization Errors**

- Return 401 Unauthorized or 403 Forbidden
- Log security events for audit
- Do not expose details about why authentication failed

**External Service Failures**

- Implement circuit breaker pattern to prevent cascading failures
- Fall back to degraded functionality where possible (e.g., keyword search when AI service is down)
- Queue requests for retry when service is restored
- Return 503 Service Unavailable with retry-after header

**Database Errors**

- Retry transient failures up to 3 times with exponential backoff
- Return 500 Internal Server Error for persistent failures
- Log full error context for debugging
- Ensure transactions are rolled back properly

**System Errors**

- Catch all unhandled exceptions at the top level
- Return 500 Internal Server Error with generic message
- Log full stack trace and context
- Alert operations team for critical errors

### Error Response Format

All API errors follow a consistent format:

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "User-friendly error message",
    "details": {
      "field": "Specific field-level errors if applicable"
    },
    "requestId": "unique-request-id-for-tracking"
  }
}
```

### Retry and Fallback Mechanisms

**AI Service Failures**

- Primary: OpenAI embeddings and semantic search
- Fallback: Keyword-based search using MongoDB text search
- Timeout: 5 seconds before fallback

**OCR Failures**

- Primary: Tesseract OCR with NER
- Fallback: Manual data entry option presented to user
- Notify user of OCR failure with clear instructions

**External Communication Failures**

- Queue messages for Twilio and WhatsApp
- Retry with exponential backoff: 1s, 2s, 4s, 8s, 16s
- Maximum retry period: 1 hour
- After max retries: Log failure and notify user via alternative channel

## Testing Strategy

### Dual Testing Approach

The JanSarkar platform requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests**: Verify specific examples, edge cases, and error conditions

- Specific user registration scenarios
- Edge cases like empty inputs, boundary values
- Error handling for specific failure modes
- Integration points between components

**Property Tests**: Verify universal properties across all inputs

- Universal properties that hold for all inputs
- Comprehensive input coverage through randomization
- Minimum 100 iterations per property test

Both approaches are complementary and necessary—unit tests catch concrete bugs while property tests verify general correctness.

### Property-Based Testing Configuration

**Testing Library**: Use `fast-check` for JavaScript/TypeScript and `Hypothesis` for Python

**Configuration**:

- Minimum 100 iterations per property test
- Each property test must reference its design document property
- Tag format: **Feature: jansarkar-platform, Property {number}: {property_text}**

**Example Property Test Structure**:

```typescript
// Feature: jansarkar-platform, Property 1: User Registration Creates Encrypted Accounts
describe("Property 1: User Registration", () => {
  it("should create encrypted accounts for any valid registration data", () => {
    fc.assert(
      fc.property(
        fc.record({
          email: fc.emailAddress(),
          password: fc.string({ minLength: 8 }),
          name: fc.string({ minLength: 1 }),
          age: fc.integer({ min: 18, max: 100 }),
        }),
        async (userData) => {
          const result = await authService.register(userData);
          expect(result.success).toBe(true);
          expect(result.user.passwordHash).toBeDefined();
          expect(result.user.passwordHash).not.toBe(userData.password);
        },
      ),
      { numRuns: 100 },
    );
  });
});
```

### Test Coverage Requirements

**Unit Test Coverage**:

- Authentication flows: registration, login, token refresh, logout
- Profile CRUD operations
- Scheme search with various filters
- Document upload and OCR processing
- Admin dashboard operations
- Error handling for each error category

**Property Test Coverage**:

- All 49 correctness properties must have corresponding property tests
- Each property test should run minimum 100 iterations
- Property tests should use randomized input generation
- Property tests should verify invariants hold across all inputs

**Integration Test Coverage**:

- End-to-end user flows: registration → profile creation → scheme search → document upload
- Multi-channel interactions: web → WhatsApp → voice
- External service integrations: Twilio, WhatsApp API, OpenAI API
- Database transactions and rollbacks
- Authentication and authorization across all endpoints

**Performance Test Coverage**:

- Search query response time under load
- Concurrent user handling
- Vector search performance with large datasets
- OCR processing time for various document sizes

### Testing Best Practices

1. **Isolation**: Each test should be independent and not rely on other tests
2. **Cleanup**: Tests should clean up any data they create
3. **Mocking**: Mock external services (Twilio, OpenAI) in unit tests
4. **Realistic Data**: Use realistic test data that matches production patterns
5. **Edge Cases**: Explicitly test boundary conditions and edge cases
6. **Error Injection**: Test error handling by injecting failures
7. **Security Testing**: Test authentication, authorization, and data protection
8. **Accessibility Testing**: Verify multilingual support and voice interface functionality

### Continuous Integration

All tests should run automatically on:

- Every pull request
- Every commit to main branch
- Nightly builds for comprehensive test suites

Test failures should block deployment to production.
