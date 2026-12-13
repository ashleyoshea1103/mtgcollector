# Roadmap

What each release holds, and the smaller items left for later. A branch that leaves minor work undone adds it under "Deferred", naming the release or branch that will do it.

## v0.1: the first release
`develop` as it is, with no new features: the release PR is #18 (`develop` → `main`), tagged `v0.1.0` with a GitHub release.

- **Cards:** Scryfall's card data imported daily; search by name, set, type, rarity and colours; a page for each printing, with its prices and other printings.
- **Your cards:** accounts with email and password; the collection, grouped by set, colour, type, rarity or mana value, searchable; custom groups (binders, decks, boxes).
- **Prices:** Cardmarket in EUR, with an EUR | GBP switch at the ECB's daily rate.
- **Design:** direction A, dark and binder-style, with a light theme.

## Next, before v0.2: a lighter pre-push hook
`feature/lighter-pre-push`. CI stays the gate: the ruleset keeps requiring its full `verify` before anything merges into `develop` or `main`.

- The hook runs only the fast checks: the lockfile check, the Go module-cache check and a compile, not the full verify with the Postgres and frontend tests. `scripts/verify.sh` stays for running by hand.
- It keeps running its own installed copy (`scripts/install-hooks.sh`), so a branch can't change the checks on it.
- A stale installed copy is reported plainly ("your installed hook is out of date: run `./scripts/install-hooks.sh`") instead of surfacing as a failed check, as happened when the bundled-packages fix was merged but not installed.

## v0.2: sign in with Google or Discord
Still run locally. Google and Discord both accept `http://localhost` redirect URLs.

- **OAuth only.** Sign-in is with Google or Discord. The password signup, login and hashing code is deleted.
- **One sign-in page.** `/login` offers "Continue with Google" and "Continue with Discord"; `/signup` redirects to it. A first sign-in makes the account, and the redirect back to the page you came from still works.
- **Matching accounts.** A sign-in whose provider says the email is **verified** joins the account with that email, so an existing account, and the same person through both providers, reach one collection. A provider email that isn't verified is refused, with a message saying to verify it there.
- **Identity.** Once linked, a sign-in is known by its provider and that provider's account id, not its email; the email shown updates from the provider at each sign-in.
- **Development login.** A dev-only login for the seeded account, turned on by a setting and refusing any database but the development one, as `cmd/seed` does.
- **Secrets.** A git-ignored `backend/.env.local`, read in development, with a tracked `.env.example` naming the variables. The README walks through making the Google OAuth client and the Discord application.

## v0.3: online
- **Hosting:** Render's free web service runs the Go server unchanged (it serves the built frontend with `STATIC_DIR`); Postgres is Neon's free plan (1 GB per project; the card data is about 225 MB). A free Render service sleeps when idle, so the first visit after a quiet spell waits for it to wake. The daily Scryfall import catches up then: the server checks hourly whether one is due.
- **Who can join:** anyone with a Google or Discord account. The per-user limits stand (50,000 entries, 500 groups).
- **Before it goes up:**
  - rate limits keyed on the client's real address from the proxy's header, trusted only from the proxy; today every request would look like it came from the proxy;
  - the build that compiles the frontend and sets `STATIC_DIR`, `ALLOWED_HOSTS` and the database URL;
  - production redirect URLs for Google and Discord;
  - backups of the database.

## Later
- **An account page:** the linked Google and Discord sign-ins, unlinking one, and deleting the account.

## Deferred
### From the pages (#16)
- **Autocomplete:** a name autocomplete in the search box. The endpoint and its client function (`autocomplete` in `frontend/src/api/endpoints.ts`) exist.
- **"In: Trade binder ×2" on the card page:** needs an endpoint listing an entry's groups.
- **Focus after a group's last card is removed:** it goes to the first section, not a page-level heading.
- **Set symbols:** retry one whose image failed to load when the browser comes back online; check in Firefox and Safari that the set-symbol probe image and its CSS mask share one fetch.

### From GBP prices (#22)
- `.rate-note` makes the collection's euro subtitle a size smaller.
- The rates handler borrows card search's timeout wording.
- **Test gaps:** conversion on the group page and in the card page's price cells; fetching the rate again after a change of user; the `RunDaily` loop itself.
- **Docs:** the README intro still says only EUR, and its app section doesn't mention the switch; the `/api/rates` row is out of order in the API table; the header comment in `frontend/src/lib/currency.ts` is out of date.
- A malformed rate's text isn't truncated in the warning log.
