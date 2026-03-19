# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev          # Start dev server with Turbopack (port 3000)
npm run build        # Production build
npm run lint         # ESLint
npm run test         # Vitest unit tests
npm run setup        # Install deps + generate Prisma client + run migrations
npm run db:reset     # Reset SQLite database
```

Run a single test file:
```bash
npx vitest run src/components/chat/__tests__/ChatInterface.test.tsx
```

Requires a `.env` with `ANTHROPIC_API_KEY`. Without it, the app falls back to a `MockLanguageModel` that returns static demo components.

## Architecture

**UIGen** is a Next.js 15 App Router app that lets users describe React components in a chat, then uses Claude AI to generate them with live preview.

### Core Data Flow

1. User types in `ChatInterface` → sent to `/api/chat` (route handler)
2. Route handler streams Claude's response via Vercel AI SDK (`useChat` hook on the client)
3. Claude calls two tools to build a **virtual file system** (in-memory, never written to disk):
   - `str_replace_editor` — create/view/modify files (str_replace, insert, view commands)
   - `file_manager` — rename/delete files and directories
4. `FileSystemContext` holds the VFS state; changes trigger `PreviewFrame` to re-render
5. `PreviewFrame` (iframe) transforms JSX via Babel Standalone, resolves imports from esm.sh CDN, and renders the component

### State Management

Two React contexts carry all shared state:

- **`FileSystemContext`** (`src/lib/contexts/file-system-context.tsx`) — VFS tree, selected file, refresh trigger
- **`ChatContext`** (`src/lib/contexts/chat-context.tsx`) — messages, streaming state, tool call results (wraps Vercel AI SDK's `useChat`)

### Virtual File System

`src/lib/file-system.ts` — an in-memory tree (no disk I/O). Supports serialization to JSON for DB persistence. Claude always targets `/App.jsx` as the entry point. Import alias `@/` maps to other VFS files.

### AI Model

`src/lib/provider.ts` selects the model: `claude-haiku-4-5` when `ANTHROPIC_API_KEY` is set, otherwise `MockLanguageModel`. The system prompt lives in `src/lib/prompts/generation.tsx` and instructs Claude to use Tailwind CSS, avoid hardcoded styles, and write self-contained JSX.

### Auth

JWT sessions via `jose`, stored in httpOnly cookies (7-day expiry). Server helpers: `getSession()`, `createSession()`, `deleteSession()` in `src/lib/auth.ts`. Server actions in `src/actions/` handle sign-up/sign-in/sign-out and project CRUD. Anonymous users can work without login — their work is tracked in localStorage via `src/lib/anon-work-tracker.ts` and preserved on sign-in.

### Database

SQLite + Prisma (`prisma/schema.prisma`). Two models:
- **User** — email + hashed password (bcrypt)
- **Project** — `messages` (JSON chat history) + `data` (serialized VFS)

### UI Layout

`src/app/main-content.tsx` renders three resizable panels (via `react-resizable-panels`):
1. Left (35%): Chat interface
2. Right top (65%): Live preview iframe **or** Monaco code editor
3. Right bottom (when code view): File tree (30%) + Monaco editor (70%)

### Key File Locations

| Concern | Path |
|---------|------|
| AI chat endpoint | `src/app/api/chat/route.ts` |
| Main layout | `src/app/main-content.tsx` |
| Virtual file system | `src/lib/file-system.ts` |
| AI tools | `src/lib/tools/str-replace.ts`, `src/lib/tools/file-manager.ts` |
| System prompt | `src/lib/prompts/generation.tsx` |
| JSX transform + import map | `src/lib/transform/jsx-transformer.ts` |
| Preview iframe | `src/components/preview/PreviewFrame.tsx` |
| Auth utilities | `src/lib/auth.ts` |
| Model provider | `src/lib/provider.ts` |
