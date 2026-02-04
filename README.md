
**ChatGPT Next.js Sample**

- **Overview:**: Minimal Next.js example that proxies requests to the OpenAI Completions API and streams responses to the client using an SSE-style ReadableStream.

- **Quick Start:**: Install deps, set your OpenAI key, and run the dev server.

```bash
npm install
cp .env.example .env.local # create .env.local and set OPENAI_API_KEY
npm run dev
```

- **Environment:**: set the OpenAI API key in `OPENAI_API_KEY` (e.g., in `.env.local`). Example:

```bash
OPENAI_API_KEY=sk-...your-key-here...
```

**Project Structure**
- **API route:**: [pages/api/generate.ts](pages/api/generate.ts) — handles POST requests with JSON `{ messageText }` and returns a streaming completion from OpenAI.
- **OpenAI stream helper:**: [utils/OpenAIStream.ts](utils/OpenAIStream.ts) — wraps the OpenAI Completions endpoint and converts the streamed response into a browser-friendly ReadableStream (uses `eventsource-parser`).
- **Frontend container:**: [pages/index.tsx](pages/index.tsx) and [container.tsx](container.tsx) — UI entry that posts user prompts to the API.

**API Usage**
- **Endpoint:**: `POST /api/generate` with `Content-Type: application/json` and body `{ "messageText": "Hello" }`.
- **Example (curl):**

```bash
curl -X POST http://localhost:3000/api/generate \
	-H "Content-Type: application/json" \
	-d '{"messageText":"Hello from curl"}'
```

**Important Notes & Recommendations**
- **Streaming:**: The project uses the OpenAI Completions API (`/v1/completions`) and streams text chunks to the client via a `ReadableStream` implemented in `utils/OpenAIStream.ts`.
- **Model & Endpoint:**: `pages/api/generate.ts` currently uses `text-davinci-003` (completions). Consider migrating to the Chat Completions API (`gpt-3.5-turbo` / `/v1/chat/completions`) for better conversational behavior.
- **Statefulness warning:**: The server uses an in-memory `message_junk` variable to accumulate prompts across requests. This is unsafe for production (memory growth, no persistence, no per-user isolation). Replace with a per-session store or send full conversation history from the client.
- **Security:**: Never expose `OPENAI_API_KEY` to the browser. Keep it only server-side (e.g., in `.env.local`). Add rate-limiting and abuse protection if exposing the endpoint publicly.
- **Edge runtime:**: The API route sets `runtime: "edge"`. Verify any Node APIs used are compatible with the Edge runtime; `fetch` is available but some Node globals are not.
- **Dependencies:**: `eventsource-parser` is used to parse streamed SSE-style OpenAI completions.

**Next Steps / Suggestions**
- **Switch to Chat Completions**: Use `gpt-3.5-turbo` with the chat endpoint for structured messages.
- **Per-user sessions**: Store conversation history per user (session cookie, database, or server cache).
- **Error handling & limits**: Add request validation, size limits, and proper error responses.

If you'd like, I can also:
- **Run the app locally** and verify the API behavior.
- **Migrate the example to chat completions** and update the streaming helper.

