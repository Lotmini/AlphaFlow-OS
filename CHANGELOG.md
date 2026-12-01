# AlphaFlow OS — Public Changelog

## v10.4.0 — Final Lab Version (Current)
*Released: December 2024*

### ✨ New in This Release
- **19 specialized skills** across 4 domains (Operations, Knowledge, Strategy, Marketing)
- **5 visual environments** with distinct wallpapers, accents, and banner art
- **12 AI personas** with distinct voices and specialties
- **Skill 18: TTS Engine** — full audio cockpit with scene-based narration
- **Flagship skills:** Content Creator (#17) + TTS Engine (#18) — production grade
- **Fully static SvelteKit 5 + Tailwind v4 frontend** — no server required
- **Local-first sessions** — data stays in your browser (localStorage)
- **Workspace guard** — catches sync artifacts before they break builds

### 🔧 Technical Highlights
- Svelte 5 runes (`$state`, `$derived`, `$props`) throughout
- Module-level rune stores for all state (theme, chat, audio)
- Vite inlines `VITE_*` at build time — no runtime config leaks
- Notion token never enters bundle — sent via `X-Notion-Token` header
- Worker Gatekeeper @ `api.lotmanit.com` (ver 10.4.2) — atomic single-turn execution

### 📋 Known Limitations (Lab Version)
- Prompt submission is a stub — creates session but doesn't dispatch to model
- Audio deck workspace commit not wired
- No license gate / BYOK flow yet
- No team workspaces or sharing
- No SLA / uptime guarantees

---

## v10.3.0 — Theme & Image Injection Spec
*November 2024*
- Visual theme system (5 environments)
- Banner art specification (448×150, 16:9 canvas)
- Image injection pipeline for skill outputs

## v10.2.0 — License Management System
*November 2024*
- URL adoption & device ID handling
- License key verification flow
- Pilot handoff pack

## v10.1.0 — KPI-M Server + Cloudflare Worker
*October 2024*
- Cloudflare Worker integration
- Episode commit endpoint (`POST /commit-episode`)
- Console HTML (`cockpit.html`) on port 8080

## v10.0.0 — AlphaFlow OS Foundation
*October 2024*
- Initial SvelteKit 5 + Tailwind v4 architecture
- Skill gallery (19 skills)
- Session persistence
- Input composer + sidebar drawer

---

**Next:** v10.5.0 — Commercialization Prep (license gate, BYOK, observability, team features)