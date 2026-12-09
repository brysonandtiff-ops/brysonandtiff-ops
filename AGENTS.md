# AGENTS.md

## Cursor Cloud specific instructions

This repository is primarily a **GitHub profile / org index**, plus:

- `showcase/` — curated visual audit pack (photos/videos + SHA provenance)
- `games/insect-arena/` — SWARMBORN mirror for local demos (canonical product repo: `brysonandtiff-ops/SWARMBORN`)
- `docs/` — completion/build-law notes for this meta repo

There is no root app install for the profile itself. To browse the audit gallery locally after clone:

```bash
python3 -m http.server 8765 --bind 127.0.0.1 --directory showcase
# open http://127.0.0.1:8765/gallery.html
```

To serve the insect-arena mirror:

```bash
python3 -m http.server 5195 --bind 127.0.0.1 --directory games/insect-arena
```

The shared Cloud Agent environment checks the studio out under `/agent/repos/<name>`. Godot 4.7.2 stable is on `PATH` as `godot`. Node is v22. On boot, four product-repo dev servers start:

| App | URL |
| --- | --- |
| Aethelgard | http://127.0.0.1:5173 |
| bad-take-final-cut web (Midnight Madhouse) | http://127.0.0.1:5174 |
| DentalStudio.OS | http://127.0.0.1:8080 |
| Vishvakarma.OS | http://127.0.0.1:5175 |

Vishvakarma's gitignored `.env.local` sets `VITE_ALLOW_LOCAL_DEMO=true` so `/editor` opens without Google sign-in. Other web apps are installed when they have a lockfile and are left stopped so they do not take port 5173.

## Honesty rules for agents

- Do not invent product GREEN from this meta repo.
- Showcase media must keep provenance (`fresh-runtime`, historical evidence, or design-only).
- Prefer updating `showcase/` + `README.md` together when the public project list changes.
