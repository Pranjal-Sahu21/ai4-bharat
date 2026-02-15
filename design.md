# JanSarkar — System Design Document

## 1. System Overview

JanSarkar follows a modular, AI-centric architecture designed to provide seamless access to government services through multiple channels such as web, WhatsApp, voice interfaces, and browser extensions.
The system is divided into independent components communicating through APIs, enabling scalability, maintainability, and easy future expansion.

## 2. System Components

### 2.1 Frontend (React <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original.svg" alt="React" width="20" /> + Tailwind CSS <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/tailwindcss/tailwindcss-plain.svg" alt="Tailwind CSS" width="20" />)

The frontend serves as the primary interface for citizens and administrators.
**Responsibilities:**

- User dashboard interface
- Scheme browsing and search
- Eligibility display
- Document management UI
- Admin dashboard for scheme management
- Multilingual interface rendering

**Why React + Tailwind:**

- Component-based architecture
- Fast UI updates
- Responsive design
- PWA-ready structure

### 2.2 Backend (Node.js <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nodejs/nodejs-original.svg" alt="Node.js" width="20" /> + Express <img src="https://img.shields.io/badge/Express.js-F5F5F5?logo=express&logoColor=000000&labelColor=F5F5F5&style=flat" alt="Express" height="20" />)

Acts as the central orchestration layer connecting UI, AI services, and database.
**Responsibilities:**

- Authentication & authorization
- User profile management
- API routing and validation
- Request orchestration
- Business logic execution
- Communication with AI microservices

### 2.3 AI Services (FastAPI <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/fastapi/fastapi-original.svg" alt="FastAPI" width="20" />)

Dedicated AI microservice handling NLP, OCR, and intelligent processing.
**Responsibilities:**

- Semantic search processing
- AI-based eligibility analysis
- Language translation pipelines
- OCR and document understanding
- Voice query handling

**Reason for separation:**

- Independent scaling for AI workloads
- GPU-friendly deployment
- Model isolation from core backend

### 2.4 Database (MongoDB Atlas <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/mongodb/mongodb-original.svg" alt="MongoDB" width="20" />)

Central storage system for structured and vector data.
**Stores:**

- User profiles
- Scheme data
- Document metadata
- Vector embeddings
- Interaction logs

**Key Feature:**

- Vector Search for semantic scheme discovery.

### 2.5 Voice Layer (Twilio Integration <img src="https://cdn.jsdelivr.net/npm/simple-icons@v11/icons/twilio.svg" alt="Twilio" width="20" />)

Voice interface enabling accessibility for users with limited digital literacy.
**Capabilities:**

- Speech-to-text conversion
- Text-to-speech responses
- Call-based interaction flows
- Voice navigation through AI assistant

### 2.6 Browser Extension

Enables automatic form filling on external government portals.
**Functionality:**

- Detect form fields dynamically
- Fetch user data securely
- Auto-fill forms using stored profile data

**Benefit:** reduces repetitive manual entry and application time.

## 3. Data Flow

The platform follows an AI-assisted request pipeline.

**Example Flow: Scheme Discovery**

1. User submits scheme query via web or WhatsApp.
2. Request is sent to Backend API.
3. Backend forwards query to AI Service.
4. AI Service converts query into embeddings.
5. Vector Search retrieves relevant schemes.
6. Eligibility engine evaluates user profile.
7. Processed result returned to backend.
8. Response displayed to user.

**Example Flow: Auto Form Filling**

1. User visits external government portal.
2. Browser extension detects form fields.
3. Extension requests stored user data.
4. Backend verifies authentication.
5. Fields auto-filled securely.

## 4. AI Design

The AI layer combines multiple models and pipelines to support intelligent interaction.

### 4.1 Semantic Search

- **Model:** openAI model
- Converts scheme descriptions and queries into embeddings.
- Enables meaning-based search rather than keyword matching.

### 4.2 Transformers Layer

Used for:

- Query understanding
- Response generation
- Context-aware reasoning
- Intent detection

### 4.3 OCR Pipeline

Used for document analysis and extraction.

**Pipeline:**

1. Document upload
2. Text extraction using Tesseract OCR
3. Field recognition using Transformer-based NER
4. Structured data storage

### 4.4 Translation Layer

Supports multilingual access.
**Functions:**

- Translate user queries
- Translate responses
- Enable local-language interaction

## 5. Security Design

Security is a core requirement due to sensitive personal data handling.

### 5.1 Authentication

- JWT-based authentication tokens
- Session validation on API requests

### 5.2 Data Protection

- Encrypted document storage
- Secure data transmission via HTTPS
- Access-controlled APIs

### 5.3 Role-Based Access Control (RBAC)

**Roles include:**

- Citizen
- Administrator
- System Admin
  Each role has controlled permissions to prevent unauthorized access.

## 6. Scalability Design

JanSarkar is designed to scale across increasing users and services.

### 6.1 Microservice Architecture

- AI services separated from backend
- Independent scaling of heavy components

### 6.2 API-Based Modules

- Loose coupling between services
- Easy addition of new channels (IVR, mobile apps)

### 6.3 Cloud Deployable

- Compatible with cloud platforms
- Horizontal scaling capability
- Stateless API design
