# Handoff: the commercial package

**For a fresh Claude Code session that will build the white-labelled,
sellable version of this software.** Everything it needs is here. Read it all
before touching anything — it is long because the work it describes was done
once already and lost, and this document is what replaces it.

Written 17 November 2026, from the chat that built both lines.

---

## 0. Read this first

The commercial fork **was built and no longer exists.**

On 29 October 2026 it was built in a cloud session as `/home/user/minga`: a
standalone git repository with five commits, plus a 354 KB tarball. It was
never pushed to any remote. The container has since been rebuilt, and the
folder, the tarball and the scripts that generated it are gone.

Nothing of it ever touched this repository — that was the point of a one-time
fork, and it held. This repository is intact.

**So the first rule of the rebuild: create the remote and push before building
anything else.** An empty commit on a new GitHub repository, pushed, in the
first five minutes. Then work.

What is lost is the typing, not the thinking. Sections 4 and 5 are the
specification: the decisions, the inventory, the bugs the work exposed and the
shape of each file. A session that follows them gets to the same place in a
few hours without re-deriving any of it.

---

## 1. The two lines

| | **original** | **package** |
|---|---|---|
| What | Viena Latina's own site, running in production | the white-labelled product, to sell |
| Repository | `pablovolenski/vienalatina` | a new one — does not exist yet |
| Branch | `claude/relaxed-faraday-h4zd09` | — |
| State | `b0ddce1`, pushed, clean, 491 tests | to be rebuilt |
| Server | one Hetzner box, live | none yet |
| Continues in | the existing chat | a new chat, separate folder |

**The rule that keeps them apart: the package is a one-time fork.** It copies
this repository once and then lives its own life. It never edits this one. The
cost was accepted deliberately when the decision was taken (§3): from the fork
onward, a fix made in one line does not reach the other by itself.

The original keeps changing. Whoever rebuilds the package should fork from
whatever `claude/relaxed-faraday-h4zd09` holds at that moment, not from
`b0ddce1`, and should read `git log` since then for anything that changes the
inventory in §5.

---

## 2. The commercial instructions, verbatim

Pablo's brief, 29 October 2026 — quoted in full, because this is the actual
requirement and everything else in this document is downstream of it:

> i need to start packing this. This is now running on a server which belongs
> to Viena Latina. That will probably suffer more modifications, probably from
> this very same chat. But I want to release a 1.0 stable version of a
> white-labeled software, and for that I need to generate a copy of this,
> white-labele it, and generate some way of installing it easily in a server
> with a set up wizard or modifying a config file like in Wordpress... the end
> result should be a bunch of files in a folder that can be excecuted in a
> server to set up the platform we have been building

And the split instruction, 17 November 2026:

> We're splitting this project into two lines:
> - "original": this chat, continues improving the original software
> - "package": the commercial version, which will continue in a new chat in a
>   separate folder

Two earlier statements of intent, from the same conversation, that give the
commercial goal its shape:

> I want to release a 1.0 **stable** version

and, as the reason the whole labels-and-identity phase was built in the first
place, the platform is meant to be sold **to other community organisations** —
which is why every word on screen is editable from inside the software rather
than in a file.

---

## 3. Decisions already taken

Put to Pablo on 29 October, with the trade-offs stated; these are his answers.
They are settled unless he reopens them.

**1. A one-time fork.** Not a release script that re-exports from this
repository, not a shared upstream with this site as install #0. A new,
standalone repository, white-labelled in itself, diverging from day one. He
was told plainly that every later fix then has to be ported twice, by hand,
forever, and chose it anyway — it keeps the live server's repository
untouched, which was worth more to him than cheap syncing.

**2. Install = one script plus a config file.** `cp install.conf.example
install.conf`, edit it, `sudo bash install.sh`, done; the script prompts for
whatever the file left blank. The alternatives offered were a compose-only
install with no host changes, and a config file plus a manual guide.

**3. One language at install; translation optional afterwards.** The installer
asks for the site's main language. Extra languages and the self-hosted
translation pipeline are a separate step afterwards, because the models are
about a gigabyte and most buyers start monolingual.

**4. The product is called Minga.** His words: *"Minga", but this can change.*
A minga is collective communal work in the Andes, which fits. It is mechanical
to rename: it appears as `themes/minga`, `minga/board:1`, `/opt/minga`,
`/srv/minga`, `minga-build`.

**Not decided, and waiting on him** (§7): the licence, whether the name
stays, and whether a Spanish-only members area is acceptable for the first
customers.

---

## 4. Architecture

What the software is, before any packaging. Everything below is in this
repository today.

