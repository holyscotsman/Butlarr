# Butlarr: summary of the cloud session work (v2512.1.5 to v2512.1.10)

Written 10 Dec 2026 from the git history and the code on the branch. Use it to merge this work with the newer Butlarr version on the Mac.

## Where the code is

- **Repository:** `holyscotsman/Butlarr` (GitHub, public)
- **Branch:** `claude/fix-loading-spinner-M7Llz`, 11 commits on top of `main`. It isn't merged and has no pull request.
- **`main`:** still at v2512.1.4 (29 Dec 2025).
- **Other branch:** `chore/deps-update-2026-11` is `main` plus one Python dependency update. It doesn't contain any of this work.
- **Size:** 18 files changed, about 8,000 lines added. About 6,000 of those are `frontend/package-lock.json`.

To get the code on the Mac:

```bash
git clone https://github.com/holyscotsman/Butlarr.git
cd Butlarr && git checkout claude/fix-loading-spinner-M7Llz
git diff main..claude/fix-loading-spinner-M7Llz --stat
```

## What was built, by version

| Version | Commit | What changed |
|---|---|---|
| 2512.1.5 | `ad12208`, `5f33409` | Fixed the endless loading spinner |
| — | `66d792d`, `aae8687` | Added `package-lock.json`; install/update scripts now pull this branch |
| 2512.1.6 | `a95e4f8` | Rewrote the setup wizard as 3 steps |
| 2512.1.7 | `c9a3806` | New Movies library page and API |
| 2512.1.8 | `48b1488` | Longer timeouts; added the quick-scan endpoints the wizard needed |
| 2512.1.9 | `6cb8b7c` | Logging for saving and loading the config |
| (2512.1.9) | `477f5c8`, `20193eb` | Plex logging; wizard passes Plex credentials directly |
| 2512.1.10 | `3807dc3` | Plex connection test also lists libraries and counts movies and shows |

### 1. Loading spinner fix (v2512.1.5)

**Problem:** the app sat on a spinner forever when the backend didn't answer, because API calls had no timeout.

- `frontend/src/services/api.js`: every request has a timeout (`AbortController`). The default is 15 seconds. URLs containing `/test/`, `/sync` or `/quick` get 60 seconds, because those wait on Plex, Radarr and the other services.
- `frontend/src/App.jsx`: if the first status call fails, the app shows an error screen with a Retry button instead of spinning.

### 2. Three-step setup wizard (v2512.1.6, extended in v2512.1.10)

`frontend/src/pages/SetupWizard.jsx` was rewritten to match the wizard you described from the earlier v2512.1.6:

1. **Connect Plex:** URL and token. After it connects, it shows a Library Status panel with movie, TV show and duplicate counts. As of v2512.1.10, if no movies are found it lists the library names and types Plex returned, or says no libraries were found.
2. **Services, all on one page:** Radarr, Sonarr, Overseerr, Tautulli and FileBot, each in a card that expands. Every card has its own Test button, which saves the settings when the test passes.
3. **AI setup:** Anthropic and OpenAI API keys, plus a card to download a free local model.

### 3. Movies library page (v2512.1.7)

- **Front end:** `frontend/src/pages/Movies.jsx`, linked from the side menu (`Layout.jsx`) and routed at `/movies` (`App.jsx`).
  - The table shows Title, Year, IMDb, Quality, Codec, Size, Duration, Status and Actions.
  - It has search, sorting, resolution and HDR filters, and 50 rows per page.
  - The "Sync from Plex" button pulls the library.
  - Delete opens a confirm dialog and deletes through Radarr.
- **Back end:** `backend/api/routes/movies.py`, registered in `backend/main.py` and `backend/api/routes/__init__.py`.
  - `GET /api/movies`: paged list with search, filters and sorting
  - `GET /api/movies/stats`: totals, resolution breakdown, HDR count, duplicates, average rating
  - `GET /api/movies/{id}`: one movie with all its files
  - `POST /api/movies/sync`: pulls every Plex movie library into the database and adds or updates each movie's details
  - `DELETE /api/movies/{id}`: deletes in Radarr by TMDB ID (with files and an import exclusion), then removes the movie from Butlarr's database and logs it in Activity

