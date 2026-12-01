# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/). Security fixes are listed under **Security**.

## [Unreleased]

### Changed
- Dependency updates are proposed by Renovate (`renovate.json`) instead of Dependabot. It regenerates the hash-pinned lockfiles in `requirements/` with the uv command in each file's header, and also covers the images in `.gitlab-ci.yml`, which used to be bumped by hand.
- Renovate now merges its own update pull requests (majors included, squash) once every required check passes, after a three-day wait for new versions; security fixes and image rebuilds skip the wait. Nothing is excluded.
- The overview names each service that is not running and its host, instead of only counting them.
- A service page labels its status "Status at last scan", so a page read days later doesn't look live. The time of the scan is on the overview.
- The break-glass guide (Pro) no longer gives a web address for Network and Infrastructure services such as Pi-hole or Traefik, which family shouldn't need to open; apps such as Plex keep theirs.
- Website: a line under the main buttons says what Pro adds and costs, the menu says "Pricing" instead of "Free vs Pro" and fits one line on phones, smooth scrolling respects reduced motion, and the support address is a link.
- Website: the screenshots come right after the introduction, the safety points lead as a plain list instead of eight cards, the screenshot links read their descriptions to screen readers, the Free vs Pro table says "No" instead of a dash, the table fits phones better, and the menu lists Screenshots before Features, in page order.