```
          the public site                      the members area
   ┌────────────────────────────┐      ┌──────────────────────────────┐
   │ Hugo: articles, pages,     │      │ Flask + SQLite at /comunidad/│
   │ an agenda, profiles        │ ◄─── │ wall, private messages,      │
   │ plain files, nothing runs  │      │ editor, calendar, roles,     │
   └────────────────────────────┘      │ Gestión                      │
                 ▲                     └──────────────────────────────┘
                 │                                    │ commits
                 └──── built from ──── Gitea on the same machine ◄─────┘
```

| Piece | What | Where |
|---|---|---|
| Public site | Hugo, static output | `config.yaml`, `content/`, `themes/vienalatina/`, `static/` |
| Members area | Flask + SQLite + gunicorn | `apps/board/` |
| Git server | Gitea, container | `infra/gitea/` |
| Build | Woodpecker CI today | `.woodpecker.yml` |
| TLS / routing | Caddy on the host | `infra/caddy/Caddyfile` |
| Translation | OPUS-MT on CPU, no API key | `scripts/translate.py`, `docker/translate/` |
| Images | board + translate | `docker/` |

**The members area is the only part that runs code to answer a request**, and
the only part whose data is not reproducible from the repository. It is what
gets backed up (`scripts/backup-board.sh`).

### The catalogue — the thing that makes white-labelling possible

`apps/board/strings/*.yaml`, 17 files, ~664 keys. Every word the members area
says: labels, flash messages, validation errors, the audit log's sentences,
the two emails, the editor toolbar. Each entry is keyed by language and
carries a `_note` saying where it appears, for whoever edits it.

```yaml
nav.muro:
  es: "Muro"
  _note: "El tablón interno donde los miembros escriben entre ellos."
```

Read through `strings.t(key, lang, **values)`. Only *differences* are stored
(in SQLite for the members area, in `data/ui.yaml` for the public site), so a
wording improved in a later version reaches every install that has not
deliberately overridden it. The Gestión → Textos screen is generated from the
catalogue, so a string extracted later appears on it by itself.

Two guard tests hold it together (`apps/board/tests/test_strings.py`) and they
are the reason this is mechanical rather than risky:

- every `t("…")` used must exist in the catalogue;
- every key in the catalogue must be used somewhere;
- no `t(...)` at module level — it reads overrides off the request, so a dict
  built at import freezes the shipped words into the process. `ROLE_LABELS`,
  `STATE_LABELS` and the audit sentences are **functions** for this reason.

The guards only see **literal** keys. `t("a" if n == 1 else "b")` renders
perfectly and reads to them as a key nobody shows; so does a key assembled
from a column value or sitting in a tuple. The ternary goes outside the call,
and a table of keys becomes a function of spelled-out `t()` calls. This bit
three times during the original work and twice during packaging.

### Identity

`apps/board/identity.py` holds the site's name, tagline, contact and social
accounts, per language, with only the differences stored; `identity.name()`
is memoised on `g` and never raises. The public theme reads the name through
`themes/*/layouts/partials/site-name.html`, so there is one source.

---

## 5. What was already built for the package — the specification

This is the lost work. Five commits, in this order, with the first
deliberately empty of changes.

### Commit 1 — the carbon copy

`git ls-files` of this repository, copied into a new folder, `git init`,
committed unchanged. **Do this again.** It costs nothing and it makes every
later commit read as a diff: without it, the fork is a new codebase nobody can
review.

### Commit 2 — white-label the application

**The inventory.** 63 files mentioned Viena Latina. They split into four
kinds, and only the first two are interesting:

*Code that carries the install's identity:*

| File | What it held | What it becomes |
|---|---|---|
| `identity.py` | `LANGUAGES` — three languages, name hardcoded ×3 | one entry built from `SITE_NAME` / `SITE_LANG` / `SITE_TAGLINE` env |
| `strings.py` | `LANGS`, `LANG_LABELS`, `DEFAULT_LANG` | `SITE_NAME`, a label map of ~13 languages, `BASE_LANG` vs `DEFAULT_LANG`, `LANGS = (DEFAULT_LANG,)` |
| `app.py` | `GITEA_URL`, `BASE_URL`, `CONTENT_REPO`, `MAIL_FROM` defaults | neutral or empty; `BASE_URL` empty on purpose, because a guessed one puts a wrong address in somebody's invitation |
| `gitea.py` | commit-author name and email fallback | `strings.SITE_NAME`, `MAIL_FROM` |
| `events.py` | ICS `PRODID` and `UID:…@vienalatina.com` | the site's name, and the host from `BASE_URL` |
| `brand.py`, `identity.py`, `ui.py` | generated-file headers naming the domain | name the install |
| `templates/profile_edit.html` | showed `vienalatina.com{{ address }}` to a member | `{{ site_host }}`, a context processor off `BASE_URL` |

