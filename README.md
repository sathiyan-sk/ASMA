# ASMA Intelligent Systems

The ASMA Intelligent Systems website is a React single-page application built with TypeScript, Vite, and Tailwind CSS.

## Prerequisites

- Node.js **22.12 or newer** (recommended). Vite also supports Node.js 20.19 or newer.
- npm, included with Node.js.
- Git, if you need to clone the repository.
- A modern web browser.

Check that Node.js and npm are available:

```powershell
node --version
npm --version
```

## Clone and install

Clone the repository, replacing the example organization and repository with the actual Git URL. Then change into the cloned project directory:

```powershell
git clone "https://github.com/YOUR-ORG/YOUR-REPOSITORY.git"
Set-Location .\YOUR-REPOSITORY
```

Run the following commands from the project root (the directory containing `package.json`):

```powershell
npm ci
```

`npm ci` installs the exact dependency versions recorded in `package-lock.json`. Keep `package.json` and `package-lock.json` committed together so a fresh clone can use this reproducible install.

## Start the development server

From the project root:

```powershell
npm run dev -- --host 127.0.0.1
```

Open the local URL printed by Vite, usually [http://localhost:3000](http://localhost:3000). Press `Ctrl+C` in the terminal to stop the server.

## Type-check, build, and preview

Run the TypeScript check and create a production build:

```powershell
npm run lint
npm run build
```

To serve the production build locally:

```powershell
npm run preview
```

Vite prints the preview URL in the terminal.

## Environment configuration

No `.env` file is required to run the local website. `.env.example` contains placeholders, but the current frontend does not need them for local development.

## Technology stack

- React and React DOM
- TypeScript
- Vite and the Vite React plugin
- Tailwind CSS
- Motion
- Lucide React
