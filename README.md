# GitVision AI

Ask questions about any GitHub codebase in plain English, and get an AI summary of every new commit.

GitVision indexes a repository, summarizes each source file with Gemini and stores vector embeddings in PostgreSQL (pgvector). When you ask a question, it finds the most relevant files and answers with references to the code it used. It also keeps a commit log, where each new commit gets a short AI summary written from its diff.

## Features

- **Codebase Q&A (RAG):** ask "where is auth handled?" or "how does checkout work?" and get an answer with code references
- **AI commit summaries:** new commits are pulled through the GitHub API and summarized from their diffs
- **Projects:** connect any public GitHub repository (or a private one with a token)
- **Credits:** each user gets usage credits that indexing draws down
- **Auth:** sign-in and sign-up with Clerk; projects are scoped per user

## Tech stack

| Layer | Tools |
|---|---|
| Frontend | Next.js (App Router), React, TypeScript, Tailwind CSS, shadcn/ui |
| API | tRPC, TanStack Query, Zod |
| AI | Google Gemini (summaries and embeddings), LangChain GitHub loader, Vercel AI SDK |
| Data | PostgreSQL with pgvector, Prisma ORM |
| Integrations | Clerk (auth), Octokit (GitHub API), Firebase (file storage) |

## How it works

1. **Index:** LangChain loads every file in the repository → Gemini summarizes each file → the summary is embedded as a 768-dimension vector and stored in pgvector.
2. **Ask:** the question is embedded → a cosine-similarity search finds the closest file summaries → Gemini answers using those files as context.
3. **Commits:** Octokit fetches recent commits → commits that haven't been processed yet are summarized from their diffs and saved.

## Getting started

```bash
git clone https://github.com/parthdubey03/GitVision_AI.git
cd GitVision_AI
bun install          # or npm install
cp .env.example .env # add your keys (see below)
./start-database.sh  # local Postgres; enable the pgvector extension
bunx prisma db push
bun dev
```

Environment variables: `DATABASE_URL`, `GEMINI_API_KEY`, `GITHUB_TOKEN`, Clerk keys (`NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY`) and Firebase config. 
