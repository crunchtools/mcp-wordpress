# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/) and this project adheres to
[Semantic Versioning](https://semver.org/).

Entries prior to 2026-09-19 are back-filled from GitHub Release notes (RT #1484).

## [Unreleased]

### Changed

- ci.yml's `gate` job gains `id-token: write`, so sdlc's scott-rules check can ask the Ashigaru Desk whether Scott approved a fenced rule change (a2271).


### Fixed

- `.sdlc/bin/sdlc` is sdlc's current bootstrap again: cosign comes from Red Hat's hardened image on registry.access.redhat.com, never ghcr.io (a2130).

## [0.9.0] - 2026-11-24

### Changed
- Gatehouse triage receives the review job's result (`review_result`), so a PR whose review died before posting anything is held instead of passing.
- Promote signs the image with the fleet cosign key (`sign: true`), because
  bootc hosts are moving to trust only signed `quay.io/crunchtools` images
  (crunchtools/rhel10-bootc-server#47). Needs the repo's `cosign-signing`
  environment to hold `COSIGN_PRIVATE_KEY` and `COSIGN_PASSWORD`.
- The container release runs constitution v1.51.0's `container-release.yml`
  (was v1.46.0) and grants it `issues: write`, so a failed weekly rebuild opens
  an issue instead of only emailing whoever last touched the cron line. A `v*`
  promote now also refuses an image whose `version` label names a different
  release of this repo; each release PR moves this image's label to the new
  version, so a release cut that way passes.

## [0.8.6] - 2026-11-17

### Security

- Bump dnspython 2.9.1 to 2.9.2 in `uv.lock` for CVE-2026-128089
  (GHSA-vvf4-9x63-8xvv, CVSS 7.5): unbounded WKS service numbers in
  `from_text()` could exhaust memory and CPU. It arrives transitively
  through email-validator.

## [0.8.5] - 2026-11-10

### Fixed

- The container build installed dependencies with `pip install .`, which
  reads only `pyproject.toml`'s floor-pins and lets pip resolve fresh
  versions pip has never been tested against. A new `lock` build stage now
  runs `uv export` against the committed, Dependabot-maintained `uv.lock`
  and the builder stage installs that locked set with `--no-deps` before
  installing the project itself, also with `--no-deps`, so pip cannot
  silently re-resolve anything. Part of RT#1564.

## [0.8.4] - 2026-11-09

### Security

- **The URL in an error message carries no secret.** `WORDPRESS_URL` is
  accepted with userinfo in it (`https://user:password@site`), and userinfo
  sits before the path where redacting query parameters never reaches it. It
  is now dropped, and `password` — a real WordPress query parameter on a
  protected post — along with `_wpnonce` and `token` are redacted by name.
  By name rather than by dropping the query string, because `per_page`,
  `search` and `status` are the diagnosis the message exists to carry.

### Fixed

- A malformed `Content-Length` is no longer an unhandled `ValueError`. The
  header is whatever the far end sent, and an unguarded `int()` on it escaped
  as itself rather than as an API error naming the site.

### Changed

- The chunk is measured before it is copied into the buffer. `aiter_bytes()`
  promises nothing about chunk size — a single chunk can be the whole body —
  so appending first and measuring after copied in exactly the response the
  cap exists to refuse, on the way to refusing it.

- Inherits constitution v1.36.0, whose MCP Server profile 1.8.0 states the
  outbound HTTP contract this repo already satisfies: #74 gave it the product
  User-Agent, #75 (released in 0.8.3) the ceiling enforced while reading, and
  both error paths already name the site, the URL and the status. It is the
  worked example the rest of the fleet is being swept against (RT #1601).

## [0.8.3] - 2026-11-09

### Security

- The 10 MB response limit now holds for every reply, not only for one that
  declares a `Content-Length`. The body is streamed and counted as it
  arrives, and a chunked reply is refused as `response_too_large` the moment
  it passes the limit, instead of being read whole into memory first (#75).

## [0.8.2] - 2026-11-08

### Fixed

- The client now identifies itself as
  `mcp-wordpress-crunchtools/<version>` instead of letting httpx send
  `python-httpx/<version>`. Cloudflare's bot protection answers the default
  library user agent with an HTML challenge page rather than the REST API,
  which is why every call against the Educated Confusion site failed while
  the site itself was healthy and a second site on the same server worked
  (RT #1596).
- A reply that is not JSON now says which site and URL produced it, what
  status came back and what content type, with a short excerpt of the body.
  The old message was the bare decoder text, `Invalid JSON response:
  Expecting value: line 1 column 1 (char 0)`, which could not tell a site
  that is down from a site that is answering with something other than JSON.
- A redirect is reported as `unexpected_redirect`, naming the Location and
  the configured `WORDPRESS_URL`, instead of being parsed as JSON. Redirects
  are still not followed: this client carries a Basic Auth header that must
  not be forwarded to another host.
- An HTML error page now reports its HTTP status (`http_error`) rather than
  `invalid_json`.

### Security

- `WORDPRESS_URL` set to plain `http` off loopback is upgraded to `https`
  instead of only logging a warning, so the application password is never
  sent in the clear. Loopback URLs keep http, and the loopback test is now
  an exact host match, so a host merely containing `localhost` is no longer
  treated as local.

## [0.8.1] - 2026-10-31

### Security

- Upgraded locked dependencies within their declared ranges to clear the
  advisories the fleet dependency audit found (anyio, authlib, certifi, cryptography, dnspython, fastmcp, joserfc, opentelemetry-api, pydantic-settings, pygments, pyjwt, python-dotenv, requests, urllib3).

## [0.8.0] - 2026-10-27

### Added
- `wordpress_edit_post`, `wordpress_edit_page` and `wordpress_edit_draft`: replace text in
  the saved source on the server, so an edit never resends the whole post. `edit_draft`
  refuses any post that is not a draft or pending, and its write keeps that status.
- `expected_version` on the post and page update and edit tools: when given, the write is
  refused if the item changed since it was read. `get_post` and `get_page` return the
  `version` to pass: a hash of `modified_gmt` and the raw title, content and excerpt, so
  two writes inside the same second are still told apart.

### Changed
- `get_post`, `get_page` and `get_revision` return the saved source (`context=edit`):
  block markup kept, no plugin output such as the ez-toc table of contents. They used to
  return the rendered page, which corrupted a post when written back.
- `update_post` and `update_page` refuse content that is rendered output or that strips
  the item's block markup, and return a summary (id, title, status, version, link)
  instead of the content.

## [0.7.0] - 2026-10-20

### Changed

- Container base images pinned to `quay.io/hummingbird/python:3.14*` instead of
  `latest`, which moved to Python 3.15.0 on 2026-10-20 (crunchtools/constitution#66).

## [0.6.1] - 2026-10-17

### Fixed
- Every integer ID argument (`post_id`, `page_id`, `media_id`, `comment_id`,
  `revision_id`, and the `post` argument of `list_comments` and `create_comment`)
  now publishes `minimum: 1` in the tool schema, so `0` and negative IDs are rejected.
- The tests import `test_connection` under an alias so pytest no longer collects it
  and makes a real request to example.com.

## [0.6.0] - 2026-10-10

### Added
- The 17 tools that only read (the `get_*`, `list_*` and `search_posts` tools,
  `get_site_info`, `test_connection`) publish `readOnlyHint: true`. A gateway
  uses it to decide whether an invalid optional argument may be dropped or must
  refuse the call (crunchtools/constitution#35).
- Tests pin every registered tool into `READ_ONLY` or `WRITES`, and check that
  each read-only tool sends WordPress nothing but GET.

### Fixed
- The Containerfile `version` label said 0.5.0 through the 0.5.1 release; it
  carries the release version again.

### Changed
- Inherits constitution v1.22.0; the workflow pins and the pre-commit hook rev
  move with it.
- Constitution is now a v1.18.0 manifest: only repo-specific facts remain;
  fleet and profile rules apply by reference.
- Constitution validation is pinned via `.github/workflows/constitution.yml`.
- Dependabot auto-merges GitHub Actions minor and patch updates.

## [0.5.1] - 2026-09-20

### Fixed
- The v0.5.0 tag's `Container Build & Push` run pushed to Quay.io but failed
  before reaching GHCR; re-running that historical workflow now fails outright
  because it pins `aquasecurity/trivy-action@0.34.1`, a version that no longer
  resolves upstream (fixed on main by #7's Trivy re-pin, well after v0.5.0
  shipped). Cutting v0.5.1 from current main — which has the Trivy fix, the
  split quay/ghcr jobs, and every dependency bump since — so the release
  actually lands in both registries.

## [0.5.0] - 2026-03-03

Upgrade to V2 architecture — the last of 8 CrunchTools MCP servers to reach V2
standard. No breaking changes: same 30 tools, same `wordpress_` prefix, same env
vars.

### Added
- AGPL-3.0 LICENSE.
- `.specify/` project governance (constitution, baseline spec, templates).
- Gourmand AI slop detection config.
- Pre-commit hooks (ruff check + format).
- GitHub issue templates (bug report, feature request).
- 85 tests (up from ~40): full mocked API tests for all 30 tools across 5
  categories, with shared fixtures in `conftest.py`.

### Changed
- All 4 version locations synced to 0.5.0.

## [0.3.0] - 2026-02-19

No GitHub Release was created for this tag, so no authored release notes exist to
back-fill from.

## [0.2.1] - 2026-02-16

Improved media upload experience for container deployments. Fixes #2.

### Changed
- **Updated tool description**: `wordpress_upload_media` includes a CONTAINER
  NOTE about the filesystem boundary.
- **Server instructions updated**: mount path info is now surfaced to MCP clients
  on connection.
- **New tests**: added `test_media.py` covering file upload validation.

### Fixed
- **Better error messages**: file-not-found errors now explain the container
  mount path requirement (`/tmp/mcp-uploads/`).

## [0.2.0] - 2026-02-16

### Changed
- **Breaking:** `wordpress_upload_media` now takes `file_path` (absolute path on
  disk) instead of `file_data` (base64 string) and `filename`. The MCP server
  container must have the upload directory mounted (e.g.
  `-v /tmp/mcp-uploads:/tmp/mcp-uploads:Z`).

### Fixed
- **Media uploads locking up Claude Code** — `upload_media` accepts a file path
  instead of base64-encoded data, eliminating multi-MB payloads over MCP stdio
  (#1).
- **Multipart upload Content-Type** — removed the default
  `Content-Type: application/json` header from the HTTP client, which was leaking
  into file uploads and causing WordPress to reject them.

## [0.1.0] - 2026-02-15

Initial release. Secure MCP server for WordPress content management.

### Added
- **30 tools** for posts, pages, media, and comments.
- **Security-focused**: credentials protected, input validation, SSRF prevention.
- **Developer workflow**: scheduled publishing, revisions, search.
