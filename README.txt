NEO — RECLAIM YOUR LIFE (PRO + LIVE AI READY)
================================================

WEBSITE FILES
- index.html: full website + live AI chat interface
- assets/: six bundled 4K background images
- worker.js: secure backend for real ChatGPT API calls

IMPORTANT: Live AI is integrated but does not connect until you deploy the backend and configure an OpenAI API key. GitHub Pages alone cannot safely store the API key.

SECURE LIVE AI SETUP (Cloudflare Worker)
1. Create/sign in to a Cloudflare account: https://dash.cloudflare.com/
2. Open Workers & Pages > Create > Create Worker.
3. Deploy a Worker and paste the contents of worker.js into its editor.
4. In Worker Settings > Variables and Secrets, add a secret:
   Name: OPENAI_API_KEY
   Value: your OpenAI Platform API key
   Never paste the key into index.html, GitHub, or a public message.
5. Deploy the Worker. Copy its URL, e.g. https://your-worker.your-subdomain.workers.dev
6. Edit index.html. Find:
   const NEO_API_URL = "PASTE_YOUR_CLOUDFLARE_WORKER_URL_HERE";
   Replace the placeholder with your Worker URL + /api/chat, for example:
   const NEO_API_URL = "https://your-worker.your-subdomain.workers.dev/api/chat";
7. Upload index.html, worker.js, README.txt and the entire assets folder to GitHub.
8. Enable GitHub Pages (Settings > Pages > Deploy from a branch > main > /(root)).

API BILLING
ChatGPT subscriptions and API usage are billed separately. OpenAI API usage may incur charges; set a usage limit in your Platform billing settings.

FEATURES
- Bangla + English bilingual layout
- 90-day recovery tracker with undo
- Daily missions and progress dashboard
- 5-minute emergency rescue timer
- Rule-based coach and guided breathing
- Milestones and trigger journal
- Local browser storage + JSON export
- Real ChatGPT API chat UI (after backend setup)
- Facebook link: https://www.facebook.com/share/1ASvqvGKNV/

PRIVACY
Journal/tracker data is stored locally in the browser. Chat messages are sent to your configured Worker and OpenAI API to generate answers. Do not enter passwords, card details, or other secrets. This is a supportive self-reflection tool, not medical advice.
