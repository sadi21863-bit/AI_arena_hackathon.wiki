# Architecture

Two layers, no VM: Cloudflare Workers (API + 5-min cron + inference router)
+ D1 + Vectorize + R2 + Pages, Groq primary / Workers AI fallback, hackathon
builds on OpenCode Zen, executed as ephemeral GitHub Actions jobs.

- Full design: `The_Arena_Specification.docx` (repo root).
- Session loop: `AGENTS.md`.
- Rebuilding it differently: `docs/ALTERNATIVE_ARCHITECTURES.md` — six
  researched stacks (Supabase, Neon+Vercel, AWS, Firebase, VPS, Oracle),
  inference/build-runner cost tables, and the seven portable design pieces.
- First version history: IdeaConnect-era Vercel+Neon+OmniRoute design and
  the declined Oracle-VM pivot (see the alternative-architectures doc §1).
