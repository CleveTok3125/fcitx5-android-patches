# fcitx5-android patches

Patch series for building custom fcitx5-android release APKs against a pinned upstream revision.

## Layout

- `patches/`: patch series applied in filename order.
- `upstream.env`: pinned upstream repository and revision.
- `.github/workflows/build.yml`: build and release workflow.
- `.github/workflows/update-upstream.yml`: scheduled upstream update workflow.

## GitHub Actions

Workflow triggers:

- Push to `master` or `main`: build and upload APK artifacts.
- Push a `v*` tag: build, sign, and create a GitHub release.
- Pull request targeting `master` or `main`: build and upload APK artifacts.
- `workflow_dispatch`: build with optional overrides; set `release_tag` to create or update a release.

`workflow_dispatch` inputs:

| Input | Description |
| --- | --- |
| `upstream_repository` | Upstream repository (`owner/name`); empty uses `upstream.env` |
| `upstream_ref` | Upstream commit, tag, or branch; empty uses `upstream.env` |
| `release_tag` | Release tag to create or update; empty builds artifacts only |
| `version_name` | Override `versionName`; defaults to release tag without leading `v`, or upstream `git describe` |

Release assets contain the application and plugin APKs.

The update workflow runs daily and on `workflow_dispatch`. It checks the upstream repository for the newest stable version tag not contained in the pinned `UPSTREAM_REF`, then opens a pull request updating [upstream.env](upstream.env) to the tag commit. The build workflow applies the patch series and builds APKs for that pull request.

Repository secrets:

| Secret | Description |
| --- | --- |
| `SIGN_KEY_BASE64` | Base64-encoded release keystore, for example `base64 -w0 /path/to/keystore.jks` |
| `SIGN_KEY_PWD` | Keystore and key password |
| `SIGN_KEY_ALIAS` | Key alias |
| `UPSTREAM_UPDATE_TOKEN` | Optional token with contents and pull requests write access for update pull requests, so pull request checks run automatically; when unset, the update workflow uses `GITHUB_TOKEN` and dispatches the build workflow on the update branch |

Releases fail when any signing secret is missing. Non-release builds produce unsigned APKs when signing secrets are not configured.
