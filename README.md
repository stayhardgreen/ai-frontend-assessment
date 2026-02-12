# AI Prompt App (Frontend Engineer Technical Assessment)

A lightweight AI-integrated web app where users can submit prompts and view responses with clean UI, loading/error states, and saved chat history.

## Features
- Prompt input + submit (Enter to submit, Shift+Enter for newline)
- Loading indicator and disabled controls during requests
- Error handling with retry
- Bonus: chat history saved to localStorage
- Bonus: clear input and clear history

## Tech Stack
- React + Vite + TypeScript (client)
- Node.js + Express (server proxy)
- OpenAI API (key stored on server)

## Setup

### 1) Server
```bash
cd server
npm install
cp .env.example .env
# set OPENAI_API_KEY in .env
npm run dev
