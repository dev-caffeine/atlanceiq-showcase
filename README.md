# AtlanceIQ — Geography-First UPSC Intelligence

**Live:** https://www.atlanceiq.com

> UPSC begins on the map, not the textbook.

AtlanceIQ is a UPSC preparation platform that uses an **interactive India map** as its main interface. Every polity question traces to a border, every economic gap to terrain, and every historical event to a landscape. So the platform anchors the whole syllabus to geography, and facts stay linked and easier to recall.

I designed and built it end to end: web app, mobile app, backend and AI pipeline.

> The source is private. This repo is a showcase of what it is and how it's built.

## Screenshots
![Landing page hero](docs/hero.jpg)
*Landing page: "UPSC begins on the map. Not the textbook."*

![Interactive India map](docs/map-learning.jpg)
*Map-first learning: click a region to unlock linked topics, PYQs and current affairs.*

![Platform features](docs/features.jpg)
*Six core features: map, AI MCQ generator, current affairs mapper, PYQ intelligence, performance dossier and syllabus graph.*

## Features
- **Interactive India map:** tap a region to see linked syllabus topics, previous-year questions (PYQs), current affairs and notes
- **AI MCQ generator:** questions built from the learner's weak areas, current events and PYQ patterns
- **Current affairs mapper:** news events linked to a location, a syllabus node and related PYQs
- **PYQ intelligence:** 13 years of Prelims, Mains and optional-subject previous-year questions, clustered by topic, trend and year
- **Performance dossier:** reports on weak topics and revision gaps
- **Syllabus knowledge graph:** the full syllabus as a connected graph of what you've mastered and what's missing
- **Lat-long chat:** an AI assistant you can query by coordinates

## Architecture

```
 Web (Next.js)          Mobile (Expo / React Native)
        \                        /
         \                      /
          ---- REST API ---------
                  |
        FastAPI backend (Python)
        /        |         \
 PostgreSQL   Redis +     Gemini / Google
 + pgvector   Celery      ADK agents
              workers
```

## Tech stack

| Layer | Technology |
|---|---|
| **Web** | Next.js, React, TypeScript, Tailwind CSS, Radix UI, Zustand, TanStack Query, Zod |
| **Maps & visuals** | Mapbox GL / MapLibre, D3, TopoJSON, Three.js (React Three Fiber), Framer Motion, Recharts |
| **Mobile** | Expo, React Native, Expo Router, Mapbox, Skia, Reanimated |
| **Backend** | FastAPI, SQLAlchemy, Alembic, Pydantic, Celery, Redis |
| **Data** | PostgreSQL with pgvector (semantic search) |
| **AI** | Google Gemini, Google ADK agents, LangChain |
| **Infra** | Docker, Vercel, EAS (Expo Application Services) |

## What this project shows
- **Product thinking:** a differentiated idea (geography as the organising principle) instead of another quiz app
- **Full-stack range:** TypeScript on web and mobile, Python on the backend
- **Applied AI:** agents for question generation, news mapping and performance analysis, not just a chat box
- **Complex UI:** map-driven interaction, a knowledge graph and 3D visuals

## About
Built and operated by [Kashyap Rohan Waghmare](https://github.com/dev-caffeine), Pune, India.
Open to full-time roles and freelance projects. Reach me through [atlanceiq.com](https://www.atlanceiq.com).
