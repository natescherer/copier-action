# Copier Action

> A GitHub Action for [Copier](https://copier.readthedocs.io/)

---

## Overview

**Copier Action** wraps [Copier](https://copier.readthedocs.io/) and its dependencies,
making it easy to automate template management tasks directly in your CI/CD workflows.

Currently supports the `check-update` subcommand to detect when a newer version of your
template is available.

This action is tested and supported on `macos-latest`, `ubuntu-latest`, and
`windows-latest` GitHub-hosted runners, and should work on any self-hosted runners that
can install [uv](https://docs.astral.sh/uv/).

---

## Usage

```yaml
- uses: natescherer/copier-action@v0
  id: copier
  with:
    subcommand: check-update
```

---

## Inputs

| Input | Description | Required | Default |
| --- | --- | --- | --- |
| `subcommand` | The Copier subcommand to run. Currently only `check-update` is supported. | **Yes** | — |
| `path` | Base path for running the action. Relative paths are resolved from the root of your repo. | No | Your repo's root via `${{ github.workspace }}` |
| `answers-file` | Path to the Copier answers file. | No | `.copier-answers.yml` |
| `prereleases` | Set to `true` to include pre-release template VCS tags when checking for updates. | No | `false` |

---

## Outputs

All outputs are namespaced by the subcommand that produced them.

### `check-update` outputs

| Output | Description |
| --- | --- |
| `check-update_current_version` | The template version currently used by your repo. |
| `check-update_latest_version` | The latest template version available upstream. |
| `check-update_update_available` | `true` if an update is available, `false` otherwise. |

---

## Private Templates

The action runs `git` to read the template's tags, with whatever credentials the job
gives Git. A workflow's `GITHUB_TOKEN` reads only its own repository, so a template in
another private repository needs a token of its own. Give Git that token before the
action runs, through
[command-scope Git config](https://git-scm.com/docs/git-config#ENVIRONMENT) in the job's
environment.

This example signs in as a GitHub App with **Contents: Read-only** access to the
template's repository, installed on the template's owner, and stores its client ID and
private key as the `TEMPLATE_APP_CLIENT_ID` and `TEMPLATE_APP_PRIVATE_KEY` secrets. One
app serves repositories under any owner. Replace `my-org` and `my-template` with the
template's owner and repository:

```yaml
steps:
  - name: Checkout Repository
    uses: actions/checkout@v6
    with:
      fetch-depth: 0 # Ensures tags are checked out
      # Git would send GITHUB_TOKEN alongside the template's token.
      persist-credentials: false
  - name: Get Template Token
    id: template-token
    uses: actions/create-github-app-token@v3
    with:
      client-id: ${{ secrets.TEMPLATE_APP_CLIENT_ID }}
      private-key: ${{ secrets.TEMPLATE_APP_PRIVATE_KEY }}
      owner: my-org
      repositories: my-template
      permission-contents: read
  - name: Give Git the Template Token
    shell: bash
    env:
      TOKEN: ${{ steps.template-token.outputs.token }}
    run: |
      auth=$(printf 'x-access-token:%s' "$TOKEN" | base64 -w0)
      echo "::add-mask::$auth"
      {
        echo "GIT_CONFIG_COUNT=1"
        echo "GIT_CONFIG_KEY_0=http.https://github.com/my-org/.extraheader"
        echo "GIT_CONFIG_VALUE_0=AUTHORIZATION: basic $auth"
      } >> "$GITHUB_ENV"
  - name: Check for Copier Template Updates
    id: copier
    uses: natescherer/copier-action@v0
    with:
      subcommand: check-update
```

The `base64 -w0` flag is GNU's; on a macOS runner, use `base64` alone.

---

## Examples

### Alerting when a repo's template has been updated

By design, this action only executes copier. If you are checking for updates, you will
need to *do* something with the fact that an update is available.

An example workflow is provided below that uses
[apprise](https://github.com/caronc/apprise), a Python library that has the ability to
send notification messages to many different applications and services. Also included is
the action
[liskin/gh-workflow-keepalive](https://github.com/liskin/gh-workflow-keepalive), which
works around the issue of GitHub automatically disabling scheduled workflow executions
on repos that haven't had activity in 60 days.

```yaml
name: Weekly Copier Template Update Check

on:
  schedule:
    - cron: "0 8 * * 0" # Runs every Sunday at 08:00 UTC
  workflow_dispatch: # Allows manual runs

jobs:
  copier-check-update:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Repository
        uses: actions/checkout@v6
        with:
          fetch-depth: 0 # Ensures tags are checked out
      - name: Check for Copier Template Updates
        id: copier
        uses: natescherer/copier-action@v0
        with:
          subcommand: check-update
      - name: Notify if Update is Available
        if: steps.copier.outputs.check-update_update_available == 'true'
        uses: cstuder/apprise-ga@v3.1.0
        with:
          title: ${{ github.repository }} Template Update Available
          message: |
            Repository ${{ github.repository }} has a new template update available.

            Current version is ${{ steps.copier.outputs.check-update_current_version }}, latest version is ${{ steps.copier.outputs.check-update_latest_version }}.
        env:
          APPRISE_URL: ${{ secrets.APPRISE_URL }}
  workflow-keepalive:
    if: github.event_name == 'schedule'
    runs-on: ubuntu-latest
    permissions:
      actions: write
    steps:
      - uses: liskin/gh-workflow-keepalive@v1
```

---

## Contributing

Contributions and bug reports are welcome! See [CONTRIBUTING.md](./CONTRIBUTING.md).

---

## License

See [LICENSE](./LICENSE) for details.
