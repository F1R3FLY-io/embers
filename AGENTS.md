---
cross_references:
  - purpose: current
    repository: https://gitlab.com/smart-assets.io/gitlab-profile
    checkout: ../../SA/top-level-gitlab-profile
    revision: master
    path: docs/common/git-interaction-policy.md
    url: https://gitlab.com/smart-assets.io/gitlab-profile/-/blob/master/docs/common/git-interaction-policy.md
  - purpose: current
    repository: https://gitlab.com/smart-assets.io/gitlab-profile
    checkout: ../../SA/top-level-gitlab-profile
    revision: master
    path: docs/common/core-prompt/README.md
    url: https://gitlab.com/smart-assets.io/gitlab-profile/-/blob/master/docs/common/core-prompt/README.md
  - purpose: current
    repository: https://gitlab.com/smart-assets.io/gitlab-profile
    checkout: ../../SA/top-level-gitlab-profile
    revision: master
    path: docs/common/core-prompt/simplified-technical-english.md
    url: https://gitlab.com/smart-assets.io/gitlab-profile/-/blob/master/docs/common/core-prompt/simplified-technical-english.md
  - purpose: current
    repository: https://gitlab.com/smart-assets.io/gitlab-profile
    checkout: ../../SA/top-level-gitlab-profile
    revision: master
    path: docs/common/cross-reference-standards.md
    url: https://gitlab.com/smart-assets.io/gitlab-profile/-/blob/master/docs/common/cross-reference-standards.md
  - purpose: current
    repository: https://gitlab.com/smart-assets.io/gitlab-profile
    checkout: ../../SA/top-level-gitlab-profile
    revision: master
    path: docs/common/markdown-link-check-standard.md
    url: https://gitlab.com/smart-assets.io/gitlab-profile/-/blob/master/docs/common/markdown-link-check-standard.md
---

# Embers agent instructions

<!-- ste-policy: required -->

This file is the authoritative repository guide for all coding agents.
The frontmatter identifies the shared Smart Assets policies and the system prompt sources.
Use the hosted sources if the workspace checkout is absent.
Keep repository rules here and development commands in the [README](README.md).

## Before work

1. Follow the current user request and applicable workspace instructions.
2. Check the branch, working tree, relevant pull requests and [task records](docs/ToDos.md).
3. Read related work logs and discoveries when available.
4. Identify the affected packages, accepted requirements and verification steps.
5. Record design decisions before implementation. Report missing requirements or conflicting evidence.

Preserve other contributors' work. Recheck the diff before you edit a shared file and before handoff.
Keep credentials, personal information, local assistant settings and private security details out of shared files and reports.
Use synthetic test data. Report sensitive findings privately.

## Git controls

Use interactive mode unless the user selects another mode. A worktree alone does not change permissions.

- Run GitHub CLI commands with `env -u GITHUB_TOKEN gh`.
- Stay on the selected branch. Obtain approval before creating, switching, renaming or deleting branches.
- In interactive mode, let the user create worktrees. Obtain approval before removing or pruning worktrees.
- Obtain approval before moving or removing files with Git, rewriting history or changing the stash.
- Do not use stash `pop`, `drop`, `clear` or `branch`.
- Use the workspace commit and push commands. Obtain review before staging files.
- Obtain explicit consent for each commit. Conflict resolution does not authorize a merge commit.
- Obtain approval before pushing or opening a pull request. Verify the target branch and the complete diff.
- Exclude unrelated files, assistant attribution and assistant session trailers from commits.

## Development and verification

Use the [workspace map](README.md#workspace) to select the affected Rust crates.
Trace API changes through handlers, domain services, contract templates and the node client.
Keep generated bindings and schema output separate from source changes.
Check the [node configuration](docs/deployment.md) against the target branch before testing.

- For Rust changes, run the [Rust checks](README.md#rust-checks). Add focused tests for changed behavior.
- For Python changes, run [Ruff and the applicable integration tests](README.md#python-tests).
- For Docker changes, validate the [Compose configuration](docs/deployment.md#local-node-clusters) before starting services.
- For documentation changes, check the commands against their manifests and run the checks below.

Report the exact checks, relevant environment, failures and skipped tests.
Separate local results from hosted checks and live node results.

## Writing and references

Follow the Smart Assets profile of ASD-STE100 Simplified Technical English (STE), Issue 9.
Apply it to new or substantially revised English technical prose.
Use active voice, consistent terms and one action per instruction.
Limit instructions to 20 words and descriptions to 25 words per sentence.
Avoid contractions and semicolons. Preserve exact commands, identifiers, quotations and technical meaning.

Use Markdown and Mermaid. Link to files and headings relative to the source document.
For shared policies, include a summary and a structured reference with a checkout and a matching hosted URL.
Pin historical evidence to a full commit ID. Keep references to current guidance separate from evidence.

## Documentation checks

Run these commands at the repository root with the Smart Assets profile available through `SA_GITLAB_PROFILE`.
Use Python 3.11 or later, Bash, `uv` and Lychee 0.24.2.

```sh
python3 "$SA_GITLAB_PROFILE/AItools/scripts/check-ste-language.py" check --require-policy-marker AGENTS.md CLAUDE.md GEMINI.md
bash "$SA_GITLAB_PROFILE/AItools/scripts/validate-todos.sh" --strict
uv run --script "$SA_GITLAB_PROFILE/scripts/check-broken-links.py" .
lychee --no-progress --exclude-loopback --include-fragments=anchor-only \
  --max-retries 2 --retry-wait-time 5 --accept '200..=299,403,429,503' './**/*.md'
```

Include any other changed prompt or policy files in the STE Check.
For missing local references, use the reference checker with `--online` when network access is available.
Report unavailable sources and checks. A human must review terminology, meaning and technical accuracy before policy publication.
An automated STE Check cannot establish full conformance.
