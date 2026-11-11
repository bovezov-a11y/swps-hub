# SWPS Hub

[![CI](https://github.com/bovezov-a11y/swps-hub/actions/workflows/ci.yml/badge.svg)](https://github.com/bovezov-a11y/swps-hub/actions/workflows/ci.yml)
![Java 25](https://img.shields.io/badge/Java-25-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot 4](https://img.shields.io/badge/Spring_Boot-4-6DB33F?logo=springboot&logoColor=white)
![React 19](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Claude API](https://img.shields.io/badge/AI-Claude_API-D97757)

**A study platform for SWPS University students:** course schedules, an exam calendar, past exams and notes shared
by students, and AI study tools that turn any lecture PDF into a summary, a quiz or a flashcard deck.

> Unofficial student project. Not affiliated with or endorsed by SWPS University.

![Dashboard with upcoming exams, deadlines and courses](docs/screenshots/dashboard.jpg)

## Highlights

- **Full-stack, end to end:** Spring Boot 4 REST API, React 19 + TypeScript client, PostgreSQL with Flyway
  migrations, all running with one `docker compose` command.
- **AI built into the product, not bolted on:** Claude reads uploaded PDFs and returns typed JSON (structured
  outputs) for summaries, quizzes, flashcards and syllabus dates. Each result is generated once and shared by every
  student, with a daily limit per student to keep costs predictable.
- **Privacy by design:** sign-up only with a university email, anonymous uploads and Q&A, GDPR-style versioned
  privacy policy, and staff analytics that withhold any figure based on fewer than 5 students (k-anonymity).
- **Tested against a real database:** 71 backend tests run against PostgreSQL in Testcontainers, 37 frontend tests
  use Vitest and React Testing Library, and GitHub Actions runs lint, type checks, tests and builds on every push.
- **Details that usually get skipped:** weekly classes keep their local time across daylight-saving changes, errors
  follow RFC 9457 problem details, and the calendar syncs to Google, Apple and Outlook through a private `.ics` feed.

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/materials.jpg" alt="Shared past exams and notes for a course"><br><sub><b>Shared materials:</b> past exams and notes, filtered by type and year, sorted by votes</sub></td>
    <td width="50%"><img src="docs/screenshots/ai-summary.jpg" alt="AI summary of a lecture PDF"><br><sub><b>AI summary:</b> key points and key terms from a lecture PDF</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/ai-quiz.jpg" alt="AI practice quiz"><br><sub><b>AI practice quiz</b> generated from the same file</sub></td>
    <td><img src="docs/screenshots/flashcards.jpg" alt="Flashcard study session"><br><sub><b>Flashcards</b> with SM-2 spaced repetition and keyboard shortcuts</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/calendar.jpg" alt="Weekly calendar"><br><sub><b>Calendar:</b> classes, exams and deadlines from every joined course</sub></td>
    <td><img src="docs/screenshots/wellbeing.jpg" alt="Workload and wellbeing page"><br><sub><b>Wellbeing:</b> crunch-week alerts and one-click study plans</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/question.jpg" alt="Anonymous course Q&A"><br><sub><b>Anonymous Q&amp;A</b> with votes and an accepted answer</sub></td>
    <td><img src="docs/screenshots/groups.jpg" alt="Study groups"><br><sub><b>Study groups</b> with a capacity limit per course</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/moderation.jpg" alt="Moderator queue"><br><sub><b>Moderation queue</b> with an audit log</sub></td>
    <td><img src="docs/screenshots/insights-heatmap.jpg" alt="University insights heatmap"><br><sub><b>Staff insights:</b> exam pressure per program, aggregate only</sub></td>
  </tr>
</table>

<p align="center"><img src="docs/screenshots/mobile.jpg" alt="Dashboard on a phone" width="260"><br><sub>Responsive on phones too</sub></p>

## Features

**Courses and calendar**
- Course catalogue organised by program (Psychology, Computer Science, Law…) and year of study, with search across
  every program
- Lectures, classes, labs, exams and deadlines, with weekly repetition
- Weekly personal calendar, a dashboard of what is coming up, and a private `.ics` feed with a resettable secret link

**Shared materials**
- Upload past exams, notes, summaries and assignments (up to 25 MB), tagged with their academic year
- Filter by type and year, sort by most helpful or newest, one upvote per student
- Feed of new materials in your courses

**AI study tools (Claude)**
- Summaries and practice quizzes for shared PDFs, images and text files
- Turn any shared PDF into a flashcard deck
- **Syllabus import:** upload a syllabus and Claude lists its exams, deadlines and grade weights; students check and
  correct them before they go into the course calendar

**Learning and community**
- Flashcards with SM-2 spaced repetition: shared decks, private progress, daily streak
- Anonymous Q&A per course: ask, answer, upvote, accept the best answer
- Study groups per course; only members see who is in a group and where it meets
- Workload page: 16-week heatmap of exams and deadlines, crunch-week alerts, study plans that land in your calendar,
  a focus timer and Polish support lines

**Trust and safety**
- Sign-up limited to `@st.swps.edu.pl` and `@swps.edu.pl` addresses, with one-time email confirmation links
- Anonymous sharing by default; other students only ever see totals
- Anonymous reports, auto-hide after 3 reports, and a moderator queue (hide, restore, delete) with an audit log;
  admins appoint moderators
- University insights for staff: assessment heatmap per program, crunch weeks, courses with no materials,
  unanswered questions. Any figure based on fewer than 5 students is withheld.

## Architecture

```mermaid
flowchart LR
    Browser["React 19 + TypeScript<br/>Vite, TanStack Query, Tailwind"]
    subgraph API["Spring Boot 4 API"]
        Security["Spring Security<br/>JWT"]
        Features["Feature modules<br/>course, event, material, ai,<br/>flashcard, qa, moderation…"]
    end
    DB[("PostgreSQL<br/>Flyway migrations")]
    Files[("File storage<br/>local disk, S3-ready")]
    Claude["Claude API<br/>structured outputs"]
    Mail["SMTP<br/>Mailpit locally"]
    Calendars["Google / Apple / Outlook<br/>calendars"]

    Browser -- "REST / JSON" --> Security --> Features
    Features -- JPA --> DB
    Features --> Files
    Features -- "PDF → typed JSON" --> Claude
    Features -- "confirmation emails" --> Mail
    Calendars -- ".ics feed" --> Features
```

### Design decisions

- **Packages by feature, not by layer.** Each feature (`course`, `event`, `material`, `ai`, `flashcard`, `qa`,
  `moderation`, `insights`…) keeps its controller, service, repository and DTOs together, so a change usually touches
  one folder.
- **AI results are stored, not regenerated.** The first request for a summary, quiz or deck calls Claude; everyone
  after that gets the stored result. A per-student daily limit (20 by default) caps the rest.
- **Structured outputs instead of parsing text.** Claude answers in a JSON schema that maps straight to Java records,
  so there is no fragile string parsing, and syllabus results are shown for review before anything is saved.
- **Storage behind an interface.** Uploads go through a `FileStorage` interface; today it writes to disk, and an S3
  implementation can replace it without touching the rest of the code.
- **Time zones done properly.** Weekly events are expanded in the university's time zone (`Europe/Warsaw`), so a
  10:00 class stays at 10:00 after the clocks change.
- **Consistent errors.** All errors are RFC 9457 problem details, with per-field messages for validation errors.

### Domain model

- **User** – email, password hash, display name, role, calendar feed token
- **Program** – field of study, such as Psychology or Computer Science
- **Course** – a subject in a program and year of study, with code, name, term, lecturer and description; the code is unique within a program
- **Enrollment** – a user joined a course
- **CourseEvent** – lecture / class / lab / exam / deadline with start, end and location
- **Material** – a shared file (past exam, notes, summary…) with its academic year and vote count
- **Question / Answer** – anonymous course Q&A with votes and an accepted answer
- **StudyGroup** – a capacity-limited group in a course, with its members
- **FlashcardDeck / Flashcard / CardProgress** – shared decks; each student's SM-2 schedule per card
- **StudySession** – personal study time planned before an exam
- **Report / ModerationAction** – anonymous reports and the moderation audit log

### API

<details>
<summary>All endpoints (interactive docs: Swagger UI at <code>/swagger-ui.html</code>)</summary>

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/auth/register`, `/api/auth/login` | Create an account or log in; returns a JWT |
| `GET` | `/api/users/me` | Current user |
| `GET` | `/api/programs` | Programs with their course counts |
| `GET` `POST` | `/api/courses` | Search courses (`q`, `program`, `year`, `mine`, `page`) or create one |
| `GET` `PUT` | `/api/courses/{id}` | Course details; edit (author or moderator) |
| `PUT` `DELETE` | `/api/courses/{id}/enrollment` | Join or leave a course |
| `GET` `POST` | `/api/courses/{id}/events` | List or add events (`repeatWeeks` for weekly classes) |
| `DELETE` | `/api/events/{id}` | Delete an event (event author, course author or moderator) |
| `GET` `POST` | `/api/courses/{id}/materials` | List materials (`type`, `year`, `sort`) or upload one (multipart) |
| `GET` | `/api/materials/{id}/file` | Download a material |
| `PUT` `DELETE` | `/api/materials/{id}/vote` | Upvote or remove the upvote |
| `DELETE` | `/api/materials/{id}` | Delete a material (uploader or moderator) |
| `GET` | `/api/materials/feed` | Newest materials in joined courses |
| `GET` | `/api/calendar?from=&to=` | Events from all joined courses |
| `GET` `POST` | `/api/calendar/feed`, `/api/calendar/feed/reset` | Private `.ics` feed link; reset it |
| `GET` | `/api/calendar/feeds/{token}.ics` | The iCalendar feed itself (no login, secret token) |
| `GET` `POST` | `/api/courses/{id}/questions` | List (`filter`, `sort`) or ask questions |
| `GET` `DELETE` | `/api/questions/{id}` | A question with its answers; delete it |
| `POST` | `/api/questions/{id}/answers` | Answer a question |
| `PUT` `DELETE` | `/api/questions/{id}/accepted-answer` | Accept an answer (asker only) |
| `PUT` `DELETE` | `/api/questions/{id}/vote`, `/api/answers/{id}/vote` | Upvote or remove the upvote |
| `GET` `POST` | `/api/courses/{id}/groups` | List or start study groups |
| `PUT` `DELETE` | `/api/groups/{id}/membership` | Join or leave a group |
| `GET` `POST` | `/api/courses/{id}/decks` | List flashcard decks with due counts, or create one |
| `GET` | `/api/decks/{id}/study` | Cards due now, then new ones |
| `POST` | `/api/cards/{id}/reviews` | Grade a card (`AGAIN`, `HARD`, `GOOD`, `EASY`) |
| `POST` | `/api/courses/{id}/ai/syllabus` | Read exams and deadlines from a syllabus file (multipart; nothing is saved) |
| `POST` | `/api/materials/{id}/ai/flashcards` | Turn a material into a flashcard deck with Claude |
| `GET` | `/api/me/learning`, `/api/me/workload` | Flashcard streak; personal workload and crunch weeks |
| `POST` | `/api/me/study-plans` | Plan study sessions before an exam |
| `POST` | `/api/reports` | Report content anonymously |
| `GET` `POST` | `/api/moderation/queue`, `/api/moderation/{type}/{id}/hide` … | Moderator queue and actions (moderators) |
| `GET` `POST` | `/api/admin/moderators` | Appoint or remove moderators (admins) |
| `GET` | `/api/insights` | Aggregate university insights (admins) |

</details>

## Tech stack

| Layer    | Technology |
|----------|------------|
| Backend  | Java 25, Spring Boot 4, Spring Security (JWT), Spring Data JPA, Flyway, springdoc-openapi |
| AI       | Claude (`claude-opus-5-5`) via the Anthropic Java SDK, structured outputs |
| Database | PostgreSQL |
| Storage  | Local disk behind a `FileStorage` interface (swappable for S3) |
| Frontend | React 19, TypeScript, Vite, TanStack Query, React Router, Tailwind CSS |
| Testing  | JUnit 5, Testcontainers, Vitest, React Testing Library |
| DevOps   | Docker Compose, GitHub Actions, nginx |

## Project structure

```
backend/            Spring Boot API, one package per feature
frontend/           React + TypeScript client
compose.yaml        Local stack (PostgreSQL, Mailpit, API, client)
scripts/demo-video  Playwright scripts that record the demo video and take the screenshots
docs/screenshots/   Images used in this README
.github/workflows/  CI pipeline
```

## Getting started

Requirements: Docker, plus Java 25 and Node.js 24 for local development.

### Run everything with Docker

```bash
docker compose --profile app up --build
```

Open http://localhost:3000. Emails the app sends (such as confirmation links) land in Mailpit at http://localhost:8025.

### Local development

```bash
# Terminal 1 – API on :8080 (starts PostgreSQL from compose.yaml automatically)
cd backend && ./mvnw spring-boot:run

# Terminal 2 – client on :5173 with hot reload
cd frontend && npm install && npm run dev
```

API documentation (Swagger UI): http://localhost:8080/swagger-ui.html

### Configuration

| Variable | Default | Purpose |
|----------|---------|---------|
| `JWT_SECRET` | random per start | Base64 key (at least 256 bits) that signs login tokens. **Required in production**; create one with `openssl rand -base64 32`. |
| `STORAGE_DIR` | `./data/uploads` | Where uploaded materials are stored. |
| `ANTHROPIC_API_KEY` | unset | Turns on AI summaries, quizzes and flashcards. Without it the AI buttons are hidden. |
| `ADMIN_EMAILS` | unset | Comma-separated emails that get the admin role when they sign in. Admins appoint moderators in the app. |
| `SHOW_UPLOADER_NAMES` | `false` | Show other students who shared each file. Off keeps sharing anonymous. |
| `PUBLIC_URL` | `http://localhost:5173` | Base URL of the web app, used in email links. |
| `MAIL_HOST`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD`, `MAIL_FROM` | local Mailpit | SMTP server for confirmation emails. |
| `SPRING_DATASOURCE_URL`, `_USERNAME`, `_PASSWORD` | local Docker database | PostgreSQL connection. |

### Updating the privacy policy

The policy text lives in [`frontend/src/content/privacy-policy.ts`](frontend/src/content/privacy-policy.ts). To change it, edit the text, raise its `version` and `lastUpdated`, and set the same version in `app.privacy.policy-version` in `backend/src/main/resources/application.yml`. Every account stores the version it accepted.

### Tests

```bash
cd backend && ./mvnw verify   # integration tests against a real PostgreSQL (Testcontainers)
cd frontend && npm test       # Vitest + React Testing Library
```

### Demo video and screenshots

`scripts/demo-video` records a narrated walkthrough of every feature with Playwright, on an isolated copy of the app (port 3100, its own database) filled with made-up students and data. The AI scenes use sample results stored by the seed script, so no API key is needed.

```bash
docker compose --profile app build              # images the demo stack runs
cd scripts/demo-video && npm install && npx playwright install chromium
./reset.sh && node record.mjs                    # writes out/swps-hub-demo.mp4
./reset.sh && node screenshots.mjs && node brief.mjs   # writes out/SWPS-Hub-project-overview.pdf
```

## Roadmap

- Public deployment with monitoring and error tracking
- S3-compatible object storage for uploads
- Email reminders before exams and deadlines
- Polish / English UI and PWA support
