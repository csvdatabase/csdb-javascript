# Releasing

Run releases from this repository only:

```bash
make release version=1.1.1
```

The target updates `package.json` and `package-lock.json`, runs the local checks,
commits the version bump, pushes the branch and tag, and creates a GitHub
Release.

Published GitHub Releases trigger `.github/workflows/release.yml`, which
validates the tag and publishes the npm package.

Major releases use `x.0.0` and must be cut from a matching major branch. For
example, `make release version=1.0.0` must be run from branch `v1`.
