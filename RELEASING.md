# Releasing Pragmatic Testing

This repository has no previous release tags. For the first plugin release, use `1.0.0`. Match the version in `plugin/.claude-plugin/plugin.json` and the plugin entry in `.claude-plugin/marketplace.json`. Keep the original skill credits in the README.

## Before merging

Run these checks from the repository root.

```sh
claude plugin validate --strict .
claude plugin validate --strict --profile directory ./plugin
npx skills add . --list
```

In a clean project, install from the PR branch with `npx skills add https://github.com/ivan-magda/pragmatic-testing-skill/tree/<branch>` and try each skill by name. For upgrades, keep a second project on the prior version. After merging, run `npx skills update -p --source ivan-magda/pragmatic-testing-skill` there and check the paths and commit in `skills-lock.json`.

Install the marketplace from a clean checkout with `claude plugin marketplace add ./`, then run `claude plugin install pragmatic-testing@pragmatic-testing-skill`. Confirm that `claude plugin details pragmatic-testing@pragmatic-testing-skill` lists one skill. Verify manual links point to `plugin/skills/pragmatic-testing/`.

## Publishing

Validate the PR branch in Claude Directory with plugin path `plugin`. After merge, compare the reviewed tree with `main` and inspect any differences. Validate `main` again and confirm the portal shows its current SHA. Increment the plugin version for each release and keep its marketplace entry in sync. Check existing tags and GitHub Releases before tagging. Publish a GitHub Release from the verified tag with upgrade notes. Submit the plugin for review as a separate step. Track the security scan and policy decision in Versions.
