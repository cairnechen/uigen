# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build and Development Commands

```bash
npm run setup        # Install deps, generate Prisma client, run migrations
npm run dev          # Start dev server with Turbopack (http://localhost:3000)
npm run build        # Production build
npm run lint         # Run ESLint
npm test             # Run Vitest tests
npm run db:reset     # Reset database (destructive)
```

Run a single test file:
```bash
npx vitest run src/lib/__tests__/file-system.test.ts
```

## Architecture Overview

UIGen is an AI-powered React component generator with live preview. Users describe components in chat, and the AI generates code that renders in real-time.

### Core Data Flow

1. **Chat API** (`src/app/api/chat/route.ts`) receives messages and file system state
2. **AI tools** (`str_replace_editor`, `file_manager`) modify the virtual file system
3. **Tool calls** are processed client-side via `onToolCall` callback in ChatProvider
4. **FileSystemContext** updates trigger PreviewFrame re-render
5. **JSX Transformer** converts files to ES modules with blob URLs for live preview

### Key Abstractions

**Virtual File System** (`src/lib/file-system.ts`)
- In-memory file system (no disk writes)
- Serializable to/from JSON for persistence
- Supports text editor operations: view, create, str_replace, insert

**Context Providers** (`src/lib/contexts/`)
- `FileSystemProvider`: Manages virtual files, handles tool calls, triggers UI updates
- `ChatProvider`: Wraps Vercel AI SDK's useChat, sends file system state with each message

**Live Preview** (`src/lib/transform/jsx-transformer.ts`)
- Transforms JSX/TSX using Babel standalone
- Creates import map with blob URLs for local files
- Third-party imports resolved via esm.sh CDN
- Tailwind CSS loaded via CDN in preview iframe

### AI Integration

- Uses Vercel AI SDK with Anthropic provider
- Two tools exposed to the model:
  - `str_replace_editor`: Create/edit files with str_replace, insert commands
  - `file_manager`: Rename/delete files
- System prompt in `src/lib/prompts/generation.tsx`
- Falls back to mock responses when `ANTHROPIC_API_KEY` not set

### Authentication

- JWT-based sessions stored in httpOnly cookies
- Server actions for auth in `src/actions/index.ts`
- Anonymous users can work without signing in; work is tracked client-side
- Projects saved to SQLite database for authenticated users

### Database

- Prisma with SQLite (`prisma/schema.prisma`)
- Generated client outputs to `src/generated/prisma`
- Two models: User and Project (projects store messages and file system as JSON)
- Reference `prisma/schema.prisma` anytime you need to understand the structure of data stored in the database

## Code Style

- Use comments sparingly. Only comment complex code.
