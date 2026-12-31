# Repertoire Trainer

A single-page chess opening trainer: learn, experiment and drill lines from my repertoire
(Accelerated Dragon, King's Indian Defense, King's Indian Attack, Italian Game, Alapin Sicilian,
Panov–Botvinnik), plus real Lichess middlegame and endgame puzzles and an endgame trainer.

- Everything lives in `index.html` – no build step. Deploy the repo as a static site on Vercel.
- Puzzles: Lichess puzzle database (CC0). Engine: Stockfish 10 (asm.js) loaded from a CDN.
- Progress is stored in the browser and, when signed in, synced through Supabase.

## Sync setup (one time)
1. Create a free project at supabase.com.
2. SQL Editor → paste `supabase.sql` → Run.
3. Project Settings → API: copy the Project URL and the `anon` public key into `SYNC_CONFIG` in `index.html`.
4. Optional: Authentication → Providers → Email → turn off "Confirm email" to skip the confirmation email.
