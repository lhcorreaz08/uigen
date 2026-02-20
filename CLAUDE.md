# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev          # Start dev server (http://localhost:3000)
npm run build        # Production build
npm run lint         # ESLint
npm test             # Run all tests (vitest)
npm test -- path/to/file.test.ts   # Run a single test file
npm test -- --watch  # Watch mode
npm run setup        # First-time setup: install deps + Prisma generate + migrate
npm run db:reset     # Reset SQLite database
```

> `dev` and `build` require `NODE_OPTIONS='--require ./node-compat.cjs'` — already included in the npm scripts.

## Architecture

UIGen is an AI-powered React component generator. The user describes a component in chat; Claude generates files into an in-memory virtual file system; a live iFrame preview renders the result.

### Data Flow

```
ChatInterface → /api/chat (POST)
    → streamText() with tools (str_replace_editor, file_manager)
    → Tool calls → FileSystemProvider.handleToolCall()
    → VirtualFileSystem mutates in memory
    → UI updates: PreviewFrame (iFrame) + CodeEditor + FileTree
    → On finish: save to Prisma if authenticated
```

### Key Layers

**API** — `src/app/api/chat/route.ts`
Single POST endpoint. Receives `messages`, `files` (serialized VirtualFileSystem), and `projectId`. Calls `streamText()` with the system prompt, tools, and up to 40 steps. Saves project to Prisma on stream finish if user is authenticated.

**Language Model** — `src/lib/provider.ts`
`getLanguageModel()` returns `anthropic("claude-haiku-4-5")` if `ANTHROPIC_API_KEY` is set, otherwise a `MockLanguageModel` that simulates 4-step component generation without hitting the API.

**Virtual File System** — `src/lib/file-system.ts`
In-memory `Map<path, FileNode>`. All file operations (create, read, update, delete, rename, serialize/deserialize) happen here — nothing is written to disk. Paths are auto-normalized; parent directories are created automatically.

**Contexts** — `src/lib/contexts/`
- `FileSystemProvider`: owns VirtualFileSystem state; exposes CRUD methods and `handleToolCall()`.
- `ChatProvider`: wraps `useChat()` from `@ai-sdk/react`; intercepts tool calls and delegates to `FileSystemProvider.handleToolCall()`. A shared `refreshTrigger` state causes the UI to re-render after tool execution.

**Tools** — `src/lib/tools/`
Zod-validated tools called by the AI:
- `str_replace_editor`: `view`, `create`, `str_replace`, `insert` — primary code editing tool.
- `file_manager`: `rename`, `delete`.

**System Prompt** — `src/lib/prompts/generation.tsx`
Instructs Claude to: generate React + Tailwind components, always include `/App.jsx` as entrypoint, use `@/` import aliases, avoid plain HTML files.

**Preview** — `src/components/preview/PreviewFrame.tsx`
Renders an iFrame that transpiles `/App.jsx` client-side using `@babel/standalone`.

**Database** — `prisma/schema.prisma` + `src/lib/auth.ts`
SQLite via Prisma. `User` → `Project` (stores `messages` and `data` as JSON strings). Auth uses JWT (HS256, 7-day expiry) stored in an httpOnly cookie. Authentication is optional — anonymous users work without any DB interaction. Reference `prisma/schema.prisma` any time you need to understand the structure of data stored.

### Constraints

- The AI must always produce `/App.jsx` as the component entrypoint.
- Only Tailwind CSS for styling — no inline styles.
- `maxTokens: 10_000`, `maxSteps: 40` (real), `4` (mock).
- System prompt uses Anthropic ephemeral prompt caching (`cacheControl: { type: "ephemeral" }`).
- Import alias `@/` maps to `src/`.

## Environment

```
ANTHROPIC_API_KEY=   # Optional. Without it, MockLanguageModel is used.
```
