# Specification: Physical AI & Humanoid Robotics Book Project

## Document Information

**Document Type:** Technical Specification
**Version:** 1.0
**Created:** 2025/12/11
**Last Updated:** 2025/12/11
**Status:** Active

---

## 1. Project Overview

### 1.1 Purpose
First, generate comprehensive educational book content from the syllabus/ directory containing a 4-module, 13-week curriculum on Physical AI and Humanoid Robotics. Then create an AI-powered, interactive educational book platform that combines this generated book content with intelligent features including RAG-powered chatbot assistance, content personalization based on user background, and Urdu translation for accessibility.

**AI Provider:** Google Gemini API (using OpenAI-compatible patterns where applicable)

### 1.2 Content Generation Process
The book content is systematically generated from the comprehensive syllabus/ directory which contains:
- **4 core modules**: Module 1 (Robotic Nervous System), Module 2 (Digital Twin), Module 3 (AI-Robot Brain), Module 4 (Vision-Language-Action)
- **13-week curriculum**: Detailed weekly breakdown of topics and learning objectives from weekly-outline.md
- **Supporting materials**: Learning objectives from learning-objectives.md, curriculum map from curriculum-map.md, and detailed module content from syllabus/modules/

The content generation workflow converts syllabus materials into interactive MDX book chapters:
1. **Source Analysis**: Parse and structure content from syllabus/ directory files
2. **Format Conversion**: Transform educational content into MDX format with interactive elements
3. **Quality Enhancement**: Add code examples, diagrams, and interactive components
4. **Integration**: Import generated content into frontend/docs/ for the Docusaurus platform

### 1.3 Scope
- **In Scope:**
  - 50+ chapters generated from 13-week curriculum on Physical AI and Humanoid Robotics in the syllabus/ directory
  - RAG chatbot for context-aware Q&A about book content (Gemini-powered)
  - User authentication with background profiling
  - Content personalization based on user's technical level and hardware (Gemini-powered)
  - Urdu translation of all content (Gemini-powered)
  - AI-generated chapter summaries (Gemini-powered)
  - AI-generated module summaries with detailed learning outcomes (Gemini-powered)
  - Module quizzes adapted to user background (Gemini-powered), available only after completing all chapters in the module
  - Interactive code examples and visualizations
  - Deployment to Vercel (frontend) and cloud platform (backend)
  - Companion GitHub repository with code examples

- **Out of Scope (Phase 2+ features - implement only when explicitly requested):**
  - Discussion forums
  - Progress tracking dashboard
  - Certificate generation
  - Email notifications
  - Video content creation
  - Interactive code editors
  - Live labs
  - Project submission system
  - Peer review system
  - Mentorship features
  - Additional languages beyond English and Urdu
  - Mobile native apps
  - Offline mode
  - Gamification features

### 1.4 Target Audience
- AI/ML engineers transitioning to robotics
- Robotics students learning Physical AI
- Software developers interested in humanoid robots
- Hobbyists with ROS 2 and Python experience
- International audience (English primary, Urdu secondary)

---

## 2. System Architecture

### 2.1 High-Level Architecture

The system architecture includes a content generation phase where educational material from the syllabus/ directory is transformed into interactive MDX book chapters before being served by the platform:

```
┌─────────────────────────────────────────────────────────────┐
│                         User Browser                         │
│  ┌────────────────────────────────────────────────────────┐ │
│  │          Docusaurus Frontend (React/TypeScript)        │ │
│  │  - Book Content (MDX)                                  │ │
│  │  - Authentication UI                                   │ │
│  │  - Chatbot Widget                                      │ │
│  │  - Personalization Controls                            │ │
│  │  - Translation Toggle                                  │ │
│  │  - Quiz Interface                                      │ │
│  │  - AI Summary Display                                  │ │
│  └────────────────────────────────────────────────────────┘ │
└─────────────────────────┬───────────────────────────────────┘
                          │ HTTPS / REST API
                          ▼
┌─────────────────────────────────────────────────────────────┐
│               FastAPI Backend (Python 3.13+)                 │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │   Auth API   │  │   Chat API   │  │  Content API     │  │
│  │  (Better     │  │  (RAG        │  │  (Personalize/   │  │
│  │   Auth)      │  │   System)    │  │   Translate)     │  │
│  └──────────────┘  └──────────────┘  └──────────────────┘  │
│          │                  │                    │           │
│          ▼                  ▼                    ▼           │
│  ┌──────────────────────────────────────────────────────┐  │
│  │           Business Logic Services Layer              │  │
│  │  - User Service                                      │  │
│  │  - Chat Service (Query Engine - Gemini)             │  │
│  │  - Personalization Service (Gemini)                 │  │
│  │  - Translation Service (Gemini)                     │  │
│  │  - Quiz Generation Service (Gemini)                 │  │
│  │  - Summary Generation Service (Gemini)              │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────┬──────────────────┬──────────────────┬─────────┘
              │                  │                  │
              ▼                  ▼                  ▼
┌──────────────────┐  ┌──────────────────┐  ┌─────────────────┐
│  Neon Postgres   │  │  Qdrant Cloud    │  │  Google Gemini  │
│  (User Data,     │  │  (Vector Store,  │  │  API            │
│   Profiles,      │  │   Book Content   │  │  (Embeddings,   │
│   Chat History,  │  │   Embeddings)    │  │   Chat,         │
│   Translations,  │  │                  │  │   Translation,  │
│   Quizzes,       │  │                  │  │   Summaries)    │
│   Summaries)     │  │                  │  │                 │
└──────────────────┘  └──────────────────┘  └─────────────────┘
```

### 2.2 Technology Stack

