# Programming Style Guide

## Prettier & ESLint
 
The project uses Prettier and ESLint as its primary tools for code formatting and quality control across the backend codebase. Together, they ensure that all TypeScript files remain clean, consistent, and free of common issues — regardless of who wrote them.
 
Prettier handles the cosmetic side of the code: indentation, quote style, semicolons, and line length are all formatted automatically. ESLint goes deeper, flagging errors, anti-patterns, and quality concerns before they make it into the codebase.
 
## Configuration
 
Both tools are pre-configured in the `backend/` directory:
 
- `.prettierrc.json` — defines formatting rules: single quotes, semicolons, and a print width of 100 characters.
- `eslint.config.ts` — sets up linting rules with support for TypeScript and Prettier compatibility.
## Installation
 
All dependencies are already declared in the project. To install use:
 
```bash
cd backend
npm install
```
 
## Usage
 
### Format code with Prettier
 
Applies formatting rules to all files inside `src/`:
 
```bash
cd backend
npm run format
```
 
### Lint with ESLint
 
Analyzes and auto-fixes (where possible) all files in `src/`, `apps/`, and `libs/`:
 
```bash
cd backend
npm run lint:eslint
```
 
## When to run them
 
- **Before committing changes** — `npm run format` + `npm run lint:eslint`
- **Working in a team** — Run both to unify code style across contributors.


# Programming Rules