### 4. Service timeouts and quick-scan endpoints (v2512.1.8)

- **Problem:** the wizard called `/api/scan/movies/quick` and `/api/scan/shows/quick`, which didn't exist. Separately, Radarr tests timed out because the front end gave up after 10 seconds while the back end waited up to 30.
- **Fix:** both endpoints were added to `backend/api/routes/scan.py`. They fetch from Plex, count movies with more than one file as duplicates, store new items in the database, and return counts. As of the later fix, they also accept `plex_url` and `plex_token` as query parameters, so they work before the config is saved.

### 5. Config logging (v2512.1.9)

- `backend/utils/config.py`: loading, saving and updating `/app/data/config.json` now log what happened.
- Before this, any error while loading the config file was silently swallowed. Butlarr then fell back to an empty config, so Plex looked unconfigured with no explanation.

### 6. Plex diagnostics (v2512.1.9 to v2512.1.10)

- `backend/core/integrations/plex.py`: logs every Plex library found with its type and title, which libraries are treated as movie libraries, and how many items came from each.
- `backend/api/routes/setup.py`: `POST /api/setup/test/plex` now also fetches the libraries and counts movies and shows in the first movie and show library. The results come back in `details` (`library_names`, `library_types`, `movie_count`, `show_count`).

## Still broken or unfinished

1. **Plex loads 0 movies.** This is the main open bug and it isn't solved. The connection test passes, but the wizard and "Sync from Plex" both show 0 movies. The v2512.1.10 change was pushed but never tested on your server.
   - The next step is to read the container logs for the lines `Plex libraries found` and `Movie libraries found`. They show whether Plex returned no libraries, returned them with a type other than `movie`, or errored.
   - You can also run this from the Unraid box: `curl "http://<plex-ip>:32400/library/sections?X-Plex-Token=<token>" -H "Accept: application/json"`
2. **The wizard calls three endpoints that don't exist.** These were found while writing this summary and haven't been fixed. Their failures are swallowed, so they fail silently.
   - `GET /api/ai/local/status`: the real one is `GET /api/embedded-ai/status`.
   - `POST /api/ai/local/download`: the real one is `POST /api/embedded-ai/download/start`, with progress at `GET /api/embedded-ai/download/progress`.
   - `POST /api/scan/analyze`: no such endpoint. The closest is `POST /api/scan/start`. So the "AI analyzes your library after setup" step never runs.
3. **Hourly auto-sync was asked for but never built.** Movies only sync when you press the button or connect Plex in the wizard.
4. **Duplicate counts are approximate.** They count movies with more than one file. The Movies page reads duplicates from the `MediaFile` table, which the sync doesn't fill, so its duplicate column will show none.
5. **Movies removed from Plex stay listed.** The sync adds and updates but never removes them, so `movies_removed` is always 0.
6. **Your Plex token goes in a URL.** The wizard passes it as a query parameter, so it can end up in server or proxy logs. Sending it in the request body or a header would be safer.
7. **Broken config files are still ignored.** If the config file is unreadable, Butlarr still falls back to an empty config. The difference now is that it logs the error.

## What to carry into the combined version

- **Keep:** the API timeouts and retry screen, the Movies page and its API, the quick-scan endpoints, the config and Plex logging, and the fuller Plex test.
- **The wizard:** decide whether to keep this 3-step wizard or use the newer version's interface. If you keep it, fix the three endpoint paths listed above first.
- **Install scripts:** `install.sh` and `update.sh` default to this branch (`BRANCH="${BUTLARR_BRANCH:-claude/fix-loading-spinner-M7Llz}"`). Point them at the combined branch.
- **Versions:** the number lives in three places: `VERSION`, `frontend/package.json`, and the fallback in `backend/utils/version.py`. Bump all three together. The last one used here is `2512.1.10`.
