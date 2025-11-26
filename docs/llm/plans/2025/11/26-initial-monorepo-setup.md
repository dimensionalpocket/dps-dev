# 26-initial-monorepo-setup

## Overview
Initial implementation of the DPS monorepo orchestrator for local development. This setup will configure the workspace to run dps-auth-api (Rust) and dps-auth-web (Bun/Vue) simultaneously.

## Files to Create

### 1. package.json (root)
```json
{
  "name": "@dimensionalpocket/dps-dev",
  "version": "1.0.0",
  "description": "DPS app orchestrator for local development",
  "main": "index.js",
  "scripts": {
    "dev": "bun --filter '*' dev"
  },
  "workspaces": [
    "dps-auth-api",
    "dps-auth-web"
  ],
  "devDependencies": {
    "@types/bun": "latest"
  },
  "peerDependencies": {
    "typescript": "^5.0.0"
  }
}
```

### 2. bun.lockb
- Will be generated automatically when running `bun install`

### 3. dps-auth-api/package.json
```json
{
  "name": "dps-auth-api",
  "version": "1.0.0",
  "description": "DPS Auth API - Rust backend",
  "scripts": {
    "dev": "cd ../../dps-auth-api && cargo run --bin run_local_server"
  }
}
```

### 4. dps-auth-web/package.json
```json
{
  "name": "dps-auth-web",
  "version": "1.0.0",
  "description": "DPS Auth Web - Frontend application",
  "scripts": {
    "dev": "cd ../../dps-auth-web && bun dev"
  }
}
```

## Implementation Steps

1. Create root package.json with workspace configuration
2. Create dps-auth-api workspace directory and package.json
3. Create dps-auth-web workspace directory and package.json
4. Test the setup by running `bun dev` from root

## Directory Structure After Implementation
```
dps-dev/
├── package.json
├── bun.lockb
├── dps-auth-api/
│   └── package.json
├── dps-auth-web/
│   └── package.json
└── README.md
```

## Key Configuration Details

- The root `package.json` uses Bun's workspaces feature
- The `dev` script uses `bun --filter '*' dev` to run the `dev` script in all workspaces simultaneously
- Each workspace has its own `package.json` with the specific command to run that app
- Rust app (dps-auth-api) uses cargo to run the local server
- Web app (dps-auth-web) uses bun to run in development mode
- All paths use `../../` to navigate from the workspace back to the actual app directories
- Bun's `--filter` automatically handles parallel execution and respects dependency order