*Catalogue strings naming the domain* — 13 sentences members actually read
("Esto va a vienalatina.com…"). They become "el sitio público". The two
emails and the sign-in line already take `{sitio}`.

The rest is prose in comments and docstrings (~26), example data in tests
(~7), and the theme path.

**Two real bugs this exposed. Both will recur in any rebuild, and neither is
cosmetic:**

1. **The catalogue's language and the install's language were one constant.**
   `sitio.yaml` ships German and Portuguese for the public strings; with
   `LANGS` reduced to the install's single language, the loader rejected them
   and *the application would not start*. The fix is the distinction worth
   keeping: `BASE_LANG = "es"` is the language the shipped words are written
   in, fixed; `DEFAULT_LANG` is the language this site is installed in. The
   loader validates entries against every language the software has a *label*
   for (so `sp` for `es` is still caught), requires `BASE_LANG`, and `t()`
   falls back to `BASE_LANG` last. A German install then shows German wherever
   the catalogue has it and the shipped Spanish everywhere else.

2. **Calendar UIDs carried one association's domain.** Two installs would have
   handed one phone two different events under a single identifier. Use the
   host from `BASE_URL`.

**The restructure.** `site-template/` holds what becomes the buyer's own site
repository — `themes/minga/` (renamed), `content/`, `static/`, `config.yaml`.
`apps/board/` stays the software. Three test constants and a few comments
follow the paths (`test_strings.py`, `test_templates.py`, `test_brand.py`).

`apps/board` was deliberately **not** renamed to `app/`: it is already neutral,
and the rename would churn imports across twenty test files for nothing.

### Commit 3 — white-label the machinery, and remove two moving parts

Templates with `@@VALUE@@` placeholders, rendered by the installer:
`infra/caddy/Caddyfile.tmpl`, `infra/gitea/docker-compose.yml`,
`site-template/config.yaml.tmpl`, `site-template/static/robots.txt.tmpl`.
Viena Latina's four redirect domains and its WordPress 301s go. Gitea gains
`INSTALL_LOCK=true`, sqlite paths and `OFFLINE_MODE=true` so its web installer
never appears. The board's compose reads every instance value from `.env`.

**Woodpecker removed.** It needs an OAuth application in Gitea, a server, an
agent, a shared secret and a trusted-repository flag — five things to automate
on somebody else's machine for one `hugo --minify`. Replaced by
`/usr/local/bin/minga-build` and a systemd timer, about forty lines: `git
fetch`, translate if enabled, `hugo --minify --printPathWarnings
--panicOnWarning`, `rsync` into the web root. Costs up to a minute of delay
and the build UI.

**Decap CMS removed.** The members area's own editor publishes the same
commits to the same repository and has since Publicaciones existed. Keeping it
meant a second OAuth app, a CORS block in Gitea, a JavaScript bundle fetched
at build time and an `/admin` route to keep crawlers out of.

Both removals are the same judgement: **an OAuth dance is the most brittle
thing an installer can be asked to do.**

### Commit 4 — the installer

`install.conf.example` (~83 lines, every value explained) and `install.sh`
(~519 lines). Nine steps:

1. read the config, ask for what is missing, show a summary, confirm
2. preflight: distro, 2 GB RAM, 10 GB disk, ports 80/443, **DNS already
   resolving here** — Let's Encrypt is answered on this machine
3. packages: docker, caddy, git, curl, openssl, rsync; timezone
4. directories: `/opt/minga` (software), `/srv/minga/{gitea,board,site}`,
   `/var/www/$DOMAIN`
5. Gitea up; admin user via `gitea admin user create`; repository and a
   `write:repository` token via its API
6. seed the site: render the templates, seed pages in the install's language,
   `git init`, push
7. members area: generate `.env` (`BOARD_SECRET_KEY` from `openssl rand`),
   build the image, `compose up`
8. the builder and its timer; first build
9. render Caddy's config, reload; then `doctor.sh` and a summary

**Three rules that are not optional:**

- **The config file is read, not sourced.** `SITE_NAME=Barrio & Plaza` is a
  reasonable thing to type and would run `Plaza` as a command. Parse `KEY=`
  lines, match against a known list, strip optional quotes, name and ignore
  anything else.
- **Escape values before substitution.** The same name through a bare `sed
  s|…|…|` becomes "Barrio Barrio Plaza", silently, because `&` means "what
  matched".
