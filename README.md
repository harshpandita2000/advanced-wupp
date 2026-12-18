# Advanced Wupp

An advanced, privacy-first WhatsApp companion app. Building on the foundation of the original [Wupp](https://github.com/hanzalaramz/Wupp) project.

## Vision

- Superior privacy controls (per-chat ghost modes, local history vault)
- AI-powered smart replies (fully local)
- Multi-platform: Web (this repo), Android, planned Desktop
- Modern Material 3 / glassmorphism UI
- Integration with `whatsapp-rust` (WASM for web, native for mobile)

## Current Status

**Phase 1 started**: Beautiful modern web landing + interactive privacy demo.

## Tech Stack

- Next.js 15 (App Router)
- TypeScript
- Tailwind CSS v4
- Future: whatsapp-rust WASM bridge

## Getting Started

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Roadmap

1. Web UI & mock features ✅ (in progress)
2. whatsapp-rust WASM integration for real messaging
3. Native mobile clients with advanced features
4. AI features & desktop

## Disclaimer

This is an independent project. Not affiliated with WhatsApp or Meta. Using unofficial clients may violate WhatsApp's Terms of Service. Use at your own risk.

Original Wupp: https://github.com/hanzalaramz/Wupp
Website: https://wupp-app.vercel.app/
