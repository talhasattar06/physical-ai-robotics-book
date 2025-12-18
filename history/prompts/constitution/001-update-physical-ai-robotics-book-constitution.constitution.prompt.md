---
id: 001
title: Update Physical AI Robotics Book Constitution
stage: constitution
date: 2025-12-09
surface: agent
model: claude-sonnet-4-5-20250929
feature: none
branch: main
user: user
command: /sp.constitution
labels: [constitution, update, governance]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
  - .specify/memory/constitution.md
tests:
null
---

## Prompt

# Constitution: Physical AI & Humanoid Robotics Book Project

## Project Identity

**Project Name:** Physical AI & Humanoid Robotics
**Project Type:** AI-Powered Interactive Educational Book Platform
**Tech Stack:** Docusaurus, Vercel, FastAPI, OpenAI Agents/ChatKit, Neon Postgres, Qdrant Cloud, Better Auth
**Development Approach:** Spec-Kit Plus + Claude Code CLI

---

## Core Objectives

This project aims to create an intelligent, personalized, and interactive book platform that:

1. **Delivers cutting-edge content** on Physical AI and Humanoid Robotics in an accessible format
2. **Provides context-aware assistance** through an embedded RAG chatbot that understands book content
3. **Personalizes learning experiences** based on user background and preferences
4. **Supports multilingual accessibility** with Urdu translation capabilities
5. **Maintains high code quality** through AI-driven development with reusable intelligence patterns

---

## Architecture Principles

### 1. Separation of Concerns
- **Frontend (Docusaurus):** Content presentation, user interface, and client-side interactions
- **Backend (FastAPI):** API services, authentication, RAG processing, and business logic
- **Data Layer:** Neon Postgres (user data, preferences) + Qdrant Cloud (vector embeddings)
- **Authentication:** Better Auth for secure, feature-rich user management

### 2. AI-First Development
- Utilize Claude Code CLI subagents for modular development tasks
- Leverage agent skills for reusable intelligence across the project
- Maintain clear specifications for each component to guide AI-assisted development

### 3. User-Centric Design
- Progressive enhancement: core content accessible without login
- Enhanced features (personalization, translation, chatbot) for authenticated users
- Responsive design for desktop and mobile experiences

---

## System Components

### Component 1: Docusaurus Book Platform

**Purpose:** Serve as the primary content delivery and presentation layer

**Responsibilities:**
- Render book chapters with MDX support for rich interactive content
- Provide navigation, search, and table of contents
- Embed authentication UI and chatbot interface
- Handle chapter-level personalization and translation controls
- Deploy seamlessly to Vercel with CI/CD integration

**Key Features:**
- Dark/light mode support
- Responsive design for all devices
- SEO optimization for discoverability
- Custom React components for enhanced interactivity

---

### Component 2: RAG Chatbot System

**Purpose:** Provide intelligent, context-aware assistance based on book content

**Architecture:**
```
User Query → FastAPI Endpoint → Query Processing → RAG Pipeline → Response
                                        ↓
                                 Vector Search (Qdrant)
                                        ↓
                                 Context Retrieval
                                        ↓
                                 LLM Generation (OpenAI)
```

**Capabilities:**
1. **Full Book Context:** Answer questions about any content in the book
2. **Selected Text Mode:** Answer questions specifically about user-highlighted text
3. **Conversational Memory:** Maintain context across multiple questions in a session
4. **Personalized Responses:** Adapt explanations based on user's technical background

**Technical Implementation:**
- Chunk book content into semantically meaningful segments
- Generate embeddings using OpenAI embedding models
- Store vectors in Qdrant Cloud (Free Tier: 1GB storage, 100 vectors/sec)
- Implement hybrid search (semantic + keyword) for optimal retrieval
- Use OpenAI Agents/ChatKit SDK for conversation management

**API Endpoints:**
- `POST /chat/query` - Submit question with optional selected text
- `GET /chat/history` - Retrieve conversation history
- `DELETE /chat/session` - Clear chat session

