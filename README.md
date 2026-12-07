# Shipyard

**A free, serverless release pipeline for Android apps.** Pick any of your GitHub repos and a branch from a web page, and get back a signed, versioned **APK** and **AAB** built on GitHub Actions. No keys in repos, no paid CI, no machine of your own.

> Built to ship my own Android apps (Kotlin/Compose and Java) without paying for CI and without ever committing a keystore.

---

## The problem

Building a release for several Android apps by hand is slow and risky:

- Each app has its own keystore, passwords and untracked files (`google-services.json`, AdMob IDs, ...) that must **never** be pushed to public repos.
- Paid CI services are overkill for a handful of side projects.
- Release builds on a single laptop mean a lost or broken machine blocks every release.

## What Shipyard does

- **One private "builder" repo for all apps.** App repos stay untouched: no workflow files, no secrets.
- **Live repo and branch pickers.** A static web page lists your repos and branches straight from the GitHub API, so new apps appear with no config change.
- **Per-app encrypted bundle.** Each app has one GitHub Secret holding its keystore, signing credentials and any untracked project files, restored into the build at the right paths.
- **Works with different projects as they are.** Builds unsigned, then signs with `zipalign`, `apksigner` and `jarsigner`. If a project already signs itself (including from environment variables), Shipyard detects that and does not sign twice.
- **Clear output names.** Artifacts and files are named `Repo-versionName-versionCode-release`, with the version read from the built APK via `aapt2`.
- **Runs from any device.** The page is hosted on GitHub Pages, so a lost laptop is not a blocker.

## Architecture

```mermaid
flowchart LR
  A["Shipyard web page<br/>repo and branch pickers"] -->|"GitHub REST API<br/>workflow_dispatch"| B["Private builder repo<br/>GitHub Actions"]
  B --> C["Checkout app repo and branch"]
  C --> D["Restore per-app secret bundle<br/>keystore + untracked files"]
  D --> E["Gradle<br/>assembleRelease + bundleRelease"]
  E --> F["zipalign + apksigner (APK)<br/>jarsigner (AAB)"]
  F --> G["Artifact<br/>Repo-1.2-5-release.apk / .aab"]
```

## How it works

1. The page calls the GitHub API with the user's own token to list repos and branches.
2. **Start build** triggers the `workflow_dispatch` event of the builder repo with the chosen repo, branch and module.
3. The workflow derives the secret name from the repo name (`Memento` becomes `MEMENTO_BUNDLE`), so adding an app needs a new secret and no workflow change.
4. It checks out the app, unpacks the bundle (keystore, signing values, `google-services.json`, ...) and exports the signing values as environment variables for projects that read them with `System.getenv`.
5. Gradle builds the release APK and AAB.
6. Unsigned outputs are aligned and signed. Already-signed outputs are kept.
7. Files are renamed from the real version in the APK and uploaded as an artifact.
8. Private files are deleted from the runner at the end, even if the build failed.

## Security design

- **No secrets in any repo.** Keystores and credentials live only in GitHub Secrets of a **private** builder repo.
- **Manual trigger only** (`workflow_dispatch`), so forks and pull requests cannot reach the secrets.
- **Credentials are masked** in logs and the signing material is removed from the runner after every run.
- **The web page holds no data and no secrets.** It is a static file. The token is pasted by the user, kept in their browser, and sent only to `api.github.com`. Without a valid token, the page shows nothing.
- **Fine-grained, short-lived token** with only the permissions it needs (Actions read/write, Contents read, Metadata read).

## Tech stack

| Area | Tools |
|---|---|
| CI | GitHub Actions |
| Build | Gradle, JDK 17, Android SDK build-tools |
| Signing | `zipalign`, `apksigner`, `jarsigner`, `keytool` |
| Versioning | `aapt2 dump badging` |
| Front end | HTML, CSS, vanilla JavaScript, GitHub REST API |
| Hosting | GitHub Pages |
| Scripting | Bash |

Verified on a Kotlin/Compose project (Kotlin DSL, signing through environment variables) and a Java project (Groovy DSL, no signing config).

