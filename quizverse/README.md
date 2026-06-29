# 🧠 QuizVerse

A modern, responsive General Knowledge Quiz Web Application.

## Features
- 20+ quiz categories (Science, History, Geography, Sports, Technology, and more)
- 15-second countdown timer per question with colour indicators
- Correct answer celebration animation (burst + flying stars)
- AI-powered question generator (uses Claude API)
- Leaderboard, Dashboard, Achievements
- Dark / Light mode
- Fully responsive (mobile + desktop)
- Admin panel

## How to Run

### Option 1 – Open directly
Just open `index.html` in any modern browser. No server needed.

### Option 2 – Local server (recommended)
```bash
# Python 3
python -m http.server 3000

# Node.js (npx)
npx serve .
```
Then visit http://localhost:3000

## AI Question Generator
The Admin → AI Generator tab calls the Anthropic Claude API.
The API key is handled by the platform when hosted on Claude.ai.
For standalone hosting, add your key to the fetch headers in `index.html`:
```
"x-api-key": "YOUR_ANTHROPIC_API_KEY"
```

## File Structure
```
quizverse/
├── index.html       ← Main application (self-contained)
├── README.md        ← This file
├── css/             ← (for future split-out stylesheets)
├── js/              ← (for future split-out scripts)
└── assets/          ← (for future images/icons)
```

## Tech Stack
- HTML5, CSS3, JavaScript (ES6+)
- No frameworks or build tools required
- Anthropic Claude API (for AI question generation)

## License
MIT — free to use and modify.
