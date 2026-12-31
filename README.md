The [Renovate](https://docs.renovatebot.com) setup shared by my repos.

```mermaid
flowchart LR
  renovate[Renovate opens a PR] --> tests[Tests]
  renovate --> socket[Socket malware scan]
  renovate --> claude[Claude review]
  tests --> passed{All passed?}
  socket --> passed
  claude --> passed
  passed -- Yes --> merge[Merges itself]
  passed -- No --> person[Waits for a person]
```

## Renovate config

Add this as `renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["local>scottrobertson/renovate-config"]
}
```

Minor and patch updates merge themselves once the repo's required checks pass. So do GitHub Actions updates, including major ones. Other major updates wait for a person.

Updates open between 12:00 and midnight. Security fixes can open at any time.

Lock files are rebuilt every day between 07:00 and 12:00, which updates the packages your dependencies rely on. npm, Cargo and Bundler ones merge themselves, and skip releases from the last 3 days.

Rebuilding a lock file can update your own dependencies too, so other updates wait until 12:00. That stops the same update getting two pull requests.

Pull requests are only rebased when they conflict with main. Rebasing every time main changes would rerun the checks and send another email for each update that's stuck. If a fix on main unblocks an update, tick the rebase box in its pull request.

Turn on "Automatically delete head branches" in each repo's settings. Without it, Renovate finds the old lock file branch after a merge and opens the same pull request again.

Ruby repos have to set that wait in their Gemfile, with Bundler 4.0.13 or later:

```ruby
source "https://rubygems.org", cooldown: 3
```

New Ruby, Node, Rust and Go versions wait until their official Docker image is out, so a file like `.ruby-version` updates in the same pull request as the Dockerfile. This applies to repos that don't use Docker too.

If a repo sets the version in a Dockerfile, it also needs a version file like `.ruby-version` or `.tool-versions`. Without one, Renovate holds back new versions of that language.

See [default.json](default.json) for the full rules.

## Review update

A workflow that asks Claude to read each Renovate pull request, including the release notes, and check them against how the repo uses the package.

- **Nothing to worry about:** the check passes.
- **Needs a look:** the check fails.
- **The review didn't finish:** the check fails.

It explains the result in a comment on the pull request. Each time the pull request changes, it marks the old comment as out of date while it reviews again, then posts a new comment and deletes the old one.

The last line of the comment shows the model, time, cost, context used and the commit it reviewed. It opens to list the files Claude read. The cost is what the review would be at API prices, not what a Claude subscription is charged.

When Renovate rebuilds a lock file, the comment also lists every package that changed. [Syft](https://github.com/anchore/syft) reads the lock files, so it works for any language Syft supports. If it can't make the list, the comment leaves it out and the check isn't affected.

Pull requests from anyone else skip the review and pass.

To use it, add a `CLAUDE_CODE_OAUTH_TOKEN` secret, made with `claude setup-token`, and this workflow:

```yaml
name: Review update

on: pull_request

permissions: {}

jobs:
  review-update:
    uses: scottrobertson/renovate-config/.github/workflows/review-update.yml@main
    permissions:
      contents: read
      pull-requests: write
    secrets:
      CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
```

It runs on `ubuntu-latest`. To use a different runner, pass its label:

```yaml
    with:
      runs-on: your-runner-label
```

To stop updates merging until they pass, make `review-update / Verdict` a required check.
