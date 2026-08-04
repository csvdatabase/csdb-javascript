# Releasing

Releases are published to npm from `.github/workflows/release.yml` when a GitHub
release with a matching `v<package-version>` tag is published.

## One-Time Setup

1. Publish the package's first version manually with npm two-factor
   authentication. npm requires the package to exist before trusted publishing
   can be configured. Do not create a GitHub release for this bootstrap version.
2. In the npm package settings, add a GitHub Actions trusted publisher for the
   `csvdatabase/csdb-typescript` repository, the `release.yml` workflow, and the
   `npm` environment.
3. In the GitHub repository, create an `npm` environment and restrict deployment
   to tags that match `v*`.

## Publish a Release

1. Update `version` in `package.json` and `package-lock.json`.
2. Run `npm ci`, `npm run check`, `npm audit --omit=dev`, and
   `npm pack --dry-run`.
3. Merge the version change to `main`.
4. Create a GitHub release from the exact tag `v<package-version>`.

The workflow verifies the tag, repeats the checks, and publishes a public
package with npm provenance. Published versions are immutable.
