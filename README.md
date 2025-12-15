# Build AI

An AI-powered application builder that lets you create, preview, and deploy web applications through natural language conversations.

## Features

- **AI-Powered Development**: Describe what you want to build and watch the AI create it
- **Live Preview**: See your application come to life in real-time with WebContainer technology
- **Multi-Model Support**: Works with Claude, GPT-4, Gemini, and more
- **One-Click Deploy**: Deploy directly to Vercel with a single click
- **Code Editor**: Full-featured code editor with syntax highlighting
- **Terminal Access**: Built-in terminal for running commands
- **Project Export**: Download your project as a ZIP file

## Tech Stack

- **Framework**: [Remix](https://remix.run/) with Vite
- **Database**: PostgreSQL with [Prisma](https://www.prisma.io/)
- **AI SDK**: [Vercel AI SDK](https://sdk.vercel.ai/)
- **Preview**: [WebContainers](https://webcontainers.io/)
- **UI**: React, Tailwind CSS, Radix UI
- **Editor**: CodeMirror

## Prerequisites

- Node.js >= 18.18.0
- pnpm 9.5.0
- PostgreSQL database

## Getting Started

### 1. Clone the repository

```bash
git clone <repository-url>
cd build-ai
```

### 2. Install dependencies

```bash
pnpm install
```

### 3. Set up environment variables

Copy the example environment file:

```bash
cp .env.example .env
```

Edit `.env` and configure at minimum:

```env
# Database connection
DATABASE_URL="postgresql://username:password@localhost:5432/buildai"

# Authentication secrets (generate with: openssl rand -hex 32)
JWT_SECRET="your-super-secret-jwt-key"
SESSION_SECRET="your-session-secret"
```

### 4. Set up the database

Create the database and run migrations:

```bash
createdb buildai
npx prisma migrate dev
```

### 5. Generate Prisma client

```bash
npx prisma generate
```

### 6. Start the development server

```bash
pnpm dev
```

The application will be available at http://localhost:5173

## Configuration

### LLM API Keys

Users can provide their own API keys in the Settings page, or you can configure default keys in `.env`:

```env
ANTHROPIC_API_KEY=""
OPENAI_API_KEY=""
GOOGLE_API_KEY=""
XAI_API_KEY=""
```

### Deployment Integration

To enable one-click Vercel deployment, configure:

```env
VERCEL_CLIENT_ID=""
VERCEL_CLIENT_SECRET=""
```

## Scripts

| Command | Description |
|---------|-------------|
| `pnpm dev` | Start development server |
| `pnpm build` | Build for production |
| `pnpm start` | Start production server |
| `pnpm test` | Run tests |
| `pnpm typecheck` | Run TypeScript type checking |
| `pnpm lint` | Run ESLint and Prettier |
| `pnpm lint:fix` | Fix linting issues |

## Project Structure

```
build-ai/
├── app/                    # Remix application
│   ├── components/         # React components
│   ├── routes/            # Remix routes
│   ├── lib/               # Utilities and stores
│   └── styles/            # CSS styles
├── buildai-agent/         # AI agent logic
├── buildai-runner/        # Code execution runner
├── buildai-lab/           # Testing utilities
├── prisma/                # Database schema and migrations
├── public/                # Static assets
└── template/              # Project template for new apps
```

## License

MIT
# buildai
