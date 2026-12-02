# GitHub Issue Automation

The issue automation uses TypeScript scripts and GitHub Actions to triage issues,
find duplicates, and close stale issues.

## Build from a clean checkout

Use Node.js 20 and npm to match the [issue triage workflow](../.github/workflows/issue-triage.yml).
From the repository root, run the following commands.

```sh
cd scripts
npm ci
npm run build
```

`npm ci` installs dependencies from the lockfile. The build writes JavaScript to
`scripts/dist/` and needs no AWS or GitHub credentials.

## Run the unit tests

From `scripts/`, run `npm test` to start the Jest unit suite. This command needs no
AWS or GitHub credentials. If Jest stops before collecting tests with
`ReferenceError: module is not defined in ES module scope`, see
[PR #12554](https://github.com/kirodotdev/Kiro/pull/12554) for the configuration fix.
See the [test directory guide](../scripts/test/README.md) for individual test scripts.

## Run the Bedrock smoke test

From `scripts/`, run `npm run test:local` to build the scripts and run the live
Bedrock smoke test. Set `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` in your shell
for an identity with access to invoke the model. `AWS_REGION` defaults to
`us-east-1`. See [the environment variable example](../scripts/.env.example) for
the names and defaults.

To include duplicate detection, also set `GITHUB_TOKEN` with read access to
issues in your test repository and set `REPOSITORY_OWNER` and `REPOSITORY_NAME` to
select that repository. The harness skips duplicate detection when
`GITHUB_TOKEN` is unset. Review the output for individual errors and skipped
checks.

## Verify the GitHub Actions workflows

Follow the [workflow setup guide](../.github/workflows/README.md#setup-instructions)
in a repository you control. The [triage](../.github/workflows/issue-triage.yml),
[duplicate closure](../.github/workflows/close-duplicates.yml), and
[stale issue closure](../.github/workflows/close-stale.yml) workflows can change
labels, post comments, or close issues. Use test issues and review the Actions
job logs and run summary to verify the expected changes.

## Further reading

- [Automation script reference](../scripts/README.md)
- [Stale issue closure](STALE_ISSUE_CLOSING_EXPLAINED.md)
- [Issue lifecycle examples](STALE_ISSUE_TIMELINE_EXAMPLES.md)
