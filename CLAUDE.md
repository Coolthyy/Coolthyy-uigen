# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev          # Start dev server with Turbopack
npm run build        # Production build
npm run lint         # ESLint
npm run test         # Vitest
npm run setup        # Install deps + generate Prisma client + run migrations
npm run db:reset     # Force reset SQLite database
```

There is no command to run a single test file; use `npm run test -- path/to/file` with Vitest's CLI filter syntax.

## Environment

Copy `.env.example` to `.env`. Required variables:
- `JWT_SECRET` — any random string for JWT signing
- `DATABASE_URL` — SQLite path, e.g. `file:./dev.db`
- `ANTHROPIC_API_KEY` — optional; if absent, the app uses a mock provider that returns static demo components

## Architecture

### Request Flow

1. User sends a message in `ChatInterface`
2. `ChatContext` (wraps Vercel AI SDK `useChat`) POSTs to `/api/chat`
3. The route streams Claude's response, which may call tools (`str_replace_editor`, `file_manager`)
4. Tool results update the in-memory `VirtualFileSystem`
5. `FileSystemContext` propagates changes to `PreviewFrame`
6. `PreviewFrame` injects updated files into an iframe via `srcdoc` + import maps (CDN deps from esm.sh)
7. For authenticated users, the completed project is saved to SQLite via Prisma

### Key Modules

**`/src/app/api/chat/route.ts`** — The main backend entry point. Calls `streamText` with the AI provider and tool definitions. Handles project persistence after streaming completes.

**`/src/lib/file-system.ts`** — In-memory virtual file system. All file operations happen here; nothing writes to disk. Serializes to JSON for DB storage.

**`/src/lib/tools/`** — Two tool groups:
- `str_replace_editor`: create file, view file, string replacement, line insertion
- `file_manager`: rename and delete files/directories

**`/src/lib/provider.ts`** — Selects between Anthropic Claude (Haiku 4.5) and `MockLanguageModel`. The mock returns a deterministic multi-step Counter/Form/Card demo and is the default when `ANTHROPIC_API_KEY` is unset.

**`/src/lib/transform/jsx-transformer.ts`** — Transforms JSX to browser-runnable JS using Babel standalone. Builds an importmap pointing React/ReactDOM to esm.sh CDN. Detects missing imports and CSS.

**`/src/lib/contexts/`**:
- `FileSystemContext` — holds VFS state, selected file, refresh counter
- `ChatContext` — coordinates `useChat` with file system tool call results

**`/src/actions/`** — Server Actions for auth (`signUp`, `signIn`, `signOut`, `getUser`) and project CRUD (`createProject`, `getProject`, `getProjects`). Auth uses `bcrypt` + `jose` JWTs (7-day TTL) stored in `httpOnly` cookies.

**`/prisma/schema.prisma`** — Two models: `User` (email + hashed password) and `Project` (name, messages JSON, VFS data JSON, userId FK). Reference this file anytime you need to understand the structure of data stored in the database.

### Component Hierarchy

```
app/page.tsx (Server Component — loads project data)
└── ChatInterface (Client)
└── FileTree (Client)
└── CodeEditor — Monaco
└── PreviewFrame (Client) — sandboxed iframe
└── AuthDialog → SignIn / SignUp
```

### Patterns to Know

- **No disk I/O for generated code** — everything lives in the VirtualFileSystem until a user saves a project (DB write).
- **Iframe sandboxing** — preview iframe uses `sandbox="allow-scripts"` with a generated `srcdoc`; CDN deps loaded via import maps, not bundled.
- **Tool call coordination** — `ChatContext` intercepts Vercel AI SDK `onToolCall` callbacks to apply file operations to the VFS and trigger re-renders.
- **Anonymous vs. authenticated** — anonymous sessions use `sessionStorage`; authenticated sessions use Prisma. The same UI serves both.
- **Path alias** — `@/*` maps to `./src/*` (tsconfig + Vitest config).