---

### Component 3: Authentication & User Management

**Purpose:** Secure user accounts and enable personalized features

**Implementation:** Better Auth (__https://www.better-auth.com/__)

**User Flow:**
1. **Signup:**
   - Email/password registration
   - OAuth providers (Google, GitHub)
   - Background questionnaire:
     - Software experience level (Beginner/Intermediate/Advanced)
     - Programming languages known
     - Hardware/robotics experience
     - Areas of interest in Physical AI
   - Store preferences in Neon Postgres

2. **Signin:**
   - Email/password or OAuth
   - Session management with secure tokens
   - Remember me functionality

3. **Profile Management:**
   - Update background information
   - Manage preferences
   - View learning progress

**Database Schema (Neon Postgres):**
```sql
-- Users table (managed by Better Auth)
users (
  id UUID PRIMARY KEY,
  email VARCHAR UNIQUE,
  name VARCHAR,
  created_at TIMESTAMP,
  ...better_auth_fields
)

-- User profiles and preferences
user_profiles (
  user_id UUID REFERENCES users(id),
  software_level VARCHAR,
  programming_languages JSON,
  hardware_experience VARCHAR,
  interests JSON,
  preferred_language VARCHAR DEFAULT 'en',
  created_at TIMESTAMP,
  updated_at TIMESTAMP
)

-- Chat history
chat_sessions (
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(id),
  created_at TIMESTAMP
)

chat_messages (
  id UUID PRIMARY KEY,
  session_id UUID REFERENCES chat_sessions(id),
  role VARCHAR, -- 'user' or 'assistant'
  content TEXT,
  selected_text TEXT,
  created_at TIMESTAMP
)
```

---

### Component 4: Content Personalization System

**Purpose:** Adapt content complexity and examples based on user background

**Trigger:** User clicks "Personalize Content" button at chapter start

**Process:**
1. Retrieve user profile data (software level, languages, interests)
2. Send chapter content + user profile to personalization API
3. Generate adapted version with:
   - Adjusted technical depth
   - Relevant code examples in familiar languages
   - Additional explanations for beginners or advanced insights for experts
   - Examples aligned with user's interests
4. Display personalized content with option to toggle back to original

**API Endpoint:**
- `POST /content/personalize`
  ```json
  {
    "chapter_id": "intro-to-humanoid-robots",
    "user_id": "uuid",
    "original_content": "...",
    "user_profile": {...}
  }
  ```

**Caching Strategy:**
- Cache personalized content per user per chapter
- Invalidate cache if user updates profile
- Expire cache after 30 days

---

### Component 5: Translation System

**Purpose:** Provide Urdu translations of book content for accessibility

**Trigger:** User clicks "Translate to Urdu" button at chapter start

**Process:**
1. Check if translation exists in cache
2. If not, send chapter content to translation API
3. Use OpenAI GPT-4 with specialized prompts for technical accuracy
4. Cache translation in database
5. Display translated content with option to toggle back to English

**API Endpoint:**
- `POST /content/translate`
  ```json
  {
    "chapter_id": "intro-to-humanoid-robots",
    "content": "...",
    "target_language": "ur"
  }
  ```

**Translation Quality Guidelines:**
- Preserve technical terms in English with Urdu explanations
- Maintain code blocks unchanged
- Ensure proper right-to-left text rendering
- Review translations for cultural appropriateness

**Database Storage:**
```sql
translations (
  id UUID PRIMARY KEY,
  chapter_id VARCHAR,
  language VARCHAR,
  content TEXT,
  created_at TIMESTAMP,
  updated_at TIMESTAMP,
  UNIQUE(chapter_id, language)
)
```

---

## Development Workflow

### Using Spec-Kit Plus

1. **Project Initialization:**
   ```bash
   npx spec-kit-plus init physical-ai-book
   cd physical-ai-book
   ```

2. **Component Specification:**
   - Create detailed specifications for each component in `/specs` directory
   - Use YAML or Markdown format for clarity
   - Include API contracts, data models, and UI mockups

3. **AI-Assisted Development:**
   - Feed specifications to Claude Code CLI
   - Iterate on implementations with Claude subagents
   - Use agent skills for common patterns (auth, API endpoints, DB queries)

### Claude Code Subagents Strategy

**Subagent Roles:**
1. **Frontend Subagent:** Docusaurus setup, React components, styling
2. **Backend Subagent:** FastAPI endpoints, business logic, error handling
3. **RAG Subagent:** Embedding generation, vector search, prompt engineering
4. **Auth Subagent:** Better Auth integration, user flows, session management
5. **DevOps Subagent:** Vercel deployment, environment config, CI/CD

**Reusable Agent Skills:**
- `skill:create-api-endpoint` - Generate FastAPI endpoints with validation
- `skill:setup-database-model` - Create SQLAlchemy models and migrations
- `skill:implement-auth-flow` - Add Better Auth to endpoints
- `skill:vector-search-query` - Build Qdrant search queries
- `skill:deploy-to-vercel` - Configure and deploy Docusaurus site

### Version Control

- **Main Branch:** Production-ready code only
- **Development Branch:** Integration branch for features
- **Feature Branches:** Individual component development
- **Commit Convention:** Conventional Commits (feat, fix, docs, refactor)

---

## API Architecture

### Base URL Structure
```
Production:  https://physical-ai-book.vercel.app/api
Development: http://localhost:8000/api
```

### Core Endpoints

#### Authentication
- `POST /auth/signup` - Register new user with background questionnaire
- `POST /auth/signin` - Authenticate user
- `POST /auth/signout` - End user session
- `GET /auth/profile` - Get current user profile
- `PUT /auth/profile` - Update user profile

#### Chat/RAG
- `POST /chat/query` - Submit question to RAG chatbot
  ```json
  {
    "question": "How do humanoid robots maintain balance?",
    "selected_text": "optional text selection",
    "session_id": "uuid"
  }
  ```
- `GET /chat/history/:session_id` - Retrieve chat history
- `DELETE /chat/session/:session_id` - Clear chat session

#### Content
- `POST /content/personalize` - Generate personalized chapter content
- `POST /content/translate` - Translate chapter to Urdu
- `GET /content/chapters` - List all chapters with metadata

#### Admin (Internal)
- `POST /admin/index-content` - Update RAG vector database
- `GET /admin/stats` - Get usage statistics

---

## Data Flow Diagrams

### User Signup Flow
```
User → Signup Form → Better Auth → User Created → Background Questionnaire
                                          ↓
                                    Store in Neon DB → Profile Created
                                          ↓
                                    Redirect to Book
```

### RAG Query Flow
```
User Query → FastAPI Endpoint → Extract Session Context
                                       ↓
                                Selected Text? → Yes → Use as context
                                       ↓ No
                                Generate Embedding
                                       ↓
                                Query Qdrant → Top-K Results
                                       ↓
                                Build Prompt with Context + User Profile
                                       ↓
                                OpenAI Chat Completion
                                       ↓
                                Store in Chat History → Return Response
```

### Content Personalization Flow
```
User Clicks "Personalize" → Fetch User Profile → Check Cache
                                                        ↓ Miss
                                                  Build Prompt
                                                        ↓
                        Original Content + Profile → OpenAI API
                                                        ↓
                                              Personalized Content
                                                        ↓
                                                  Cache Result
                                                        ↓
                                                  Render to User
```

---

## Security Considerations

### Authentication & Authorization
- Use Better Auth's built-in security features (CSRF, XSS protection)
- Implement rate limiting on API endpoints (100 requests/minute per user)
- Secure session tokens with HttpOnly cookies
- Validate user permissions before content personalization/translation

### Data Protection
- Encrypt sensitive data at rest in Neon Postgres
- Use environment variables for all secrets (API keys, DB credentials)
- Implement input validation and sanitization on all endpoints
- Follow OWASP Top 10 security practices

### API Security
- Require authentication for personalization, translation, and chat features
- Implement request signing for critical operations
- Add CORS policies to restrict API access
- Monitor for unusual usage patterns (DDoS, scraping)

---

## Performance Optimization

### Frontend
- Code splitting for faster initial load
- Image optimization with next-gen formats (WebP, AVIF)
- Lazy loading for chat interface and personalization features
- CDN delivery via Vercel Edge Network

### Backend
- Connection pooling for Neon Postgres
- Redis caching for frequently accessed data (optional enhancement)
- Async processing for heavy operations (translation, personalization)
- Database query optimization with proper indexing

### RAG System
- Batch embedding generation during content updates
- Implement semantic caching for common queries
- Optimize vector search parameters (ef, ef_construction)
- Use streaming responses for real-time chat experience

---

## Monitoring & Analytics

### Application Monitoring
- Vercel Analytics for frontend performance
- FastAPI logging with structured JSON format
- Error tracking with Sentry (optional)
- Uptime monitoring with status page

### Usage Analytics
- Track chapter views and engagement
- Monitor chatbot usage (queries, satisfaction, topics)
- Analyze personalization adoption rates
- Track translation feature usage

### Key Metrics
- Page load time (target: <2s)
- API response time (target: <500ms)
- RAG query accuracy (measure through feedback)
- User retention rate
- Feature adoption rates

---

## Deployment Strategy

### Vercel Deployment (Frontend)
```yaml
# vercel.json
{
  "buildCommand": "npm run build",
  "outputDirectory": "build",
  "framework": "docusaurus",
  "routes": [
    { "src": "/api/(.*)", "dest": "https://api.physical-ai-book.com/$1" }
  ]
}
```

### Backend Deployment Options
1. **Vercel Serverless Functions** (Recommended for MVP)
2. **Railway/Render** (For dedicated FastAPI server)
3. **AWS Lambda + API Gateway** (For scalability)

### Database Setup
- **Neon Postgres:** Serverless, auto-scaling, free tier available
- **Qdrant Cloud:** Free tier (1GB storage, sufficient for book content)

### Environment Variables
```bash
# .env.production
BETTER_AUTH_SECRET=xxx
BETTER_AUTH_URL=https://physical-ai-book.vercel.app
DATABASE_URL=postgresql://...neon.tech/...
QDRANT_URL=https://...qdrant.cloud
QDRANT_API_KEY=xxx
OPENAI_API_KEY=xxx
```

---

## Testing Strategy

### Unit Tests
- Test FastAPI endpoints with pytest
- Test React components with Jest + React Testing Library
- Test RAG pipeline components in isolation
- Target: >80% code coverage

### Integration Tests
- Test authentication flows end-to-end
- Test RAG system with sample queries
- Test personalization and translation APIs
- Verify database transactions

### E2E Tests
- User signup and signin flows
- Chapter reading and navigation
- Chatbot interactions
- Content personalization and translation
- Use Playwright or Cypress

---

## Content Strategy

### Book Structure
```
/docs
  /intro
    - overview.md
    - prerequisites.md
  /fundamentals
    - what-is-physical-ai.md
    - robotics-basics.md
    - sensors-actuators.md
  /humanoid-robots
    - bipedal-locomotion.md
    - manipulation-grasping.md
    - human-robot-interaction.md
  /ai-algorithms
    - reinforcement-learning.md
    - computer-vision.md
    - motion-planning.md
  /case-studies
    - boston-dynamics.md
    - tesla-optimus.md
    - figure-ai.md
  /advanced-topics
    - sim-to-real-transfer.md
    - multi-robot-systems.md
    - future-directions.md
```

### Content Guidelines
- Each chapter: 2000-5000 words
- Include code examples with syntax highlighting
- Use diagrams, images, and videos where appropriate
- Add interactive demos (React components) for key concepts
- Provide chapter summaries and key takeaways
- Include exercises and discussion questions

---

## Maintenance & Evolution

### Regular Updates
- Monthly content updates based on field developments
- Quarterly RAG model retraining with new content
- Continuous monitoring of chatbot accuracy
- Regular security audits and dependency updates

### Feature Roadmap
**Phase 1 (MVP):** Core book, RAG chatbot, auth, basic personalization
**Phase 2:** Enhanced personalization, progress tracking, bookmarks
**Phase 3:** Community features (discussions, annotations)
**Phase 4:** Additional languages, video content, interactive simulations
**Phase 5:** Certificate program, assessments, project submissions

### Feedback Loop
- Collect user feedback through in-app forms
- Monitor chatbot thumbs up/down ratings
- Analyze drop-off points in chapters
- A/B test personalization strategies
- Regular user surveys for satisfaction

---

## Success Criteria

### MVP Launch Criteria
- [ ] All chapters published and readable
- [ ] RAG chatbot functional with <2s response time
- [ ] Authentication working (signup, signin, profile)
- [ ] Content personalization operational
- [ ] Urdu translation available for all chapters
- [ ] Mobile-responsive design
- [ ] <2s page load time
- [ ] Deployed to Vercel with custom domain

### Long-term Success Metrics
- 10,000+ active users within 6 months
- 90%+ user satisfaction with chatbot
- 70%+ adoption of personalization feature
- 40%+ Urdu translation usage (among Urdu speakers)
- <1% critical error rate
- Average session duration >10 minutes

---

## Appendix: Technology Reference

### Core Technologies
- **Docusaurus:** https://docusaurus.io
- **Spec-Kit Plus:** https://github.com/panaversity/spec-kit-plus
- **Claude Code CLI:** https://www.claude.com/product/claude-code
- **Better Auth:** https://www.better-auth.com
- **FastAPI:** https://fastapi.tiangolo.com
- **OpenAI Agents/ChatKit:** https://platform.openai.com
- **Neon Postgres:** https://neon.tech
- **Qdrant Cloud:** https://qdrant.tech/cloud
- **Vercel:** https://vercel.com

### Development Tools
- **Language:** TypeScript (frontend), Python 3.11+ (backend)
- **Package Managers:** npm/pnpm, pip/poetry
- **Testing:** Jest, Playwright, pytest
- **Linting:** ESLint, Prettier, Black, Ruff
- **Version Control:** Git, GitHub

---

## Document Control

**Version:** 1.0
**Created:** December 9, 2024
**Last Updated:** December 9, 2024
**Status:** Active
**Review Cycle:** Quarterly or as needed for major updates

This constitution serves as the foundational specification for the Physical AI & Humanoid Robotics book project. All development work should align with the principles, architecture, and requirements outlined herein.

## Response snapshot

The project constitution has been updated to version 1.1.0. This is a minor version bump due to material expansions of guidance and additions to core principles, including "High Code Quality" and "Context-Aware Assistance" and new sections for "Non-Functional Requirements" and "Development Workflow & Testing".

No files were explicitly flagged for manual follow-up in the Sync Impact Report, but please manually verify that the templates `.specify/templates/plan-template.md`, `.specify/templates/spec-template.md`, `.specify/templates/tasks-template.md`, and `.specify/templates/commands/*.md` align with the updated constitution.

Suggested commit message:
`docs: amend constitution to v1.1.0 (principle additions + governance update)`

## Outcome

- ✅ Impact: The project constitution for "Physical AI & Humanoid Robotics" has been updated with detailed principles, non-functional requirements, and development workflow.
- 🧪 Tests: null
- 📁 Files: .specify/memory/constitution.md
- 🔁 Next prompts: null
- 🧠 Reflection: The PHR was successfully created after updating the constitution, ensuring a record of this interaction and the changes made.

## Evaluation notes (flywheel)

- Failure modes observed: The `create-phr.sh` script was not found, requiring manual PHR creation.
- Graders run and results (PASS/FAIL): null
- Prompt variant (if applicable): null
- Next experiment (smallest change to try): null
