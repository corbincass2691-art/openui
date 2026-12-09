# My OpenUI setup

My fork of [thesysdev/openui](https://github.com/thesysdev/openui): a toolkit for
AI chat apps that answer with live charts, tables and forms instead of plain text.

Checked on 2026-12-09: the starter chat app below scaffolds, builds and opens
at http://localhost:3000.

## Try it with no install

[openui.com/playground](https://www.openui.com/playground) runs in the browser,
phone included.

## Make my own chat app (on my computer)

1. Install **Node.js 24** from [nodejs.org](https://nodejs.org/).
2. In a terminal:

```bash
npx @openuidev/cli@latest create --name my-genui-app --backend-framework vercel-ai-sdk
cd my-genui-app
npx @openuidev/cli@latest generate-api-key
npm run dev
```

3. Open **http://localhost:3000** and ask something like "Compare breakfast nutrition".

`generate-api-key` signs me up for an OpenUI (Thesys) key and saves it to `.env`.
That one key covers every model in the app's model picker; the Gemini models
marked **Free** cost nothing. Never commit `.env`.

## Change it

- Pick models in the header, or edit the list in `src/lib/models.tsx`.
- Edit the AI's instructions and tools in `src/app/api/chat/route.ts`.
- Put it online: `npx @openuidev/cli@latest deploy` (deploys to Vercel).

## This fork

This repo is the framework's source code, for changing OpenUI itself. To build
apps I only need the commands above. To get the original project's updates,
click **Sync fork** on GitHub.
