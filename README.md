# fantasy-soccer-showcase

# Fantasy Soccer

A head-to-head fantasy soccer game where every player from Europe's top 5 leagues (Premier League, La Liga, Serie A, Bundesliga and Ligue 1) is in **one combined player pool**. Instead of picking a squad from a single league, managers draft from all five, set a weekly lineup in the formation of their choice, and play a different opponent in their league each week, like ESPN or Sleeper fantasy football, but for soccer.

**Live site:** [fantasy-soccer-liart.vercel.app](https://fantasy-soccer-liart.vercel.app)

> Status: running on live data from all five leagues (Premier League, La Liga, Serie A, Bundesliga and Ligue 1). The app is in private testing ahead of a public launch.

## Features

- **One global player pool:** players from every competition in a single draft, with rankings built from real match stats.
- **Live snake draft:** a real-time draft room with a server-side pick timer, autopick from your queue or the rankings, and bots that fill empty spots and draft a balanced squad.
- **Formations and positions:** pick a formation (4-3-3, 3-5-2, 4-2-3-1 and more) and fill each slot with an eligible player. Players can also play positions they've started at regularly, not just their listed one.
- **Scoring based on Fantasy Premier League:** points for minutes, goals, assists, clean sheets, saves, penalty saves, defensive contributions and cards, plus bonus points for the top-rated players in each match.
- **Head-to-head matchups:** weekly opponents, live scoring as stats come in, a full schedule and standings (3 points for a win, 1 for a draw).
- **Playoffs:** a 4- or 6-team bracket with a play-in, reseeded semifinals, a final and a third-place game.
- **Waivers and free agents:** rolling priority or FAAB bidding, processed automatically each week.
- **Trades:** propose, counter, accept or reject, with a review period (commissioner veto or league vote) and roster checks.
- **Injuries and suspensions:** player statuses synced from the data provider, with IR spots on every roster.
- **Automatic data updates:** fixtures, stats, points and injuries import on a schedule, more often around match times.

## Tech stack

- **Frontend:** [Next.js](https://nextjs.org) (App Router), TypeScript, Tailwind CSS
- **Backend and database:** [Supabase](https://supabase.com) (Postgres, Auth, Realtime, `pg_cron` for scheduled jobs). Game rules such as scoring, drafts, waivers, trades and playoffs are enforced in the database, with row-level security.
- **Data:** [Sportmonks](https://www.sportmonks.com) Football API
- **Hosting:** [Vercel](https://vercel.com)
- **Testing:** Vitest unit tests, database tests against an in-memory Postgres (PGlite), and a headless-Chrome check that loads every page of the app

## Source code

The source code is private for now. This repository is a public overview of the project. If you'd like to see the code (for example, as a recruiter or interviewer), reach out on [LinkedIn](https://www.linkedin.com/in/abhinav-mummidi-010461392/) or [GitHub](https://github.com/Abhi-M777) and I can walk you through it.

## Disclaimer

This is an independent project. It isn't affiliated with or endorsed by any league, club or player. No club crests, league logos or player photos are used.

<img width="1232" height="963" alt="image" src="https://github.com/user-attachments/assets/13214504-1126-4cb7-b016-91f5efe3c09d" />

<img width="1232" height="969" alt="image" src="https://github.com/user-attachments/assets/3b0ab030-8b63-4268-be3a-995c3733071c" />

<img width="1400" height="856" alt="image" src="https://github.com/user-attachments/assets/08df3852-c2a1-4ca2-a3d3-fbef4d177fc5" />


