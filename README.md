# Pragmatic Testing

An agent skill for reviewing test value, choosing test doubles, and removing redundant tests with evidence that regression protection remains intact.

## Install

Run in your project directory:

```sh
npx skills add https://github.com/ivan-magda/pragmatic-testing-skill --skill pragmatic-testing
```

### Claude Code plugin

```text
/plugin marketplace add ivan-magda/pragmatic-testing-skill
/plugin install pragmatic-testing@pragmatic-testing-skill
```

### Manual installation

Copy or link [`pragmatic-testing`](plugin/skills/pragmatic-testing/) into your agent’s skills directory. If you linked the repository root, repoint that link to `plugin/skills/pragmatic-testing/`. Update scripts that read the former root `SKILL.md`.

## Use

Ask your agent:

> Audit this project's tests using pragmatic-testing. Identify duplicate, brittle, and low-value tests. Explain each finding and the regression protection that must remain before making changes.

> Use pragmatic-testing to choose a test double for a checkout request that can finish after the user cancels. What should I assert?

> I merged three discount tests into one parameterized test. Use pragmatic-testing to check whether the new cases still catch the rounding bug.

## Source

The [SKILL.md](plugin/skills/pragmatic-testing/SKILL.md) file is based on [sergdort's gist](https://gist.github.com/sergdort/bf5bc692937f9789e4a121ecb47be6ed) at revision `2e6861e28988088c0e5ba9fc9bc2d89fc332c45f`.
The original skill credits [Orta Therox's Pragmatic Testing](https://github.com/orta/pragmatic-testing).

Installation uses the [Vercel skills CLI](https://github.com/vercel-labs/skills).

## Troubleshooting

If your agent misses the skill, ask for `pragmatic-testing` by name. Run `npx skills list` in your project or `npx skills list -g` for a global install. For the Claude Code plugin, check `claude plugin details pragmatic-testing@pragmatic-testing-skill` and restart Claude Code after an update.

## Support

[Open a GitHub issue](https://github.com/ivan-magda/pragmatic-testing-skill/issues) with your agent version, install command and a small example that reproduces the problem.

## License

[MIT](LICENSE)