- **`--dry-run` is a property of the script.** Everything that changes the
  machine goes through two functions, `run()` and `write()`, so the rehearsal
  cannot drift from the real thing. `MINGA_DRY_DIR=/tmp/x` makes `write()`
  put every file it *would* write under that directory, values substituted —
  which is how the whole thing was verified without a server.

Also: `scripts/doctor.sh` (the health of an install, asked from outside the
members area so it still answers when the members area is what is broken),
`scripts/enable-translations.sh`, and the existing `backup-board.sh`,
`set-password.sh`, `deploy-board.sh`.

**The bug that only a build could find:** the Hugo config template was cut
from `languages:` to the first `params:` — which is the one *nested inside*
the language block, not the top-level key. A third of Viena Latina's Spanish
survived inside a file that looked fine and was not valid YAML. Make the cut
on a key at column zero, and then **build the rendered site** to know.

### Commit 5 — documentation and release metadata

`README.md` (what an association gets, not what the software is made of),
`docs/install.md`, `docs/languages.md`, `docs/updating.md`, `LICENSE`
(placeholder laying out proprietary / AGPL-3.0 / dual), `CHANGELOG.md`,
`RELEASE-CHECKLIST.md`, `VERSION` = `1.0.0-rc1`.

`docs/server-setup.md` (1,946 lines) was **deleted rather than de-branded**:
it describes a stack with Woodpecker and Decap in it, and a wrong manual is
worse than no manual. What replaces it is a pointer to `install.sh`, which is
readable and cannot go out of date with itself.

### What verification actually caught things

Running the test suite caught the renames. It did **not** catch the YAML bug,
the seed-language problem or the `&` in a name. These did:

- `MINGA_DRY_DIR=/tmp/x bash install.sh --dry-run --conf …` then reading the
  rendered files;
- copying `site-template/` + the rendered overlay into a directory and running
  `hugo --minify --printPathWarnings --panicOnWarning` on it;
- doing both for a Spanish install **and** a German one — which is how it
  became obvious that the seed pages were Spanish prose regardless of the
  install's language. They are now `site-template/seed/{es,en}/`, with English
  used for any language that has no seed set.

Last known good: 772 tests passing in the fork (the original's 771 plus one
new: *a catalogue carrying a language this install does not use must still
load*).

---

## 6. Known limitations to carry forward, stated not hidden

- **The members area is in Spanish whatever language the public site is in.**
  The catalogue is keyed by language and already carries German and Portuguese
  for the public strings, so adding one is data entry (~664 entries, each with
  a `_note` to translate from) rather than programming. It is not done. A
  buyer whose site is in German administers it in Spanish.
- **Nothing has ever been installed on a real machine.** Docker does not run
  in the cloud sandbox. That is why `VERSION` says `1.0.0-rc1`.
- The licence is undecided.
- No multi-tenancy, no hosted offering, no automatic upgrades between
  versions, nothing about billing.

---

## 7. Open tasks, in order

1. **Create the remote and push an empty commit.** Before anything else. This
   is the whole reason this document exists.
2. **Rebuild the fork** from §5, forking from the current head of
   `claude/relaxed-faraday-h4zd09` (read `git log b0ddce1..HEAD` first — the
   original line has moved on and may have changed the inventory). Five
   commits, the first a carbon copy. Suite green at each.
3. **Verify as §5 describes**: dry-run into a sandbox, render and build with
   Hugo, for two different install languages.
4. **The install test on a real VPS** — `RELEASE-CHECKLIST.md`. One €5 server,
   a spare domain, about twenty minutes. Until this is done and signed off it
   is a release candidate, not 1.0. Pablo offered to supply a throwaway box;
   ask.
5. **Decisions waiting on Pablo**: the licence; whether "Minga" stays; whether
   Spanish-only administration is acceptable for the first customers.
6. Then: `VERSION` to `1.0.0`, tag, and whatever he wants to do about
   distribution.

---

## 8. Things that will bite, collected

- The repository `pablovolenski/plataforma` is **not** a home for this: it
  holds the old WordPress/DeepL work.
- A cloud session's disk is disposable. Push first.
- The Content-Security-Policy has no `unsafe-inline`. It has already eaten
  three features that assumed otherwise; this is why the editor hands words to
  the browser in a `data-` attribute rather than an inline `<script>`.
- `python3` on PATH in these sandboxes has been 3.11 while the packages are
  under 3.13 — run the suite with `/usr/bin/python3 -m pytest`.
- Hugo's `--panicOnWarning` is load-bearing: without it, two pages resolving
  to one address are written into one file and the page renders as itself
  followed by a copy of the whole site, silently.
- The orphan/typo guards are the safety net for all string work. When one
  complains, it is usually right; the three ways to fool it are in §4.
