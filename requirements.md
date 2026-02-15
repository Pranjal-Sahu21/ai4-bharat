# Requirements Document: JanSarkar Platform

## Introduction

JanSarkar is a unified AI-powered digital platform designed to simplify citizen access to government schemes and public services. The system reduces digital barriers by providing multilingual access, voice assistance, intelligent scheme discovery, and automated form filling through multiple interaction channels including web, WhatsApp, and browser extensions.

## Glossary

- **System**: The JanSarkar platform
- **User**: A citizen accessing government schemes and services
- **Admin**: A government official managing scheme information
- **Scheme**: A government program or service available to citizens
- **Document_Vault**: Secure storage system for user documents
- **AI_Service**: The FastAPI-based microservice handling NLP, OCR, and intelligent processing
- **Voice_Assistant**: Twilio-integrated voice interface for accessibility
- **WhatsApp_Integration**: WhatsApp Business API integration for chat-based interactions
- **Browser_Extension**: Chrome/Firefox extension for auto-filling forms
- **Vector_Search**: MongoDB Atlas vector search for semantic scheme discovery
- **OCR_Pipeline**: Optical Character Recognition system for document processing

## Requirements

### Requirement 1: User Registration and Authentication

**User Story:** As a citizen, I want to register and securely log into the platform, so that I can access personalized government services.

#### Acceptance Criteria

1. WHEN a user submits valid registration information, THE System SHALL create a new user account with encrypted credentials
2. WHEN a user attempts to register with an existing email, THE System SHALL reject the registration and display an appropriate error message
3. WHEN a user submits valid login credentials, THE System SHALL authenticate the user and issue a JWT token
4. WHEN a user submits invalid login credentials, THE System SHALL reject the authentication attempt and log the failed attempt
5. THE System SHALL enforce password complexity requirements of minimum 8 characters with at least one uppercase, one lowercase, and one number
6. WHEN a JWT token expires, THE System SHALL require re-authentication before allowing access to protected resources

### Requirement 2: User Profile Management

**User Story:** As a user, I want to create and manage my profile information, so that the system can provide personalized scheme recommendations.

#### Acceptance Criteria

1. WHEN a user creates a profile, THE System SHALL store personal information including name, age, location, income, and occupation
2. WHEN a user updates profile information, THE System SHALL validate the changes and persist them to the database
3. THE System SHALL allow users to view their complete profile information at any time
4. WHEN profile data is accessed, THE System SHALL enforce role-based access control to prevent unauthorized viewing
5. THE System SHALL maintain an audit log of all profile modifications with timestamps

### Requirement 3: Scheme Discovery and Search

**User Story:** As a user, I want to discover government schemes relevant to my needs, so that I can access benefits I'm eligible for.

#### Acceptance Criteria

1. WHEN a user browses schemes, THE System SHALL display all available schemes with basic information
2. WHEN a user submits a search query, THE AI_Service SHALL convert the query to embeddings and perform vector search
3. WHEN search results are returned, THE System SHALL rank schemes by relevance score
4. WHEN a user applies eligibility filters, THE System SHALL return only schemes matching the specified criteria
5. THE System SHALL support semantic search that matches user intent rather than exact keywords
6. WHEN a scheme is displayed, THE System SHALL show title, description, eligibility criteria, required documents, and application deadline

### Requirement 4: AI-Powered Scheme Recommendations

**User Story:** As a user, I want personalized scheme recommendations based on my profile, so that I don't miss relevant opportunities.

#### Acceptance Criteria

1. WHEN a user views their dashboard, THE AI_Service SHALL analyze the user profile and generate personalized scheme recommendations
2. WHEN generating recommendations, THE AI_Service SHALL evaluate eligibility criteria against user profile data
3. THE System SHALL display recommended schemes sorted by relevance and eligibility match score
4. WHEN user profile data changes, THE System SHALL update recommendations within 24 hours
5. THE System SHALL explain why each scheme was recommended based on matching criteria

### Requirement 5: Multilingual Support

**User Story:** As a user who speaks a regional language, I want to interact with the platform in my preferred language, so that I can understand scheme information clearly.

#### Acceptance Criteria

1. THE System SHALL support at least 3 Indian languages including Hindi, Odia, and English.
2. WHEN a user selects a language preference, THE System SHALL display all UI elements in that language
3. WHEN scheme information is requested, THE AI_Service SHALL translate scheme descriptions to the user's preferred language
4. WHEN a user submits a query in a regional language, THE AI_Service SHALL process it and respond in the same language
5. THE System SHALL persist language preference across user sessions

### Requirement 6: Voice Assistant Integration

**User Story:** As a user with limited digital literacy, I want to interact with the platform using voice, so that I can access services without typing.

#### Acceptance Criteria

