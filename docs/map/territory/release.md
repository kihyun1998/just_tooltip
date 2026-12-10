# Release

## What it is

Getting a version to pub.dev and to the consumers: the manifest (version, SDK floor), what the
archive contains, CI, the changelog and README migration sections, publishing, and closing the
downstream loop.

## Governing decisions

**None.** The rules live as working discipline in `docs/agents/thegraph.md` (Proof · gates · release) and `docs/downstream-consumers.md`, not as decision records.

## Design model

From the bindings and history, confirmed where the repo can show it:

- CI (`.github/workflows/ci.yml`) runs `pub get`, repo-wide `dart format --set-exit-if-changed`, `analyze`, `test` on Flutter 3.41.9 pinned. It does not analyse or test `example/`, does not run `pub publish --dry-run`, and never builds at the declared floor.
- `.pubignore` replaces `.gitignore` for pub, so everything git ignores is repeated there (`coverage/`, `pubspec.lock`, `build/`), plus internal docs and example platform dirs.
- Before a release, run `pub-ready`.
- On `0.x`, `^0.4.0` does not admit `0.5.0`: a fix shipped as a minor reaches nobody (ADR-0004 consequences; 0.4.4 shipped as a patch).
- A deprecation inside the consumers' caret range turns their `flutter analyze` red, because an info is fatal there by default and no consumer commits `pubspec.lock`. Measured for #66 (2026-10-23): flutter_folderview, flutter_table_plus and flutter_password_input went from rc 0 to rc 1 on `deprecated_member_use` of `enableTap`. So #66 ships as `0.5.0`, which `^0.4.4` does not admit and each consumer takes with its migration (maintainer, 2026-10-23).
- Dependabot (`.github/dependabot.yml`) watches the root pub manifest weekly, `example/` monthly and the workflows' actions monthly. The root uses `increase-if-necessary` with one PR per dependency: the root commits no `pubspec.lock`, so a PR opens only when a release falls outside the caret (a new major for the current dependencies, all `>=1.0`; a new minor for any `0.x` one). A PR on `meta`, the one runtime dependency, raises a floor every consumer resolves against, so it is a release decision rather than a chore; the dev dependencies (`flutter_lints`, `fake_async`) never reach consumers. One PR per dependency keeps each a single decision to accept or decline. `example/` and the actions are grouped because nothing ships from them. Same configuration as the sibling packages (#76).
- Consumers are derived at release time (`for d in ../*/; do grep -l '^  just_tooltip:' "$d/pubspec.yaml"; done`) and unioned with `docs/downstream-consumers.md` for the private one.
- **Publishing is a tag push, approved in GitHub.** Pushing a `v<version>` tag runs `.github/workflows/publish.yml`, which waits for approval in the GitHub environment `pub.dev` and then runs `flutter pub publish --force` with the OIDC token `dart-lang/setup-dart` fetches, on Flutter 3.41.9, the CI pin. pub.dev accepts the upload only because its admin page names this repository, the tag pattern `v{{version}}` and that environment, and only when `pubspec.yaml`'s `version` equals the tag's (dart.dev "Automated publishing", read 2026-12-10). The tag push asks for a publish; approving the run is the publish.

## Code

- `pubspec.yaml` — `version`, `environment`
- `.pubignore`, `CHANGELOG.md`, `README.md` (`## Install`, `## Migration to …`)
- `.github/workflows/ci.yml` — `FLUTTER_VERSION`, the `run:` steps
- `.github/dependabot.yml` — the three update entries
- `.github/workflows/publish.yml`
- `docs/downstream-consumers.md`

## Reference behaviour

- pub.dev API, `https://pub.dev/api/packages/just_tooltip` — what is actually published (`docs/agents/thegraph.md` References).

## Cross-cutting invariants

- [sdk-floor-covers-api-use](../invariant/sdk-floor-covers-api-use.md)

## Blast radius

- [public-surface](public-surface.md) — an export or parameter change decides the version segment.
- [demonstration](demonstration.md) — `example/lib` ships in the archive; its separate manifest is gated by hand only.

## Known holes / open

- Nothing builds at the declared floor (3.32).
- `example/` analyse/test and the publish dry run are local-only gates.
- `docs/downstream-consumers.md` calls itself the source of truth while the release rule derives the list and only unions the file in for the private consumer.
