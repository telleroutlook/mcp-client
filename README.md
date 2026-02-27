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

## Upgrading from Upstream

This project is based on `agents/examples/mcp-client`. When Cloudflare updates the upstream, follow this process:

### Step 1: Update the agents monorepo

```bash
cd /path/to/agents
git pull origin main
npm install
npm run build -w agents
```

### Step 2: Compare differences

```bash
# Compare our version with upstream
diff -r /path/to/agents/examples/mcp-client/src /path/to/mcp-client/src

# Or use a visual diff tool
code --diff /path/to/agents/examples/mcp-client/src/client.tsx /path/to/mcp-client/src/client.tsx
```

### Step 3: Merge changes

1. **Identify new features** in upstream that we want
2. **Preserve our customizations**:
   - `src/components/` - Our custom components (McpItemCard, Toaster)
   - `src/hooks/` - Our custom hooks (useToast)
   - Toast integration in `client.tsx`
   - Loading states and form validation
   - Error handling in `server.ts`

3. **Manual merge** - Copy relevant changes from upstream, preserving our additions

### Step 4: Test and deploy

```bash
cd /path/to/mcp-client
npm run dev     # Test locally
npm run deploy  # Deploy when ready
```

### What we've added (preserve these)

| File | Custom additions |
|------|------------------|
| `src/client.tsx` | Toast integration, loading states, form validation, useCallback/useMemo |
| `src/server.ts` | try-catch error handling |
| `src/components/McpItemCard.tsx` | Memoized JSON display component |
| `src/components/Toaster.tsx` | Toast notification display |
| `src/hooks/useToast.tsx` | Toast state management |
| `src/styles.css` | Toast animation styles |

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
