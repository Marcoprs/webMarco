# Sito con Chat IA — Starter

Contiene:
- `index.html` con widget chat 💬 già integrato
- **Vercel**: `api/chat.js` (serverless) — usa `'/api/chat'`
- **Netlify**: `netlify/functions/chat.mjs` (+ `netlify.toml`)
- `package.json` con dipendenza `openai`

## Avvio rapido (Vercel consigliato)
1. Imposta `OPENAI_API_KEY` nelle variabili ambiente del progetto.
2. Deploy con Vercel collegando questo repository.
3. Apri il sito e prova la chat.

## Alternativa: GitHub Pages + Netlify Functions
1. Deploy del sito statico su GitHub Pages.
2. Deploy Funzioni su Netlify (stesso repo o separato). Imposta `OPENAI_API_KEY` su Netlify.
3. Nel `<head>` del tuo `index.html` aggiungi **prima** degli script:
   ```html
   <script>
     window.AI_ENDPOINT = "https://<tuo-sito>.netlify.app/.netlify/functions/chat";
   </script>
   ```

## CLI (prima installa Node.js)
```bash
npm install
```

Creato il 2025-09-03.
