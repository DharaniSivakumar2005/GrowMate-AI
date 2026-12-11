# GrowMate AI – Your Personal AI Learning Companion

**Tagline:** Learn. Adapt. Grow.  
**Description:** Your Personal AI Learning Companion.

GrowMate AI is a full-stack adaptive AI learning platform built to work *with* each learner:
1. **Ask Before Assuming** – Clarifies goal, skill level, daily time, target timeline, and learning preference before proposing a plan, and always asks confirmation before creating or modifying a roadmap.
2. **Guide Step by Step** – Breaks goals into stages, topics, and tasks; teaches one concept at a time; checks understanding; and provides hints instead of immediately revealing answers.
3. **Learn From Feedback** – Collects structured and written feedback at the end of sessions and reflects on it to update future behaviour.
4. **Persistent Long-Term Memory (MongoDB)** – Stores learner profile, roadmaps, sessions, feedback, and deduplicated `LearnerMemory` records across logins and refreshes.
5. **Visible Behaviour Adaptation (Session 1 vs Session 5)** – Dedicated comparison page backed by real MongoDB `Session`, `Feedback`, and `LearnerMemory` documents.

---

## Project Architecture

```text
GrowMate-AI/
├── client/                     # React + Vite + Tailwind CSS + Recharts + Framer Motion
│   └── src/
│       ├── api/client.js       # Authenticated REST API client
│       ├── context/AuthContext.jsx
│       ├── components/         # Layout, UI primitives, FeedbackModal
│       └── pages/              # SaaS LandingPage, AuthPage, and 9 workspace pages
└── backend/                    # Node.js + Express + Mongoose + Google Gen AI SDK + JWT + Zod
    ├── .env                    # Environment configuration (never committed)
    ├── src/
    │   ├── config/             # env.js, db.js (Atlas connection + sanitized logging)
    │   ├── models/             # User, LearnerProfile, LearningRoadmap, Session, Feedback, LearnerMemory
    │   ├── middleware/         # JWT auth, Zod validation, error handler
    │   ├── services/
    │   │   ├── demoSeedService.js
    │   │   └── agent/          # geminiService, llmClient, contextService, intentService,
    │   │                       # clarificationService, planningService, teachingService,
    │   │                       # reflectionService, agentOrchestrator
    │   ├── controllers/        # Separated REST controllers
    │   └── routes/api.js
    └── tests/adaptiveLearning.test.js
```

---

## Setup & Environment Variables

Copy `.env.example` to `backend/.env` and configure:

```env
PORT=5000
NODE_ENV=development
CLIENT_URL=http://localhost:5173
MONGO_URI=<your-mongodb-atlas-or-local-uri>
JWT_SECRET=<strong-random-secret>
AI_PROVIDER=gemini
GEMINI_API_KEY=<your-gemini-api-key>
GEMINI_MODEL=gemini-2.5-flash
OPENAI_API_KEY=<optional-openai-api-key>
```

---

## Running Locally

```bash
# Install dependencies
npm run install:all

# Start backend API (port 5000)
npm run dev:backend

# Start frontend dev server (port 5173)
npm run dev:client

# Run backend adaptive learning test suite
npm run test:backend
```
