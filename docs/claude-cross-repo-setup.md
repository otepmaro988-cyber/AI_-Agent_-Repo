# Claude cross-repository workflow

This workflow listens for the `claude-run` label on an issue in
`otepmaro988-cyber/AI_-Agent_-Repo`. The issue must be created by and labeled by
`otepmaro988-cyber`. Its body is the prompt. Claude inspects all other repositories
visible to the configured token; it makes changes only when requested and then
creates pull requests rather than pushing to default branches.

## Required configuration

1. Install the official Claude GitHub App on this repository.
2. Create the `claude-write` Actions environment and require a reviewer before
   deployment. Add these environment secrets:
   - `ANTHROPIC_API_KEY`: Anthropic API key.
   - `CROSS_REPO_TOKEN`: fine-grained token scoped to the target repositories
     (exclude this orchestration repository), with metadata read, contents
     read/write, and pull requests read/write.
3. Create the `claude-run` issue label.
4. Create an issue with the task prompt, then apply `claude-run`. Approve the
   deployment in the Actions environment when ready.

The existing Claude.ai GitHub connection does not itself grant GitHub Actions
runner access or trigger this workflow. The issue is the handoff point; Claude.ai
can prepare the prompt, but the issue and label still need to be created/applied
through a GitHub integration that supports those operations or in GitHub itself.

The cross-repository token is available to Claude Code during approved runs.
Limit its scope to the intended repositories and review generated pull requests
before merging.
