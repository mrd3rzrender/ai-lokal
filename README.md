#-#-#-#-#

## Development

```bash
cd frontend
npm install
npm run dev      # Vite dev server on :5173
npm run build    # Production build
```

## Architecture

```
Ai Lokal/
├── frontend/           # Deployable Vite SPA
│   ├── src/
│   │   ├── api.ts      # Client-side Gemini REST calls
│   │   ├── App.tsx     # Main UI with settings panel
│   │   ├── hooks/      # useChat (conversation state)
│   │   └── components/ # MessageBubble, LoadingBubble
│   └── vercel.json
└── backend/            # Reference FastAPI server (not deployed)
    ├── app.py
    └── ai_lokal_model_resolver.py
```

#-#-#-#+#+#+#
