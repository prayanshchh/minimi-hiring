# Chat agent with web search and dated memory

Remembers every conversation by date, so it can tell you what it said back then and whether it is still true.

[Design](DESIGN.md) · [Test report](docs/results/hard-test.md)

https://github.com/user-attachments/assets/ac9d4f55-b2c8-4d3a-8802-3a0ed22b185e

## Results

- **Hard test: 26 of 28 correct, 2 partly correct, 0 wrong.** A made-up user sends 56 messages over three weeks, then asks 28 questions about them, with Claude Sonnet 5.5 and live web search. Median 3.4 s to the first word; $0.72 for the 28 answers. The [test report](docs/results/hard-test.md) has every answer and its grade.
- **Retrieval eval: 12 of 13** (`npm run eval`). The miss: asked about email tools on a day with no chats, it offered a CRM chat from the day before instead of the email-tools chat five days earlier.
- **63 unit and integration tests pass** (`npm test`), and `npm run typecheck` is clean.

## Getting started

Needs Node 20+, an Anthropic key and an Exa key.

```bash
cp .env.example .env   # paste in both keys
npm install
npm run dev            # http://localhost:3000
```

The first start downloads the embedding model once (about 315 MB). **View memories** in the sidebar shows what it remembers about you.

For a ready-made dated history: stop the server, run `npm run seed`, start it again and open http://localhost:3000/?seed=1. The seed prints questions to ask, such as *"Last Tuesday I asked you about Postgres hosting. Has any pricing changed since then?"*
