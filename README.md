
# Blogger ↔️ OpenAI Proxy (Vercel)

A minimal, production-ready proxy for safely calling OpenAI API from Blogger (Blogspot) without exposing your secret key.

## Deploy

1. Push this repo to GitHub.
2. Import into Vercel as a new project.
3. In Vercel → Settings → Environment Variables, add:
   - `OPENAI_API_KEY` = your OpenAI key
   - `PUBLIC_AUTH_TOKEN` = a long random string (must match in Blogger frontend)
   - `ALLOWED_ORIGINS` = `https://your-blog.blogspot.com,https://your-custom-domain.com`
4. Deploy.

## API

- **POST** `/api/chat`  
  JSON body:
  ```json
  {
    "model": "gpt-4o-mini",
    "messages": [{ "role": "user", "content": "Hello" }]
  }
  ```
  Headers:
  - `Content-Type: application/json`
  - `X-Auth-Token: <your PUBLIC_AUTH_TOKEN>`

Response mirrors OpenAI's response.

## Blogger frontend snippet

```html
<div id="aiBox">
  <textarea id="msg" placeholder="Ask me anything..."></textarea>
  <button id="ask">Ask</button>
  <pre id="out"></pre>
</div>
<script>
const ENDPOINT = "https://your-project.vercel.app/api/chat"; // replace with your Vercel URL
const AUTH = "your-random-token"; // must match PUBLIC_AUTH_TOKEN

document.getElementById('ask').onclick = async () => {
  const q = document.getElementById('msg').value.trim();
  if(!q) return;
  const out = document.getElementById('out');
  out.textContent = "Thinking...";
  try {
    const res = await fetch(ENDPOINT, {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        "X-Auth-Token": AUTH
      },
      body: JSON.stringify({
        model: "gpt-4o-mini",
        messages: [{ role: "user", content: q }]
      })
    });
    if(!res.ok){ throw new Error(await res.text()); }
    const data = await res.json();
    out.textContent = data?.choices?.[0]?.message?.content || "(no content)";
  } catch (e) { out.textContent = "Error: " + e.message; }
};
</script>
<style>
#aiBox { max-width: 680px; margin:auto; padding:1rem; border:1px solid #ddd; border-radius:12px; }
#msg { width:100%; min-height:90px; }
#ask { margin-top:.5rem; }
#out { white-space:pre-wrap; background:#f7f7f7; padding:.75rem; border-radius:8px; }
</style>
```

## Notes
- Do NOT commit `.env` with real keys.
- Use `.env.example` locally, and set secrets in Vercel Dashboard.
- CORS is restricted via `ALLOWED_ORIGINS`.
- Shared token prevents public abuse.
