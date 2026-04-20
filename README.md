# PinClickDown - Production Deployment

## Quick Start

1. Upload this entire folder to your Hostinger server
2. Open terminal/SSH on your server
3. Run: npm start
   (or: node _entry_src.mjs)

The server will start on port 3000 by default.
To use a different port: PORT=8080 node _entry_src.mjs

## Requirements

- Node.js 18 or higher
- No additional npm install needed (everything is bundled)

## Hostinger Setup (Node.js Hosting)

1. Upload all files from this folder to your Hostinger public_html or app directory
2. In Hostinger Node.js settings:
   - Set startup file to: _entry_src.mjs
   - Set Node.js version to 18+ (or 20+)
   - Set PORT environment variable if needed (Hostinger usually sets this automatically)
3. Start/restart the application

## Files

- _entry_src.mjs          - Main server (API + frontend combined)
- pino-worker.mjs         - Logging worker
- pino-file.mjs           - Logging file handler
- pino-pretty.mjs         - Log formatting
- thread-stream-worker.mjs - Threading support
- public/                 - Frontend static files (HTML, CSS, JS, images)
- package.json            - Node.js package config

## Environment Variables

- PORT (default: 3000) - The port the server listens on