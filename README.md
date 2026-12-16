# SAYS News Pulse

**SAYS News Pulse** is a live Malaysian newsroom curation workspace that aggregates breaking news and trending discussions from the past 24 hours across **English (`EN`)**, **Bahasa Melayu (`BM`)**, **Chinese (`ZH`)**, and **Tamil (`TA`)** sources into one unified, English-first editorial wire.

---

## Key Features

- **Unified 24-Hour Malaysian Editorial Wire (`All News`)**:
  - Pulls live dispatches across rotating feed waves covering **Google Trends Malaysia**, **Google News MY** (`EN`, `BM`, `ZH`, `TA`), **Malay Mail**, **Free Malaysia Today (FMT)**, **SoyaCincau**, **Amanz**, **Malaysiakini ZH**, **Makkal Osai**, **Astro Ulagam**, **Threads Malaysia** buzz, and Malaysian Reddit communities (`r/Malaysia`, `r/Malaysianow`, `r/Malaysians`, `r/KualaLumpur`, `r/ExpatInMalaysia`, `r/Malaysianfood`).
  - Supports **endless scrolling** plus a **5-minute auto-refresh** (`Auto 5m` / `Auto Off` with countdown and tab-visibility catch-up) and manual **Refresh**.
- **Automatic English Translation & AI Briefings**:
  - Non-English headlines, snippets, and clustered source titles (`BM`, `ZH`, `Tamil`) are automatically translated into English so editors can scan every story at a glance.
  - When `GEMINI_API_KEY` is configured, the backend uses Gemini (`@google/genai`) to produce crisp English headlines, 1-sentence previews, and 3-bullet editorial summaries.
  - Without a Gemini API key, the server seamlessly falls back to keyless translation providers.
- **Cross-Language Story Clustering**:
  - Automatically groups duplicate reports of the same developing event—even across `EN`, `BM`, `ZH`, and `TA` outlets—into a single clustered card (`+N sources`) with Malaysian entity/alias normalization and a full outlet breakdown inside the summary pane.
- **"Heating Up" Velocity Detection**:
  - Surfaces fast-moving stories with a **Heating Up** badge and velocity explanation when stories cross multiple languages, gain rapid multi-outlet pickup, surge on Google Trends Malaysia, spike on Malaysian Reddit (`replies/hr`, comments, upvotes), or trend on Threads.
  - Includes a **Heating Up Only** filter toggle.
- **Language, Beat & Keyword Filtering**:
  - Filter by **Language** (`All`, `EN`, `BM`, `ZH`, `Tamil`), **Beat** (`All Beats`, `Travel`, `Tech`, `Economy`, `Entertainment`, `Crime`, `Politics`, `Reddit`), and **Keyword Search** across the live Malaysian wire.
- **Split-Pane Editorial Workspace & Claim Queue (`Claimed Stories`)**:
  - Desktop split-pane master-detail view pairs the scrollable wire on the left with a sticky **Story Summary** reading pane on the right (switching to dedicated views on mobile/tablet).
  - Inspect original-language headlines, MYT timestamps, and excerpts via **Inspect Excerpt**, link out to live source articles, copy formatted **Google Chat pitches** (`Copy Pitch for Google Chat`), and claim/unclaim stories with writer initials persisted in `localStorage`.

---

## Project Structure

```text
├── server.ts                         # Express server, live RSS/Trends/Reddit aggregator, translation & Gemini enrichment, /api/news
├── src/
│   ├── App.tsx                       # App state, split-pane workspace, auto-refresh, filtering & claim persistence
│   ├── components/
│   │   ├── Header.tsx                # Top navigation bar (All News / Claimed Stories)
│   │   ├── NewsFeedView.tsx          # Editorial wire feed, language/beat/search/velocity filters & endless scroll
│   │   ├── StorySummaryView.tsx      # 3-bullet English summary, clustered outlets, source links & pitch/claim actions
│   │   ├── ClaimedStoriesView.tsx    # Active writer claims queue & Google Chat pitch copying
│   │   ├── OriginalSourceModal.tsx   # Original dispatch excerpt & citation modal
│   │   ├── ClaimStoryModal.tsx       # Writer name/initials claim dialog
│   │   ├── HeatingUpBadge.tsx        # Velocity indicator badge & tooltip
│   │   ├── LangTag.tsx               # Source language tag
│   │   ├── WriterBadge.tsx           # Assigned writer badge
│   │   ├── Toast.tsx                 # Transient status notifications
│   │   └── ErrorBoundary.tsx         # Top-level React error boundary
│   ├── types/
│   │   └── story.ts                  # Shared Story, ClusterSource, LanguageFilter, BeatFilter & ViewMode types
│   └── utils/
│       ├── storyClustering.ts        # Cross-language event deduplication & Malaysian alias matching
│       ├── storyVelocity.ts          # Heating-up velocity scoring & reason generation
│       └── googleChatPitch.ts        # Google Chat pitch formatting & clipboard helpers
└── index.html
```

---

## Running Locally

### 1. Install dependencies
```bash
npm install
```

### 2. Optional: Configure environment variables
Copy `.env.example` to `.env` if you want Gemini AI to generate enhanced English headlines, previews, and 3-bullet summaries:
```bash
cp .env.example .env
```
Set `GEMINI_API_KEY` inside `.env`. *(Without a key, the app still fetches live Malaysian feeds and translates non-English stories automatically.)*

### 3. Start the development server
```bash
npm run dev
```
Open `http://localhost:3000` in your browser.

### 4. Type-check, build, and run in production
```bash
npm run lint
npm run build
NODE_ENV=production npm start
```

---

## API Endpoint

- **`POST /api/news`**: Returns a paginated, clustered batch of English-normalized Malaysian stories from the last 24 hours.
  - **Request body**: `{ lang?: "All" | "EN" | "BM" | "ZH" | "TA", beat?: BeatFilter, query?: string, page?: number, excludeHeadlines?: string[] }`
  - **Response**: `{ stories: Story[], page: number, hasMore: boolean, fetchedAt: string }`

---

## Tech Stack

- **Frontend**: React 19, TypeScript, Tailwind CSS v4, Lucide Icons, Motion
- **Backend**: Node.js, Express (`server.ts`), Vite middleware (dev), `@google/genai` (optional enrichment)