1. WHEN a user initiates a voice call, THE Voice_Assistant SHALL answer and provide an interactive menu
2. WHEN a user speaks a query, THE Voice_Assistant SHALL convert speech to text using Twilio's speech recognition
3. WHEN text is extracted from speech, THE AI_Service SHALL process the query and generate a response
4. WHEN a response is generated, THE Voice_Assistant SHALL convert text to speech and play it to the user
5. THE Voice_Assistant SHALL support conversational flows for scheme discovery and application guidance
6. WHEN voice recognition fails, THE Voice_Assistant SHALL ask the user to repeat their query

### Requirement 7: WhatsApp Integration

**User Story:** As a user who prefers messaging, I want to interact with the platform via WhatsApp, so that I can access services through a familiar interface.

#### Acceptance Criteria

1. WHEN a user sends a message to the JanSarkar WhatsApp number, THE WhatsApp_Integration SHALL receive and process the message via WhatsApp Business API
2. WHEN a user queries about schemes via WhatsApp, THE AI_Service SHALL process the query and return relevant results formatted for WhatsApp
3. THE WhatsApp_Integration SHALL support document retrieval requests via WhatsApp chat
4. WHEN a user uploads a document via WhatsApp, THE System SHALL store it in the Document_Vault and process it with OCR
5. WHEN a user requests scheme information, THE WhatsApp_Integration SHALL format the response appropriately for WhatsApp message limits (1600 characters)
6. THE WhatsApp_Integration SHALL maintain conversation context across multiple WhatsApp messages within a session
7. WHEN a user sends an unsupported request, THE WhatsApp_Integration SHALL provide helpful guidance on available commands
8. THE WhatsApp_Integration SHALL support interactive WhatsApp buttons for common actions like "Search Schemes", "Check Eligibility", "View My Documents"
9. WHEN a user initiates a WhatsApp conversation, THE WhatsApp_Integration SHALL send a welcome message with available options
10. THE WhatsApp_Integration SHALL support multilingual interactions via WhatsApp in all supported languages

### Requirement 8: Document Vault with OCR

**User Story:** As a user, I want to securely store my documents and have data automatically extracted, so that I don't need to repeatedly enter the same information.

#### Acceptance Criteria

1. WHEN a user uploads a document, THE System SHALL store it securely with encryption
2. WHEN a document is uploaded, THE OCR_Pipeline SHALL extract text from the document using Tesseract OCR
3. WHEN text is extracted, THE AI_Service SHALL identify and structure key fields using NER (Named Entity Recognition)
4. THE System SHALL store extracted data as structured metadata linked to the document
5. WHEN a user requests a document, THE System SHALL verify authorization before allowing access
6. THE System SHALL support common document formats including PDF, JPG, and PNG
7. WHEN OCR extraction fails, THE System SHALL notify the user and allow manual data entry

### Requirement 9: Auto Form Filling Browser Extension

**User Story:** As a user applying to multiple schemes, I want forms to be automatically filled with my stored data, so that I can save time and reduce errors.

#### Acceptance Criteria

1. WHEN a user visits a government portal with the extension installed, THE Browser_Extension SHALL detect form fields on the page
2. WHEN form fields are detected, THE Browser_Extension SHALL request user data from the backend API
3. WHEN the backend receives an auto-fill request, THE System SHALL verify the user's JWT token before providing data
4. WHEN user data is retrieved, THE Browser_Extension SHALL map stored data to detected form fields
5. THE Browser_Extension SHALL auto-fill matched fields while highlighting filled fields for user review
6. WHEN field mapping is uncertain, THE Browser_Extension SHALL prompt the user for confirmation
7. THE System SHALL log all auto-fill operations for security audit purposes

### Requirement 10: Admin Dashboard for Scheme Management

**User Story:** As a government administrator, I want to manage scheme information through a dashboard, so that I can keep scheme data current and accurate.

#### Acceptance Criteria

1. WHEN an admin logs in, THE System SHALL verify admin role before granting dashboard access
2. THE System SHALL allow admins to create new schemes with all required fields
3. WHEN an admin creates a scheme, THE System SHALL validate all required fields before saving
4. THE System SHALL allow admins to edit existing scheme information
5. WHEN a scheme is modified, THE System SHALL update the vector embeddings for search
6. THE System SHALL allow admins to deactivate schemes that are no longer available
7. WHEN scheme data changes, THE System SHALL log the modification with admin ID and timestamp
8. THE System SHALL provide analytics on scheme views and applications

### Requirement 11: Security and Data Protection

**User Story:** As a user, I want my personal data and documents to be secure, so that I can trust the platform with sensitive information.

#### Acceptance Criteria

1. THE System SHALL encrypt all documents at rest using AES-256 encryption
2. WHEN a user accesses protected resources, THE System SHALL validate JWT tokens on every request
3. THE System SHALL implement role-based access control with roles for Citizen, Admin, and System Admin
4. THE System SHALL enforce session timeout after certain period of inactivity
