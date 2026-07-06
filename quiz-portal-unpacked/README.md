# Quiz Portal

A full-stack quiz and gaming platform with AI-powered quiz generation. Create quizzes using Claude AI, share them with participants, and track results with a leaderboard.

## Features

### Quiz Module
- **AI-Powered Quiz Generation**: Describe a topic and Claude AI generates MCQ and True/False questions
- **Quiz Management**: Create, edit, and preview quizzes before sharing
- **Live Quiz Mode**: Participants answer questions with configurable timers
- **Results Tracking**: Admin can review all answers and override correctness
- **Leaderboard**: Automatically ranked by score with tie-breaking by response time

### Tambola Module
- **Tambola Game Setup**: Configure custom win conditions (Early Five, Top/Middle/Bottom Line, Full House)
- **Live Tambola Session**: Host draws numbers 1–99, participants play with unique 3×9 tickets
- **Real-time Updates**: Drawn numbers, claims, and verifications broadcast to all players via Socket.io
- **Ticket Generation**: Unique random ticket generation following Tambola rules (5 per row, by column bands)
- **Claim Validation**: Server-side validation of win claims (auto-verified if valid)

### Cross-Module Features
- **Real-time Updates**: Socket.io integration for live quiz and Tambola sessions
- **Responsive UI**: Works on desktop, tablet, and mobile

## Tech Stack

- **Frontend**: React 18 + TypeScript + Vite + Tailwind CSS
- **Backend**: Node.js + Express + TypeScript
- **Database**: SQLite (better-sqlite3)
- **AI**: Anthropic Claude API
- **Real-time**: Socket.io

## Project Structure

```
quiz-portal/
├── backend/           # Express API server
│   ├── src/
│   │   ├── index.ts   # Main server entry point
│   │   ├── db.ts      # Database singleton and queries
│   │   ├── routes/    # API route handlers
│   │   ├── services/  # Business logic (Claude, scoring)
│   │   └── sockets/   # Socket.io handlers
│   └── data/
│       └── quiz.db    # SQLite database (auto-created)
├── frontend/          # React SPA
│   └── src/
│       ├── pages/     # Page components
│       ├── components/# Reusable UI components
│       ├── hooks/     # Custom React hooks
│       └── api/       # API client utilities
└── package.json       # Root workspace
```

## Setup

### Prerequisites