### Fixed
- The links on an archived page work. A page moved to `archive/services/` or `archive/hosts/` kept its links as they were (`../hosts/media.md`, `sonarr.md`), so they pointed inside `archive/`, where those pages usually are not: in Obsidian they were unresolved, and the HTML copy kept them as `.md` links. Now the links HomelabScribe wrote ("Runs on", "Is the Docker host", "Runs as", a host's table, "Depends on" and "Used by") point at the live page (`../../hosts/media.md`), or at the archived copy of a page archived in the same run, under the name it got (`../../archive/services/sonarr-2.md`); a link to a page that is gone becomes plain text with its name. The notes, links you wrote included, and the rest of the page stay byte for byte, CRLF line endings too. Pages archived before this release are left as they are.
- Two services (or hosts) whose names look alike no longer share one page. `Plex Media` and `Plex-Media`, a `Plex` on host `atlas` next to a service called `Plex Atlas`, two services with the same title on one host, titles without a to z or 0 to 9 (which all gave `item.md`) and hosts such as `NAS 1` and `nas-1` used to write the same file, so one page overwrote the other, links opened the wrong service, and notes could end up on another service's page. Now one keeps the name and each other one gets the name with a short code from its host and title (`plex-media-1a2b3c4d.md`), which does not change from run to run. The page already there stays with the service it was written for, notes included: the pages of these services carry the service's id (`<host>/<name>/<kind>`, and a VM's or LXC's number) in a new `id:` front matter key, so even services with the same title on one host, and VMs with the same name on one node, keep their own pages when look-alikes come and go. Services with the same title are also listed in a fixed order on the index and host pages. Without such a page, a fixed order decides, not the order of the scan. When the service with the plain name goes away, the first remaining look-alike takes the plain name with the notes in that file, and its coded page goes to `archive/` with its notes. Every link follows, and `render` and `run` print one `note:` line per page that got a code. Pages without such a clash keep their names. If you have such a clash today, one of the services gets a new page once; nothing is deleted.
- An unquoted `on:` in a `notify` entry (as written in the example config) is no longer ignored: YAML reads that key as `true`, and it is now taken as `on`. Having both `on` and a quoted `"on"` is a config error.
- Two skipped files whose names differ only after a ` (` (such as `services/plex (1).md` and `services/plex (2).md`) each get their own `skipped:` line; the second no longer goes unreported.
- A file that cannot be used no longer stops the run with a Python error. A page that cannot be read or is not UTF-8 (UTF-16 without a byte-order mark included), a page name held by a link, a folder or a pipe, a read-only page or folder, an old page with notes that cannot be archived, a cut-off or damaged snapshot or `changelog.json`, are left as they are and printed as `skipped: <path> (<reason>)`; the other pages and the HTML copy are still written, and the old-page clean-up never deletes or archives what it could not read. A `services/` or `hosts/` folder that is a link to a folder is still followed. The HTML copy still does not follow links, so with `html_dir` set such a folder's pages are reported as skipped there and `run --strict` exits 1. The exit status stays 0 without `--strict`; with `--strict`, `scan` and `run` exit 1 after the docs are written (`run` also counts pages the HTML copy skipped). A damaged `changelog.json` is moved to `changelog.json.damaged` and a new one is started; if it cannot be moved, it is left alone and not written over. A `notify-state.json` of the wrong shape or one that cannot be read is not reported: it is quietly read as empty. A changelog entry with a date that has no local time is skipped. If the snapshot folder cannot be written, `scan` prints one `error:` line and exits 1.
- Pages, snapshots, `changelog.json` and `notify-state.json` are written to a temporary file and swapped in, so a write that fails halfway no longer leaves a short page without its notes.
- A link named like a generated page is no longer written through: it could create a file wherever it pointed, outside the output folder.
- A license key that is mistyped or cut off no longer stops every command with an error: it is reported as `Free edition (Malformed license key.)`.
- The Pro changelog page has a notes block, like every other page. Notes added to it by hand no longer make the next render fail.
- A service title or host name too long for a file name no longer stops the render: a page name is at most 200 characters, and a longer one is cut and ends with a short hash of the whole name.
- Text that cannot be saved to a file (a lone surrogate, for example in a container label) no longer stops a scan or a render: it is saved and written as U+FFFD, the replacement character.
- Text from a scanned lab that contains the notes markers (in a description, an image name or a label, for example) can no longer be taken for your notes block: your notes stay where you wrote them.
- Archiving a page never overwrites anything in `archive/`. A page archived when its name is already taken there (by an earlier archived page of the same name, a folder or a link) is saved as `name-2.md`, `name-3.md` and so on; before, the older archived page and its notes were replaced, a folder of that name had the page moved inside it, and a link of that name had the page moved to where it pointed.
- The front matter of generated pages is always valid YAML and always text: a title, host, category, status or image such as `Media: TV`, `123`, `true` or one with a line break is now quoted, and the category tag keeps letters and digits of any language, `_`, `-` and `/`. The HTML copy shows the text of a quoted title without the quotes.
- Proxmox nodes each show their own address (from the cluster status) instead of the address of the node the API was reached through. Unreadable-source messages are one short line.

### Added
- `run` now sends skipped files to ntfy and Discord targets with `on: errors` (the default includes it): one `Skipped: <file> (<reason>)` line per file, after the pages and the HTML copy are written, so a page or HTML file left alone in that round is included. Only the short name printed in the `skipped:` line is sent, never a full path or an error text. Each file is sent once while it stays skipped (kept in `notify-state.json`, which now holds `errors` and `skips`; older files still work), sent again if it goes away and returns, and "Every skipped file can be read again." is sent once when the last one is fine. Existing setups with `on: errors` get these after upgrading, including one alert on the first run for a file that is already skipped. `scan` and `render` alone still send nothing.
- A long notification is cut at a whole line (at most 15 lines, then `...and N more`) so it fits Discord's 2,000 characters and stays well under ntfy's limit; before, Discord's copy could be cut in the middle of a line.
- A skipped file's name in a notification is untrusted text: control characters and bidirectional controls are escaped, names that are not valid UTF-8 no longer stop `run`, Discord formatting is escaped and Discord messages carry `allowed_mentions` so they ping no one.
- If the render stops with an error, `run` still sends what the scan found (changes and unreadable sources); the files already known as skipped are kept, and "Every skipped file can be read again." is only sent after a render that finished.
- `homelabscribe doctor --bundle` writes a redacted archive to attach to a bug report (`homelabscribe-bundle-<UTC time>.zip` in the current folder, or `-o FILE`): the result of each check, versions, the config with its values masked and counts from the newest snapshot. Names become numbered placeholders, and no address, token, path or other text from your lab is copied. Read it before you share it ([what it holds](docs/security.md#the-bug-report-bundle)).
- The README and website screenshots are re-rendered from the current release's demo (they said 0.1.0).
- The Pro license terms are stated on the website and in the license email: valid for life, includes future Pro features, no refunds.
- A Pro box on the website (lifetime license, $2.99) with a buy button that stays hidden until a sales switch is flipped, and a Notifications row in the Free vs Pro table.
- `license-worker/`: the Cloudflare Worker that sells Pro as a lifetime license. After a paid Lemon Squeezy order it signs a key with the license signing key (a Worker secret) and emails it. Nothing in the app calls it.
- A Proxmox VM or LXC that is also a scanned Docker host (same name) is linked both ways: the host page says which VM and node it runs as, the VM page links to the host, and the topology diagram connects them.
- Notifications (Pro): a `notify` list in the config sends the changes found by a scan, and sources that could not be read, to an ntfy topic or a Discord webhook. Opt-in; an unreadable source is reported once, not on every run, and again when it recovers.
- Coverage-guided fuzzing (Atheris, `fuzz/`) of the parser properties, run weekly and on pull requests that touch the code.
- `.gitlab-ci.yml` for the copy of the repository on the maintainer's self-hosted GitLab: a scheduled job mirrors `main` and the tags from GitHub (fast-forward only), and the lint, tests, secret scan and workflow lint re-run on every commit it receives. GitHub stays the home.
- An access table in GOVERNANCE.md listing who and what can reach each sensitive resource.
- The image is also on Docker Hub (`honeybeartech/homelabscribe`). A workflow that mirrors each release's container image from GHCR to Docker Hub (same digest, so the release attestation applies to both).
- A static HTML copy of the generated pages, for readers without a Markdown viewer (Free). Set `html_dir` in the config and `render` and `run` write it after the Markdown; `homelabscribe demo --html DIR` shows it for the sample lab. The pages are plain files with inline styles and a dark mode, no JavaScript and no outside requests, and HTML in a label or a note is shown as text. `html_dir` has to be a folder of its own, and only files the export wrote are ever replaced or removed there. `markdown-it-py` (MIT, already in the lockfiles as a dependency of `typer`'s `rich`) becomes a direct dependency.

## [0.2.1] - 2026-10-17

First release with signed artifacts. Functionally identical to 0.2.0.

### Fixed
- The container image no longer pip-installs the project (it runs from its source directory), removing the last unpinned install step flagged by OpenSSF Scorecard. The image's `homelabscribe` command is unchanged.
- CI, the release workflow and the container image now install from hash-pinned lockfiles (`requirements/`), so a changed or tampered package is refused; Dependabot keeps them current.
- The release workflow failed to sign and attest the container image because the registry name has to be lowercase. 0.2.0 was published to PyPI and GHCR but has no signatures, checksums, SBOM or GitHub release; use 0.2.1 or later if you want to verify what you install ([verifying releases](docs/verifying-releases.md)).

## [0.2.0] - 2026-10-17

First public release (PyPI and GHCR only; see 0.2.1).

### Added
- Project documentation in `docs/`, security policy, governance, contribution and support guides.
- CI security workflows: CodeQL, OpenSSF Scorecard, dependency review, DCO check, secret scanning.
- Signed releases: cosign keyless signatures, checksums, SBOM and build provenance.
- `link_host` per Docker host: the hostname or IP that service links use (default: the host's `name`).
- `npm` in the config: read Nginx Proxy Manager's proxy hosts to give services their real web address and write a `routes.md` page of every domain and where it goes.
- Website source in `site/` (static page for homelabscribe.com, with a pre-launch switch).
- Release workflow: a manual dry run that builds and checks everything and publishes nothing; the real run now checks that the tag matches the package version and smoke-tests the wheel. CI smoke-tests the container image.
- `--strict` for `scan` and `run`: exit with status 1 when a host, cluster or proxy could not be read, so a scheduler can notice.
- Docker network aliases are read, so a proxy route that points at an alias (for example a compose service name) is matched to its service when exactly one service answers to that alias.
- Catalog entries for HaspelSync, Kometa, ImageMaid, Aura, TitleCardMaker, Tdarr, Diun, Caddy, Nginx, InvenTree, Homebox, Spoolman, Minecraft, the GPU and Plex exporters, Argus Loki and HomelabScribe itself.
- `doctor` tests the Nginx Proxy Manager login. Proxy routes also match hand-described services by the address in their URL (when only one service has that address).
- Catalog entries for Seerr, Whisparr, Dozzle, Autoheal, Argus Agent, trash-watch and the Prometheus exporters and tools in the Argus stack (Blackbox, Varken, Exportarr, SNMP, Tdarr, Proxmox, qBittorrent, GitLab CI, UniFi Poller, Pi-hole, PeaNUT).
- `manual_services` in the config: describe things the scanners can't see (Pi-hole on a Raspberry Pi, a NAS, a router). They get pages, show in the index and can be marked critical or as the DNS server in the break-glass guide.

### Fixed
- Two containers that match the same catalog entry on one host (for example `sonarr` and `sonarr4k`) no longer share one page. The second is titled "Sonarr (sonarr4k)" and gets its own page.
- A host, cluster or proxy that is down for one scan keeps its last known services and routes instead of being recorded as removed (which deleted or archived its pages).
- The break-glass guide names every DNS server (for example two Pi-holes), not just the first.
- The break-glass guide no longer mistakes a Pi-hole exporter for the DNS server; only Pi-hole and AdGuard Home images (or a manual entry) count.

- The source distribution is now lean (about 68 KB, was 3.4 MB): it no longer includes the Hypothesis cache, `.claude/`, `.github/`, `site/` or images.
- The README shown on PyPI no longer has dead relative links or images: links are rewritten to the repository and the images load from homelabscribe.com.

### Security
- The container base image is pinned by digest.
- Property-based (Hypothesis) fuzz tests cover the Docker, Proxmox, redaction, notes and license parsers.

### Changed
- The container image now runs on Python 3.14, and CI tests Python 3.11 to 3.14.
- Image defaults such as `PATH`, `HOME`, `S6_*` and `XDG_*` are left out of the "Configuration variables" list.
- The default `output_dir` is now `homelabscribe-docs` (was `docs`), so generated output no longer collides with the project's own `docs/` folder. Set `output_dir` explicitly if you relied on the old default.

## [0.1.0] - 2026-10-17 (internal, never published)

Initial scaffold: Docker collector, Proxmox collector (Pro), app catalog, snapshots and diff, Markdown renderer with preserved notes, offline license keys, CLI.
