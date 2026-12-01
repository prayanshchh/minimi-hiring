<img src="assets/icon.svg" width="64" height="64" alt="">

# Chat agent with web search and dated memory

A chat agent with web search that remembers every conversation by date, so it can tell you what it said back then and whether it is still true.

**[Read the design](DESIGN.md)** · **[Read the test report](docs/results/hard-test.md)**

## Demo

https://github.com/user-attachments/assets/ac9d4f55-b2c8-4d3a-8802-3a0ed22b185e

## Run

Requires Node 20 or newer.

```bash
cp .env.example .env   # add your Anthropic and Exa keys
npm install
npm run dev
```

Open http://localhost:3000. The first start downloads the embedding model once (about 315 MB); after that it starts in seconds. **View memories** in the sidebar shows what it remembers about you.

To try it on a dated history, stop the server, run `npm run seed`, start it again and open http://localhost:3000/?seed=1. The seed prints questions to ask, such as *"Last Tuesday I asked you about Postgres hosting. Has any pricing changed since then?"*

## Tested

| What | How | Latest |
| --- | --- | --- |
| Unit and integration tests | `npm test`, with mocked models and an in-memory Postgres | 63 passing |
| Retrieval eval | `npm run eval`: 8 dated chats seeded into a fresh database; checks which chats the Retriever finds for each question | 12 / 13 on 2 Dec 2026 |
| Hard test | `scripts/persona/`: a made-up user's 56 messages over three weeks, then 28 questions through the real agent with live web search | 26 correct, 2 partly correct, 0 wrong on Claude Sonnet 5.5; median 3.4 s to first word; $0.72 for the 28 answers |
| Types | `npm run typecheck` | Clean |

The hard test needs API keys and spends real money (about $2.40 a run), so it runs on demand. Its [report](docs/results/hard-test.md) shows each question's answer, web searches, past chats read, timing and grade. The retrieval eval's one miss: asked about email tools on a day with no chats, it offered a CRM chat from the day before instead of the email-tools chat five days earlier.
