# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Code Style

- Use comments sparingly. Only comment complex or non-obvious code.

## Commands

```bash
# First-time setup (install deps, generate Prisma client, run migrations)
npm run setup

# Development server (Turbopack)
npm run dev

# Build
npm run build

# Lint
npm lint

# Run all tests
npm test

# Run a single test file
npx vitest run src/lib/__tests__/file-system.test.ts

# Reset database
npm run db:reset
```

## Architecture

UIGen is a Next.js 15 App Router application where users chat with Claude to generate React components, which render live in an iframe preview — all without touching the filesystem.

### Virtual File System

The core abstraction is `VirtualFileSystem` (`src/lib/file-system.ts`). All generated code exists only in memory as a tree of `FileNode` objects. The file system is serialized to JSON when sent to the API and when persisted to the database.

### AI Integration

- **API route**: `src/app/api/chat/route.ts` — receives messages + serialized VFS state, reconstructs a `VirtualFileSystem`, calls `streamText` via Vercel AI SDK, and streams tool calls back to the client.
- **Tools**: Claude uses two tools to manipulate the VFS: `str_replace_editor` (`src/lib/tools/str-replace.ts`) for view/create/edit operations and `file_manager` (`src/lib/tools/file-manager.ts`) for delete/rename/move operations.
- **Model**: `claude-haiku-4-5` when `ANTHROPIC_API_KEY` is set; falls back to `MockLanguageModel` (`src/lib/provider.ts`) which returns static components.
- **Prompt**: `src/lib/prompts/generation.tsx` — system prompt with `anthropic.cacheControl` set for prompt caching.

### Live Preview

`PreviewFrame` (`src/components/preview/PreviewFrame.tsx`) renders an iframe with `srcdoc`. The pipeline:
1. All VFS files are passed to `createImportMap` (`src/lib/transform/jsx-transformer.ts`)
2. Each `.jsx/.tsx/.js/.ts` file is transpiled with `@babel/standalone` (JSX + TypeScript)
3. Each transpiled file becomes a Blob URL; all Blob URLs + `react`/`react-dom` CDN URLs are injected as an ES module import map
4. Third-party imports are automatically resolved via `esm.sh`; missing local imports get placeholder stub modules
5. The iframe loads the entry point (`/App.jsx` by default) as an ES module
6. Tailwind CSS is loaded from CDN inside the iframe

### State Management

Two React contexts wrap the app:
- `FileSystemContext` (`src/lib/contexts/file-system-context.tsx`) — holds the VFS instance and exposes `handleToolCall` which applies AI tool calls to the VFS and triggers preview refresh
- `ChatContext` (`src/lib/contexts/chat-context.tsx`) — wraps `useChat` from `@ai-sdk/react`, passes serialized VFS in every request body, and routes tool calls to `FileSystemContext`

### Auth & Persistence

- JWT-based session auth via `jose`, stored in an httpOnly cookie (`src/lib/auth.ts`)
- SQLite via Prisma (`prisma/schema.prisma`): `User` and `Project` models; `Project.messages` and `Project.data` store serialized chat history and VFS state as JSON strings
- Anonymous users can work freely; their work is tracked in `src/lib/anon-work-tracker.ts` (localStorage) and migrated on sign-up
- Server Actions (`src/actions/`) handle project CRUD

### Path Aliases

`@/` maps to `src/` (configured in `tsconfig.json`). The jsx-transformer also supports `@/` imports inside the preview iframe.
