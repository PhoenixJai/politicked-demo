# Politicked

Live 1v1 debate platform. Get matched on a topic, debate in timed turns over WebRTC, and let the audience vote in real time. Players earn ELO and climb a leaderboard.

> Demo repo: screenshots and overview only. Live site: [politicked.live](https://politicked.live/)

![Live debate arena: timed turn, live vote, live chat](docs/screenshots/01-live-debate-arena.png)
*Debate arena. The turn banner shows whose turn it is and the time left, the live vote updates as the audience votes, and live chat runs alongside.*

## Flow

| Step | What happens | Screenshot |
|---|---|---|
| 1. Dashboard | Rank, ELO, and trending arenas with one-click join | [Dashboard](docs/screenshots/02-dashboard.png) |
| 2. Pick a category | Categories ranked by a trending signal | [Categories](docs/screenshots/03-choose-category.png) |
| 3. Pick a question | Questions with players online and ELO range | [Questions](docs/screenshots/04-pick-question.png) |
| 4. Debate live | Structured phases (e.g. Pro Opening), per-turn timer, live vote, live chat | [Arena](docs/screenshots/01-live-debate-arena.png) |
| 5. Review | Past debates with a review option | [Live debates](docs/screenshots/06-live-debates.png) |
| 6. Rank | ELO, tiers, and a leaderboard | [Leaderboard](docs/screenshots/07-leaderboard.png), [Profile](docs/screenshots/08-profile.png) |
| Extra | Submit your own topic for review, optionally challenging a specific opponent | [Submit topic](docs/screenshots/05-submit-topic.png) |

## Screenshots

### Dashboard
![Dashboard](docs/screenshots/02-dashboard.png)

### Choose a category
![Choose a category](docs/screenshots/03-choose-category.png)

### Pick a question
![Pick a question](docs/screenshots/04-pick-question.png)

### Submit a topic
Topics are reviewed before going live. A direct challenge targets a specific opponent.

![Submit a topic](docs/screenshots/05-submit-topic.png)

### Live debates
![Live debates](docs/screenshots/06-live-debates.png)

### Leaderboard
![Leaderboard](docs/screenshots/07-leaderboard.png)

### Profile
![Profile](docs/screenshots/08-profile.png)

### Marketing site
Waitlist landing page at [politicked.live](https://politicked.live/).

![Landing hero](docs/screenshots/09-landing-hero.png)
![How it works](docs/screenshots/10-landing-how-it-works.png)

## Stack

React, TypeScript, Node.js/Express, MongoDB, LiveKit (WebRTC), deployed on Railway.

## My contributions

- Built the public landing page and waitlist capture, with tests (AI-assisted design, refined by the team's front-end engineer)
- Implemented the debate arena UI
- Implemented security-audit fixes across auth, sessions, and voting
- Wrote a post-deploy smoke-check script (health, auth, CORS) and manually verified each release
- Configured Railway deployment

## Notes

Screenshots use test accounts and sample data. AI-assisted development; all generated code reviewed.
