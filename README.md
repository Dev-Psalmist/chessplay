# Chess Play

Chess Play is an online chess application for players who want to practise, solve puzzles and play matches against the computer or another player.

Players can start a game, use the chess clock, review their progress and invite another player to an online match.

## Main sections

- **Play:** Start a game against the computer.
- **Puzzles:** Solve chess puzzles and progress through levels.
- **Multiplayer:** Create or join an online game with an opponent.
- **Profile:** View player details and game statistics.

## Run locally

```bash
npm install
npm run dev
```

## Configuration

Create `.env.local` and provide:

```env
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
```

Apply the SQL migrations in `supabase/migrations` to the connected Supabase project before using online multiplayer.

## Project details

- Next.js
- React
- Supabase
- chess.js
- Stockfish