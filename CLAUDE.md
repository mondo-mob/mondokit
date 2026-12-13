# MondoKit

Monorepo of ESM-only NodeJS toolkit libraries for building on the cloud (currently focused on GCP),
published to npm under the `@mondokit/*` scope. Evolved from [gae-js](https://github.com/mondo-mob/gae-js).
Docs: https://mondokit.dev

## Layout

npm **workspaces** monorepo; every package lives in `packages/*` and publishes only its `/dist`.

| Package | Runtime deps that ship | Notes |
|---|---|---|
| `core` | bunyan, lodash-es | express + zod are peers |
| `gcp-core` | @google-cloud/logging-bunyan, @google-cloud/secret-manager | foundation for all gcp-* |
| `gcp-datastore` / `gcp-datastore-backups` | dataloader, lodash-es, p-limit / luxon, nanoid | |
| `gcp-firestore` / `gcp-firestore-backups` / `gcp-firestore-migrations` | dataloader, lodash-es / luxon, nanoid | |
| `gcp-storage`, `gcp-tasks`, `gcp-bigquery`, `gcp-google-auth`, `gcp-firebase-auth` | mostly peer-only | |

The heavy Google Cloud SDKs (`@google-cloud/*`, `firebase-admin`, `google-gax`) are **peer + dev**
dependencies, never bundled — consumers bring their own. Peer ranges are deliberately wide (`>= X`).

## Commands (from repo root)

- `npm run build` — `tsc --build` across all workspaces (project references).
- `npm run test:ci` — runs each workspace's `test:ci` (see Testing).
- `npm run lint` — eslint (flat config, `eslint.config.js`).
- `npm run clean` — wipe `dist/` + tsbuildinfo per workspace (build artifacts only; used by `prepublish-libs`).
- `npm run clean:deps` — remove every `node_modules` (root + all workspaces). Follow with `npm ci` (from lockfile) or `npm install`.
- `npm run reinstall` — nuke all `node_modules` **and** `package-lock.json`, then `npm install` from scratch. Use this for a truly clean re-resolve (it's what fixes a corrupted lockfile).

Requires **node >=22, npm >=10** (`engines`). Use `lts/latest` (`.node-version`).

## Testing topology

Vitest. Two kinds of package:

- **Pure unit** (`core`, `gcp-core`, `gcp-tasks`, `gcp-bigquery`, `gcp-google-auth`): plain `vitest run`,
  no external services. Run these directly, they're fast.
- **Emulator-backed** — need a live emulator and will hang/fail without one:
  - `gcp-datastore` → `test:ci` uses `vitest-ci.config.ts` which starts `google-datastore-emulator`
    on a **hardcoded port 8081**; needs the gcloud `cloud-datastore-emulator` component + a JDK.
    (`npm run datastore:start` starts one manually for the non-CI `vitest.config.ts`.)
  - `gcp-firestore`, `gcp-firestore-migrations`, `gcp-firebase-auth`, `gcp-storage` → `test:ci` wraps
    vitest in `firebase-tools emulators:exec`. Current firebase-tools needs **JDK 21+** (warns it will
    require 25+ "soon").

Running the emulator tests locally requires **JDK 25+** — as of Cloud SDK 592.0.0 (Nov 2026), `gcloud
beta emulators datastore start` hard-refuses Java < 25 (silently: it exits code 1 with no stderr unless
`debug: true` is passed to `google-datastore-emulator`, so a Java-too-old failure looks identical to a
flaky/port-in-use failure in CI logs) — the datastore emulator **port 8081** must also be free, and no
other firebase emulator suite holding ports 4000/8080/9099/9199. CI installs JDK 25 explicitly
(`actions/setup-java`) because the ubuntu-latest default JDK is older.

The repo pins Java via `.java-version` (jenv) to a 25+ release; without it, jenv falls back to its global
default and an older global (e.g. 21) makes every datastore emulator test fail with an opaque "Error
starting emulator 1" (exit code, not a real error object) rather than a clear version-mismatch message.

## Publishing — Atlassian Changesets

Versioning + changelogs via [changesets](https://github.com/changesets/changesets) (`.changeset/config.json`:
restricted access, `commit: false`, base branch `main`). Done **locally, not from CI**.

1. **Add a changeset** for your change: `npx changeset` → pick packages + bump level (patch/minor/major),
   write a summary. Commit the generated `.changeset/*.md`. (One PR can have several.)
   Bump level = the change's public API impact: new API → minor, breaking → major, fix → patch.
2. **Version**: `npx changeset version` — applies bumps + writes changelogs. Commit.
3. **Build + publish**: on a suitable node/npm (clean `node_modules` if switching), run
   `npm run publish-libs` (= `changeset publish && git push --follow-tags`). `prepublish-libs`
   (clean + build) must succeed first.

Internal `@mondokit/*` cross-deps use `updateInternalDependencies: patch`, so a bump ripples to dependents.

## Dependency gotchas (learned the hard way)

- **`@google-cloud/datastore` is pinned to v8**, not latest (v10). `google-datastore-emulator@7.1.0`
  (the latest emulator) declares a peer of `@google-cloud/datastore >=1.0.0 <9.0.0`, so datastore v9/v10
  is a hard `ERESOLVE`. Bump datastore only when the emulator widens that peer (or replace the emulator).
- **firestore v8** removed its deep-import subpaths from the package `exports` map. Don't import
  `@google-cloud/firestore/types/v1/...` or `/build/protos/...`; reach types via the public
  `firestore.v1` namespace (see `gcp-firestore/src/firestore/connect.ts`) or model them locally.
- **express 5**: `path-to-regexp` v8 rejects unnamed wildcard routes (`app.use("/*", …)`). Use a
  pathless `app.use(mw)` for catch-alls (valid on express 4 and 5) or a named `"/*splat"`.
- **zod 4**: `ZodTypeDef` is gone and `ZodType` is now `ZodType<Output, Input>`. Use `ZodType<T>`.
- **jest-extended matchers aren't typed for vitest.** `expect.extend` registers them at runtime, but their
  types only augment jest's namespace, and vitest 4's global `expect` has its own `ExpectStatic` that
  module augmentation doesn't cleanly reach. So `expect.toBeWithin(...)` etc. work at runtime but fail
  `tsc` (which `build:watch` runs over tests). Prefer built-in matchers (`toBeGreaterThanOrEqual`, …).
- **`build` vs `build:watch`**: `build` uses each package's `tsconfig.prod.json` (excludes `*.test.ts`);
  `build:watch` uses `tsconfig.packages.json` which **does** type-check tests. A green `build` can still
  have test type errors that only `build:watch` (or the IDE) surfaces.

## npm audit

`npm audit` reports **0 vulnerabilities**, held there by the `overrides` in the root `package.json`:

```json
"overrides": { "uuid": "^11.1.1", "tar-fs": "^2.1.5", "minimatch": "^11.0.1", "rimraf@^5": "^6.1.4",
  "mv": { "rimraf": { "glob": "^14.0.9" } } }
```

Every advisory we ever saw rooted in a handful of leaf packages. Everything else that was flagged
(`gaxios`, `google-gax`, `teeny-request`, `retry-request`, `eventid`, `glob`, `rimraf`, `mv`,
the `@google-cloud/*`, `firebase-admin`, `dockerode`, `google-datastore-emulator`) was flagged only
because it *depends on* one of them, so forcing patched leaves clears the whole tree. `npm audit fix`
can't do this — its only "fix" is to downgrade `@google-cloud/storage` / `google-datastore-emulator` /
`google-gax` to ancient majors.

Where they come from: `uuid@9` survives via **`google-gax@4`**, which `@google-cloud/logging` (used by the
latest `@google-cloud/logging-bunyan`) and the v8-pinned `@google-cloud/datastore` still depend on — the
newest `google-gax@5` / `gaxios@7` dropped `uuid` entirely. `tar-fs@2.0.x` comes from `dockerode@3.3.5`
inside the datastore emulator.

**Why the `minimatch` override and not `brace-expansion`** (GHSA-mh99-v99m-4gvg, the unbounded-expansion
DoS): the advisory's only patched release is `brace-expansion@5.0.8` — there are no 1.x/2.x/3.x backports.
But v5 is an API break: `module.exports` is now `{ expand, ... }` instead of the callable `expand`, so
overriding `brace-expansion` directly makes `minimatch@3` and `@9` throw `expand is not a function` on any
brace pattern (verified — it breaks `bunyan`'s rotating-file stream via `mv` → `rimraf@2` → `glob@6`).
Overriding **`minimatch` to `^10`** instead pulls the patched `brace-expansion@5` through a caller that
speaks its API, and dedupes the whole tree to one `minimatch`. The old CJS consumers (`glob@6`, `rimraf@2`,
`mv`, `glob@10`, `google-gax`) all still work against `minimatch@10`. If you ever need to touch this,
re-test those, not just `npm audit`.

**The `minimatch` override later moved to `^11.0.1`** (GHSA-g3hv-75wg-m249, DoS via globparts
amplification — vulnerable `>=7.0.0 <11.0.1`, so the whole v10 line including `10.2.6` is dead; there is
no 10.x backport). Watch out: minimatch v11's CJS default export is **no longer callable** —
`typeof require('minimatch') === 'object'`; use the named `minimatch` export. `glob@6` survives because it
only uses the `minimatch.Minimatch` class (verified: brace patterns + bunyan rotating-file still work).
Anything that `require`s minimatch and calls it directly would break.

**Why the `"rimraf@^5": "^6.1.4"` override** (GHSA-3g3m-2fjr-6pw4, glob AbortSignal cancellation bypass —
vulnerable `glob` 9.0.0–14.0.1, patched 14.0.2): the vulnerable `glob@10` entered via
`google-gax@5` / `gaxios@7.1.3` → `rimraf@5.0.10` (google-gax declares `rimraf: ^5.0.1`, so no in-range
fix; npm's `--force` "fix" was google-gax@6, a major). `rimraf@6.1.4` is the patched release (pulls
`glob ^14.0.3`). The override is **version-scoped to `@^5`** on purpose: a bare `rimraf` override would
also hit `mv`'s callback-era `rimraf@2.4.5` → `glob@6` chain and break bunyan's rotating-file stream
(rimraf v4+ dropped the callback API). `glob@6` itself is below the glob advisory's range, so it can stay.

**That `glob@6` chain got directly targeted later** (GHSA-c6wh-w8c3-cv3g, an `ignore`/`root` composition
bug that silently drops ignore rules when the root path contains braces — patched in `14.0.6`). The GHSA
range (`<=14.0.5`) blankets every pre-fix version including `glob@6`, but it's a false positive there:
the vulnerable mechanism (pasting `root` into a glob string, escaping braces incompletely, re-parsing with
Minimatch) only exists in the `Ignore` class introduced in glob's v9 rewrite — verified by reading
`glob@6`'s `common.js`, where `ignore` patterns compile straight to `Minimatch` instances and `root` is
only ever used via `path.resolve`/`path.join`, never glued into a pattern string. No patched release
exists for the old callback-style API either way: `glob@9` silently no-ops a callback argument (worse than
erroring) and `glob@10+` isn't callable at all (`glob(...)` throws "glob is not a function") — confirmed
by installing each and calling it directly. Fixed it anyway with a scoped
`"mv": { "rimraf": { "glob": "^14.0.9" } }` override, because `mv` (bunyan's optional dep for log-file
*rotation*) is never actually invoked by this repo — we only use bunyan for structured stdout logging
(`packages/core/src/logging/*`), never its rotating-file stream — so breaking that unused code path is
safe. Plain `npm audit` has no per-advisory ignore mechanism, so a real (if cosmetic, for this chain)
version bump was the only way to keep the daily audit green.

**`braces`/`micromatch` had no upstream fix — the fix was upgrading `@changesets/cli` to v3**
(GHSA-vfj7-8cjw-p6xm, stack exhaustion on deeply nested patterns; `braces` is still at 3.0.3 and the
advisory covers `<=3.0.3`). The only consumers were `@changesets/*` and `fast-glob` → `globby` →
`@manypkg/get-packages@1`, all dev tooling. `@changesets/cli@3` swapped `micromatch` for `picomatch` and
moved to `@manypkg/get-packages@3`, which drops `globby`/`fast-glob` **and** `read-yaml-file`/`js-yaml`
entirely — so the `read-yaml-file: ^2.1.0` + `js-yaml: ^4.3.1` override pair (GHSA-5p4m-2wfm-xmqj) is now
dead and was removed. Don't trust npm's "`--force` will install `@changesets/cli@3.0.3`, which is a
breaking change" wording — here that was an *upgrade* to the current major, not the usual downgrade.
Caveat: changesets v3 needs node `^22.11 || ^24 || >=26` and npm `>=10.9.0`, stricter than the repo's
`engines` (`node >=22`, `npm >=10`). After touching changesets, run `npx changeset status`, not just
`npm audit`.

**`npm update` can nest a copy that escapes a root override.** Updating `@grpc/grpc-js` et al. made npm
plant a fresh `node_modules/google-gax/node_modules/uuid@9.0.1` beside the overridden root `uuid@11`,
re-introducing the `uuid` buffer-bounds advisory. Overrides are only reapplied on a real resolve, so after any
`npm update` check `npm explain <pkg>` / the lockfile for nested copies — `npm audit` is what caught it,
but a less-watched advisory would have slipped through.

Advisories that were *only* stale lockfile pins, needing no override — the patched version already sat
inside the existing range, so `npm run reinstall` alone cleared them: `brace-expansion@5.0.9`
(GHSA-rgw5-rvv9-x895, the follow-up bypass of the DoS mitigation above; `minimatch@10` ranges `^5.0.8`)
and `nanoid@3.3.18` (GHSA-2v37-7h3g-55p8, via `postcss` → `vite` → `vitest`; our own `nanoid@5` in the
`*-backups` packages was never affected); `js-yaml@4.3.2` (GHSA-2883-xcg3-v3hh, `maxTotalMergeKeys`
doesn't bound CPU on empty merge sources — already inside the `^4.3.1` override) and
`vitest`/`@vitest/mocker@4.1.11` (GHSA-82fw-gwwq-j7x9, path traversal via the mocker's redirect mock —
inside our `^4.1.10` devDep range); and a whole round of `@grpc/grpc-js@1.14.5` (GHSA-m9gg-hp2v-232j,
GHSA-f596-whhp-79r4), `@fastify/busboy@3.2.2` (GHSA-xjh9-v7x6-24jw, GHSA-x8mw-p69m-v3mx, via
`firebase-admin`), `moment@2.31.0` (GHSA-4p3w-j4w9-5jqw, `bunyan`'s optional dep) and
`brace-expansion@5.0.12` (GHSA-q2hr-2g5m-vwhr and friends); and a round of pure devDep advisories —
`zod@4.6.7` (GHSA-mrhx-c7xc-m3w5, memory exhaustion on oversized constrained collections; inside
`core`'s `^4.4.3` devDep, and consumers pick their own via the `>=3.21.0` peer), `body-parser@2.4.0`
(GHSA-27r3-jxmh-p828, DoS via trailing bytes after a compressed body; inside the pinned root
`express@5.2.1`'s `^2.2.1`), and `vite@8.3.5` + `launch-editor@2.14.2` (GHSA-9jrq-w75r-8gcw,
GHSA-rq7h-c2jc-7f22, GHSA-vfpm-58rq-9qcg, GHSA-698v-4r3x-3vcv, GHSA-r825-w8mm-5pxw, GHSA-587h-7wmj-h5pm
— all dev-server-only, reached through `vitest`). Check for this before reaching for a new
override — a targeted `npm update <pkg>` is enough and keeps the lockfile diff small.

`npm update` does not always move a package to the newest in-range version. The `@vitest/mocker`
advisories (GHSA-qxg6-89mg-rqv8, GHSA-xp26-3454-mjgp) are fixed in `4.1.12`, well inside the then-current
`^4.1.10`, but `npm update vitest` left the lockfile on `4.1.11`; `npm i -D vitest@^4.1.12` moved it (and
raised the floor in `package.json`, which is the point — it stops the pin drifting back). If an update
reports success but `npm audit` still flags the same package, check the installed version before
assuming the advisory needs an override.

Changing `overrides` alone is not enough: npm keeps already-locked transitive versions and reports
"up to date". Run `npm run reinstall` to force a real re-resolve, then re-check `npm audit`.

These overrides only affect **this repo's** install (npm ignores a dependency's overrides), so they're
CI/dev hygiene — a consumer of `@mondokit/gcp-core` would need their own override until Google's
`@google-cloud/logging` moves to `google-gax@5`. **Revisit/remove the overrides** once upstream ships the
fixes. The daily `.github/workflows/npm-audit.yml` runs a full `npm audit` and must stay green.
