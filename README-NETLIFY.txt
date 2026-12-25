Netlify deployment settings:
Base directory: leave blank
Build command: leave blank
Publish directory: .
Functions directory: netlify/functions

Add Environment Variables in Netlify:
OPENROUTER_API_KEY = your NEW OpenRouter key
OPENROUTER_MODEL = openrouter/auto (optional)
SITE_URL = your Netlify site URL (optional)

After adding variables, trigger a fresh deploy. Do not put API keys in frontend files. Revoke the API key previously shared in chat and create a new one.
