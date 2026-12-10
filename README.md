# ilumd-docs, the docs checker

`ilumd-docs` checks a repository's Markdown docs against the ilumd docs standard: front matter, links, claims about the code (paths, commands, environment variables), and docs a change makes out of date. It is the same rule set ilumd runs on a connected repository, so a repository that passes in CI shows no problem in ilumd for the same rules.

It uses no AI and no telemetry. Every rule works offline.

## Install

```sh
npm install --save-dev ilumd-docs
npx ilumd-docs init
```

`init` writes `.ilumd-docs.yml`, a baseline of today's findings and the CI files, showing each file and asking before it writes. It never writes a doc.

## Commands

| Command                                 | What it does                                                                                                                                                                                      |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ilumd-docs check [paths…]`             | Checks the docs and prints new findings. `--format` takes `text`, `json`, `github`, `sarif` (GitHub code scanning) or `codequality` (GitLab). `--strict` fails on new errors.                     |
| `ilumd-docs check --changed <base-ref>` | Checks a change: the docs it changes, and the docs whose `covers` it touches. `--label <name>` passes a pull request label, such as `docs-not-needed`.                                            |
| `ilumd-docs check --hook claude`        | A Claude Code PostToolUse hook: checks the doc Claude just edited and hands it a short summary.                                                                                                   |
| `ilumd-docs check --staged`             | Checks the docs staged for commit, as staged. For a pre-commit hook.                                                                                                                              |
| `ilumd-docs baseline [--prune]`         | Records today's findings in `.ilumd-docs/baseline.json`, so only new ones show. `--prune` drops fixed ones.                                                                                       |
| `ilumd-docs fix [paths…] [--dry-run]`   | Makes the rules' mechanical fixes. Never AI.                                                                                                                                                      |
| `ilumd-docs init`                       | Sets the repository up. `--yes` writes without asking, `--dry-run` only shows. `--ci github\|gitlab\|none`, `--no-weekly`, `--hook`, `--ai-fix`, `--claude-md`, `--skill-links`, `--claude-hook`. |
| `ilumd-docs codeowners [--write]`       | Prints CODEOWNERS entries from each doc's `owner` and `covers`. `--write` puts them between their markers in CODEOWNERS.                                                                          |
| `ilumd-docs agents export`              | Writes the "Docs by area" index in AGENTS.md and the pointer rules for coding agents.                                                                                                             |
| `ilumd-docs map`                        | Prints which docs describe which app route.                                                                                                                                                       |
| `ilumd-docs --version`                  | Prints the pack version and the rules version.                                                                                                                                                    |

Any command takes `--root <dir>` to run against another repository's working tree.

## Versions

The CLI, the `ilumd/docs-check` Action, the GitLab template and the ilumd skills share one version, recorded in [CHANGELOG.md](CHANGELOG.md). Reports also carry the rules version, which changes only when the rules could find something different.

## Releases

Each release is published to npm from this package's repository by a GitHub Actions workflow, with npm provenance, so npmjs.com shows the commit and workflow that built it. The first release uses a publish token; after it, the package moves to npm trusted publishing (OIDC) and the token is deleted.

## Licence

MIT. See [LICENSE](LICENSE).
