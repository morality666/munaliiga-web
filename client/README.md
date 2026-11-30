# Munaliiga website

## Local setup

```sh
npm install
npm run dev
```

## Site configuration

The committed production configuration lives in `.env.production`. Vite loads
it automatically for production builds, including the GitHub Pages build.
Local development uses the fallback values from `src/config.ts`; create an
uncommitted `.env.local` only when you need local overrides.

| Variable | Purpose |
| --- | --- |
| `VITE_DISCORD_URL` | Discord invite used across the landing page and sidebar |
| `VITE_YOUTUBE_URL` | Community YouTube channel |
| `VITE_SEASON_NUMBER` | Season shown beside the language controls |
| `VITE_SIGNUPS_OPEN` | Optional `true`/`false` override for registration status |
| `VITE_SIGNUP_OPENS_AT` | ISO date and time for automatic opening when no override is set |
| `VITE_SIGNUP_CLOSES_AT` | ISO date and time the season gets underway; after it the off-season form replaces the signup links |
| `VITE_SIGNUP_URL` | Registration form |
| `VITE_OFFSEASON_FORM_URL_FI` / `VITE_OFFSEASON_FORM_URL_EN` | Off-season interest forms for the next season, per language |
| `VITE_DOTA_LEAGUE_ID` | The season's Valve league ticket that match results are fetched for |
| `VITE_TWITCH_CHANNELS` | Comma-separated caster channels the homepage stream always offers; `morality666` is checked first, except while a match is on and its casters from the schedule come first |

The application reads these values through `src/config.ts`. All `VITE_`
variables are bundled into the public site, so they must never contain secrets.

## Match results

`npm run fetch:matches` reads the games of `VITE_DOTA_LEAGUE_ID` from OpenDota,
which needs no API key. It adds new games to `src/matches/matches.json` and
their ids to the fixture's `matchIds` in `notes/schedule/season-<n>.csv` or
`notes/schedule/playoffs.csv`. The
`Fetch league match results` workflow runs it, commits any new results to
`main` and redeploys. During a season it runs every night at midnight Finnish
time; between seasons its schedule is commented out, and it can still be
started by hand from the Actions tab. It is not part of `npm run build`, so builds
work offline.

The standings at `/standings` are calculated from those same results when the
site is built, one point per game won, leaving out the playoffs. The homepage
playoff bracket fills the final from the semifinal winners.
`notes/schedule/README.md` explains the rules.

## Markdown notes

Main navigation notes live in:

- `notes/en/`
- `notes/fi/`

Community content is grouped into three folders:

- `notes/<language>/community/articles/`
- `notes/<language>/community/guides/`
- `notes/<language>/community/other/`

Each category’s `index.md` is its landing page and contribution guide. Other Markdown files in that folder automatically become children of the category. The first heading is used as the navigation title and the optional frontmatter `order` value controls its position.
