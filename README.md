# MCP Client

A standalone tool for managing MCP (Model Context Protocol) server connections.

## Features

- Connect to remote MCP servers with OAuth support
- View available tools, prompts, and resources
- Test MCP server connections
- Toast notifications for operation feedback
- Loading states and confirmation dialogs
- Form validation

## URLs

| Environment | URL |
|-------------|-----|
| Production | https://mcpclienttool.3we.org |
| Workers.dev | https://mcpclienttool.lintao-mailbox.workers.dev |

## Setup

This project depends on `agents` and `@cloudflare/agents-ui` packages from the [Cloudflare Agents](https://github.com/cloudflare/agents) monorepo.

> ⚠️ **Important**: This project must be deployed from within the agents monorepo to ensure proper client-side build.

### Prerequisites

1. Clone and build the agents monorepo:
```bash
git clone https://github.com/cloudflare/agents.git
cd agents
npm install
npm run build -w agents
```

## Development

For local development, you can work in the standalone directory:
```bash
cd /path/to/mcp-client
npm install
npm run dev
```

## Deployment

> ⚠️ **Critical**: Deploy from the agents monorepo for proper client build:

```bash
# 1. Copy source files to agents monorepo
cp -r /path/to/mcp-client/src/* /path/to/agents/examples/mcp-client/src/
cp /path/to/mcp-client/wrangler.jsonc /path/to/agents/examples/mcp-client/

# 2. Deploy from agents monorepo
cd /path/to/agents/examples/mcp-client
npm run deploy
```

This is required because the `@cloudflare/vite-plugin` needs the monorepo environment to properly build both the Worker and client assets.

---

## Debugging Guide

### Check Deployment Status

```bash
# View recent deployments
npx wrangler deployments list

# View current version
npx wrangler versions list
```

### View Real-time Logs

```bash
# Tail logs from production
npx wrangler tail

# Tail with filters
npx wrangler tail --format=json | jq .
```

### Check Worker Status

```bash
# Test if worker is responding
curl -sI https://mcp-client-tool.3we.org

# Expected: HTTP/2 200
# If 404: DNS or routing issue
# If 5xx: Worker error
```

### DNS Troubleshooting

```bash
# Check DNS resolution
dig mcp-client-tool.3we.org

# Expected: A record pointing to Cloudflare IPs
# If HINFO: DNS record not created yet

# Quick DNS check
dig mcp-client-tool.3we.org +short
# Expected: 172.xx.xx.xx (Cloudflare IP)
```

### Common Issues

#### 1. 404 Error on Custom Domain

**Cause**: DNS record not created or SSL pending

**Solution**:
1. Go to Cloudflare Dashboard → 3we.org → DNS
2. Add record if missing:
   - Type: `CNAME`
   - Name: `mcp-client-tool`
   - Target: `mcp-client-tool.lintao-mailbox.workers.dev`
   - Proxy: ✅ Enabled
3. Wait 5-10 minutes for SSL certificate

#### 2. Build Fails with Module Not Found

**Cause**: Local agents packages not linked

**Solution**:
```bash
# Rebuild agents packages
cd /path/to/agents
npm run build -w agents

# Reinstall in mcp-client
cd /path/to/mcp-client
rm -rf node_modules package-lock.json
npm install
```

#### 3. OAuth Authentication Fails

**Cause**: HOST environment variable not set correctly

**Solution**:
1. Check wrangler.jsonc has correct HOST:
```json
"vars": {
  "HOST": "mcp-client-tool.3we.org"
}
```
2. Redeploy: `npm run deploy`

#### 4. Toast Notifications Not Showing

**Cause**: CSS animation not loaded

**Solution**:
1. Check `src/styles.css` includes animation:
```css
@keyframes slide-in { ... }
.animate-slide-in { ... }
```
2. Verify import in client.tsx: `import "./styles.css";`

### Debug Commands Quick Reference

```bash
# Local development with debug output
npm run dev

# Build and check for errors
npm run build

# Deploy with verbose output
npx wrangler deploy --verbose

# Check worker bindings
npx wrangler deployments view

# View real-time logs
npx wrangler tail

# Test specific endpoint
curl -v https://mcp-client-tool.3we.org/agents/my-agent

# Check DNS
dig mcp-client-tool.3we.org +short

# Check SSL
curl -vI https://mcp-client-tool.3we.org 2>&1 | grep -E "(SSL|TLS|certificate)"
```

---

## Lessons Learned ⚠️

### 1. Worker Name Cannot Contain Hyphens
- ❌ `mcp-client-tool` - Will cause routing issues
- ✅ `mcpclienttool` - Use camelCase or lowercase only

Cloudflare Workers custom domain routing has issues with hyphens in worker names. Always use alphanumeric names without special characters.

### 2. Must Deploy from Agents Monorepo
The `@cloudflare/vite-plugin` requires the monorepo environment to properly build **both**:
- Worker code (server.ts)
- Client assets (React frontend)

If you deploy from the standalone directory, only the Worker is built, resulting in **404 errors** because the frontend HTML/JS/CSS is missing.

**Symptom**: Both custom domain and workers.dev return 404
**Root Cause**: Client assets not being generated
**Solution**: Copy source to agents monorepo and deploy from there

### 3. 404 Error Checklist
When encountering 404 errors:
1. Check if DNS record exists and is proxied
2. Wait 5-10 minutes for SSL certificate
3. **Check if client assets were built** (this is the most common issue!)
4. Verify `wrangler.jsonc` has correct `assets` configuration

---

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

---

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

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    mcp-client-tool                      │
│                  (Cloudflare Worker)                    │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ┌─────────────┐    ┌─────────────┐    ┌────────────┐  │
│  │   React     │    │   Agent     │    │   Durable  │  │
│  │   Client    │◄──►│   Server    │◄──►│   Object   │  │
│  │   (UI)      │    │   (Hono)    │    │  (MyAgent) │  │
│  └─────────────┘    └─────────────┘    └────────────┘  │
│         │                  │                            │
│         │                  │                            │
│         ▼                  ▼                            │
│  ┌─────────────────────────────────────────────────┐   │
│  │              MCP Protocol Client                │   │
│  │        (Connect to external MCP servers)        │   │
│  └─────────────────────────────────────────────────┘   │
│                                                         │
└─────────────────────────────────────────────────────────┘
                          │
                          │ MCP Protocol
                          ▼
              ┌───────────────────────┐
              │   External MCP        │
              │   Servers             │
              │   (GitHub, Slack...)  │
              └───────────────────────┘
```

## License

MIT
