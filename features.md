# ZimLearn Platform Specification – v1.1

## Project Overview
**Name:** ZimLearn  
**Description:** Zimbabwean education platform where educators create structured courses, receive AI-assisted content suggestions, manage finances, and monetize communities. Learners access unlimited content based on preferences, with WhatsApp notifications and local payment integrations.  

**Tech Stack (MVP):**
- Frontend: Next.js + Tailwind CSS (web & mobile responsive) PWA  
- Backend: FastAPI + PostgreSQL  
- Storage: AWS S3 / Cloudinary (for media)  
- AI Assistant: gemini-3-27b-it-powered course assistant (course generation & suggestions)  
- Integrations: WhatsApp Business API, EcoCash API, PayNow API  
- Containerization: Docker + Docker Compose  
- Reverse Proxy & Load Balancer: NGINX (SSL, caching, routing)

---

## User Roles & Features

### 1. Educator
**Features:**
- Upload content in structured manner: `Course → Modules → Lessons → Resources`  
- AI-guided course creation assistant  
- Receive payments: EcoCash, Bank, PayNow, Cash  
- Manage finances via dashboard (earnings, pending payments, payouts)  
- Pay subscription to access platform  
- Analytics on student engagement & course performance  

**Workflow Example:**
1. Sign up → verify identity → pay subscription  
2. Launch AI course assistant → generate syllabus & modules  
3. Upload lessons/resources  
4. Publish course → students enroll → revenue tracked

---

### 2. Learner
**Features:**
- Browse communities and courses based on interests/preferences  
- Unlimited access to content  
- Enroll in courses / pay subscription  
- Track progress, complete quizzes, earn certificates  
- Participate in community chats via WhatsApp integration  
- Downloadable resources (PDFs, videos, audio)  

**Workflow Example:**
1. Sign up → select interests/preferences  
2. Browse recommended communities/courses  
3. Enroll & pay  
4. Access lessons, quizzes, AI-guided suggestions  
5. Track progress and certificates

---

## Data Model (Simplified)

### Users
| Field | Type | Notes |
|-------|------|-------|
| id | UUID | Primary key |
| name | string | Full name |
| email | string | Unique |
| role | enum | ["educator", "learner", "admin"] |
| password_hash | string | Hashed password |
| profile_picture | URL | Optional |

### Courses
| Field | Type | Notes |
|-------|------|-------|
| id | UUID | Primary key |
| educator_id | UUID | Foreign key to Users |
| title | string | Course title |
| description | string | Course description |
| modules | list | Module IDs |
| price | float | Optional if free |
| visibility | enum | ["public", "private"] |

### Modules
| Field | Type | Notes |
|-------|------|-------|
| id | UUID | Primary key |
| course_id | UUID | Foreign key to Courses |
| title | string | Module title |
| lessons | list | Lesson IDs |

### Lessons
| Field | Type | Notes |
|-------|------|-------|
| id | UUID | Primary key |
| module_id | UUID | Foreign key to Modules |
| title | string | Lesson title |
| type | enum | ["pdf", "video", "audio", "text", "quiz"] |
| content_url | string | URL to resource |
| order | int | Sequence in module |

### Transactions
| Field | Type | Notes |
|-------|------|-------|
| id | UUID | Primary key |
| user_id | UUID | Learner making payment |
| course_id | UUID | Target course |
| amount | float | Amount paid |
| method | enum | ["EcoCash", "Bank", "PayNow", "Cash"] |
| timestamp | datetime | Payment date/time |

---

## AI Course Assistant

**Purpose:** Help educators structure and create courses faster and smarter.  

**Inputs:**  
- Subject  
- Target grade/level  
- Duration  
- Teaching style  

**Outputs:**  
- Suggested syllabus  
- Module structure  
- Lesson content outlines  
- Quiz templates  
- Optional content recommendations (PDF, video, exercises)

---

## Payment & Access Flow

1. Educators pay subscription → gain access to course builder  
2. Learners pay subscription or per course → access content  
3. Transactions logged in `Transactions` table  
4. Financial dashboards update in real-time for educators  
5. Revenue-sharing algorithm ensures fair payouts to educators

---

## Integrations

- **WhatsApp Business API:** Community notifications, chat, course reminders  
- **EcoCash / PayNow API:** Local payment processing  
- **Cloud Storage (S3 / Cloudinary):** Host PDFs, videos, audio files  
- **AI Assistant:** Course suggestions & content generation  

---

## Docker & Deployment Architecture

### Container Setup
- `frontend` → Next.js container  
- `backend` → FastAPI container  
- `database` → PostgreSQL container  
- `media` → optional container for caching media files  
- `nginx` → reverse proxy, SSL termination, static content delivery  
- Docker Compose orchestrates all containers

**Benefits:**  
- Reproducible development & production environments  
- Easy deployment & scaling  
- Isolated dependencies per service  
- Handles routing, HTTPS, caching via NGINX  

### Traffic Flow

```

```
       ┌─────────────┐
       │   Users     │
       └─────┬───────┘
             │
             ▼
       ┌─────────────┐
       │   NGINX     │  <-- SSL, caching, routing
       └─────┬───────┘
     ┌───────┴────────┐
     ▼                ▼
```

┌───────────────┐    ┌───────────────┐
│  Frontend     │    │  Backend API   │
│  Next.js      │    │  FastAPI      │
└───────────────┘    └─────┬─────────┘
│
▼
┌──────────┐
│  DB/API  │
│PostgreSQL│
└──────────┘

```

---

## MVP Feature Prioritization

**Phase 1 (Must-Have):**
- Educator signup & course creation (text & PDF)  
- Learner signup & enrollment  
- EcoCash payments  
- Basic dashboards  
- WhatsApp notifications

**Phase 2 (Nice-to-Have):**
- AI course assistant  
- Quizzes & certificates  
- Multi-format content (video/audio)  
- Advanced analytics

**Phase 3 (Advanced):**
- PWA / native mobile apps  
- Revenue-sharing algorithm  
- Scaling & caching for high traffic  
- Full Docker orchestration with load balancing  

---

## Next Steps

1. Define detailed **API endpoints** for all features  
2. Create **database schema & migrations**  
3. Build **Dockerfiles** for frontend, backend, database, NGINX  
4. Set up **docker-compose.yml** for orchestration  
5. Create UI wireframes for educator and learner dashboards  
6. Integrate AI course assistant  
7. Integrate EcoCash, PayNow, and WhatsApp APIs  
8. Deploy MVP on cloud (DigitalOcean, AWS, or Render)  

---
```

---

This file is now **fully up-to-date** with:

* Docker + multi-container orchestration
* NGINX for SSL, routing, caching
* AI features for course creation
* Payment handling (EcoCash, PayNow)
* Full educator/learner feature set
* Deployment logic built-in

---

