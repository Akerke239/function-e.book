# Functions & Their Graphs — FunctionLab integrated

## Files
- `index.html`: interactive e-book.
- `functionlab.html`: your original FunctionLab 3.5 app, preserved.
- `api/chat.js`: your original Groq AI serverless endpoint, preserved.

The Practice section loads `/functionlab.html` from this same project. This means FunctionLab is integrated into the e-book rather than linked to a separate Vercel deployment.

## Deploy
1. Upload all files to a GitHub repository.
2. Import the repository into Vercel.
3. Add the environment variable `GROQ_API_KEY` in Vercel Project Settings. Optionally set `GROQ_MODEL` (default: `openai/gpt-oss-120b`).
4. Redeploy. Never put the Groq API key in HTML or browser JavaScript.

## Saved progress
- E-book quiz attempts and best score are saved in browser localStorage.
- FunctionLab already saves correct answers, attempts and streak in browser localStorage.
- This is device/browser-specific storage; cross-device cloud sync is not included.

PhET, GeoGebra and the original Our Story website remain embedded with fallback links in the e-book. Some third-party sites may restrict iframe embedding.
