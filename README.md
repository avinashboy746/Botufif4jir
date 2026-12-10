# OA BOT Dashboard — Vercel Package

This ZIP contains only the React/Vite frontend. Deploy this folder as its own Vercel project. The Discord bot and OAuth/API backend are in the separate `OA_BOT_Bot.zip`.

## Dashboard pages/features present in the supplied code

### Login & server selection
- Login with Discord OAuth2
- Shows servers where the user has Administrator / Manage Server permission and OA BOT is installed
- Server selector in the sidebar and first-login server picker

### Overview
- Server information and bot status details
- Moderation statistics and activity charts
- Moderation action breakdown
- AI overview analysis (requires backend/Groq configuration)
- AutoMod configuration insights/recommendations

### Moderation
- Moderation case list
- Search cases and warnings
- Warning list and remove-warning action
- Update moderation case reason

### Auto Moderation
- Main protection enable/disable
- Static filters: spam, mass mentions, attachment flood, excessive caps, emoji spam, wall of text, invite/link filtering and word blacklist
- AI categories: insults, threats, identity attacks and offensive language
- Low / Medium / Strict levels
- Chill and Strict presets
- Log channel and response/action controls
- Configuration save/revert
- Message simulator

### Command Center
- Search commands
- Filter by category and command mode
- Slash/prefix command catalog and descriptions

### Docs & Guides
- In-dashboard documentation page

## Deploy to Vercel
1. Extract this ZIP.
2. Import the extracted dashboard folder as a new Vercel project (Root Directory is the folder containing this `package.json`).
3. Framework preset: Vite.
4. Build command: `npm run build`.
5. Output directory: `dist`.
6. Add Environment Variable:
   `VITE_API_BASE_URL=https://YOUR-BOT-HOST`
   Use your actual bot backend origin only; do not add `/api` at the end.
7. Deploy / redeploy.

## Discord OAuth callback
In the bot host environment, set:
`APP_URL=https://YOUR-VERCEL-DOMAIN`
`REDIRECT_URI=https://YOUR-BOT-HOST/api/auth/callback`

Add that exact `REDIRECT_URI` in Discord Developer Portal → OAuth2 → Redirects.

## Notes
- Dashboard theme is black + OA orange (`#FF8C00`).
- The frontend contains no Discord bot token or OAuth Client Secret.
- A working dashboard requires the separate bot backend to be online and correctly configured.