- Node.js v20+
- npm v10+
- An Anthropic API key (free trial available at [console.anthropic.com](https://console.anthropic.com))

### 1. Install Dependencies

```bash
cd quiz-portal
npm install                    # Root: installs concurrently
cd backend && npm install      # Backend dependencies
cd ../frontend && npm install  # Frontend dependencies
```

### 2. Configure Environment

**Backend Configuration** (`backend/.env`):

```env
PORT=3001
ANTHROPIC_API_KEY=sk-ant-YOUR_KEY_HERE
DB_PATH=./data/quiz.db
CORS_ORIGIN=http://localhost:5173
CLAUDE_MODEL=claude-sonnet-4-5
```

Get your API key from [console.anthropic.com](https://console.anthropic.com):
1. Go to Settings → API keys
2. Create a new API key
3. Copy and paste into `backend/.env`

**Frontend Configuration** (`frontend/.env`):

```env
VITE_API_BASE_URL=http://localhost:3001
VITE_SOCKET_URL=http://localhost:3001
```

### 3. Start Development Servers

From the root directory:

```bash
npm run dev
```

This starts:
- **Backend**: http://localhost:3001
- **Frontend**: http://localhost:5173

## Usage

### Create a Quiz

1. Go to http://localhost:5173/admin
2. Click "Create Quiz"
3. Enter a topic (e.g., "Biology: Photosynthesis")
4. Adjust timer (5-120 seconds, default 15)
5. Set question counts (default: 10 MCQ, 5 T/F)
6. Click "Generate Quiz"

Claude will generate questions and save them to the database.

### Preview & Customize

After generation, you can:
- View all questions
- Edit any question's text or options
- Change the correct answer
- Delete questions you don't like
- Click "Generate Public Link" to create a shareable URL

### Share the Quiz

1. After customizing, click "Generate Public Link"
2. Copy the URL shown
3. Share with participants via email, chat, etc.

### Take the Quiz

Participants open the shared link and:
1. Enter their name
2. Answer each question (timer counts down)
3. See results when complete

### Review Results

1. Go to `/admin/results/:quizId`
2. View all participant answers
3. Override any answer by clicking ✓ or ✗ buttons
4. Click "Publish Leaderboard" when done

### View Leaderboard

Automatically available at `/leaderboard/:quizId` after publishing. Shows:
- Rankings with medal icons (🏆 1st, 🥈 2nd, 🥉 3rd)
- Scores (5 points per correct answer)
- Response times for tie-breaking

## Database Schema

The SQLite database auto-initializes with tables for:
- **quizzes**: Quiz metadata
- **questions**: Generated questions with type, options, and correct answer
- **quiz_sessions**: Shareable quiz sessions with unique session codes
- **participants**: User responses linked to sessions
- **answers**: Individual question responses with timing and admin overrides

Database file: `backend/data/quiz.db` (auto-created on first run)

## API Routes

### Quiz Management
- `POST /api/quiz/generate` - Generate quiz with Claude
- `GET /api/quiz/:id` - Fetch quiz with all questions
- `PUT /api/quiz/:id/question/:qid` - Edit a question
- `DELETE /api/quiz/:id/question/:qid` - Delete a question

### Quiz Sessions
- `POST /api/quiz/:id/session` - Create shareable session
- `POST /api/session/:code/join` - User joins quiz
- `POST /api/session/:code/answer` - Submit answer to a question

### Results & Scoring
- `GET /api/results/:id` - Get all participant answers
- `PUT /api/results/answer/:id/override` - Admin override answer correctness
- `POST /api/leaderboard/:id/publish` - Publish leaderboard
- `GET /api/leaderboard/:id` - Get ranked leaderboard

## Pages

| URL | Role | Purpose |
|-----|------|---------|
| `/admin` | Admin | Main dashboard with quiz options |
| `/admin/create-quiz` | Admin | Quiz generation form |
| `/admin/preview/:quizId` | Admin | Edit questions & generate share link |
| `/admin/results/:quizId` | Admin | Review answers & override scores |
| `/quiz/:quizId/:sessionCode` | Participant | Live quiz taking interface |
| `/leaderboard/:quizId` | Public | Published leaderboard (public access) |

## Building for Production

```bash
npm run build
```

Outputs:
- `backend/dist/` - Compiled backend (run with `node dist/index.js`)
- `frontend/dist/` - Optimized React bundle (serve with Express static)

## Troubleshooting

### "Quiz not found" or 500 error on generation
- Check that `ANTHROPIC_API_KEY` in `backend/.env` is valid
- Verify you have credits/quota on [console.anthropic.com](https://console.anthropic.com)

### Port already in use
- Change `PORT` in `backend/.env` (default 3173)
- Change Vite port: update `vite.config.ts` server.port (default 5173)

### Database locked
- Ensure only one backend instance is running
- Restart the backend if you see "database is locked"

### CORS errors
- Verify `CORS_ORIGIN` in `backend/.env` matches your frontend URL
- For development: `http://localhost:5173`

## Performance Tips

- Quiz generation takes 5-10 seconds (depends on Claude API)
- Use `claude-sonnet-4-5` for fast, cost-effective generation
- Use `claude-opus-4-5` for more detailed questions (slower)
- Leaderboard auto-refreshes every 30 seconds

## Future Enhancements

- [ ] Admin authentication & multi-user support
- [ ] Question image support
- [ ] Scheduled quizzes with open/close times
- [ ] Email notifications for participants
- [ ] Quiz templates & saved drafts
- [ ] Analytics dashboard
- [ ] Tambola ticket PDF download
- [ ] Multiple concurrent games per host
