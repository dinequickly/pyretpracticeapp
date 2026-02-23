# Pyret Midterm Coach

An AI-enabled learning platform to help students prepare for a Pyret midterm, focused on the exact 8 question types in your sample exam.

## What it includes

- Concept roadmap for all 8 exam topics
- Practice question generator (easy/medium/hard)
- Answer workspace for Pyret code
- AI coach feedback endpoint:
  - Uses OpenAI if `OPENAI_API_KEY` is set
  - Falls back to a built-in local tutor if no key is set
- Mock midterm generator (8 questions, one per topic)
- Progress tracking in browser localStorage

## Run locally

```bash
npm install
npm start
```

Open: `http://localhost:3000`

## Optional: enable OpenAI feedback

1. Copy `.env.example` values into your shell environment.
2. Set `OPENAI_API_KEY`.
3. (Optional) set `OPENAI_MODEL`.

Example:

```bash
export OPENAI_API_KEY="..."
export OPENAI_MODEL="gpt-4o-mini"
npm start
```

If no key is configured, the app still works with local rubric-based feedback.

## Tech

- Node.js + Express backend
- Vanilla HTML/CSS/JS frontend

## Notes

- The platform emphasizes Pyret exam habits: explicit syntax, boundary testing, and exact table-function usage.
- Scores are estimates to guide revision, not official marks.
# pyretpracticeapp
