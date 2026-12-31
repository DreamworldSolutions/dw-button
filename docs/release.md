# How we release packages

This page is for all Dreamworld packages. The `docs/development.md` of each package links here.

GitHub Actions releases a package with `semantic-release` when you push to one of these branches:

| Branch | Release |
|---|---|
| `master` (`main` in some packages) | A normal release on npm. |
| `feature/*` or `fix/*` | A test version, in the snapshot registry. |

The commit messages decide the new version:

| Commit message | Version |
|---|---|
| Starts with `fix:` or `perf:` | Patch, such as 1.0.0 to 1.0.1 |
| Starts with `feat:` | Minor, such as 1.0.0 to 1.1.0 |
| Has `BREAKING CHANGE:` in the footer | Major, such as 1.0.0 to 2.0.0 |

Other types, such as `docs:`, do not make a release. Do not change `version` in `package.json`. `semantic-release` sets it.
