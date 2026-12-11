# Project Template

Starter template for new projects: React Native (Expo) mobile app,
Next.js web app, Azure Functions backend and Azure SQL Database,
deployed via GitHub Actions.

See `CLAUDE.md` for the full stack decisions and conventions Claude
follows automatically in this repo.

## First-time setup (once per new project created from this template)

Clone the new repo into `C:\Users\<name>\code\<repo>` (not into the
OneDrive-synced Desktop or Documents), then run these in PowerShell from
the repo root:

```powershell
# Mobile app (Expo)
npx create-expo-app@latest apps/mobile --template blank-typescript

# Web app (Next.js)
npx create-next-app@latest apps/web --typescript

# Backend (Azure Functions)
Set-Location backend/azure-functions
npm install -g azure-functions-core-tools@4
func init . --typescript
Set-Location ../..
```

The database (Azure SQL Database, see `CLAUDE.md`) is not created by
these commands: it is an Azure resource that costs money, so Claude
proposes it, with the tier, and waits for the owner's OK.

Then just tell Claude Code what you want to build — it will follow
`CLAUDE.md` automatically.

## One-time machine setup (do this once, not per project)

In PowerShell:

```powershell
# Node.js 22 (LTS), GitHub CLI and Azure CLI
winget install OpenJS.NodeJS.22
winget install GitHub.cli
winget install Microsoft.AzureCLI

# Then sign in (open a new PowerShell window first)
gh auth login
az login
```

## Folder structure

```
apps/mobile/            Expo app
apps/web/                Next.js app
backend/azure-functions/ Azure Functions app
.github/workflows/       CI/CD
CLAUDE.md                Conventions Claude reads automatically
```