## Repository layout

```
.
├── index.html                  # the Shipyard web page (static, no secrets)
├── workflow/
│   └── android-release.yml     # the GitHub Actions workflow (goes in your private builder repo)
└── README.md
```

## Set it up for your own apps

### 1. Create a private builder repo

Add `workflow/android-release.yml` as `.github/workflows/android-release.yml` in a new **private** repo.

### 2. Create one bundle per app

A bundle is a `tar.gz` of files placed at the same paths as in the project, encoded as base64:

```
_signing/release.jks         # the keystore
_signing/signing.env         # KEYSTORE_PASSWORD, KEY_ALIAS, KEY_PASSWORD
app/google-services.json     # optional, any untracked file the build needs
```

`signing.env` format (single quotes protect special characters):

```bash
KEYSTORE_PASSWORD='...'
KEY_ALIAS='...'
KEY_PASSWORD='...'
```

On macOS:

```bash
cd my-app-bundle
rm -f .DS_Store
COPYFILE_DISABLE=1 tar czf ../bundle.tgz .
base64 -i ../bundle.tgz | tr -d '\n' | pbcopy
```

### 3. Save the bundle as a secret

In the builder repo: **Settings, Secrets and variables, Actions, New repository secret**. Name it after the app repo, uppercase, with symbols replaced by `_`, plus `_BUNDLE`:

| App repo | Secret |
|---|---|
| `Memento` | `MEMENTO_BUNDLE` |
| `Colorized-Note` | `COLORIZED_NOTE_BUNDLE` |

If a project reads signing values from environment variables, add those exact names to `signing.env`. `KEYSTORE_FILE_PATH` is set automatically.

### 4. Create a token

Fine-grained personal access token with access to your repos and these permissions: **Actions** (read and write), **Contents** (read), **Metadata** (read). Use a short expiry.

### 5. Host the page

Enable **GitHub Pages** for this repo (Settings, Pages, deploy from `main` / root).

## Usage

1. Open the Pages URL.
2. Enter the builder repo (`owner/name`) and paste your token, then **Load my repos**.
3. Pick the repo and branch, set the module (usually `app`), and press **Start build**.
4. Open the run in GitHub Actions. When it finishes, download the artifact:

```
Memento-1.2-5-release/
├── Memento-1.2-5-release.apk   # signed, installable
└── Memento-1.2-5-release.aab   # signed, for Google Play
```

## Screenshots

![Shipyard: Connect the Release Builder to GitHub using a Personal Access Token and configure the builder repository and workflow.](docs/release-builder-connection.png)
![Shipyard: Load your GitHub repositories and select the target repository, branch, and Gradle module for the release build.](docs/release-builder-selection.png)
![Shipyard: Select the specific Android project within the chosen repository before triggering the release build.](docs/release-builder-project-selection.png)


## Design decisions

- **Why a separate web page?** GitHub's *Run workflow* form only supports dropdowns with options written in the workflow file. A page that reads the GitHub API gives live repo and branch lists with no maintenance.
- **Why build unsigned and sign afterwards?** It makes the pipeline project-agnostic: no changes to an app's Gradle files, and projects that sign themselves are detected and left alone.
- **Why one secret per app?** One bundle holds everything an app needs, and the name is derived from the repo, so onboarding an app is a single secret.
- **Why read the version from the APK?** It is correct for any Gradle setup, including computed or environment-driven versions.

## Limitations

- Artifacts are kept for 14 days (configurable in the workflow).
- Secrets are limited to 48 KB each.
- Assumes a single release variant (no product flavors yet).
- Free-plan limits apply: 2,000 minutes per month for private repos.

## Roadmap

- Product flavor support
- Debug/release switch
- Optional upload to Google Play (internal track) and Firebase App Distribution
- Build notifications
- Auto-increment `versionCode`

## License

MIT. See `LICENSE`.

## Author

**Abdelrahman Rafaat Amer** · Android developer · [GitHub](https://github.com/AbdElrahman-Rafaat-Amer)
