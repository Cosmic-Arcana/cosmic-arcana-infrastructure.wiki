# Cosmic Arcana

Every repository keeps its own wiki, generated from the repositories themselves.

| Repository | What it is |
| --- | --- |
| [ai-service-api](https://github.com/Cosmic-Arcana/ai-service-api/wiki) | Cosmic Arcana AI service (NestJS): the fortune-teller's mind. Tarot readings, fictional predictions and every call to Claude through the Anthropic SDK. Built with Claude Code Remote Control from my smartphone, wherever I am, whenever I have tokens left worth spending |
| [arcana-prng-fingerprint](https://github.com/Cosmic-Arcana/arcana-prng-fingerprint/wiki) | No description is set on GitHub yet. |
| [arcana-rng-lab](https://github.com/Cosmic-Arcana/arcana-rng-lab/wiki) | No description is set on GitHub yet. |
| [cosmic-arcana-extension](https://github.com/Cosmic-Arcana/cosmic-arcana-extension/wiki) | Manifest V3 Cosmic Arcana browser extension |
| [cosmic-arcana-infrastructure](https://github.com/Cosmic-Arcana/cosmic-arcana-infrastructure/wiki) | Cosmic Arcana infrastructure: reusable GitHub Actions, digest-pinned application manifests, and the validation that asks whether a new service still fits the whole stack. |
| [cosmic-arcana-mobile](https://github.com/Cosmic-Arcana/cosmic-arcana-mobile/wiki) | Expo React Native client for Cosmic Arcana |
| [cosmic-arcana-sdk](https://github.com/Cosmic-Arcana/cosmic-arcana-sdk/wiki) | Cosmic Arcana SDK: the contracts the services agree on. Versioned domain events, resources and parsers that reject anything off-contract. No dependencies. |
| [cosmic-arcana-storefront](https://github.com/Cosmic-Arcana/cosmic-arcana-storefront/wiki) | Cosmic Arcana frontend + BFF (Next.js): an AI fortune-teller that turns your question, tarot cards and real NASA data into a fictional reading. Built with Claude Code Remote Control from my smartphone, wherever I am, whenever I have tokens left worth spending |
| [history-service-api](https://github.com/Cosmic-Arcana/history-service-api/wiki) | Cosmic Arcana history service (NestJS): the read side. Consumes spread.created and projects it into a denormalized spread history, once and only once, behind an inbox. |
| [mcp-service-api](https://github.com/Cosmic-Arcana/mcp-service-api/wiki) | Cosmic Arcana MCP service (NestJS): the AI agent's doorway. Exposes app capabilities as MCP tools, with agent auth, on-behalf-of tokens and user-scoped data access. Built with Claude Code Remote Control from my smartphone, wherever I am, whenever I have tokens left worth spending |
| [nasa-service-api](https://github.com/Cosmic-Arcana/nasa-service-api/wiki) | Cosmic Arcana NASA service (NestJS): the window to the real sky. Fetches, normalizes and caches NASA data so readings can draw on real astronomy without pretending it's science. Built with Claude Code Remote Control from my smartphone, wherever I am, whenever I have tokens left worth spending |
| [tarot-service-api](https://github.com/Cosmic-Arcana/tarot-service-api/wiki) | Cosmic Arcana tarot service (NestJS): the write side of spreads. Owns the spread aggregate and announces spread.created through a transactional outbox, atomically with the write. |

Start with [Architecture](https://github.com/Cosmic-Arcana/cosmic-arcana-infrastructure/wiki/Architecture).