#### Frontend
- **Framework:** Docusaurus 3.x
- **Language:** TypeScript 5.x
- **UI Library:** React 18.x
- **Styling:** Tailwind CSS (via Docusaurus plugin)
- **State Management:** React Context + Hooks
- **HTTP Client:** Fetch API / Axios
- **Authentication:** Better Auth client SDK
- **Deployment:** Vercel (https://physical-ai-robotics-book-lemon.vercel.app)

#### Backend
- **Framework:** FastAPI 0.115+
- **Language:** Python 3.13+
- **Database ORM:** SQLAlchemy 2.0+
- **Migration Tool:** Alembic
- **Authentication:** Better Auth
- **Validation:** Pydantic 2.x
- **Async Runtime:** asyncio + uvicorn
- **Deployment:** Railway / Render / Vercel Serverless Functions

#### Data Storage
- **Primary Database:** Neon Postgres (Serverless)
- **Vector Database:** Qdrant Cloud (Free Tier: 1GB)
- **Cache:** In-memory (Redis for Phase 2)

#### AI/ML Services
- **LLM Provider:** Google Gemini API (Google AI Studio)
- **API Key:** Free tier from Google AI Studio
- **Model for Chat:** gemini-2.5-flash (stable, general availability as of June 2025)
- **Model for Embeddings:** text-embedding-004 (768 dimensions, free)
- **Translation:** gemini-2.5-flash (fast, accurate, multilingual)
- **Summaries:** gemini-2.5-flash (optimized for speed)
- **Quiz Generation:** gemini-2.5-flash (excellent reasoning for educational content)

**Gemini 2.5 Flash Advantages:**
- **Latest stable model** (GA as of June 2025, current as of December 2025)
- Hybrid reasoning model with optional thinking mode
- Exceptional performance on coding, math, and STEM benchmarks
- 1 million token context window (perfect for long book chapters)
- Faster than previous 2.0 versions
- Native multimodality (text, images, audio, video)
- Free tier from Google AI Studio with generous limits
- Best-in-class code understanding (ideal for ROS 2 and robotics content)
- Excellent at following complex instructions
- Better agentic tool use capabilities

**Model Information:**
- Model String: `gemini-2.5-flash`
- Status: General Availability (stable for production)
- Knowledge Cutoff: January 2025
- Input: Text, Image, Video, Audio, PDF
- Output: Text (with optional audio output)
- Context Window: 1 million tokens
- Max Output: 64k tokens

**Note on OpenAI Compatibility:**
- Gemini API can be used with OpenAI-compatible client libraries in many cases
- Embedding dimensions differ: Gemini (768) vs OpenAI (1536)
- Qdrant configuration will use 768-dimensional vectors
- Prompt engineering may need adjustment for Gemini's behavior

#### DevOps
- **Version Control:** Git + GitHub
- **CI/CD:** GitHub Actions
- **Containerization:** Docker + Docker Compose
- **Monitoring:** Vercel Analytics + FastAPI logging
- **Error Tracking:** Sentry (optional, Phase 2)

---

## 3. Detailed Component Specifications

### 3.1 Frontend (Docusaurus Application)

The frontend serves book content that has been generated from the syllabus/ directory. The content generation process transforms educational materials into interactive MDX chapters that are then rendered by the Docusaurus platform.

#### 3.1.1 Directory Structure
```
frontend/
├── docs/                           # Book content in MDX (generated from syllabus/ directory content)
│   ├── introduction/
│   ├── module-1-robotic-nervous-system/
│   ├── module-2-digital-twin/
│   ├── module-3-nvidia-isaac/
│   ├── module-4-vla/
│   ├── capstone-project/
│   ├── hardware-guides/
│   └── reference/
├── src/
│   ├── components/                 # React components
│   │   ├── Auth/
│   │   │   ├── SignupForm.tsx
│   │   │   ├── SigninForm.tsx
│   │   │   └── ProfileForm.tsx
│   │   ├── Chat/
│   │   │   ├── ChatWidget.tsx
│   │   │   ├── ChatMessage.tsx
│   │   │   └── ChatInput.tsx
│   │   ├── Content/
│   │   │   ├── PersonalizeButton.tsx
│   │   │   ├── TranslateButton.tsx
│   │   │   └── CodeBlock.tsx
│   │   └── Common/
│   │       ├── Loading.tsx
│   │       └── ErrorBoundary.tsx
│   ├── hooks/                      # Custom React hooks
│   │   ├── useAuth.ts
│   │   ├── useChat.ts
│   │   └── usePersonalization.ts
│   ├── services/                   # API service layer
│   │   ├── authService.ts
│   │   ├── chatService.ts
│   │   └── contentService.ts
│   ├── types/                      # TypeScript type definitions
│   │   ├── user.ts
│   │   ├── chat.ts
│   │   └── content.ts
│   ├── utils/                      # Utility functions
│   │   ├── api.ts
│   │   └── storage.ts
│   ├── css/
│   │   └── custom.css
│   └── pages/                      # Custom pages
│       ├── index.tsx
│       └── profile.tsx
├── static/                         # Static assets
│   ├── img/
│   └── fonts/
├── docusaurus.config.js
├── sidebars.js
├── package.json
├── tsconfig.json
└── README.md
```

#### 3.1.2 Key Features

**A. Authentication UI**
- **Signup Form:**
  - Fields: Email, Password, Confirm Password, Name
  - Background Questionnaire:
    - Software Experience: Beginner / Intermediate / Advanced
    - Programming Languages: Python, C++, JavaScript, Other (multiselect)
    - Hardware Experience: None / Some / Extensive
    - Prior Robotics: None / Hobbyist / Professional
    - Available Hardware: Checkboxes for RTX Workstation, Jetson Kit, Robot Platform
  - Validation: Email format, password strength (min 8 chars)
  - Error handling: Display API errors

- **Signin Form:**
  - Fields: Email, Password
  - OAuth options: Google, GitHub (via Better Auth)
  - Remember me checkbox
  - Forgot password link

- **Profile Page:**
  - Display user information
  - Edit background questionnaire
  - View personalization preferences
  - Logout button

**B. Chatbot Widget**
- **UI Design:**
  - Floating button in bottom-right corner
  - Expandable chat panel (400px width, 600px height)
  - Message history with user/assistant bubbles
  - Input field with send button
  - "Clear conversation" button
  - Thumbs up/down feedback on each message

- **Functionality:**
  - Send question to backend `/api/chat/query`
  - Display streaming responses (if implemented)
  - Handle selected text: "Ask about selected text" mode
  - Store conversation in session
  - Show loading indicator while waiting for response
  - Error handling: Display friendly error messages

- **Context Awareness:**
  - Automatically include current chapter ID in queries
  - Allow users to toggle "current chapter only" mode
  - Display relevant chapter links in responses

**C. Content Personalization**
- **PersonalizeButton Component:**
  - Displayed at the top of each chapter
  - Button text: "Personalize Content for My Level"
  - On click:
    - Fetch user profile
    - Call `/api/content/personalize` with chapter content
    - Display loading spinner
    - Replace chapter content with personalized version
    - Show "View Original" toggle button
  - Store personalization preference (persist across sessions)

**D. Translation Toggle**
- **TranslateButton Component:**
  - Displayed next to PersonalizeButton
  - Button text: "اردو میں پڑھیں" (Read in Urdu)
  - On click:
    - Call `/api/content/translate`
    - Display loading spinner
    - Replace content with Urdu translation
    - Apply RTL text direction
    - Preserve code blocks in original language
    - Show "Switch to English" toggle
  - Store language preference

**E. Interactive Code Examples**
- **CodeBlock Component:**
  - Syntax highlighting for Python, YAML, XML, Bash
  - Copy to clipboard button
  - Line numbers
  - File name header (if specified)
  - "Run in Cloud IDE" link (future feature)

#### 3.1.3 API Integration

**Authentication Service (authService.ts):**
```typescript
interface SignupData {
  email: string;
  password: string;
  name: string;
  backgroundQuestionnaire: {
    softwareLevel: 'beginner' | 'intermediate' | 'advanced';
    programmingLanguages: string[];
    hardwareExperience: 'none' | 'some' | 'extensive';
    roboticsExperience: 'none' | 'hobbyist' | 'professional';
    availableHardware: string[];
  };
}

async function signup(data: SignupData): Promise<User>;
async function signin(email: string, password: string): Promise<User>;
async function signout(): Promise<void>;
async function getCurrentUser(): Promise<User | null>;
async function updateProfile(profileData: Partial<UserProfile>): Promise<UserProfile>;
```

**Chat Service (chatService.ts):**
```typescript
interface ChatQuery {
  question: string;
  selectedText?: string;
  chapterId?: string;
  sessionId?: string;
}

interface ChatResponse {
  answer: string;
  sources: Array<{ chapterId: string; title: string }>;
  sessionId: string;
}

async function sendQuery(query: ChatQuery): Promise<ChatResponse>;
async function getChatHistory(sessionId: string): Promise<ChatMessage[]>;
async function clearSession(sessionId: string): Promise<void>;
async function submitFeedback(messageId: string, feedback: 'up' | 'down'): Promise<void>;
```

**Content Service (contentService.ts):**
```typescript
interface PersonalizeRequest {
  chapterId: string;
  originalContent: string;
}

interface TranslateRequest {
  chapterId: string;
  content: string;
  targetLanguage: 'ur';
}

async function personalizeContent(request: PersonalizeRequest): Promise<string>;
async function translateContent(request: TranslateRequest): Promise<string>;
```

#### 3.1.4 Responsive Design Requirements
- Mobile breakpoints: 320px, 768px, 1024px, 1440px
- Sidebar collapses to hamburger menu on mobile
- Chatbot widget scales to full-screen on mobile
- Code blocks horizontally scrollable
- Images scale proportionally
- Touch-friendly button sizes (min 44x44px)

---

### 3.2 Backend (FastAPI Application)

#### 3.2.1 Directory Structure
```
backend/
├── app/
│   ├── main.py                     # FastAPI app initialization
│   ├── config.py                   # Configuration management
│   ├── dependencies.py             # Shared dependencies
│   │
│   ├── api/                        # API route handlers
│   │   ├── __init__.py
│   │   ├── auth.py                 # Authentication routes
│   │   ├── chat.py                 # RAG chatbot routes
│   │   ├── content.py              # Personalization/translation
│   │   └── admin.py                # Admin routes (reindexing)
│   │
│   ├── core/                       # Core business logic
│   │   ├── __init__.py
│   │   ├── security.py             # Auth utilities
│   │   ├── rag/                    # RAG system
│   │   │   ├── __init__.py
│   │   │   ├── embeddings.py      # Embedding generation
│   │   │   ├── vector_store.py    # Qdrant operations
│   │   │   ├── query_engine.py    # Query processing
│   │   │   └── chunking.py        # Content chunking
│   │   ├── personalization.py      # Content personalization
│   │   └── translation.py          # Content translation
│   │
│   ├── models/                     # SQLAlchemy models
│   │   ├── __init__.py
│   │   ├── user.py
│   │   ├── chat.py
│   │   └── content.py
│   │
│   ├── schemas/                    # Pydantic schemas
│   │   ├── __init__.py
│   │   ├── user.py
│   │   ├── chat.py
│   │   └── content.py
│   │
│   ├── services/                   # Business logic services
│   │   ├── __init__.py
│   │   ├── user_service.py
│   │   ├── chat_service.py
│   │   └── content_service.py
│   │
│   └── utils/                      # Utility functions
│       ├── __init__.py
│       ├── database.py             # DB connection management
│       ├── logging.py              # Structured logging
│       └── openai_client.py        # OpenAI API wrapper
│
├── tests/                          # Test suite
│   ├── unit/
│   │   ├── test_embeddings.py
│   │   ├── test_query_engine.py
│   │   └── test_personalization.py
│   ├── integration/
│   │   ├── test_auth_flow.py
│   │   ├── test_chat_flow.py
│   │   └── test_content_flow.py
│   └── conftest.py                 # Pytest configuration
│
├── alembic/                        # Database migrations
│   ├── versions/
│   └── env.py
│
├── scripts/                        # Utility scripts
│   ├── index_content.py            # Index book content
│   └── create_test_user.py         # Create test users
│
├── requirements.txt
├── pyproject.toml                  # Poetry configuration
├── .env.example
├── Dockerfile
└── README.md
```

#### 3.2.2 Database Schema

**Users Table (Managed by Better Auth):**
```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    name VARCHAR(255),
    email_verified BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**User Profiles Table:**
```sql
CREATE TABLE user_profiles (
    user_id UUID PRIMARY KEY REFERENCES users(id) ON DELETE CASCADE,
    software_level VARCHAR(20) CHECK (software_level IN ('beginner', 'intermediate', 'advanced')),
    programming_languages JSONB DEFAULT '[]'::jsonb,
    hardware_experience VARCHAR(20) CHECK (hardware_experience IN ('none', 'some', 'extensive')),
    robotics_experience VARCHAR(20) CHECK (robotics_experience IN ('none', 'hobbyist', 'professional')),
    available_hardware JSONB DEFAULT '[]'::jsonb,
    preferred_language VARCHAR(5) DEFAULT 'en',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**Chat Sessions Table:**
```sql
CREATE TABLE chat_sessions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_chat_sessions_user_id ON chat_sessions(user_id);
```

**Chat Messages Table:**
```sql
CREATE TABLE chat_messages (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id UUID REFERENCES chat_sessions(id) ON DELETE CASCADE,
    role VARCHAR(20) CHECK (role IN ('user', 'assistant')),
    content TEXT NOT NULL,
    selected_text TEXT,
    chapter_id VARCHAR(255),
    sources JSONB,
    feedback VARCHAR(10) CHECK (feedback IN ('up', 'down', NULL)),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_chat_messages_session_id ON chat_messages(session_id);
CREATE INDEX idx_chat_messages_created_at ON chat_messages(created_at DESC);
```

**Personalized Content Cache Table:**
```sql
CREATE TABLE personalized_content (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    chapter_id VARCHAR(255) NOT NULL,
    content TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP DEFAULT (CURRENT_TIMESTAMP + INTERVAL '30 days'),
    UNIQUE(user_id, chapter_id)
);

CREATE INDEX idx_personalized_content_user_chapter ON personalized_content(user_id, chapter_id);
CREATE INDEX idx_personalized_content_expires_at ON personalized_content(expires_at);
```

**Translations Table:**
```sql
CREATE TABLE translations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    chapter_id VARCHAR(255) NOT NULL,
    language VARCHAR(5) NOT NULL,
    content TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(chapter_id, language)
);

CREATE INDEX idx_translations_chapter_language ON translations(chapter_id, language);
```

**Chapter Summaries Table:**
```sql
CREATE TABLE chapter_summaries (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    chapter_id VARCHAR(255) UNIQUE NOT NULL,
    summary TEXT NOT NULL,
    key_points JSONB,  -- Array of key takeaways
    generated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    content_hash VARCHAR(64)  -- To detect if chapter content changed
);

CREATE INDEX idx_chapter_summaries_chapter_id ON chapter_summaries(chapter_id);
```

**Quizzes Table:**
```sql
CREATE TABLE quizzes (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    module_id VARCHAR(255) NOT NULL,
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    difficulty_level VARCHAR(20) CHECK (difficulty_level IN ('beginner', 'intermediate', 'advanced')),
    questions JSONB NOT NULL,  -- Array of question objects
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_quizzes_user_id ON quizzes(user_id);
CREATE INDEX idx_quizzes_module_id ON quizzes(module_id);
```

**Quiz Attempts Table:**
```sql
CREATE TABLE quiz_attempts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    quiz_id UUID REFERENCES quizzes(id) ON DELETE CASCADE,
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    module_id VARCHAR(255) NOT NULL,
    answers JSONB NOT NULL,  -- User's answers
    score INTEGER NOT NULL,
    total INTEGER NOT NULL,
    percentage DECIMAL(5,2) NOT NULL,
    passed BOOLEAN NOT NULL,
    feedback TEXT,  -- AI-generated feedback
    attempted_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_quiz_attempts_user_id ON quiz_attempts(user_id);
CREATE INDEX idx_quiz_attempts_module_id ON quiz_attempts(module_id);
CREATE INDEX idx_quiz_attempts_attempted_at ON quiz_attempts(attempted_at DESC);
```

#### 3.2.3 API Endpoints Specification

**Authentication API (`/api/auth`)**

```python
# POST /api/auth/signup
@router.post("/signup", response_model=UserResponse)
async def signup(
    signup_data: SignupSchema,
    db: AsyncSession = Depends(get_db)
) -> UserResponse:
    """
    Register new user with background questionnaire.

    Request Body:
        {
            "email": "user@example.com",
            "password": "SecurePassword123!",
            "name": "John Doe",
            "background_questionnaire": {
                "software_level": "intermediate",
                "programming_languages": ["Python", "C++"],
                "hardware_experience": "some",
                "robotics_experience": "hobbyist",
                "available_hardware": ["RTX Workstation"]
            }
        }

    Returns:
        {
            "id": "uuid",
            "email": "user@example.com",
            "name": "John Doe",
            "profile": { ... }
        }

    Raises:
        400: Email already exists
        422: Validation error
    """
    pass

# POST /api/auth/signin
@router.post("/signin", response_model=TokenResponse)
async def signin(
    credentials: SigninSchema,
    db: AsyncSession = Depends(get_db)
) -> TokenResponse:
    """
    Authenticate user and return access token.

    Request Body:
        {
            "email": "user@example.com",
            "password": "SecurePassword123!"
        }

    Returns:
        {
            "access_token": "jwt_token",
            "token_type": "bearer",
            "user": { ... }
        }

    Raises:
        401: Invalid credentials
    """
    pass

# POST /api/auth/signout
@router.post("/signout")
async def signout(
    current_user: User = Depends(get_current_user)
):
    """
    End user session and invalidate token.

    Returns:
        {"message": "Successfully signed out"}
    """
    pass

# GET /api/auth/profile
@router.get("/profile", response_model=UserProfileResponse)
async def get_profile(
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db)
) -> UserProfileResponse:
    """
    Get current user's profile information.

    Returns:
        {
            "id": "uuid",
            "email": "user@example.com",
            "name": "John Doe",
            "profile": {
                "software_level": "intermediate",
                "programming_languages": ["Python", "C++"],
                ...
            }
        }
    """
    pass

# PUT /api/auth/profile
@router.put("/profile", response_model=UserProfileResponse)
async def update_profile(
    profile_data: UpdateProfileSchema,
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db)
) -> UserProfileResponse:
    """
    Update user profile information.

    Request Body:
        {
            "name": "Jane Doe",
            "profile": {
                "software_level": "advanced",
                "available_hardware": ["RTX Workstation", "Jetson Orin"]
            }
        }

    Returns:
        Updated user profile
    """
    pass
```

**Chat API (`/api/chat`)**

```python
# POST /api/chat/query
@router.post("/query", response_model=ChatResponseSchema)
async def send_chat_query(
    query: ChatQuerySchema,
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db),
    chat_service: ChatService = Depends(get_chat_service)
) -> ChatResponseSchema:
    """
    Send question to RAG chatbot and get answer (powered by Gemini).

    Request Body:
        {
            "question": "How do I create a ROS 2 node?",
            "selected_text": "optional text selection from chapter",
            "chapter_id": "ros2-fundamentals/nodes-topics",
            "session_id": "optional existing session uuid"
        }

    Returns:
        {
            "answer": "To create a ROS 2 node...",
            "sources": [
                {
                    "chapter_id": "ros2-fundamentals/nodes-topics",
                    "title": "Nodes and Topics",
                    "relevance_score": 0.95
                }
            ],
            "session_id": "uuid"
        }

    Processing Steps:
        1. Validate user is authenticated
        2. Get or create chat session
        3. If selected_text provided, use as primary context
        4. Otherwise, generate query embedding using Gemini
        5. Search Qdrant for relevant content chunks
        6. Retrieve user profile for personalization
        7. Build prompt with context + user background
        8. Call Gemini API (gemini-1.5-flash for speed or gemini-1.5-pro for quality)
        9. Store user query and assistant response in database
        10. Return formatted response

    Rate Limit: 100 requests per minute per user
    """
    pass

# GET /api/chat/history/{session_id}
@router.get("/history/{session_id}", response_model=List[ChatMessageSchema])
async def get_chat_history(
    session_id: str,
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db)
) -> List[ChatMessageSchema]:
    """
    Retrieve chat history for a session.

    Path Parameters:
        session_id: UUID of chat session

    Returns:
        [
            {
                "id": "uuid",
                "role": "user",
                "content": "How do I...",
                "created_at": "2025-12-11T10:30:00Z"
            },
            {
                "id": "uuid",
                "role": "assistant",
                "content": "You can...",
                "sources": [...],
                "created_at": "2025-12-11T10:30:05Z"
            }
        ]

    Raises:
        403: Session does not belong to user
        404: Session not found
    """
    pass

# DELETE /api/chat/session/{session_id}
@router.delete("/session/{session_id}")
async def clear_chat_session(
    session_id: str,
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db)
):
    """
    Clear chat session and delete all messages.

    Path Parameters:
        session_id: UUID of chat session

    Returns:
        {"message": "Session cleared successfully"}

    Raises:
        403: Session does not belong to user
        404: Session not found
    """
    pass

# POST /api/chat/feedback
@router.post("/feedback")
async def submit_feedback(
    feedback: FeedbackSchema,
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db)
):
    """
    Submit thumbs up/down feedback on chatbot response.

    Request Body:
        {
            "message_id": "uuid",
            "feedback": "up" | "down"
        }

    Returns:
        {"message": "Feedback recorded"}
    """
    pass
```

**Content API (`/api/content`)**

```python
# POST /api/content/personalize
@router.post("/personalize", response_model=PersonalizedContentResponse)
async def personalize_content(
    request: PersonalizeRequestSchema,
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db),
    content_service: ContentService = Depends(get_content_service)
) -> PersonalizedContentResponse:
    """
    Generate personalized chapter content based on user background (powered by Gemini).

    Request Body:
        {
            "chapter_id": "ros2-fundamentals/nodes-topics",
            "original_content": "# Nodes and Topics\n\n..."
        }

    Returns:
        {
            "personalized_content": "# Nodes and Topics\n\nBased on your intermediate level...",
            "cached": false
        }

    Processing Steps:
        1. Check cache for existing personalized content
        2. If cached and not expired, return cached version
        3. Otherwise, fetch user profile
        4. Build personalization prompt based on:
           - software_level (adjust complexity)
           - programming_languages (provide examples in familiar language)
           - hardware_experience (add hardware-specific notes)
           - available_hardware (suggest cloud alternatives if needed)
        5. Call Gemini API (gemini-2.5-flash) to generate personalized content
        6. Cache result in database (expires in 30 days)
        7. Return personalized content

    Rate Limit: 20 requests per hour per user
    """
    pass

# POST /api/content/translate
@router.post("/translate", response_model=TranslatedContentResponse)
async def translate_content(
    request: TranslateRequestSchema,
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db),
    content_service: ContentService = Depends(get_content_service)
) -> TranslatedContentResponse:
    """
    Translate chapter content to Urdu (powered by Gemini).

    Request Body:
        {
            "chapter_id": "ros2-fundamentals/nodes-topics",
            "content": "# Nodes and Topics\n\n...",
            "target_language": "ur"
        }

    Returns:
        {
            "translated_content": "# نوڈز اور ٹاپکس\n\n...",
            "cached": true
        }

    Processing Steps:
        1. Check if translation exists in database
        2. If exists, return cached translation
        3. Otherwise, build translation prompt with instructions:
           - Translate prose to Urdu
           - Keep technical terms in English with Urdu explanations
           - Preserve code blocks unchanged
           - Maintain markdown structure
        4. Call Gemini API (gemini-2.5-flash) to translate
        5. Store translation in database
        6. Return translated content

    Translation Guidelines:
        - Technical terms: ROS 2 → ROS 2 (آر او ایس 2)
        - Code blocks: Unchanged
        - UI elements: Translated
        - File names: Unchanged

    Rate Limit: 10 requests per hour per user
    """
    pass

# GET /api/content/chapters
@router.get("/chapters", response_model=List[ChapterMetadataSchema])
async def list_chapters(
    module: Optional[str] = None,
    db: AsyncSession = Depends(get_db)
) -> List[ChapterMetadataSchema]:
    """
    List all chapters with metadata.

    Query Parameters:
        module: Optional filter by module name

    Returns:
        [
            {
                "chapter_id": "ros2-fundamentals/nodes-topics",
                "title": "Nodes and Topics",
                "module": "Module 1",
                "week": "Week 3",
                "difficulty": "intermediate",
                "summary": "AI-generated chapter summary..."
            }
        ]
    """
    pass

# POST /api/content/generate-summary
@router.post("/generate-summary", response_model=SummaryResponse)
async def generate_chapter_summary(
    request: GenerateSummarySchema,
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db),
    content_service: ContentService = Depends(get_content_service)
) -> SummaryResponse:
    """
    Generate AI summary for a chapter (powered by Gemini Flash).

    Request Body:
        {
            "chapter_id": "ros2-fundamentals/nodes-topics",
            "content": "# Nodes and Topics\n\n..."
        }

    Returns:
        {
            "summary": "This chapter introduces ROS 2 nodes and topics...",
            "key_points": [
                "Nodes are the basic building blocks",
                "Topics enable publish-subscribe communication",
                "rclpy is used for Python development"
            ]
        }

    Processing Steps:
        1. Check if summary exists in database
        2. If exists and content hasn't changed, return cached summary
        3. Build summary prompt requesting:
           - 2-3 sentence overview
           - 3-5 key takeaways
           - Relevant for chapter's difficulty level
        4. Call Gemini API (gemini-2.5-flash) for speed
        5. Store summary in database
        6. Return summary

    Note: Summaries are displayed at the top of each chapter automatically
    """
    pass

# POST /api/content/generate-module-summary
@router.post("/generate-module-summary", response_model=ModuleSummaryResponse)
async def generate_module_summary(
    request: GenerateModuleSummarySchema,
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db),
    content_service: ContentService = Depends(get_content_service)
) -> ModuleSummaryResponse:
    """
    Generate AI summary for a module with detailed learning outcomes (powered by Gemini Flash).
    Module summary is only available after user has completed all chapters in the module.

    Request Body:
        {
            "module_id": "module-1-robotic-nervous-system",
            "module_content": [
                {
                    "chapter_id": "ros2-fundamentals/nodes-topics",
                    "content": "# Nodes and Topics\\n\\n..."
                },
                {
                    "chapter_id": "ros2-fundamentals/services-actions",
                    "content": "# Services and Actions\\n\\n..."
                }
                // ... all chapters in the module
            ]
        }

    Returns:
        {
            "summary": "This module covers the fundamentals of ROS 2...",
            "learning_outcomes": [
                "Understand the concept of ROS 2 nodes and their role in robotic systems",
                "Implement communication between nodes using topics, services, and actions",
                "Design node architectures for complex robotic applications"
            ],
            "key_concepts": [
                "ROS 2 Nodes",
                "Communication Patterns",
                "Node Architecture"
            ],
            "next_module_preview": "In the next module, we'll explore..."
        }

    Processing Steps:
        1. Verify user has completed all chapters in the requested module
        2. Check if module summary exists in database
        3. If exists and content hasn't changed, return cached summary
        4. Build module summary prompt requesting:
           - Comprehensive overview of the entire module
           - 4-6 detailed learning outcomes
           - 5-8 key concepts covered
           - Preview of next module
           - Relevant for user's difficulty level
        5. Call Gemini API (gemini-2.5-flash) for speed
        6. Store summary in database
        7. Return module summary

    Note: Module summaries are displayed after module completion and include detailed learning outcomes
    """
    pass
```

**Quiz API (`/api/quiz`)**

```python
# POST /api/quiz/generate
@router.post("/generate", response_model=QuizResponse)
async def generate_module_quiz(
    request: GenerateQuizSchema,
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db),
    quiz_service: QuizService = Depends(get_quiz_service)
) -> QuizResponse:
    """
    Generate adaptive quiz for a module based on user background (powered by Gemini).
    Quiz is only available after user has completed all chapters in the module.

    Request Body:
        {
            "module_id": "module-1",
            "module_content_summary": "Module covered ROS 2 basics..."
        }

    Returns:
        {
            "quiz_id": "uuid",
            "module_id": "module-1",
            "questions": [
                {
                    "id": "q1",
                    "question": "What is the primary purpose of a ROS 2 node?",
                    "options": [
                        "To store data",
                        "To execute specific tasks",
                        "To compile code",
                        "To manage users"
                    ],
                    "correct_answer": 1,
                    "explanation": "Nodes are computational units..."
                },
                // ... more questions based on difficulty
            ],
            "difficulty_level": "intermediate",
            "estimated_time_minutes": 15
        }

    Processing Steps:
        1. Verify user has completed all chapters in the requested module
        2. Retrieve user profile (software_level, background)
        3. Build quiz generation prompt:
           - Module content summary
           - User's skill level (beginner/intermediate/advanced)
           - Request 10 questions for beginner, 12 for intermediate, 15 for advanced
           - Mix of multiple choice, true/false, and short answer
           - Include explanations for each answer
        4. Call Gemini API (gemini-2.5-flash)
        5. Parse and validate generated quiz
        6. Store quiz in database
        7. Return quiz questions

    Quiz Characteristics:
        - Beginner: Basic concepts, definitions, simple scenarios
        - Intermediate: Application, debugging, design choices
        - Advanced: Optimization, trade-offs, complex scenarios
    """
    pass

# POST /api/quiz/submit
@router.post("/submit", response_model=QuizResultResponse)
async def submit_quiz_answers(
    submission: QuizSubmissionSchema,
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db)
) -> QuizResultResponse:
    """
    Submit quiz answers and get results.

    Request Body:
        {
            "quiz_id": "uuid",
            "answers": {
                "q1": 1,
                "q2": 0,
                "q3": 2,
                ...
            }
        }

    Returns:
        {
            "score": 8,
            "total": 10,
            "percentage": 80,
            "passed": true,
            "results": [
                {
                    "question_id": "q1",
                    "user_answer": 1,
                    "correct_answer": 1,
                    "is_correct": true,
                    "explanation": "..."
                },
                ...
            ],
            "feedback": "Great job! You have a solid understanding of..."
        }

    Processing Steps:
        1. Retrieve quiz from database
        2. Validate quiz belongs to user
        3. Grade answers against correct answers
        4. Calculate score and percentage
        5. Store results in database
        6. Generate personalized feedback using Gemini
        7. Return detailed results
    """
    pass

# GET /api/quiz/results/{module_id}
@router.get("/results/{module_id}", response_model=List[QuizAttemptSchema])
async def get_quiz_attempts(
    module_id: str,
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db)
) -> List[QuizAttemptSchema]:
    """
    Get user's quiz attempt history for a module.

    Path Parameters:
        module_id: Module identifier

    Returns:
        [
            {
                "quiz_id": "uuid",
                "attempted_at": "2025-12-11T14:30:00Z",
                "score": 8,
                "total": 10,
                "percentage": 80,
                "passed": true
            },
            ...
        ]
    """
    pass
```

**Admin API (`/api/admin`)**

```python
# POST /api/admin/index-content
@router.post("/index-content")
async def index_content(
    admin_user: User = Depends(require_admin),
    rag_service: RAGService = Depends(get_rag_service)
):
    """
    Reindex all book content into vector database.

    Requires: Admin privileges

    Processing Steps:
        1. Read all MDX files from docs/ directory
        2. Chunk content into semantic segments
        3. Generate embeddings using Gemini (text-embedding-004)
        4. Upsert vectors into Qdrant (768-dimensional vectors)
        5. Update metadata (chapter_id, module, week)
        6. Return indexing statistics

    Returns:
        {
            "status": "success",
            "chapters_indexed": 52,
            "chunks_created": 847,
            "embeddings_generated": 847,
            "time_taken_seconds": 45.2
        }
    """
    pass

# POST /api/admin/generate-all-summaries
@router.post("/generate-all-summaries")
async def generate_all_summaries(
    admin_user: User = Depends(require_admin),
    content_service: ContentService = Depends(get_content_service)
):
    """
    Generate AI summaries for all chapters.

    Requires: Admin privileges

    Processing Steps:
        1. Read all chapter files
        2. For each chapter, generate summary using Gemini 2.5 Flash
        3. Store summaries in database
        4. Return generation statistics

    Returns:
        {
            "status": "success",
            "chapters_processed": 52,
            "summaries_generated": 52,
            "time_taken_seconds": 120.5
        }
    """
    pass

# GET /api/admin/stats
@router.get("/stats", response_model=SystemStatsSchema)
async def get_system_stats(
    admin_user: User = Depends(require_admin),
    db: AsyncSession = Depends(get_db)
) -> SystemStatsSchema:
    """
    Get system usage statistics.

    Requires: Admin privileges

    Returns:
        {
            "total_users": 1247,
            "active_users_30d": 892,
            "total_chat_sessions": 3421,
            "total_messages": 15893,
            "personalization_requests": 2341,
            "translation_requests": 876,
            "quizzes_generated": 456,
            "quiz_attempts": 1234,
            "avg_quiz_score": 78.5,
            "avg_messages_per_session": 4.6,
            "chatbot_satisfaction_rate": 0.87
        }
    """
    pass
```

---

### 3.3 RAG (Retrieval-Augmented Generation) System

#### 3.3.1 Content Chunking Strategy

**Objective:** Break down book chapters into semantically meaningful segments for embedding and retrieval.

**Implementation (`core/rag/chunking.py`):**

```python
from typing import List, Dict
import re

class ContentChunker:
    """
    Chunk MDX content into semantic segments.

    Strategy:
        1. Split by markdown headers (##, ###)
        2. Keep code blocks intact
        3. Target chunk size: 500-1000 tokens
        4. Preserve context with overlapping windows
    """

    def __init__(
        self,
        chunk_size: int = 800,
        chunk_overlap: int = 100,
        min_chunk_size: int = 200
    ):
        """
        Initialize chunker with configuration.

        Args:
            chunk_size: Target tokens per chunk
            chunk_overlap: Overlap between chunks for context
            min_chunk_size: Minimum tokens to create a chunk
        """
        self.chunk_size = chunk_size
        self.chunk_overlap = chunk_overlap
        self.min_chunk_size = min_chunk_size

    def chunk_chapter(
        self,
        content: str,
        chapter_id: str,
        metadata: Dict[str, str]
    ) -> List[Dict]:
        """
        Chunk chapter content into semantic segments.

        Args:
            content: MDX content of the chapter
            chapter_id: Unique identifier for chapter
            metadata: Chapter metadata (title, module, week)

        Returns:
            List of chunks with metadata:
            [
                {
                    "chunk_id": "ros2-fundamentals/nodes-topics-0",
                    "content": "# Nodes and Topics\n\nROS 2...",
                    "chapter_id": "ros2-fundamentals/nodes-topics",
                    "title": "Nodes and Topics",
                    "module": "Module 1",
                    "week": "Week 3",
                    "chunk_index": 0,
                    "tokens": 650
                }
            ]

        Processing Steps:
            1. Extract front matter (metadata)
            2. Split by markdown headers
            3. Identify and preserve code blocks
            4. Create chunks respecting token limits
            5. Add overlap between consecutive chunks
            6. Attach metadata to each chunk
        """
        pass

    def _extract_code_blocks(self, content: str) -> List[Dict]:
        """Extract code blocks to preserve them intact."""
        pass

    def _split_by_headers(self, content: str) -> List[Dict]:
        """Split content by markdown headers."""
        pass

    def _count_tokens(self, text: str) -> int:
        """Estimate token count using tiktoken."""
        pass
```

**Chunking Rules:**
1. **Header-based splitting:** Use ## and ### as primary split points
2. **Code block preservation:** Never split code blocks
3. **Token management:** Target 800 tokens, min 200, max 1200
4. **Context overlap:** 100 tokens overlap between chunks
5. **Metadata preservation:** Include chapter_id, module, week in each chunk

#### 3.3.2 Embedding Generation

**Implementation (`core/rag/embeddings.py`):**

```python
from typing import List, Dict
import google.generativeai as genai
import asyncio

class EmbeddingGenerator:
    """
    Generate embeddings for text chunks using Google Gemini.

    Model: text-embedding-004 (768 dimensions)
    Cost: Free tier available, then pay-as-you-go
    """

    def __init__(self, api_key: str):
        """Initialize Gemini client."""
        genai.configure(api_key=api_key)
        self.model_name = "models/text-embedding-004"
        self.dimensions = 768  # Gemini embedding dimensions

    async def generate_embedding(self, text: str) -> List[float]:
        """
        Generate embedding for a single text.

        Args:
            text: Text to embed

        Returns:
            List of 768 floats representing embedding vector

        Error Handling:
            - Retry on rate limit errors (3 attempts)
            - Log failures for manual review
            - Return None on unrecoverable errors
        """
        try:
            result = genai.embed_content(
                model=self.model_name,
                content=text,
                task_type="retrieval_document"
            )
            return result['embedding']
        except Exception as e:
            logger.error(f"Embedding generation failed: {e}")
            raise

    async def generate_batch_embeddings(
        self,
        texts: List[str],
        batch_size: int = 100
    ) -> List[List[float]]:
        """
        Generate embeddings for multiple texts in batches.

        Args:
            texts: List of texts to embed
            batch_size: Number of texts per batch

        Returns:
            List of embedding vectors

        Implementation:
            - Process in batches to respect API limits
            - Use asyncio for parallel processing
            - Add exponential backoff for rate limits

        Note: Gemini API supports batch embedding with embed_content
        """
        embeddings = []
        for i in range(0, len(texts), batch_size):
            batch = texts[i:i + batch_size]
            try:
                # Gemini supports batch processing directly
                result = genai.embed_content(
                    model=self.model_name,
                    content=batch,
                    task_type="retrieval_document"
                )
                embeddings.extend(result['embedding'])
            except Exception as e:
                logger.error(f"Batch embedding failed: {e}")
                # Fallback to individual processing
                for text in batch:
                    embedding = await self.generate_embedding(text)
                    embeddings.append(embedding)
        return embeddings
```

#### 3.3.3 Vector Store (Qdrant)

**Implementation (`core/rag/vector_store.py`):**

```python
from typing import List, Dict, Optional
from qdrant_client import AsyncQdrantClient
from qdrant_client.models import (
    Distance,
    VectorParams,
    PointStruct,
    Filter,
    FieldCondition,
    MatchValue
)

class VectorStore:
    """
    Manage vector storage and retrieval in Qdrant Cloud.

    Collection: book_content
    Distance Metric: Cosine
    Vector Size: 768 (for Gemini text-embedding-004)
    """

    def __init__(
        self,
        url: str,
        api_key: str,
        collection_name: str = "book_content"
    ):
        """Initialize Qdrant client and collection."""
        self.client = AsyncQdrantClient(url=url, api_key=api_key)
        self.collection_name = collection_name

    async def initialize_collection(self):
        """
        Create collection if it doesn't exist.

        Configuration:
            - Vector size: 768 (Gemini embeddings)
            - Distance: Cosine similarity
            - On-disk storage: True (for free tier)
            - Indexed payload fields: chapter_id, module, week
        """
        collections = await self.client.get_collections()
        if self.collection_name not in [c.name for c in collections.collections]:
            await self.client.create_collection(
                collection_name=self.collection_name,
                vectors_config=VectorParams(
                    size=768,  # Gemini embedding dimensions
                    distance=Distance.COSINE
                )
            )
            # Create payload indexes for filtering
            await self.client.create_payload_index(
                collection_name=self.collection_name,
                field_name="chapter_id",
                field_schema="keyword"
            )
            await self.client.create_payload_index(
                collection_name=self.collection_name,
                field_name="module",
                field_schema="keyword"
            )

    async def upsert_chunks(
        self,
        chunks: List[Dict],
        embeddings: List[List[float]]
    ):
        """
        Insert or update chunk embeddings in vector store.

        Args:
            chunks: List of chunk metadata
            embeddings: Corresponding embedding vectors (768-dimensional from Gemini)

        Implementation:
            - Generate unique IDs from chunk_id
            - Batch upsert for efficiency (100 per batch)
            - Store full metadata in payload
        """
        points = [
            PointStruct(
                id=self._generate_point_id(chunk["chunk_id"]),
                vector=embedding,
                payload={
                    "chunk_id": chunk["chunk_id"],
                    "content": chunk["content"],
                    "chapter_id": chunk["chapter_id"],
                    "title": chunk["title"],
                    "module": chunk["module"],
                    "week": chunk["week"],
                    "chunk_index": chunk["chunk_index"]
                }
            )
            for chunk, embedding in zip(chunks, embeddings)
        ]

        await self.client.upsert(
            collection_name=self.collection_name,
            points=points
        )

    async def search(
        self,
        query_embedding: List[float],
        top_k: int = 5,
        filter_conditions: Optional[Dict] = None
    ) -> List[Dict]:
        """
        Search for most similar chunks.

        Args:
            query_embedding: Query vector (768-dimensional from Gemini)
            top_k: Number of results to return
            filter_conditions: Optional metadata filters
                Example: {"chapter_id": "ros2-fundamentals/nodes-topics"}

        Returns:
            List of results with content and metadata:
            [
                {
                    "chunk_id": "...",
                    "content": "...",
                    "chapter_id": "...",
                    "title": "...",
                    "score": 0.87
                }
            ]

        Implementation:
            - Use cosine similarity
            - Apply metadata filters if provided
            - Return results sorted by relevance score
        """
        search_filter = None
        if filter_conditions:
            conditions = [
                FieldCondition(
                    key=key,
                    match=MatchValue(value=value)
                )
                for key, value in filter_conditions.items()
            ]
            search_filter = Filter(must=conditions)

        results = await self.client.search(
            collection_name=self.collection_name,
            query_vector=query_embedding,
            limit=top_k,
            query_filter=search_filter
        )

        return [
            {
                **result.payload,
                "score": result.score
            }
            for result in results
        ]

    def _generate_point_id(self, chunk_id: str) -> int:
        """Generate integer ID from chunk_id string."""
        return hash(chunk_id) % (10 ** 16)
```

#### 3.3.4 Query Engine

**Implementation (`core/rag/query_engine.py`):**

```python
from typing import List, Dict, Optional
import google.generativeai as genai

class QueryEngine:
    """
    Process user queries and generate RAG responses using Gemini 2.5 Flash.

    Flow:
        1. Generate query embedding (Gemini)
        2. Search vector store
        3. Build prompt with context
        4. Call Gemini 2.5 Flash for response
        5. Format and return answer
    """

    def __init__(
        self,
        gemini_api_key: str,
        embedding_generator: EmbeddingGenerator,
        vector_store: VectorStore
    ):
        """Initialize query engine components."""
        genai.configure(api_key=gemini_api_key)
        # Use Gemini 2.5 Flash (stable, GA) for production-ready responses
        self.model = genai.GenerativeModel('gemini-2.5-flash')
        self.embedding_generator = embedding_generator
        self.vector_store = vector_store

    async def process_query(
        self,
        question: str,
        user_profile: Dict,
        selected_text: Optional[str] = None,
        chapter_filter: Optional[str] = None,
        conversation_history: Optional[List[Dict]] = None
    ) -> Dict:
        """
        Process user query and generate RAG response.

        Args:
            question: User's question
            user_profile: User background for personalization
            selected_text: Optional text selection from chapter
            chapter_filter: Optional filter to current chapter
            conversation_history: Previous messages in session

        Returns:
            {
                "answer": "...",
                "sources": [
                    {
                        "chapter_id": "...",
                        "title": "...",
                        "relevance_score": 0.87
                    }
                ]
            }

        Processing Steps:
            1. Handle selected text as priority context
            2. Generate query embedding using Gemini
            3. Search vector store with filters
            4. Rerank results by relevance
            5. Build context window (max 3000 tokens)
            6. Construct prompt with user profile
            7. Call Gemini 2.5 Flash with conversation history
            8. Parse and format response
        """
        # Step 1: Handle selected text
        if selected_text:
            context_chunks = [
                {
                    "content": selected_text,
                    "chapter_id": chapter_filter or "selected",
                    "score": 1.0
                }
            ]
        else:
            # Step 2: Generate query embedding using Gemini
            query_embedding = await self.embedding_generator.generate_embedding(
                question
            )

            # Step 3: Search vector store
            filter_conditions = {}
            if chapter_filter:
                filter_conditions["chapter_id"] = chapter_filter

            context_chunks = await self.vector_store.search(
                query_embedding=query_embedding,
                top_k=5,
                filter_conditions=filter_conditions
            )

        # Step 4: Build prompt
        prompt = self._build_prompt(
            question=question,
            context_chunks=context_chunks,
            user_profile=user_profile
        )

        # Step 5: Call Gemini 2.5 Flash (stable, production-ready)
        # Note: Using GA model for reliability and consistent performance
        chat = self.model.start_chat(history=[])

        # Add conversation history if exists
        if conversation_history:
            for msg in conversation_history:
                if msg["role"] == "user":
                    chat.send_message(msg["content"])

        response = chat.send_message(prompt)
        answer = response.text

        # Step 6: Format response
        return {
            "answer": answer,
            "sources": [
                {
                    "chapter_id": chunk["chapter_id"],
                    "title": chunk.get("title", ""),
                    "relevance_score": chunk["score"]
                }
                for chunk in context_chunks[:3]  # Top 3 sources
            ]
        }

    def _build_prompt(
        self,
        question: str,
        context_chunks: List[Dict],
        user_profile: Dict
    ) -> str:
        """
        Build RAG prompt with context and personalization.

        Prompt Structure:
            1. System instructions
            2. User background context
            3. Retrieved content context
            4. User question
            5. Response format instructions
        """
        # Extract user background
        software_level = user_profile.get("software_level", "intermediate")
        hardware = user_profile.get("available_hardware", [])

        # Build context from chunks
        context = "\n\n".join([
            f"[From {chunk.get('title', 'Chapter')}]\n{chunk['content']}"
            for chunk in context_chunks
        ])

        prompt = f"""You are an expert teaching assistant for a book on Physical AI and Humanoid Robotics.

User Background:
- Software Level: {software_level}
- Available Hardware: {', '.join(hardware) if hardware else 'None specified'}

Context from the book:
{context}

User Question: {question}

Instructions:
1. Answer based on the provided context
2. Adjust complexity to the user's {software_level} level
3. If hardware is mentioned, provide hardware-specific guidance
4. If the user doesn't have required hardware, suggest cloud alternatives
5. Include code examples when relevant
6. Cite specific chapters when possible
7. If the answer isn't in the context, say so honestly

Answer:"""

        return prompt
```

---

### 3.4 Content Personalization System

**Implementation (`core/personalization.py`):**

```python
from typing import Dict
import google.generativeai as genai

class PersonalizationEngine:
    """
    Personalize chapter content based on user background using Gemini 2.5 Flash.

    Strategies:
        - Beginner: More explanations, step-by-step, avoid jargon
        - Intermediate: Balanced, some assumptions, code examples
        - Advanced: Concise, technical depth, optimization tips
    """

    def __init__(self, gemini_api_key: str):
        """Initialize Gemini client."""
        genai.configure(api_key=gemini_api_key)
        # Use Gemini 2.5 Flash (stable) for consistent personalization
        self.model = genai.GenerativeModel('gemini-2.5-flash')

    async def personalize_chapter(
        self,
        original_content: str,
        user_profile: Dict
    ) -> str:
        """
        Generate personalized version of chapter.

        Args:
            original_content: Original MDX content
            user_profile: User background and preferences

        Returns:
            Personalized MDX content

        Personalization Rules:
            1. Adjust technical depth based on software_level
            2. Provide code examples in familiar programming languages
            3. Add hardware-specific notes if user has equipment
            4. Suggest cloud alternatives if no local hardware
            5. Keep code blocks and structure intact
        """
        software_level = user_profile.get("software_level", "intermediate")
        languages = user_profile.get("programming_languages", ["Python"])
        hardware = user_profile.get("available_hardware", [])

        prompt = self._build_personalization_prompt(
            content=original_content,
            level=software_level,
            languages=languages,
            hardware=hardware
        )

        response = self.model.generate_content(prompt)
        return response.text

    def _build_personalization_prompt(
        self,
        content: str,
        level: str,
        languages: List[str],
        hardware: List[str]
    ) -> str:
        """Build prompt for content personalization."""
        return f"""Personalize the following technical content for a reader with these characteristics:

- Software Experience Level: {level}
- Programming Languages: {', '.join(languages)}
- Available Hardware: {', '.join(hardware) if hardware else 'None'}

Original Content:
{content}

Personalization Instructions:

For {level} level:
{"- Add detailed explanations of concepts" if level == "beginner" else ""}
{"- Include beginner-friendly analogies" if level == "beginner" else ""}
{"- Explain technical terms when first used" if level == "beginner" else ""}
{"- Provide balanced explanations" if level == "intermediate" else ""}
{"- Include practical examples" if level == "intermediate" else ""}
{"- Be concise and technical" if level == "advanced" else ""}
{"- Focus on optimization and best practices" if level == "advanced" else ""}
{"- Discuss trade-offs and alternatives" if level == "advanced" else ""}

Code Examples:
- Prefer {languages[0]} in examples when possible
- Keep original code blocks but add comments explaining key parts

Hardware Considerations:
{f"- Add notes specific to {', '.join(hardware)}" if hardware else "- Add cloud alternative suggestions for users without local hardware"}
{f"- Mention performance considerations for local setup" if hardware else ""}

Rules:
1. Preserve all markdown structure (headers, lists, etc.)
2. Keep code blocks intact (just add comments)
3. Don't remove any essential information
4. Maintain professional, educational tone
5. Keep personalization subtle and natural

Personalized Content:"""
```

---

### 3.5 Translation System

**Implementation (`core/translation.py`):**

```python
from typing import Dict
import google.generativeai as genai
import re

class TranslationEngine:
    """
    Translate chapter content to Urdu using Gemini 2.5 Flash.

    Challenges:
        - Technical terms handling
        - Code block preservation
        - RTL text formatting
        - Cultural adaptation
    """

    def __init__(self, gemini_api_key: str):
        """Initialize Gemini client."""
        genai.configure(api_key=gemini_api_key)
        # Use Gemini 2.5 Flash (stable) with excellent translation capabilities
        self.model = genai.GenerativeModel('gemini-2.5-flash')

    async def translate_chapter(
        self,
        content: str,
        target_language: str = "ur"
    ) -> str:
        """
        Translate chapter content to target language.

        Args:
            content: Original English MDX content
            target_language: Target language code (currently only "ur")

        Returns:
            Translated MDX content

        Translation Strategy:
            1. Extract and preserve code blocks
            2. Translate prose to Urdu
            3. Keep technical terms in English with Urdu explanation
            4. Restore code blocks unchanged
            5. Ensure proper RTL formatting
        """
        # Step 1: Extract code blocks
        code_blocks = self._extract_code_blocks(content)
        content_without_code = self._replace_code_with_placeholders(
            content,
            code_blocks
        )

        # Step 2: Translate using Gemini 2.5 Flash
        prompt = self._build_translation_prompt(content_without_code)

        response = self.model.generate_content(prompt)
        translated = response.text

        # Step 3: Restore code blocks
        translated_with_code = self._restore_code_blocks(
            translated,
            code_blocks
        )

        return translated_with_code

    def _build_translation_prompt(self, content: str) -> str:
        """Build prompt for translation."""
        return f"""Translate the following technical content from English to Urdu.

Original Content:
{content}

Translation Guidelines:

1. Technical Terms:
   - Keep in English with Urdu explanation in parentheses
   - Examples:
     * "ROS 2" → "ROS 2 (آر او ایس 2)"
     * "Node" → "Node (نوڈ)"
     * "Topic" → "Topic (ٹاپک)"

2. Code-Related Terms:
   - Keep function names, variable names, file paths in English
   - Example: "def create_node()" → "def create_node() (فنکشن)"

3. Prose:
   - Translate naturally to Urdu
   - Maintain professional, educational tone
   - Use formal Urdu suitable for technical documentation

4. Markdown Structure:
   - Preserve all headers, lists, links
   - Keep markdown syntax unchanged

5. Cultural Adaptation:
   - Use appropriate Urdu technical terminology
   - Maintain clarity for Pakistani/Indian Urdu speakers

6. Code Block Placeholders:
   - Keep {{CODE_BLOCK_N}} placeholders unchanged

Translated Content (in Urdu):"""

    def _extract_code_blocks(self, content: str) -> List[str]:
        """Extract code blocks from markdown."""
        pattern = r'```[\s\S]*?```'
        return re.findall(pattern, content)

    def _replace_code_with_placeholders(
        self,
        content: str,
        code_blocks: List[str]
    ) -> str:
        """Replace code blocks with placeholders."""
        result = content
        for i, block in enumerate(code_blocks):
            result = result.replace(block, f"{{{{CODE_BLOCK_{i}}}}}", 1)
        return result

    def _restore_code_blocks(
        self,
        content: str,
        code_blocks: List[str]
    ) -> str:
        """Restore code blocks from placeholders."""
        result = content
        for i, block in enumerate(code_blocks):
            result = result.replace(f"{{{{CODE_BLOCK_{i}}}}}", block)
        return result
```

---

## 4. Data Flow Diagrams

### 4.1 User Signup Flow

```
User fills signup form
    ↓
Frontend validates input
    ↓
POST /api/auth/signup
    {
        email, password, name,
        background_questionnaire
    }
    ↓
Backend validates data
    ↓
Check if email exists → Yes → Return 400 error
    ↓ No
Create user in database
    ↓
Create user_profile with questionnaire data
    ↓
Generate JWT token
    ↓
Return user + token
    ↓
Frontend stores token in memory
    ↓
Redirect to book homepage
```

### 4.2 RAG Query Flow

```
User types question in chatbot
    ↓
Optional: User selects text in chapter
    ↓
Frontend sends POST /api/chat/query
    {
        question,
        selected_text (optional),
        chapter_id (optional),
        session_id (optional)
    }
    ↓
Backend authenticates user
    ↓
Get or create chat session
    ↓
┌─────────────────────────────────────┐
│ If selected_text provided:          │
│   Use as primary context            │
│   Skip vector search                │
└─────────────────────────────────────┘
    ↓
┌─────────────────────────────────────┐
│ Otherwise:                           │
│   Generate query embedding           │
│   Search Qdrant (top 5 results)    │
│   Apply chapter filter if specified  │
└─────────────────────────────────────┘
    ↓
Retrieve user profile from database
    ↓
Build RAG prompt:
    - System instructions
    - User background context
    - Retrieved content chunks
    - Question
    ↓
Add conversation history if exists
    ↓
Call Gemini 2.5 Flash
    ↓
Receive AI response
    ↓
Store user message in database
Store assistant response in database
    ↓
Return response to frontend
    {
        answer,
        sources: [{chapter_id, title, score}],
        session_id
    }
    ↓
Frontend displays response
User can provide thumbs up/down feedback
```

### 4.3 Content Personalization Flow

```
User clicks "Personalize Content" button
    ↓
Frontend displays loading spinner
    ↓
Check local cache for personalized version
    ↓
┌────────────────────────────────────┐
│ If cached and not expired:         │
│   Return cached content            │
│   Skip API call                     │
└────────────────────────────────────┘
    ↓
POST /api/content/personalize
    {
        chapter_id,
        original_content
    }
    ↓
Backend authenticates user
    ↓
Check database cache
    ↓
┌────────────────────────────────────┐
│ If cached in database:              │
│   Return cached content            │
└────────────────────────────────────┘
    ↓
Fetch user profile from database
    ↓
Build personalization prompt:
    - Original content
    - User's software_level
    - Programming languages
    - Available hardware
    ↓
Call Gemini 2.5 Flash
    ↓
Receive personalized content
    ↓
Cache in database (expires in 30 days)
    ↓
Return personalized content
    ↓
Frontend replaces chapter content
Show "View Original" toggle button
Store preference in local storage
```

### 4.4 Translation Flow

```
User clicks "اردو میں پڑھیں" button
    ↓
Frontend displays loading spinner
    ↓
POST /api/content/translate
    {
        chapter_id,
        content,
        target_language: "ur"
    }
    ↓
Backend authenticates user
    ↓
Check translations table in database
    ↓
┌────────────────────────────────────┐
│ If translation exists:              │
│   Return cached translation        │
└────────────────────────────────────┘
    ↓
Extract code blocks from content
Replace with placeholders
    ↓
Build translation prompt:
    - Content without code blocks
    - Translation guidelines
    - Technical term handling rules
    ↓
Call Gemini 2.5 Flash
    ↓
Receive translated content
    ↓
Restore code blocks (unchanged)
    ↓
Store translation in database
    ↓
Return translated content
    ↓
Frontend replaces chapter content
Apply RTL text direction (dir="rtl")
Preserve LTR for code blocks
Show "Switch to English" toggle button
Store language preference
```

---

## 5. Non-Functional Requirements

### 5.1 Performance

**Response Times:**
- Page load: <2 seconds (first contentful paint)
- Chatbot response: <2 seconds (streaming if possible)
- Personalization: <5 seconds
- Translation: <5 seconds
- API endpoints: <500ms (excluding LLM calls)

**Throughput:**
- Support 1000 concurrent users
- Handle 100 chat requests per minute per user
- Process 20 personalization requests per hour per user
- Handle 10 translation requests per hour per user

**Optimization Strategies:**
- Database connection pooling
- Response caching (Redis in Phase 2)
- CDN for static assets (Vercel Edge)
- Lazy loading for images and components
- Code splitting in React
- Database query optimization with indexes
- Batch processing for embeddings

### 5.2 Security

**Authentication & Authorization:**
- JWT tokens with 24-hour expiration
- HTTP-only cookies for token storage
- CSRF protection via Better Auth
- Password requirements: min 8 chars, 1 uppercase, 1 number
- Rate limiting on authentication endpoints (5 attempts per 15 minutes)

**Data Protection:**
- HTTPS only (TLS 1.3)
- Password hashing with bcrypt (salt rounds: 12)
- Sensitive data encrypted at rest in Neon Postgres
- Environment variables for all secrets
- No API keys in frontend code

**API Security:**
- Authentication required for all protected endpoints
- Rate limiting per user (100 req/min for chat, 20/hour for personalization)
- Input validation with Pydantic
- SQL injection prevention via ORM
- XSS prevention via Content Security Policy
- CORS configuration (whitelist frontend domain only)

**Monitoring:**
- Log all authentication attempts
- Alert on suspicious patterns (multiple failed logins)
- Track API usage per user
- Monitor for abuse (excessive API calls)

### 5.3 Scalability

**Database:**
- Neon Postgres auto-scales compute and storage
- Connection pooling (max 20 connections)
- Read replicas for high-traffic queries (Phase 2)
- Database indexes on frequently queried columns

**Vector Database:**
- Qdrant Cloud free tier: 1GB storage, 100 vectors/sec
- Upgrade to paid tier if exceeding limits
- Estimated capacity: 50 chapters × ~850 chunks = 42,500 vectors
- Vector size: 1536 floats × 4 bytes = 6KB per vector
- Total storage: ~250MB (well within free tier)

**Backend:**
- Horizontal scaling with multiple FastAPI instances
- Load balancer (Railway/Render handles automatically)
- Async I/O for concurrent request handling
- Background task queue for heavy operations (Celery in Phase 2)

**Frontend:**
- Vercel auto-scales based on traffic
- Edge functions for global low-latency
- Static site generation where possible
- Incremental static regeneration for updated content

### 5.4 Reliability

**Uptime:**
- Target: 99.9% uptime (8.76 hours downtime per year)
- Monitored by Vercel and Railway status pages
- Health check endpoints: `/health` and `/api/health`

**Error Handling:**
- Graceful degradation (show cached content if API fails)
- Retry logic with exponential backoff
- Circuit breaker pattern for external services
- User-friendly error messages (no stack traces)
- Error logging with structured JSON

**Backup & Recovery:**
- Neon Postgres: Automatic daily backups (7-day retention)
- Qdrant Cloud: Weekly vector database snapshots
- Git repository: All code versioned
- Database migration rollback capability

**Disaster Recovery:**
- Recovery Time Objective (RTO): 4 hours
- Recovery Point Objective (RPO): 24 hours
- Documented recovery procedures
- Regular restore testing (quarterly)

### 5.5 Accessibility

**WCAG 2.1 Level AA Compliance:**
- Semantic HTML structure
- ARIA labels for interactive elements
- Keyboard navigation support
- Focus indicators visible
- Color contrast ratio ≥4.5:1
- Text resizable up to 200%
- Screen reader compatible

**Multi-language Support:**
- English (primary)
- Urdu (full translation)
- RTL text support for Urdu
- Language toggle accessible via keyboard

**Mobile Accessibility:**
- Touch targets ≥44×44 pixels
- Responsive text sizing
- Pinch-to-zoom enabled
- Portrait and landscape orientation support

### 5.6 Maintainability

**Code Quality:**
- Type hints for all Python functions
- TypeScript for all frontend code
- Docstrings for public functions/classes
- Comments for complex logic
- Consistent naming conventions
- Small, modular functions (<50 lines)

**Testing:**
- Unit test coverage ≥80%
- Integration tests for critical flows
- E2E tests for user journeys
- Automated testing in CI/CD pipeline

**Documentation:**
- API documentation (Swagger/OpenAPI)
- README files in all directories
- Architecture decision records (ADRs)
- Deployment guides
- Troubleshooting documentation

**Monitoring:**
- Application logs (structured JSON)
- Error tracking (Sentry in Phase 2)
- Performance metrics (Vercel Analytics)
- Usage analytics (PostHog in Phase 2)

---

## 6. Development Guidelines

### 6.1 Git Workflow

**Branch Strategy:**
- `main`: Production-ready code
- `development`: Integration branch
- `feature/*`: New features
- `bugfix/*`: Bug fixes
- `hotfix/*`: Emergency production fixes

**Commit Messages:**
Follow Conventional Commits:
```
feat: add Urdu translation toggle button
fix: resolve chatbot scrolling issue on mobile
docs: update API documentation for personalization
refactor: simplify embedding generation logic
test: add unit tests for query engine
```

**Pull Request Process:**
1. Create feature branch from `development`
2. Implement changes with tests
3. Run linters and formatters
4. Create PR with description and screenshots
5. Request review from team
6. Address review comments
7. Squash and merge to `development`
8. Delete feature branch

### 6.2 Code Style

**Python (Backend):**
```python
# Use Black formatter (line length: 88)
# Use Ruff for linting
# Use mypy for type checking

# Good example
async def get_user_profile(
    user_id: str,
    db: AsyncSession
) -> Optional[UserProfile]:
    """
    Retrieve user profile from database.

    Args:
        user_id: Unique identifier for user
        db: Database session

    Returns:
        UserProfile if found, None otherwise

    Raises:
        DatabaseError: If database query fails
    """
    try:
        result = await db.execute(
            select(UserProfile).where(UserProfile.user_id == user_id)
        )
        return result.scalar_one_or_none()
    except SQLAlchemyError as e:
        logger.error(f"Failed to fetch user profile: {e}")
        raise DatabaseError("Unable to retrieve user profile") from e
```

**TypeScript (Frontend):**
```typescript
// Use ESLint for linting
// Use Prettier for formatting (2 spaces)

// Good example
interface ChatQueryRequest {
  question: string;
  selectedText?: string;
  chapterId?: string;
  sessionId?: string;
}

async function sendChatQuery(
  query: ChatQueryRequest
): Promise<ChatResponse> {
  try {
    const response = await fetch('/api/chat/query', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        Authorization: `Bearer ${getAuthToken()}`,
      },
      body: JSON.stringify(query),
    });

    if (!response.ok) {
      throw new Error(`API error: ${response.status}`);
    }

    return await response.json();
  } catch (error) {
    console.error('Failed to send chat query:', error);
    throw error;
  }
}
```

### 6.3 Testing Standards

**Unit Tests (Python):**
```python
# tests/unit/test_embeddings.py
import pytest
from app.core.rag.embeddings import EmbeddingGenerator

@pytest.mark.asyncio
async def test_generate_embedding():
    """Test embedding generation for single text."""
    generator = EmbeddingGenerator(api_key="test_key")

    text = "ROS 2 is a robot middleware framework"
    embedding = await generator.generate_embedding(text)

    assert isinstance(embedding, list)
    assert len(embedding) == 1536
    assert all(isinstance(x, float) for x in embedding)

@pytest.mark.asyncio
async def test_generate_batch_embeddings():
    """Test batch embedding generation."""
    generator = EmbeddingGenerator(api_key="test_key")

    texts = ["Text 1", "Text 2", "Text 3"]
    embeddings = await generator.generate_batch_embeddings(texts)

    assert len(embeddings) == 3
    assert all(len(e) == 1536 for e in embeddings)
```

**Integration Tests (Python):**
```python
# tests/integration/test_auth_flow.py
import pytest
from httpx import AsyncClient
from app.main import app

@pytest.mark.asyncio
async def test_signup_and_signin_flow():
    """Test complete authentication flow."""
    async with AsyncClient(app=app, base_url="http://test") as client:
        # Signup
        signup_data = {
            "email": "test@example.com",
            "password": "SecurePass123!",
            "name": "Test User",
            "background_questionnaire": {
                "software_level": "intermediate",
                "programming_languages": ["Python"],
                "hardware_experience": "some",
                "robotics_experience": "hobbyist",
                "available_hardware": ["RTX Workstation"]
            }
        }

        response = await client.post("/api/auth/signup", json=signup_data)
        assert response.status_code == 201
        user_data = response.json()
        assert user_data["email"] == "test@example.com"

        # Signin
        signin_data = {
            "email": "test@example.com",
            "password": "SecurePass123!"
        }

        response = await client.post("/api/auth/signin", json=signin_data)
        assert response.status_code == 200
        token_data = response.json()
        assert "access_token" in token_data
```

**E2E Tests (Playwright):**
```typescript
// tests/e2e/chatbot.spec.ts
import { test, expect } from '@playwright/test';

test('chatbot conversation flow', async ({ page }) => {
  // Navigate to book page
  await page.goto('/docs/ros2-fundamentals/nodes-topics');

  // Open chatbot
  await page.click('[data-testid="chatbot-button"]');
  await expect(page.locator('[data-testid="chatbot-panel"]')).toBeVisible();

  // Send message
  await page.fill('[data-testid="chat-input"]', 'What is a ROS 2 node?');
  await page.click('[data-testid="send-button"]');

  // Wait for response
  await expect(page.locator('[data-testid="assistant-message"]')).toBeVisible({
    timeout: 5000,
  });

  // Verify response contains relevant content
  const response = await page.textContent('[data-testid="assistant-message"]');
  expect(response).toContain('node');

  // Verify sources are displayed
  await expect(page.locator('[data-testid="message-sources"]')).toBeVisible();
});
```

### 6.4 Deployment Process

**Environment Setup:**
```bash
# Development
cp .env.example .env
# Edit .env with development credentials

# Staging
# Configure staging environment variables in Railway/Vercel

# Production
# Configure production environment variables in Railway/Vercel
# Enable branch protection on main branch
# Require PR reviews before merge
```

**CI/CD Pipeline (GitHub Actions):**
```yaml
# .github/workflows/ci.yml
name: CI/CD Pipeline

on:
  push:
    branches: [main, development]
  pull_request:
    branches: [main, development]

jobs:
  backend-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-python@v4
        with:
          python-version: '3.13'
      - name: Install dependencies
        working-directory: ./backend
        run: |
          pip install poetry
          poetry install
      - name: Run linters
        working-directory: ./backend
        run: |
          poetry run black --check .
          poetry run ruff check .
          poetry run mypy .
      - name: Run tests
        working-directory: ./backend
        run: poetry run pytest --cov=app tests/
      - name: Upload coverage
        uses: codecov/codecov-action@v3

  frontend-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - name: Install dependencies
        working-directory: ./frontend
        run: npm install
      - name: Run linters
        working-directory: ./frontend
        run: |
          npm run lint
          npm run type-check
      - name: Run tests
        working-directory: ./frontend
        run: npm run test
      - name: Build
        working-directory: ./frontend
        run: npm run build

  deploy-frontend:
    needs: [backend-tests, frontend-tests]
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Deploy to Vercel
        uses: amondnet/vercel-action@v20
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
          working-directory: ./frontend

  deploy-backend:
    needs: [backend-tests, frontend-tests]
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Deploy to Railway
        uses: bervProject/railway-deploy@main
        with:
          railway_token: ${{ secrets.RAILWAY_TOKEN }}
          service: backend
```

---

## 7. API Reference Summary

### 7.1 Authentication Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/auth/signup` | Register new user | No |
| POST | `/api/auth/signin` | Authenticate user | No |
| POST | `/api/auth/signout` | End session | Yes |
| GET | `/api/auth/profile` | Get user profile | Yes |
| PUT | `/api/auth/profile` | Update profile | Yes |

### 7.2 Chat Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/chat/query` | Send question to chatbot | Yes |
| GET | `/api/chat/history/{session_id}` | Get chat history | Yes |
| DELETE | `/api/chat/session/{session_id}` | Clear chat session | Yes |
| POST | `/api/chat/feedback` | Submit feedback | Yes |

### 7.3 Content Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/content/personalize` | Personalize chapter | Yes |
| POST | `/api/content/translate` | Translate chapter | Yes |
| GET | `/api/content/chapters` | List chapters | No |

### 7.4 Admin Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/admin/index-content` | Reindex book content | Admin |
| GET | `/api/admin/stats` | Get system stats | Admin |

---

## 8. Database Schema Summary

### 8.1 Tables Overview

| Table | Description | Key Columns |
|-------|-------------|-------------|
| `users` | User accounts | id, email, password_hash, name |
| `user_profiles` | User backgrounds | user_id, software_level, programming_languages |
| `chat_sessions` | Chat conversations | id, user_id, created_at |
| `chat_messages` | Chat messages | session_id, role, content, sources |
| `personalized_content` | Cached personalized chapters | user_id, chapter_id, content, expires_at |
| `translations` | Cached translations | chapter_id, language, content |

### 8.2 Indexes

```sql
-- User profiles
CREATE INDEX idx_user_profiles_user_id ON user_profiles(user_id);

-- Chat sessions
CREATE INDEX idx_chat_sessions_user_id ON chat_sessions(user_id);

-- Chat messages
CREATE INDEX idx_chat_messages_session_id ON chat_messages(session_id);
CREATE INDEX idx_chat_messages_created_at ON chat_messages(created_at DESC);

-- Personalized content
CREATE INDEX idx_personalized_content_user_chapter ON personalized_content(user_id, chapter_id);
CREATE INDEX idx_personalized_content_expires_at ON personalized_content(expires_at);

-- Translations
CREATE INDEX idx_translations_chapter_language ON translations(chapter_id, language);
```

---

## 9. Qdrant Vector Database Schema

### 9.1 Collection Configuration

```python
{
    "collection_name": "book_content",
    "vector_config": {
        "size": 768,  # Gemini text-embedding-004 dimensions
        "distance": "Cosine"
    },
    "payload_schema": {
        "chunk_id": "keyword",      # Unique chunk identifier
        "content": "text",          # Actual text content
        "chapter_id": "keyword",    # Chapter identifier
        "title": "text",            # Chapter title
        "module": "keyword",        # Module name
        "week": "keyword",          # Week number
        "chunk_index": "integer"    # Chunk position in chapter
    },
    "indexed_fields": ["chapter_id", "module", "week"]
}
```

### 9.2 Example Vector Point

```json
{
    "id": 12345678901234,
    "vector": [0.023, -0.145, 0.089, ...],  // 768 floats (Gemini embeddings)
    "payload": {
        "chunk_id": "ros2-fundamentals/nodes-topics-0",
        "content": "# Nodes and Topics\n\nROS 2 uses a publish-subscribe...",
        "chapter_id": "ros2-fundamentals/nodes-topics",
        "title": "Nodes and Topics",
        "module": "Module 1",
        "week": "Week 3",
        "chunk_index": 0
    }
}
```

**Note:** Vector dimensions changed from 1536 (OpenAI) to 768 (Gemini). This affects:
- Qdrant collection configuration
- Storage requirements (768 floats vs 1536 = ~50% storage reduction)
- Search performance (faster with smaller vectors)

---

## 10. Environment Variables Reference

### 10.1 Backend Environment Variables

```bash
# Database
DATABASE_URL=postgresql://user:password@host:5432/dbname
QDRANT_URL=https://your-cluster.qdrant.cloud
QDRANT_API_KEY=your_qdrant_api_key

# Authentication
BETTER_AUTH_SECRET=your_secret_key_here
BETTER_AUTH_URL=https://physical-ai-robotics-book-lemon.vercel.app

# Google Gemini API (Google AI Studio - FREE)
GEMINI_API_KEY=your-free-gemini-api-key-from-ai-studio

# Note: Get free API key from https://aistudio.google.com/app/apikey
# Free tier includes:
# - 15 RPM (requests per minute)
# - 1M TPM (tokens per minute)
# - 1,500 RPD (requests per day)
# Sufficient for development and moderate production use

# Application
API_HOST=0.0.0.0
API_PORT=8000
CORS_ORIGINS=["https://physical-ai-robotics-book-lemon.vercel.app"]
LOG_LEVEL=INFO

# Optional (Phase 2+)
SENTRY_DSN=your_sentry_dsn
REDIS_URL=redis://localhost:6379
```

### 10.2 Frontend Environment Variables

```bash
# API Configuration
NEXT_PUBLIC_API_URL=https://api.your-backend-domain.com

# Authentication
NEXT_PUBLIC_BETTER_AUTH_URL=https://physical-ai-robotics-book-lemon.vercel.app

# Optional (Phase 2+)
NEXT_PUBLIC_ANALYTICS_ID=your_analytics_id
```

**Important Notes:**
- **NO OpenAI API key required** - using Google Gemini API instead
- Gemini API offers free tier for development and testing
- Embedding dimensions are 768 (not 1536 like OpenAI)
- Qdrant vector configuration must use 768-dimensional vectors
- Frontend deployed to: https://physical-ai-robotics-book-lemon.vercel.app

---

## 11. Third-Party Services

### 11.1 Required Services

| Service | Purpose | Tier | Cost | Notes |
|---------|---------|------|------|-------|
| Neon Postgres | Primary database | Free/Pro | $0-19/mo | Serverless, auto-scaling |
| Qdrant Cloud | Vector database (768-dim) | Free | $0 | 1GB storage sufficient |
| Google Gemini API | Embeddings, Chat, Translation, Summaries, Quizzes | Pay-as-you-go | Variable | Free tier available |
| Vercel | Frontend hosting | Hobby/Pro | $0-20/mo | Deployed at physical-ai-robotics-book-lemon.vercel.app |
| Railway/Render | Backend hosting | Free/Starter | $0-7/mo | FastAPI deployment |

### 11.2 Optional Services (Phase 2+ - Implement Only When Requested)

| Service | Purpose | Tier | Cost |
|---------|---------|------|------|
| Sentry | Error tracking | Developer | $0-26/mo |
| Redis Cloud | Caching | Free | $0 |
| PostHog | Analytics | Free | $0 |

### 11.3 Estimated Monthly Costs

**MVP (Free Tier with Google AI Studio):**
- Neon Postgres: $0 (Free tier)
- Qdrant Cloud: $0 (Free tier - 768-dim vectors)
- Google Gemini API: **$0 (Free tier from Google AI Studio)**
  - text-embedding-004: Free tier generous limits
  - gemini-2.0-flash-exp: Free tier with rate limits
  - Google AI Studio provides free API key with good quotas
- Vercel: $0 (Hobby tier)
- Railway: $0 (Free tier with credit)
- **Total: $0/month** (completely free for MVP development!)

**Free Tier Limits (Google AI Studio):**
- 15 requests per minute (RPM)
- 1 million tokens per minute (TPM)
- 1,500 requests per day (RPD)
- Sufficient for development, testing, and moderate production use

**Production (If Free Tier Exceeded - Pay-as-you-go):**
- Neon Postgres: $19/mo (Scale plan)
- Qdrant Cloud: $0 (still within free tier)
- Google Gemini API: ~$50-150/mo (if exceeding free tier)
  - text-embedding-004: $0.00025/1K tokens (very cheap)
  - gemini-2.0-flash-exp: Currently free, future pricing TBD
- Vercel: $20/mo (Pro plan)
- Railway: $20/mo (for stable backend)
- **Total: ~$109-209/month** (only if free tier exceeded)

**Cost Advantages with Free Google AI Studio Key:**
- **Development Phase:** Completely free ($0/month)
- **MVP Launch:** Can run on free tier indefinitely with moderate usage
- **Scale-up:** Only pay when exceeding generous free quotas
- No upfront costs or commitments
- Gemini 2.0 Flash is latest model with best price/performance ratio

---

## 12. Deployment Architecture

### 12.1 Production Architecture

```
                    ┌──────────────────┐
                    │   Cloud DNS      │
                    │  (Vercel/CF)     │
                    └────────┬─────────┘
                             │
                    ┌────────▼─────────┐
                    │  Vercel Edge     │
                    │  (Global CDN)    │
                    └────────┬─────────┘
                             │
              ┌──────────────┴──────────────┐
              │                             │
     ┌────────▼─────────┐         ┌────────▼─────────┐
     │  Docusaurus      │         │   FastAPI        │
     │  Static Site     │─────────│   Backend        │
     │  (Frontend)      │   API   │  (Railway)       │
     └──────────────────┘         └────────┬─────────┘
                                           │
                    ┌──────────────────────┴────────────────────┐
                    │                      │                     │
           ┌────────▼─────────┐  ┌────────▼──────────┐  ┌──────▼───────┐
           │  Neon Postgres   │  │  Qdrant Cloud     │  │  Gemini API  │
           │  (User Data)     │  │  (Vector DB)      │  │  (LLM/Embed) │
           └──────────────────┘  └───────────────────┘  └──────────────┘
```

### 12.2 Deployment Checklist

**Pre-Deployment:**
- [ ] All tests passing (unit, integration, E2E)
- [ ] Code reviewed and approved
- [ ] Environment variables configured
- [ ] Database migrations tested
- [ ] Vector database indexed with content
- [ ] Performance testing completed
- [ ] Security audit passed
- [ ] Documentation updated

**Deployment Steps:**
1. Merge feature branch to `development`
2. Test on staging environment
3. Create release branch from `development`
4. Run final tests on release branch
5. Merge release branch to `main`
6. GitHub Actions triggers deployment
7. Monitor deployment logs
8. Verify health checks pass
9. Smoke test critical features
10. Monitor error rates and performance

**Post-Deployment:**
- [ ] Verify frontend accessible
- [ ] Test authentication flow
- [ ] Test chatbot functionality
- [ ] Test personalization feature
- [ ] Test translation feature
- [ ] Monitor error logs for 24 hours
- [ ] Check performance metrics
- [ ] Verify database connections stable

---

## 13. Monitoring & Alerts

### 13.1 Health Checks

**Frontend Health:**
```typescript
// pages/api/health.ts
export default function handler(req, res) {
  res.status(200).json({
    status: 'healthy',
    timestamp: new Date().toISOString(),
    version: process.env.VERSION || '1.0.0'
  });
}
```

**Backend Health:**
```python
# app/api/health.py
@router.get("/health")
async def health_check(db: AsyncSession = Depends(get_db)):
    """Health check endpoint."""
    try:
        # Check database connection
        await db.execute(text("SELECT 1"))

        # Check Qdrant connection
        collections = await vector_store.client.get_collections()

        return {
            "status": "healthy",
            "timestamp": datetime.utcnow().isoformat(),
            "database": "connected",
            "vector_store": "connected",
            "version": "1.0.0"
        }
    except Exception as e:
        return JSONResponse(
            status_code=503,
            content={
                "status": "unhealthy",
                "error": str(e)
            }
        )
```

### 13.2 Metrics to Track

**Application Metrics:**
- Request rate (requests/minute)
- Response time (p50, p95, p99)
- Error rate (%)
- Active users (concurrent)
- Chat sessions created (/hour)
- Messages sent (/hour)
- Personalization requests (/hour)
- Translation requests (/hour)

**Infrastructure Metrics:**
- CPU usage (%)
- Memory usage (%)
- Database connections (active/max)
- Database query time (ms)
- API latency (ms)
- CDN cache hit rate (%)

**Business Metrics:**
- New signups (/day)
- Active users (/day, /week, /month)
- Chapters viewed (/user)
- Chatbot satisfaction rate (thumbs up/down)
- Personalization adoption rate (%)
- Translation usage rate (%)
- Session duration (avg)
- Feature usage (personalization, translation, chat)

### 13.3 Alerting Rules

**Critical Alerts (Page immediately):**
- Error rate >5% for >5 minutes
- Response time p95 >5s for >5 minutes
- Database connection failures
- Vector store unavailable
- Gemini API quota exceeded

**Warning Alerts (Notify via email/Slack):**
- Error rate >2% for >10 minutes
- Response time p95 >3s for >10 minutes
- Disk usage >80%
- Memory usage >85%
- Unusual traffic patterns

---

## 14. Security Hardening

### 14.1 Security Headers

**Frontend (Vercel Configuration):**
```json
{
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        {
          "key": "X-Content-Type-Options",
          "value": "nosniff"
        },
        {
          "key": "X-Frame-Options",
          "value": "DENY"
        },
        {
          "key": "X-XSS-Protection",
          "value": "1; mode=block"
        },
        {
          "key": "Strict-Transport-Security",
          "value": "max-age=31536000; includeSubDomains"
        },
        {
          "key": "Content-Security-Policy",
          "value": "default-src 'self'; script-src 'self' 'unsafe-inline' 'unsafe-eval'; style-src 'self' 'unsafe-inline';"
        }
      ]
    }
  ]
}
```

**Backend (FastAPI Middleware):**
```python
from fastapi.middleware.cors import CORSMiddleware
from fastapi.middleware.trustedhost import TrustedHostMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.CORS_ORIGINS,
    allow_credentials=True,
    allow_methods=["GET", "POST", "PUT", "DELETE"],
    allow_headers=["*"],
)

app.add_middleware(
    TrustedHostMiddleware,
    allowed_hosts=settings.ALLOWED_HOSTS
)
```

### 14.2 Rate Limiting

```python
from slowapi import Limiter, _rate_limit_exceeded_handler
from slowapi.util import get_remote_address

limiter = Limiter(key_func=get_remote_address)

# Authentication endpoints
@app.post("/api/auth/signin")
@limiter.limit("5/15minutes")
async def signin(...):
    pass

# Chat endpoint
@app.post("/api/chat/query")
@limiter.limit("100/minute")
async def chat_query(...):
    pass

# Personalization endpoint
@app.post("/api/content/personalize")
@limiter.limit("20/hour")
async def personalize(...):
    pass
```

### 14.3 Input Validation

```python
from pydantic import BaseModel, EmailStr, Field, validator

class SignupSchema(BaseModel):
    email: EmailStr
    password: str = Field(min_length=8, max_length=100)
    name: str = Field(min_length=1, max_length=255)

    @validator('password')
    def validate_password(cls, v):
        if not any(c.isupper() for c in v):
            raise ValueError('Password must contain uppercase letter')
        if not any(c.isdigit() for c in v):
            raise ValueError('Password must contain digit')
        return v
```

---

## 15. Future Enhancements (Phase 2+ - IMPLEMENT ONLY WHEN EXPLICITLY REQUESTED)

**IMPORTANT:** The features listed below are NOT part of the current MVP. They should only be implemented when explicitly requested by the user. Focus on completing the core features first.

### 15.1 Phase 2 Features (NOT in current scope)
- **Discussion Forums:** Community discussions per chapter
- **Progress Tracking Dashboard:** Track chapter completion and quiz scores
- **Bookmarks:** Save favorite sections
- **Notes:** Personal annotations on chapters
- **Certificate Generation:** Completion certificates with verification
- **Email Notifications:** Weekly summaries, new content alerts
- **Social Features:** Share progress, compare with peers
- **Redis Caching:** Implement Redis for performance optimization

### 15.2 Phase 3 Features (NOT in current scope)
- **Video Content:** Embedded tutorials and demonstrations
- **Interactive Code Editors:** Run code directly in browser
- **Live Labs:** Cloud-based ROS 2 environments
- **Project Submissions:** Upload and review capstone projects
- **Peer Review:** Student code review system
- **Mentorship:** Connect students with expert mentors
- **Advanced Analytics:** Learning path recommendations

### 15.3 Phase 4 Features (NOT in current scope)
- **Additional Languages:** Spanish, Arabic, Hindi, Chinese (beyond English and Urdu)
- **Mobile Apps:** Native iOS and Android apps
- **Offline Mode:** Download chapters for offline reading
- **Advanced Analytics:** Learning path recommendations
- **Adaptive Learning:** AI-driven curriculum adaptation
- **Gamification:** Badges, leaderboards, challenges

**Reminder:** Only implement these features when specifically requested. The current project focuses on:
1. Core book content generation (50+ chapters from syllabus/ directory)
2. RAG chatbot (Gemini-powered)
3. User authentication and profiles
4. Content personalization (Gemini-powered)
5. Urdu translation (Gemini-powered)
6. AI-generated chapter summaries (Gemini Flash)
7. Module quizzes adapted to user background (Gemini Pro)

---

## Document Control

**Version:** 1.0
**Created:** 2025/12/11
**Last Updated:** 2025/12/11
**Status:** Active
**Review Cycle:** Quarterly or as needed

This specification document provides comprehensive technical details for implementing the Physical AI & Humanoid Robotics interactive book platform. All development work should follow these specifications to ensure consistency and quality.

---

## Clarifications

### Session 2025-12-11

- Q: How should the personalization system adapt content based on user profiles? → A: Rule-based personalization with predefined complexity levels based on user's technical background
- Q: How should the RAG system handle errors or failures? → A: Graceful degradation with fallback responses and clear user communication
- Q: What are the data retention policies? → A: Compliance-based retention following GDPR/CCPA guidelines
- Q: How should translation quality be validated and maintained? → A: Fully automated AI translation without review
- Q: What should be the session duration and concurrent session policies? → A: Token-based with refresh tokens and multiple concurrent sessions