# MCP Client

A standalone tool for managing MCP (Model Context Protocol) server connections.

## Features

- Connect to remote MCP servers with OAuth support
- View available tools, prompts, and resources
- Test MCP server connections
- Toast notifications for operation feedback
- Loading states and confirmation dialogs
- Form validation

## Setup

This project depends on `agents` and `@cloudflare/agents-ui` packages from the [Cloudflare Agents](https://github.com/cloudflare/agents) monorepo.

### Prerequisites

1. Clone and build the agents monorepo:
```bash
git clone https://github.com/cloudflare/agents.git
cd agents
npm install
npm run build -w agents
```

2. Link the packages:
```bash
cd packages/agents && npm link
cd ../agents-ui && npm link
```

### Install

```bash
cd mcp-client
npm install
npm run setup  # Links agents and @cloudflare/agents-ui
```

## Development

```bash
npm run dev
```

## Deployment

```bash
npm run deploy
```

## Project Structure

```
mcp-client/
├── src/
│   ├── client.tsx          # Main React application
│   ├── server.ts           # Cloudflare Worker server
│   ├── styles.css          # Tailwind CSS styles
│   ├── components/
│   │   ├── McpItemCard.tsx # Memoized MCP item display
│   │   └── Toaster.tsx     # Toast notification component
│   └── hooks/
│       └── useToast.tsx    # Toast state management
├── vite.config.ts          # Vite configuration
├── wrangler.jsonc          # Cloudflare Workers configuration
├── tsconfig.json           # TypeScript configuration
└── package.json            # Dependencies and scripts
```

## License

MIT
