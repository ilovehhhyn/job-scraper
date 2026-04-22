# Job Hunter Agent v2 — Comprehensive Build Plan
### Three-Track Architecture: PM · AI Engineer/Research · Quant Research/Trading

> Autonomous 2027 internship discovery and application agent.
> Scrapes LinkedIn + GitHub job lists, scores roles against three separate candidate profiles,
> generates tailored cover letters per track, edits the LaTeX resume with JD-specific keywords,
> and applies automatically or routes to a human-in-the-loop checkpoint queue.

---

## Table of Contents

1. [System Overview](#1-system-overview)
2. [Repository Structure](#2-repository-structure)
3. [Track Definitions](#3-track-definitions)
4. [Data Models & Database Schema](#4-data-models--database-schema)
5. [Module Specifications](#5-module-specifications)
   - 5.1 [Scrapers](#51-scrapers)
   - 5.2 [Track Classifier](#52-track-classifier-keyword-matching)
   - 5.3 [Resume LaTeX Editor](#53-resume-latex-editor)
   - 5.4 [Scorer & Cover Letter Generator](#54-scorer--cover-letter-generator)
   - 5.5 [Applicator](#55-applicator)
   - 5.6 [Scheduler / Orchestrator](#56-scheduler--orchestrator)
   - 5.7 [Dashboard API](#57-dashboard-api)
   - 5.8 [Dashboard Frontend](#58-dashboard-frontend)
6. [Per-Track Configuration Schema](#6-per-track-configuration-schema)
7. [Per-Track Prompt Engineering](#7-per-track-prompt-engineering)
8. [Resume LaTeX Editing Spec](#8-resume-latex-editing-spec)
9. [Candidate Profile Reference](#9-candidate-profile-reference)
10. [Environment Variables](#10-environment-variables)
11. [Dependencies](#11-dependencies)
12. [Testing Plan](#12-testing-plan)
13. [Deployment](#13-deployment)
14. [Known Hard Problems & Mitigations](#14-known-hard-problems--mitigations)
15. [Build Order](#15-build-order)

---

## 1. System Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                     Scheduler (APScheduler)                         │
│         runs full pipeline every N hours per track                  │
└────────────┬────────────────────────────────────────────────────────┘
             │
     ┌───────▼────────┐
     │   Scrapers      │   LinkedIn + GitHub markdown job lists
     │  (shared layer) │   Dedup across all three tracks
     └───────┬─────────┘
             │ raw Job objects (status='new', track=null)
             ▼
     ┌───────────────────┐
     │  Track Classifier  │   local keyword match: role title + JD snippet
     │  (no API call)    │   A job can match multiple tracks (stored separately)
     └───────┬───────────┘
             │ track assigned
             ▼
     ┌───────────────────────────────────────────────────────────┐
     │                  Per-Track Pipeline                        │
     │                                                           │
     │  ┌──────────┐  ┌──────────────┐  ┌──────────────────┐   │
     │  │    PM     │  │ AI Eng/Res   │  │  Quant Res/Trade │   │
     │  │  track    │  │   track      │  │     track        │   │
     │  └────┬──────┘  └──────┬───────┘  └────────┬─────────┘   │
     │       │                │                    │              │
     │       └────────────────┴────────────────────┘              │
     │                        │                                   │
     │              ┌─────────▼──────────┐                       │
     │              │  Scorer + CL Gen    │  Claude API           │
     │              │  (track-specific    │  system prompt +      │
     │              │   system prompts)   │  resume variant       │
     │              └─────────┬──────────┘                       │
     │                        │                                   │
     │              ┌─────────▼──────────┐                       │
     │              │  Resume LaTeX Editor│  edits .tex keywords  │
     │              │  (per application)  │  compiles to PDF      │
     │              └─────────┬──────────┘                       │
     │                        │                                   │
     │              ┌─────────▼──────────┐                       │
     │              │    Tier Router      │                       │
     │              │  auto/checkpoint/   │                       │
     │              │  skip               │                       │
     │              └─────────┬──────────┘                       │
     └────────────────────────┼──────────────────────────────────┘
                              │
                    ┌─────────▼──────────┐
                    │     Applicator      │
                    │  email / Playwright │
                    │  / checkpoint queue │
                    └─────────┬──────────┘
                              │
                    ┌─────────▼──────────┐
                    │  Dashboard (Next.js) │
                    │  queue / pipeline /  │
                    │  sources / settings  │
                    └─────────────────────┘
```

**Core design principles:**
- Scrapers are **shared** — they run once and feed all three tracks.
- Everything downstream is **track-scoped** — scorer prompts, cover letter voice, resume variant, thresholds.
- A single job can exist in multiple tracks (e.g. a "Quant ML Research" role may match both AI Research and Quant tracks), stored as separate `TrackApplication` rows.
- All per-track config lives in `config/tracks/{track_name}.yaml`; global config in `config/global.yaml`.
- Resume LaTeX source lives in `resumes/src/`; compiled PDFs are generated per-application with targeted keyword edits.

---

## 2. Repository Structure

```
job-agent/
├── README.md
├── Makefile
│
├── config/
│   ├── global.yaml                  # sweep interval, shared sources, global excludes
│   └── tracks/
│       ├── pm.yaml                  # PM track config
│       ├── ai.yaml                  # AI Engineer / AI Research track config
│       └── quant.yaml               # Quant Research / Trading track config
│
├── resumes/
│   ├── src/
│   │   ├── base.tex                 # master LaTeX resume (all content, all sections)
│   │   ├── pm_base.tex              # PM-flavored base (reordered sections, PM bullets)
│   │   ├── ai_base.tex              # AI-flavored base (research-forward, ML skills prominent)
│   │   └── quant_base.tex           # Quant-flavored base (trading, math, RL/optimization)
│   ├── compiled/                    # gitignored — auto-generated per-application PDFs
│   │   └── {job_id}_{track}.pdf
│   └── cover_letters/               # gitignored — auto-generated per-application
│       └── {job_id}_{track}.txt
│
├── candidate/
│   ├── profile.json                 # structured profile (see §9)
│   └── writing_samples/
│       ├── pm_cover_sample.txt      # example PM cover letter in Helen's voice
│       ├── ai_cover_sample.txt      # example AI cover letter in Helen's voice
│       └── quant_cover_sample.txt   # example quant cover letter in Helen's voice
│
├── agent/
│   ├── __init__.py
│   ├── db.py
│   ├── models.py
│   ├── config_loader.py
│   │
│   ├── scrapers/
│   │   ├── __init__.py
│   │   ├── base.py
│   │   ├── linkedin.py
│   │   └── github_lists.py
│   │
│   ├── classifier.py               # track classification via local keyword matching (no API)
│   ├── resume_editor.py            # LaTeX keyword injection + PDF compilation
│   ├── scorer.py                   # per-track scoring + cover letter generation
│   ├── applicator.py               # email / Playwright / checkpoint
│   ├── scheduler.py                # orchestration
│   │
│   └── utils/
│       ├── claude_client.py
│       ├── gmail.py
│       └── dedup.py
│
├── api/
│   ├── __init__.py
│   └── server.py                   # Flask REST API
│
├── dashboard/                      # Next.js frontend
│   ├── package.json
│   ├── next.config.js
│   ├── app/
│   │   ├── layout.tsx
│   │   ├── queue/page.tsx
│   │   ├── pipeline/page.tsx
│   │   ├── sources/page.tsx
│   │   └── settings/page.tsx
│   ├── components/
│   │   ├── JobCard.tsx
│   │   ├── TrackBadge.tsx
│   │   ├── CoverLetterEditor.tsx
│   │   ├── ResumePreview.tsx        # renders the compiled PDF inline
│   │   ├── StatusBadge.tsx
│   │   └── StatCard.tsx
│   └── lib/
│       └── api.ts
│
├── scripts/
│   ├── seed_profile.py             # interactive: builds candidate/profile.json
│   ├── run_sweep.py
│   ├── compile_resume.py           # standalone: compile a specific track resume
│   └── migrate_db.py
│
├── tests/
│   ├── test_scrapers.py
│   ├── test_classifier.py
│   ├── test_scorer.py
│   ├── test_resume_editor.py
│   ├── test_applicator.py
│   └── fixtures/
│       ├── sample_jd_pm.txt
│       ├── sample_jd_ai.txt
│       ├── sample_jd_quant.txt
│       └── sample_github_list.md
│
├── requirements.txt
└── .env
```

---

## 3. Track Definitions

Each track has a distinct identity, resume, voice, and scoring criteria.

### Track 1: Product Manager (`pm`)

**Target roles:** Product Manager Intern, Associate PM Intern, Technical PM Intern, Product Intern

**Candidate angle for this track:**
Helen presents as a technical PM with product sense — built PrincetonCourses (TigerApps), led PM work at Dedalus Labs, conducted user research, ran PSV grant committee evaluations (startup due diligence). The resume for this track leads with product experience and de-emphasizes raw research depth.

**Key experiences to surface:**
- TigerApps PM (PrincetonCourses) — product roadmap, user research, feature prioritization
- Dedalus Labs PM assessment — ICP analysis, funnel analysis, onboarding mockup
- PSV Grant Committee — evaluating startups (Rexari, Etienne Lane), market research, GTM analysis
- Memories.ai — architected MemoryBench (product thinking + technical execution)
- Personal projects: RankMyWater (Next.js + Firebase), helen's world portfolio site

**Cover letter voice:** Product-oriented, user-empathy-forward, data-informed but not deeply mathematical. References metrics, user interviews, product decisions.

---

### Track 2: AI Engineer / AI Research (`ai`)

**Target roles:** AI Research Intern, ML Research Intern, AI Engineer Intern, Research Scientist Intern, Applied ML Intern, NLP Intern, Research Engineer Intern

**Candidate angle for this track:**
Helen presents as a researcher-engineer at the intersection of RL theory and systems. Two active research labs, strong ML coursework, and practical deployment experience (MemoryBench). The resume for this track leads with research and ML experience.

**Key experiences to surface:**
- Griffiths Lab — hindsight credit assignment, off-policy H-DICE, credit-aware exploration, advantage-conditioned hindsight model
- Allen-Blanchette Lab — equivariance in higher-order GNNs, MARL in robotics, graph neural networks
- Memories.ai — MemoryBench: benchmarking framework for large memory models (NarrativeQA, Mem0, MemGPT, MemOS, M3Agent)
- COS435/ECE433 — RL coursework: value iteration, SARSA, Q-learning, GAE, PPO, TRPO, RLHF
- ORF307 — optimization: LP, duality, KKT, CVXPY
- GitHub: `ilovehhhyn`

**Cover letter voice:** Research-precise, cites specific methods and papers, shows genuine intellectual curiosity. References the lab's or team's specific work.

---

### Track 3: Quantitative Research / Trading (`quant`)

**Target roles:** Quantitative Research Intern, Quant Trader Intern, Quantitative Analyst Intern, Algorithmic Trading Intern, Quant Developer Intern, Systematic Trading Intern

**Candidate angle for this track:**
Helen presents as a quant with both theoretical depth (RL, optimization, probability) and hands-on trading system experience. The resume for this track leads with quant experience and mathematical skills.

**Key experiences to surface:**
- Derivatives China Capital — mid-frequency alpha generation (upcoming role)
- Paragon Global Investments — Markowitz mean-variance optimization, expanding-window statistics, RL-based dynamic rebalancing
- UChicago Trading Competition 2026 — built `bot_v5.py`: Avellaneda-Stoikov quoting, ETF arb, options market-making, VPIN adverse selection defense, FEDSPEAK sentiment, CPI z-score signals, delta hedging, C-accelerated execution
- Multimodal AI internship — quantitative/ML work
- COS435 — RL theory (Bellman, policy gradient, credit assignment)
- ORF307 — LP geometry, duality, KKT, LQ control
- COS445 — game theory: auction theory, zero-sum games, information cascades

**Cover letter voice:** Sharp, quantitative, shows both theoretical grounding and practical system-building. References specific strategies, models, or mathematical frameworks.

---

## 4. Data Models & Database Schema

### 4.1 SQLite Schema

```sql
-- jobs: one raw job per discovered posting (shared across tracks)
CREATE TABLE IF NOT EXISTS jobs (
    id            INTEGER PRIMARY KEY AUTOINCREMENT,
    hash          TEXT UNIQUE NOT NULL,
    source        TEXT NOT NULL,           -- 'linkedin' | 'github_pittcsc' | 'github_other'
    company       TEXT NOT NULL,
    role          TEXT NOT NULL,
    location      TEXT,
    url           TEXT,
    description   TEXT,
    deadline      TEXT,
    discovered_at TEXT NOT NULL DEFAULT (datetime('now'))
);

-- track_applications: one row per (job, track) pair
-- A job appearing in two tracks creates two rows here
CREATE TABLE IF NOT EXISTS track_applications (
    id              INTEGER PRIMARY KEY AUTOINCREMENT,
    job_id          INTEGER NOT NULL REFERENCES jobs(id),
    track           TEXT NOT NULL,         -- 'pm' | 'ai' | 'quant'
    match_score     REAL,
    tier            TEXT,                  -- 'auto' | 'checkpoint' | 'skip'
    status          TEXT NOT NULL DEFAULT 'new',
    -- 'new'|'scored'|'resume_edited'|'queued'|'applying'|'applied'|'skipped'|'error'
    scored_at       TEXT,
    applied_at      TEXT,
    UNIQUE(job_id, track)
);

-- cover_letters: one per track_application
CREATE TABLE IF NOT EXISTS cover_letters (
    id                    INTEGER PRIMARY KEY AUTOINCREMENT,
    track_application_id  INTEGER NOT NULL REFERENCES track_applications(id),
    draft                 TEXT NOT NULL,
    edited                TEXT,
    created_at            TEXT NOT NULL DEFAULT (datetime('now')),
    updated_at            TEXT NOT NULL DEFAULT (datetime('now'))
);

-- resume_edits: tracks what LaTeX changes were made per application
CREATE TABLE IF NOT EXISTS resume_edits (
    id                    INTEGER PRIMARY KEY AUTOINCREMENT,
    track_application_id  INTEGER NOT NULL REFERENCES track_applications(id),
    base_tex_file         TEXT NOT NULL,   -- e.g. 'resumes/src/quant_base.tex'
    edited_tex_content    TEXT NOT NULL,   -- full edited .tex source
    compiled_pdf_path     TEXT,            -- path to compiled PDF
    keywords_injected     TEXT,            -- JSON array of injected keywords
    compiled_at           TEXT
);

-- applications: submission state
CREATE TABLE IF NOT EXISTS applications (
    id                    INTEGER PRIMARY KEY AUTOINCREMENT,
    track_application_id  INTEGER NOT NULL REFERENCES track_applications(id),
    method                TEXT NOT NULL,   -- 'email' | 'playwright' | 'manual'
    status                TEXT NOT NULL DEFAULT 'pending',
    submitted_at          TEXT,
    error_message         TEXT,
    notes                 TEXT
);

-- scrape_runs: audit log
CREATE TABLE IF NOT EXISTS scrape_runs (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    source      TEXT NOT NULL,
    started_at  TEXT NOT NULL,
    finished_at TEXT,
    jobs_found  INTEGER DEFAULT 0,
    jobs_new    INTEGER DEFAULT 0,
    error       TEXT
);

-- settings: runtime config overrides from dashboard
CREATE TABLE IF NOT EXISTS settings (
    key        TEXT PRIMARY KEY,
    value      TEXT NOT NULL,
    updated_at TEXT NOT NULL DEFAULT (datetime('now'))
);
```

### 4.2 Pydantic Models (`agent/models.py`)

```python
from pydantic import BaseModel
from typing import Optional, Literal
from enum import Enum

Track = Literal["pm", "ai", "quant"]
Tier = Literal["auto", "checkpoint", "skip"]
AppStatus = Literal["new","scored","resume_edited","queued",
                    "applying","applied","skipped","error"]

class Job(BaseModel):
    hash: str
    source: str
    company: str
    role: str
    location: Optional[str]
    url: Optional[str]
    description: Optional[str]
    deadline: Optional[str]

class TrackApplication(BaseModel):
    job_id: int
    track: Track
    match_score: Optional[float] = None
    tier: Optional[Tier] = None
    status: AppStatus = "new"

class CoverLetter(BaseModel):
    track_application_id: int
    draft: str
    edited: Optional[str] = None

class ResumeEdit(BaseModel):
    track_application_id: int
    base_tex_file: str
    edited_tex_content: str
    compiled_pdf_path: Optional[str] = None
    keywords_injected: list[str] = []

class ScoreResult(BaseModel):
    match_score: float               # 0.0–1.0
    match_reasons: list[str]         # 3–5 specific reasons
    red_flags: list[str]             # 0–3 items
    tier: Tier
    cover_letter_draft: str          # 280–340 words
    resume_keywords: list[str]       # 5–10 keywords/phrases to inject into resume
    resume_bullets_to_emphasize: list[str]  # existing bullet points to move up
```

---

## 5. Module Specifications

### 5.1 Scrapers (`agent/scrapers/`)

Scrapers are **track-agnostic** — they run once and produce raw `Job` objects. Track assignment happens downstream in the keyword classifier.

#### `base.py` — AbstractScraper

```python
class AbstractScraper(ABC):
    source_name: str

    def scrape(self) -> list[Job]: ...
    
    def dedup_hash(self, company: str, role: str, location: str) -> str:
        """sha256 of normalized(company) + normalized(role) + normalized(location)"""
        ...

    def normalize(self, s: str) -> str:
        """lowercase, strip punctuation, resolve abbreviations:
           SWE → software engineer, ML → machine learning, PM → product manager,
           quant → quantitative, etc."""
        ...
```

#### `linkedin.py` — LinkedIn Scraper

Uses Proxycurl API (preferred) or LinkedIn's public RSS job search feed (free fallback). Does **not** use `linkedin-jobs-scraper` — that library is unreliable as of 2025 due to LinkedIn's anti-bot measures.

**Proxycurl (primary):**
```python
# GET https://nubela.co/proxycurl/api/v2/linkedin/company/job
# Headers: Authorization: Bearer {PROXYCURL_API_KEY}
# Params: keyword, location, type=INTERNSHIP
# Returns structured JSON — no HTML parsing required
```

**RSS fallback (if PROXYCURL_API_KEY not set):**
```python
# URL pattern: https://www.linkedin.com/jobs/search/?keywords={query}&f_TPR=r604800&f_E=1&format=rss
# f_TPR=r604800 → last 7 days; f_E=1 → internship experience level
# Parse with feedparser; extract title, company, location, link
# Fetch full JD from link (best-effort, 10s timeout)
```

**Queries pulled from ALL three track configs** and deduplicated:

```python
def build_query_list(all_track_configs: list[dict]) -> list[str]:
    """Union of all search_queries across pm, ai, and quant configs."""
    queries = set()
    for tc in all_track_configs:
        queries.update(tc["linkedin"]["search_queries"])
    return list(queries)
```

**Per-query behavior:**
1. Search with date posted = last 7 days, experience level = internship
2. Collect: company, role, location, url, posted_date
3. Fetch full JD from detail page (best-effort, 10s timeout)
4. Dedup via hash; skip if already in DB
5. Sleep 2–4s (random jitter) between requests

**Error handling:** Exponential backoff on 429/5xx (max 5 retries). Partial results on failure. Log to `scrape_runs`.

#### `github_lists.py` — GitHub Markdown List Scraper

Fetches markdown from configured GitHub repos via the GitHub REST API. Parses all markdown tables in the document.

**Repos (from `global.yaml`):**
```yaml
github_sources:
  - repo: "pittcsc/Summer2027-Internships"
    file: "README.md"
  - repo: "SimplifyJobs/Summer2025-Internships"
    file: "README.md"
  - repo: "ouckah/Summer2025-Internships"
    file: "README.md"
```

**Table parsing requirements:**
- Detect column headers dynamically (repos differ slightly)
- Normalize: Company, Role/Position/Title, Location/Locations, Application Link/Apply/Link, Date Posted, Notes/Status
- Skip rows where link is `🔒`, `N/A`, or Notes contains "closed" / "no longer accepting"
- Extract URL from markdown link syntax `[text](url)`
- Handle multi-location cells (split on `,` or `/`)
- Handle `↳` continuation rows (same company as previous row)

**Caching:** Cache raw markdown keyed on `{repo}:{sha}` from the GitHub API response. Re-fetch only when SHA changes.

---

### 5.2 Track Classifier — Keyword Matching (`agent/classifier.py`)

For each new job, determines which track(s) it belongs to using **local keyword matching against the role title only** — no API call required. Fast, free, and runs inline during the pipeline.

```python
def classify_job(job: Job, all_track_configs: dict) -> list[Track]:
    """
    Match job.role (lowercased) against role_keywords from each track config.
    Returns a list of matched tracks. A job can match multiple tracks.
    Jobs matching zero tracks are logged and skipped (no track_applications created).
    """
    title = job.role.lower()
    matched = []
    for track, config in all_track_configs.items():
        if any(kw.lower() in title for kw in config["role_keywords"]):
            matched.append(track)
    return matched
```

**Post-classification:**
- For each matched track, insert a `TrackApplication` row with `status='new'`
- If zero tracks match, log the job title and move on — the job stays in the `jobs` table but no `track_applications` are created
- Classification is deterministic; re-running the classifier on the same job hash is a no-op (DB unique constraint prevents duplicate rows)

**Ambiguous titles:** If the role title is vague (e.g. "Research Intern", "Quantitative Intern") and the JD is available, the classifier also runs keywords against the first 500 characters of `job.description` as a tiebreaker. This catches cases where the title alone is insufficient.

```python
def classify_job(job: Job, all_track_configs: dict) -> list[Track]:
    title = job.role.lower()
    description_snippet = (job.description or "")[:500].lower()
    matched = []
    for track, config in all_track_configs.items():
        keywords = [kw.lower() for kw in config["role_keywords"]]
        title_match = any(kw in title for kw in keywords)
        desc_match = any(kw in description_snippet for kw in keywords)
        if title_match or desc_match:
            matched.append(track)
    return matched
```

---

### 5.3 Resume LaTeX Editor (`agent/resume_editor.py`)

For each `TrackApplication` that passes scoring (tier ≠ skip), the agent:
1. Reads the track-specific base `.tex` file
2. Calls Claude with the JD + current `.tex` → gets targeted keyword edits
3. Applies edits to produce a per-application `.tex` file
4. Compiles to PDF using `latexmk` or `pdflatex`
5. Saves both `.tex` and `.pdf` to `resumes/compiled/`

#### 5.3.1 LaTeX Edit Types

The agent performs three types of edits to the resume — all conservative, never adding false experience:

**Type 1: Keyword injection in existing bullets**
Replace a generic term with a more JD-aligned term where both are accurate.
Example: "built evaluation framework" → "built benchmarking framework for memory retrieval" (if JD mentions retrieval)

**Type 2: Bullet reordering within a section**
Move the most JD-relevant bullet to the first position within an experience block.
Never add, remove, or fabricate bullets.

**Type 3: Skills section reordering**
Move the most relevant skill categories to the top of the skills list.
Example: if JD emphasizes C++, move C/C++ to the front of the languages list.

**What the editor NEVER does:**
- Add experience that isn't in the base `.tex`
- Change dates, company names, or role titles
- Remove any bullet entirely
- Change GPAs, graduation year, or university

#### 5.3.2 Claude Call Structure

```python
async def generate_resume_edits(
    track: Track,
    jd: str,
    base_tex: str,
    score_result: ScoreResult
) -> ResumeEditInstructions:
    """
    Returns structured edit instructions (not the edited .tex directly).
    Apply instructions programmatically to avoid Claude mangling LaTeX syntax.
    """
```

**System prompt:**

```
You are a resume editor for a Princeton sophomore (Class of 2028) applying for {track_label} internships.
You will receive their LaTeX resume source and a job description.
Your job is to suggest targeted, truthful edits that improve keyword alignment.

CONSTRAINTS:
- NEVER add experience that does not exist in the resume
- NEVER change company names, role titles, dates, or GPA
- NEVER remove bullets
- ONLY suggest: (a) synonym substitution within existing bullets, (b) bullet reordering within a block, (c) skill reordering
- Maximum 5 edits total per resume
- Every suggested edit must be directly supported by something already in the resume

JD-RELEVANT KEYWORDS TO PRIORITIZE:
{score_result.resume_keywords}

OUTPUT FORMAT — respond ONLY with valid JSON:
{
  "edits": [
    {
      "type": "keyword_substitution",
      "location": "Griffiths Lab bullet 2",
      "original": "per-step advantage signals",
      "replacement": "per-step advantage estimation for credit assignment"
    },
    {
      "type": "bullet_reorder",
      "location": "Memories.ai experience",
      "move_to_top": "Architected MemoryBench..."
    },
    {
      "type": "skill_reorder",
      "category": "Languages",
      "new_order": ["Python", "C/C++", "Java", "R", "SQL"]
    }
  ]
}
```

#### 5.3.3 Applying Edits Programmatically

```python
def apply_edits(base_tex: str, edits: list[dict]) -> str:
    """
    Apply each edit to the LaTeX source using simple string replacement.
    For keyword_substitution: find `original` string, replace with `replacement`
    For bullet_reorder: find the relevant \item block, reorder \item lines
    For skill_reorder: find the relevant section, reorder comma-separated entries
    Return the modified .tex source.
    """
```

#### 5.3.4 PDF Compilation

```python
def compile_pdf(tex_content: str, output_path: str) -> bool:
    """
    1. Write tex_content to a temp .tex file
    2. Run: latexmk -pdf -interaction=nonstopmode -output-directory={tmpdir} {tmpfile}
       (requires latexmk + texlive installed)
    3. Copy output PDF to output_path
    4. Clean up temp files
    5. Return True on success, False on compile error (log stderr)
    """
```

**Fallback if LaTeX not installed:** Skip compilation, set `compiled_pdf_path = None`, flag in dashboard as "PDF not compiled — apply with base resume." The cover letter and application still proceed; user is warned.

---

### 5.4 Scorer & Cover Letter Generator (`agent/scorer.py`)

For each `TrackApplication` with `status='new'`, runs a track-specific Claude call.

```python
async def score_track_application(
    job: Job,
    track: Track,
    track_config: dict,
    profile: CandidateProfile,
    base_tex: str            # the track's base resume .tex (for resume context)
) -> ScoreResult:
```

**One Claude call per (job, track) pair.** Returns: match_score, tier, match_reasons, red_flags, cover_letter_draft, resume_keywords, resume_bullets_to_emphasize.

**System prompt varies by track** — see §7 for full per-track prompts.

**Batching:** Up to 5 concurrent Claude calls via `asyncio.gather` + semaphore.

**Tier override logic** (applied after Claude's response):

```python
def apply_tier_overrides(result: ScoreResult, job: Job, track: Track, track_config: dict) -> ScoreResult:
    # Force checkpoint for always-checkpoint companies (per track — lists differ)
    if any(co.lower() in job.company.lower()
           for co in track_config.get("always_checkpoint_companies", [])):
        result.tier = "checkpoint"

    # Force skip for exclude keywords in JD
    if job.description:
        jd_lower = job.description.lower()
        if any(kw.lower() in jd_lower for kw in track_config.get("exclude_keywords", [])):
            result.tier = "skip"

    # Enforce score thresholds
    if result.match_score >= track_config["checkpoint_threshold"]:
        if result.tier == "auto":
            result.tier = "checkpoint"
    elif result.match_score < track_config["auto_apply_threshold"]:
        if result.tier != "checkpoint":
            result.tier = "skip"

    return result
```

---

### 5.5 Applicator (`agent/applicator.py`)

Operates on `TrackApplication` objects, using the track-specific compiled PDF and cover letter. Two supported submission paths:

```python
async def apply(track_app: TrackApplication, job: Job, cover_letter: str, resume_pdf_path: str):
    """
    Detect application method from job.url:
      - mailto: → apply_email()
      - all other URLs → open_checkpoint_browser() for manual submission

    The agent never auto-fills or auto-submits ATS portal forms. All non-email
    applications route through the checkpoint queue. The dashboard surfaces the
    pre-written cover letter and compiled PDF so the user can copy-paste and submit.
    """
```

**Email application (`apply_email`):**
Used when the job URL is a `mailto:` link or when `application_method = 'email'` is detected from the JD. Composes and sends via Gmail OAuth2 with the compiled PDF as attachment. Can auto-submit for `auto` tier jobs.

**All ATS portals (Workday, Greenhouse, Lever, and everything else):**
Opens the job URL in the default browser via `open_checkpoint_browser()`. The agent does not attempt to fill ATS forms — they are too varied and fragile to automate reliably. The dashboard card shows the pre-written cover letter and compiled PDF (with keywords highlighted) so the user can copy-paste and submit manually. Status is set to `queued`; user marks as `applied` from the dashboard after submitting.

**Checkpoint approval flow:**
1. Write job to `checkpoint_pending.json`; send desktop notification: "Checkpoint: {company} — {role} ({track})"
2. Dashboard `/queue` card shows cover letter editor, compiled PDF preview, and a direct link to the job URL
3. User edits cover letter if needed, opens the job URL, pastes and submits manually
4. User clicks **Mark as Applied** in the dashboard
5. `POST /api/track-applications/:id/approve` → marks `status='applied'`

---

### 5.6 Scheduler / Orchestrator (`agent/scheduler.py`)

```python
async def run_pipeline():
    log.info("Starting sweep")

    # 1. Scrape (shared, track-agnostic)
    all_jobs = []
    for scraper_cls in [LinkedInScraper, GitHubListScraper]:
        jobs = await asyncio.to_thread(scraper_cls(global_config).scrape)
        all_jobs.extend(jobs)
    new_jobs = db.insert_new_jobs(all_jobs)
    log.info(f"{len(new_jobs)} new jobs discovered")

    # 2. Classify into tracks (local keyword matching — no API call)
    for job in new_jobs:
        matched_tracks = classifier.classify_job(job, all_track_configs)
        for track in matched_tracks:
            db.create_track_application(job.id, track)   # status='new'

    # 3. Score + generate cover letters per track application
    pending = db.get_track_applications(status="new")
    score_tasks = [
        score_track_application(
            job=db.get_job(ta.job_id),
            track=ta.track,
            track_config=load_track_config(ta.track),
            profile=profile,
            base_tex=read_base_tex(ta.track)
        )
        for ta in pending
    ]
    results = await asyncio.gather(*score_tasks)

    # 4. Edit resumes + compile PDFs for non-skip applications
    for ta, result in zip(pending, results):
        db.save_score_result(ta.id, result)
        if result.tier != "skip":
            edited_tex = resume_editor.generate_and_apply_edits(
                track=ta.track,
                jd=db.get_job(ta.job_id).description,
                result=result
            )
            pdf_path = resume_editor.compile_pdf(edited_tex, ta.id, ta.track)
            db.save_resume_edit(ta.id, edited_tex, pdf_path, result.resume_keywords)
            db.update_track_application_status(ta.id, "resume_edited")

    # 5. Route by tier
    for ta in db.get_track_applications(status="resume_edited"):
        if ta.tier == "skip":
            db.update_track_application_status(ta.id, "skipped")
        elif ta.tier == "auto":
            db.update_track_application_status(ta.id, "applying")
            await applicator.apply(ta, db.get_job(ta.job_id),
                                   db.get_cover_letter(ta.id).draft,
                                   db.get_resume_pdf_path(ta.id))
        elif ta.tier == "checkpoint":
            db.update_track_application_status(ta.id, "queued")
            notify_checkpoint(ta, db.get_job(ta.job_id))
```

---

### 5.7 Dashboard API (`api/server.py`)

Flask REST API. CORS enabled for `localhost:3000`.

```
GET  /api/stats
     → { discovered, queued_by_track: {pm, ai, quant}, applied, interviews, today }

GET  /api/track-applications?track=quant&status=queued&sort=match_score&limit=20
     → { applications: [TrackApplication + Job + CoverLetter + ResumeEdit], total }

GET  /api/track-applications/:id
     → TrackApplication + Job + CoverLetter + ResumeEdit + Application history

PATCH /api/track-applications/:id/cover-letter
      body: { edited: string }
      → saves edited cover letter

GET  /api/track-applications/:id/resume-pdf
     → serves the compiled PDF file (for inline preview)

POST /api/track-applications/:id/approve
     body: { cover_letter?: string }
     → triggers applicator.approve_checkpoint()
     → returns { status: "submitted" | "error", message }

POST /api/track-applications/:id/skip
     → marks skipped

GET  /api/sources
     → scraper health + last run stats

GET  /api/settings
     → global config + all three track configs (sanitized)

PATCH /api/settings
      body: { scope: "global"|"pm"|"ai"|"quant", key: string, value: any }

POST /api/sweep
     → triggers run_pipeline()
     → returns { run_id, started_at }
```

---

### 5.8 Dashboard Frontend (`dashboard/`)

**Stack:** Next.js 14 (App Router), TypeScript, Tailwind CSS.

**`/queue` — Checkpoint Review Queue**

Three tab groups at the top: **PM** | **AI Research** | **Quant** — each shows only that track's queue. Color-coded track badges: PM = purple, AI = teal, Quant = amber.

Each job card shows:
- Company + role + location + source badge + track badge
- Match score bar (color: green ≥ 85%, yellow 72–85%, red < 72%)
- Expandable cover letter editor (textarea with char count, diff vs draft)
- Resume preview section: shows the compiled PDF inline (using `<iframe>` pointing to `/api/track-applications/:id/resume-pdf`) with a "view full PDF" link
- Keywords injected (pill list showing what was added)
- Two actions: **Submit** and **Skip**

**`/pipeline` — All Applications**

Table with columns: track badge, role, company, source, status, match score, applied date.
Filterable by track and by status. Click row → detail modal.

**`/sources` — Scraper Health**

Card per source with last run timestamp, jobs found, new jobs, error state. "Run sweep now" button.

**`/settings` — Per-Track Configuration**

Tab switcher: Global | PM | AI | Quant. Each tab shows:
- Checkpoint threshold slider
- Auto-apply threshold slider
- Always-checkpoint companies (tag input)
- Role keywords (tag input)
- Location filters (tag input)
- Exclude keywords (tag input)
- LinkedIn search queries (editable list)

**`ResumePreview.tsx`**

```typescript
// Renders the per-application compiled PDF inline
// Falls back to "PDF not compiled" warning with link to base resume
interface ResumePreviewProps {
  trackApplicationId: number;
  keywordsInjected: string[];
}
```

---

## 6. Per-Track Configuration Schema

### `config/global.yaml`

```yaml
sweep_interval_hours: 6

github_sources:
  - repo: "pittcsc/Summer2027-Internships"
    file: "README.md"
  - repo: "SimplifyJobs/Summer2025-Internships"
    file: "README.md"
  - repo: "ouckah/Summer2025-Internships"
    file: "README.md"

# Global excludes — applied before track scoring
global_exclude_keywords:
  - "PhD only"
  - "PhD students only"
  - "full-time only"
  - "no internship"

global_exclude_locations:
  - "India"
  - "China"

claude_max_concurrent: 5
scraper_delay_seconds: [2, 4]
resume_pdf_fallback_path: "./resumes/src/base_compiled.pdf"
```

### `config/tracks/pm.yaml`

```yaml
track: pm
label: "Product Manager"
base_tex: "resumes/src/pm_base.tex"

checkpoint_threshold: 0.80
auto_apply_threshold: 0.65

always_checkpoint_companies:
  - "Stripe"
  - "Figma"
  - "Notion"
  - "Linear"
  - "Anthropic"
  - "OpenAI"
  - "Scale AI"
  - "Ramp"
  - "Brex"
  - "Airtable"
  - "Vercel"
  - "Coda"

role_keywords:
  - "product manager"
  - "associate product manager"
  - "APM"
  - "technical product manager"
  - "TPM"
  - "product intern"
  - "product management intern"
  - "growth product"

exclude_keywords:
  - "5+ years"
  - "senior PM"
  - "director of product"

target_locations:
  - "United States"
  - "Remote"
  - "New York"
  - "San Francisco"
  - "Seattle"

linkedin:
  search_queries:
    - "product manager intern 2027"
    - "associate product manager intern 2027"
    - "APM intern 2027"
    - "technical product manager intern 2027"
    - "product intern 2027 tech"
  max_results_per_query: 40
```

### `config/tracks/ai.yaml`

```yaml
track: ai
label: "AI Engineer / AI Research"
base_tex: "resumes/src/ai_base.tex"

checkpoint_threshold: 0.85
auto_apply_threshold: 0.70

always_checkpoint_companies:
  - "Google DeepMind"
  - "Anthropic"
  - "OpenAI"
  - "Meta FAIR"
  - "Microsoft Research"
  - "Apple MLR"
  - "DeepSeek"
  - "Cohere"
  - "Mistral"
  - "Hugging Face"
  - "Allen Institute for AI"
  - "Waymo"
  - "Scale AI"

role_keywords:
  - "machine learning research"
  - "ML research intern"
  - "AI research intern"
  - "research scientist intern"
  - "AI engineer intern"
  - "applied ML intern"
  - "NLP intern"
  - "research engineer intern"
  - "deep learning intern"
  - "reinforcement learning intern"
  - "multiagent systems"
  - "graph neural network"

exclude_keywords:
  - "PhD required"
  - "PhD students only"
  - "computer vision only"  # only exclude if Helen hasn't done CV work

target_locations:
  - "United States"
  - "Remote"
  - "United Kingdom"
  - "New York"
  - "San Francisco"
  - "Seattle"
  - "Boston"

linkedin:
  search_queries:
    - "machine learning research intern 2027"
    - "AI research intern 2027"
    - "research scientist intern 2027"
    - "reinforcement learning intern 2027"
    - "AI engineer intern 2027"
    - "NLP research intern 2027"
  max_results_per_query: 50
```

### `config/tracks/quant.yaml`

```yaml
track: quant
label: "Quantitative Research / Trading"
base_tex: "resumes/src/quant_base.tex"

checkpoint_threshold: 0.85
auto_apply_threshold: 0.72

always_checkpoint_companies:
  - "Jane Street"
  - "Citadel"
  - "Citadel Securities"
  - "DE Shaw"
  - "Jump Trading"
  - "HRT"
  - "Two Sigma"
  - "Virtu"
  - "IMC"
  - "Susquehanna"
  - "Optiver"
  - "Akuna Capital"
  - "Five Rings"
  - "Millennium"
  - "Point72"
  - "DRW"
  - "Tower Research"

role_keywords:
  - "quantitative research"
  - "quant research intern"
  - "quant trader intern"
  - "quantitative analyst"
  - "algorithmic trading intern"
  - "systematic trading"
  - "quant developer"
  - "trading research intern"
  - "quantitative finance intern"
  - "alpha research"

exclude_keywords:
  - "actuarial"
  - "insurance"
  - "risk management only"

target_locations:
  - "United States"
  - "United Kingdom"
  - "Singapore"
  - "Hong Kong"
  - "New York"
  - "Chicago"

linkedin:
  search_queries:
    - "quantitative research intern 2027"
    - "quant trader intern 2027"
    - "algorithmic trading intern 2027"
    - "quantitative analyst intern 2027"
    - "trading intern 2027 finance"
  max_results_per_query: 50
```

---

## 7. Per-Track Prompt Engineering

Each track has a unique system prompt for the scorer. The `{...}` placeholders are filled at runtime from `candidate/profile.json`.

---

### 7.1 PM Track System Prompt

```
You are evaluating an internship application for {name}, a sophomore (Class of 2028) at Princeton
University studying Computer Science with minors in Statistics & ML and Optimization.

CANDIDATE PM PROFILE:
- TigerApps PM (PrincetonCourses): led product roadmap, user research, feature prioritization for
  Princeton's most-used course planning tool
- Dedalus Labs (YC S25) PM assessment: ICP analysis, funnel analysis, interactive onboarding mockup
- Princeton Student Ventures grant committee: evaluated 10+ startups (Rexari, Etienne Lane),
  conducted market sizing (TAM/SAM/SOM), GTM analysis, competitor research
- Memories.ai: architected MemoryBench — defined requirements, scoped evaluation metrics,
  shipped open-source benchmarking framework
- Technical depth: CS, systems programming, ML — can work directly with engineering teams
- Creative projects: RankMyWater (Next.js + Firebase), personal portfolio site, poetry generator

PM SCORING RUBRIC (weights):
- Product sense fit (35%): Does the role match Helen's product experience level and domain?
- Technical fit (25%): Does the company value technical PMs? Can Helen's CS depth help?
- Domain fit (20%): Consumer, B2B SaaS, fintech, developer tools, AI products — all strong fits
- Company stage/type (20%): Early-stage startups and growth-stage tech companies preferred

COVER LETTER STYLE FOR PM TRACK:
- Open with a specific product observation about the company (a UX friction point, a market gap,
  a recent product decision that caught attention)
- Reference 1-2 specific PM experiences with concrete outcomes (user research, metrics, decisions made)
- Show product thinking, not just execution
- Do NOT open with "I am excited to apply" or "I am passionate about"
- Tone: thoughtful, user-empathy-forward, slightly informal — like a PM writing a product brief

[remainder of output format spec — see §4.2 ScoreResult schema]
```

---

### 7.2 AI Research Track System Prompt

```
You are evaluating an internship application for {name}, a sophomore (Class of 2028) at Princeton
University studying Computer Science with minors in Statistics & ML and Optimization.

CANDIDATE AI/ML RESEARCH PROFILE:
- Griffiths Lab (Princeton): hindsight credit assignment in RL — training models conditioned on
  per-step advantage U_t; uncertainty-guided exploration toward causally ambiguous states;
  connects H-DICE, MALLOC, delight/Kondo gate literature. Written research proposals on
  off-policy H-DICE and credit-aware exploration.
- Allen-Blanchette Lab (Princeton): equivariance in higher-order GNNs for multi-agent RL
  in robotics; surveyed SLAM/MARL simulation environments (Habitat-Sim, iGibson, VMAS)
- Memories.ai: architected MemoryBench — benchmarking framework for large memory models
  (NarrativeQA dataset, adapters for Mem0, MemGPT, MemOS, M3Agent); evaluation metrics
  covering retrieval accuracy, update/delete correctness, latency, consistency
- COS435/ECE433 (RL): value iteration, SARSA, Q-learning, GAE, PPO, TRPO, RLHF
- ORF307 (Optimization): LP geometry, duality, KKT, CVXPY, LQ control
- UChicago Trading Competition: built MARL-adjacent multi-agent trading bot
- GitHub: ilovehhhyn

AI SCORING RUBRIC (weights):
- Research alignment (40%): Does the team's research overlap with RL, credit assignment, MARL,
  GNNs, memory systems, or adjacent areas?
- Technical depth required (30%): Can Helen's coursework + research credibly match the JD?
- Engineering component (15%): Helen can implement, not just theorize (MemoryBench, bot_v5)
- Lab/team prestige & learning (15%): Is this a strong research environment?

COVER LETTER STYLE FOR AI TRACK:
- Open by naming a specific paper, system, or research direction from the lab/team that
  connects to Helen's current research
- Reference specific technical work: H-DICE, advantage conditioning, GNN equivariance — by name
- Show that Helen understands the research at a depth beyond "I'm interested in AI"
- Tone: precise, intellectually engaged, peer-to-peer (writing to researchers, not recruiters)
- Do NOT use vague phrases like "I am passionate about AI" or "transformative technology"

[output format spec]
```

---

### 7.3 Quant Track System Prompt

```
You are evaluating an internship application for {name}, a sophomore (Class of 2028) at Princeton
University studying Computer Science with minors in Statistics & ML and Optimization.

CANDIDATE QUANT PROFILE:
- Derivatives China Capital (upcoming): mid-frequency alpha generation
- Paragon Global Investments: Markowitz mean-variance optimization, expanding-window
  covariance estimation, RL-based dynamic rebalancing research
- UChicago Trading Competition 2026: built algorithmic trading bot (bot_v5.py) with:
  * Avellaneda-Stoikov market-making (spread optimization)
  * ETF creation/redemption arbitrage
  * Put-call parity arbitrage
  * VPIN-based adverse selection defense
  * FEDSPEAK sentiment signal + CPI z-score signal
  * Delta hedging
  * C-accelerated execution layer (bot_v5_c.py)
  * Parameter tuning via Nelder-Mead optimization + synthetic simulation
- COS435/ECE433: RL — Bellman equations, policy gradient, credit assignment
- ORF307: LP geometry, duality, KKT conditions, LQ control (Boeing 747 case)
- COS445: game theory — auction theory, zero-sum games, information cascades, voting theory
- Math: probability theory, statistics, linear algebra, optimization
- Languages: Python (primary), C/C++ (performance-critical), R, SQL

QUANT SCORING RUBRIC (weights):
- Strategy/signal fit (35%): Does the firm's focus (HFT, stat arb, options MM, macro, etc.)
  match Helen's demonstrated experience?
- Math/CS depth (30%): LP, KKT, Bellman, Avellaneda-Stoikov — does the JD require this level?
- Implementation ability (20%): Helen can build systems, not just model (C-accelerated bot)
- Firm prestige & desk fit (15%): Is this a serious quant shop with strong training?

COVER LETTER STYLE FOR QUANT TRACK:
- Open by referencing the firm's known strategy or a specific mathematical/trading concept
  relevant to their approach (e.g. "Optiver's options market-making" or "Jane Street's
  approach to ETF arbitrage")
- Reference specific technical work: Avellaneda-Stoikov, VPIN, delta hedging, Markowitz — by name
- Show both theoretical grounding AND practical system-building
- Tone: sharp, mathematical, confident — like a quant writing a strategy memo, not a cover letter
- Do NOT use phrases like "I am passionate about finance" or "I have always been interested in markets"

[output format spec]
```

---

## 8. Resume LaTeX Editing Spec

### 8.1 Base Resume Structure

Each track has its own base `.tex` file. These are **pre-written by Helen** (not generated by the agent). The agent only makes targeted edits to these bases. They differ in:

- **Section order:** PM leads with product experience; AI leads with research; Quant leads with quant experience + skills
- **Bullet selection:** Each base already contains the most relevant bullets for that track (manually curated by Helen)
- **Skills section:** Pre-sorted by relevance for that track

The master `base.tex` contains ALL content. Track bases are derived from it.

### 8.2 LaTeX Section Markers

Add comment markers to each `.tex` file so the editor can locate sections reliably:

```latex
% ==SECTION: EXPERIENCE ==
\section{Experience}

% ==BLOCK: Griffiths Lab ==
\resumeSubheading{Griffiths Lab}{Princeton, NJ}{Undergraduate Researcher}{Jan 2025 -- Present}
\resumeItemListStart
    \resumeItem{Developed hindsight model conditioned on per-step advantage...}  % ==BULLET:1==
    \resumeItem{Designed credit-aware exploration strategy...}                    % ==BULLET:2==
\resumeItemListEnd
% ==END BLOCK==

% ==SECTION: SKILLS ==
\section{Technical Skills}
% ==SKILLS: Languages ==
\textbf{Languages}{: Python, C/C++, Java, R, SQL, LaTeX}
% ==SKILLS: Frameworks ==
\textbf{ML/AI}{: PyTorch, scikit-learn, NumPy, CVXPY, Gymnasium}
```

The editor uses these markers to locate and modify content without regex-based guessing.

### 8.3 Keyword Injection Safety Rules

1. Only inject keywords that appear verbatim or near-verbatim in the JD
2. Only inject into bullets where the new phrasing is still factually accurate
3. Maximum character increase per bullet: 30 characters (prevents over-stuffing)
4. If no safe injection point exists, skip that keyword
5. Log all injections to `resume_edits.keywords_injected`

---

## 9. Candidate Profile Reference

`candidate/profile.json` — pre-populated based on Helen's background. The `seed_profile.py` script builds this interactively and can be re-run to update.

```json
{
  "name": "Helen Hui",
  "email": "",
  "phone": "",
  "linkedin": "https://www.linkedin.com/in/helen-hui-7125b929b/",
  "github": "https://github.com/ilovehhhyn",
  "website": "https://ilovehhhyn.github.io/helenhui/",
  "university": "Princeton University",
  "graduation_year": 2028,
  "class_year": "Sophomore",
  "majors": ["Computer Science"],
  "minors": ["Statistics & Machine Learning", "Optimization & Quantitative Decision Science"],

  "research": [
    {
      "lab": "Griffiths Lab",
      "advisor": "Prof. Griffiths",
      "dates": "Jan 2025 – Present",
      "topic": "Hindsight credit assignment in RL",
      "details": [
        "Training hindsight model conditioned on per-step advantage U_t",
        "Uncertainty-guided exploration toward causally ambiguous states",
        "Credit-aware gradient filtering",
        "Connects H-DICE, MALLOC, delight/Kondo gate literature",
        "Written proposals: off-policy H-DICE, credit-aware exploration"
      ]
    },
    {
      "lab": "Allen-Blanchette Lab",
      "advisor": "Prof. Allen-Blanchette",
      "dates": "2025 – Present",
      "topic": "Equivariance in higher-order GNNs for MARL in robotics",
      "details": [
        "Higher-order graph neural networks with geometric equivariance",
        "Multi-agent reinforcement learning in robotic settings",
        "Surveyed SLAM/MARL sim environments: Habitat-Sim, iGibson, VMAS"
      ]
    }
  ],

  "experiences": [
    {
      "company": "Derivatives China Capital",
      "role": "Quantitative Research Intern",
      "dates": "Summer 2026 (upcoming)",
      "track": "quant",
      "bullets": ["Mid-frequency alpha generation"]
    },
    {
      "company": "Paragon Global Investments",
      "role": "Quantitative Research",
      "dates": "2025",
      "track": "quant",
      "bullets": [
        "Markowitz mean-variance portfolio optimization",
        "Expanding-window covariance estimation and rolling statistics",
        "Researching RL-based dynamic rebalancing"
      ]
    },
    {
      "company": "Memories.ai",
      "role": "Research Intern",
      "dates": "2024–2025",
      "track": "ai",
      "bullets": [
        "Architected MemoryBench: open-source benchmarking framework for large memory models",
        "NarrativeQA dataset; adapters for Mem0, MemGPT, MemOS, M3Agent",
        "Evaluation metrics: retrieval accuracy, update/delete correctness, latency, consistency"
      ]
    },
    {
      "company": "TigerApps (PrincetonCourses)",
      "role": "Product Manager",
      "dates": "2024 – Present",
      "track": "pm",
      "bullets": [
        "PM for PrincetonCourses, Princeton's primary course planning platform",
        "Led product roadmap, user research, feature prioritization"
      ]
    },
    {
      "company": "Princeton Student Ventures",
      "role": "Grant Committee Member",
      "dates": "2024 – Present",
      "track": "pm",
      "bullets": [
        "Evaluated 10+ startups for grant funding",
        "Market sizing, GTM analysis, competitor research",
        "Prepared presentation scripts for Rexari, Etienne Lane"
      ]
    }
  ],

  "competitions": [
    {
      "name": "UChicago Trading Competition 2026",
      "role": "Competitor",
      "details": [
        "Built bot_v5.py: Avellaneda-Stoikov market-making, ETF arb, options MM",
        "VPIN adverse selection defense, FEDSPEAK sentiment, CPI z-score signals",
        "Delta hedging, C-accelerated execution layer",
        "Parameter tuning: Nelder-Mead + synthetic simulation"
      ]
    }
  ],

  "courses": {
    "cs": ["COS316 (Distributed Systems)", "COS435/ECE433 (RL)", "COS217 (Systems)", "COS445 (Game Theory)"],
    "math_stats": ["ORF307 (Linear Programming)", "Probability Theory", "Statistics"],
    "ml": ["COS435 (RL — PPO, TRPO, RLHF, GAE)", "Linear regression, CNNs, gradient descent"]
  },

  "skills": {
    "languages": ["Python", "C/C++", "Java", "R", "SQL", "LaTeX", "ARM64 Assembly"],
    "ml_frameworks": ["PyTorch", "scikit-learn", "NumPy", "CVXPY", "Gymnasium"],
    "tools": ["Git", "Next.js", "Firebase", "Playwright", "Supabase"],
    "concepts": ["Reinforcement Learning", "Graph Neural Networks", "Market Making",
                  "Portfolio Optimization", "Linear Programming", "Game Theory"]
  },

  "projects": [
    {
      "name": "RankMyWater",
      "description": "Personal water fountain rating website",
      "tech": ["Next.js", "Firebase"]
    },
    {
      "name": "MemoryBench",
      "description": "Open-source benchmarking framework for large memory models",
      "tech": ["Python", "NarrativeQA", "Mem0", "MemGPT"]
    },
    {
      "name": "helen's world",
      "description": "Personal portfolio site with drawings gallery",
      "tech": ["GitHub Pages", "HTML/CSS"]
    }
  ]
}
```

---

## 10. Environment Variables

```bash
# Claude API
ANTHROPIC_API_KEY=sk-ant-...

# Gmail OAuth2
GMAIL_CLIENT_ID=...
GMAIL_CLIENT_SECRET=...
GMAIL_REFRESH_TOKEN=...
GMAIL_SEND_FROM=helen@...

# GitHub (higher rate limits)
GITHUB_TOKEN=ghp_...

# App
SECRET_KEY=random-secret-for-flask
DATABASE_URL=sqlite:///./job_agent.db
DASHBOARD_PORT=3000
API_PORT=5001

# LaTeX
LATEXMK_PATH=/usr/bin/latexmk   # or wherever latexmk is installed
```

---

## 11. Dependencies

### Python (`requirements.txt`)

```
anthropic>=0.28.0
pydantic>=2.0
python-dotenv>=1.0
PyYAML>=6.0
aiohttp>=3.9

# Database
sqlalchemy>=2.0
aiosqlite>=0.19

# Scraping
beautifulsoup4>=4.12
requests>=2.31
feedparser>=6.0          # LinkedIn RSS feed fallback
# Note: linkedin-jobs-scraper is NOT used — unreliable as of 2025
# Primary LinkedIn source: Proxycurl API (set PROXYCURL_API_KEY in .env)
# Fallback: LinkedIn RSS feed via feedparser

# Scheduling
APScheduler>=3.10

# Gmail
google-auth>=2.29
google-auth-oauthlib>=1.2
google-api-python-client>=2.126

# API
flask>=3.0
flask-cors>=4.0

# Utilities
plyer>=2.1
tenacity>=8.2
structlog>=24.1
rich>=13.7
```

### Node.js (`dashboard/package.json`)

```json
{
  "dependencies": {
    "next": "^14.0.0",
    "react": "^18.0.0",
    "react-dom": "^18.0.0",
    "typescript": "^5.0.0",
    "tailwindcss": "^3.4.0",
    "swr": "^2.2.0",
    "@types/node": "^20.0.0",
    "@types/react": "^18.0.0"
  }
}
```

### System Dependencies

- `latexmk` + `texlive-full` (or MacTeX on macOS) — for PDF compilation

---

## 12. Testing Plan

### Unit Tests

**`test_scrapers.py`**
- Parse pittcsc-style markdown table → correct row count, correct URL extraction, 🔒 rows excluded
- Dedup hash is stable across equivalent inputs with different formatting

**`test_classifier.py`**
- "Quant ML Research Intern" at Two Sigma → tracks = ["ai", "quant"]
- "Product Manager Intern" at Stripe → tracks = ["pm"]
- "Data Analyst" at insurance company → tracks = []
- "AI Engineer" at Anthropic → tracks = ["ai"]

**`test_scorer.py`**
- Valid Claude JSON response → ScoreResult parses correctly for each track
- Tier override: always-checkpoint company (Jane Street, score 0.5) → tier = "checkpoint"
- Tier override: exclude keyword in JD → tier = "skip"
- Cover letter length: assert 280–340 words

**`test_resume_editor.py`**
- Keyword substitution applies correctly to marked section
- Bullet reorder moves correct bullet to position 1
- Skills reorder changes order within section
- Editor never adds content longer than base + 30 chars per bullet
- PDF compilation produces a valid file (file size > 0, ends in `%%EOF`)

**`test_applicator.py`**
- `apply_email` sends correctly structured email with PDF attachment via Gmail OAuth2
- `open_checkpoint_browser` writes to `checkpoint_pending.json` and triggers desktop notification
- `mailto:` URL → routes to `apply_email()`
- Non-mailto URL → routes to `open_checkpoint_browser()`

### Integration Test

- `test_full_pipeline_dry_run`: mocked scrapers (10 jobs), mocked Claude → assert correct DB state transitions across all three tracks, correct tier assignments, correct resume edit records created

### Manual Test Checklist

- [ ] `python scripts/seed_profile.py` produces valid `candidate/profile.json`
- [ ] GitHub scraper returns > 0 jobs, including multi-track jobs
- [ ] Classifier correctly assigns a sample "ML Trading" JD to both ai + quant tracks
- [ ] Scorer produces a cover letter with no forbidden phrases for each track
- [ ] Resume editor produces a valid `.tex` diff and compiles a PDF successfully
- [ ] Dashboard `/queue` shows jobs grouped by track tab
- [ ] PDF preview loads inline for a checkpoint job
- [ ] Approving a checkpoint from the dashboard marks it as applied and removes it from the queue

---

## 13. Deployment

### Local (default)

```bash
# First-time setup
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env              # fill in secrets
python scripts/seed_profile.py    # build candidate/profile.json
python scripts/migrate_db.py      # initialize DB

# Provide your LaTeX resume files
# Place: resumes/src/pm_base.tex, ai_base.tex, quant_base.tex

# Run
make dev
# Starts: Flask API :5001, Next.js :3000, scheduler in background
```

### Makefile

```makefile
dev:
	python -m agent.scheduler &
	cd api && flask run --port 5001 &
	cd dashboard && npm run dev

sweep:
	python scripts/run_sweep.py

test:
	pytest tests/ -v

migrate:
	python scripts/migrate_db.py

seed:
	python scripts/seed_profile.py

compile-resume:
	python scripts/compile_resume.py --track $(TRACK)
```

---

## 14. Known Hard Problems & Mitigations

**LinkedIn bot detection** — Use Proxycurl API (primary, requires `PROXYCURL_API_KEY`) or LinkedIn's public RSS feed as a free fallback (`f_TPR=r604800&f_E=1` for last 7 days, internship level). Do not use `linkedin-jobs-scraper` — unreliable as of 2025. RSS: randomize delays (2–4s jitter) between feed fetches.

**ATS portal submissions** — The agent opens the job URL in the browser and presents the cover letter + PDF in the dashboard for copy-paste. No form auto-fill is attempted. This is intentional — ATS portals (Workday, Greenhouse, Lever, iCIMS) are too varied and fragile to automate reliably without significant ongoing maintenance.

**GitHub 2027 lists not yet published** — Fall back to 2026 lists, filter by future deadlines. The scraper checks SHA-based cache and picks up the 2027 list automatically when it appears.

**LaTeX compilation failure** — If `latexmk` fails, log stderr, set `compiled_pdf_path = None`, flag in dashboard, proceed with base PDF. Never block the pipeline on a compile failure.

**Multi-track double-application** — The `UNIQUE(job_id, track)` constraint on `track_applications` prevents the same job+track from being processed twice. Different tracks for the same job are intentional and expected.

**Cover letter voice drift** — Claude's cover letter quality degrades without a voice anchor. The `candidate/writing_samples/` directory provides one sample cover letter per track in Helen's actual voice, included in the system prompt as a style reference.

**Resume keyword over-injection** — The 30-char-per-bullet cap and the "5 edits max" limit prevent keyword stuffing. Every injection is logged and shown in the dashboard so Helen can spot problematic edits.

---

## 15. Build Order

Build and test each module in isolation before wiring the pipeline. Recommended sequence:

```
1.  agent/db.py               — schema + CRUD helpers
2.  agent/models.py           — Pydantic models
3.  agent/config_loader.py    — loads global.yaml + all track configs
4.  candidate/profile.json    — run scripts/seed_profile.py
5.  resumes/src/*.tex         — Helen provides base LaTeX files
6.  agent/scrapers/base.py    — AbstractScraper + dedup
7.  agent/scrapers/github_lists.py  — GitHub list parser (easier, no auth)
8.  agent/scrapers/linkedin.py      — LinkedIn scraper (Proxycurl / RSS)
9.  agent/classifier.py       — local keyword-based track classification
10. agent/scorer.py           — per-track scoring + cover letter
11. agent/resume_editor.py    — LaTeX edit + PDF compilation
12. api/server.py             — Flask REST API
13. dashboard/                — Next.js frontend (queue, pipeline, settings)
14. agent/applicator.py       — email apply + checkpoint open + desktop notify
15. agent/scheduler.py        — full pipeline orchestration
```

Test after each step. Do not proceed to step N+1 until step N passes its unit tests.

---

*End of build plan. Provide this document to a coding agent along with:*
- *`candidate/profile.json` (run `scripts/seed_profile.py` interactively)*
- *`resumes/src/pm_base.tex`, `ai_base.tex`, `quant_base.tex` (your LaTeX resume source, split by track)*
- *`candidate/writing_samples/pm_cover_sample.txt`, `ai_cover_sample.txt`, `quant_cover_sample.txt` (one real cover letter per track in your voice)*
- *`config/tracks/pm.yaml`, `ai.yaml`, `quant.yaml` with your actual thresholds and company lists adjusted*
- *`.env` with API keys filled in*
