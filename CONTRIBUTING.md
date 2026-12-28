# Contributing

Thanks for helping SealForge. Open an issue before a non-trivial or structural
change so scope and approach can be agreed first.

- Keep changes focused and follow the repository's existing structure.
- Update affected callers, tests, and documentation.
- Run the relevant checks before opening a pull request.
- Never include PINs, private keys, API keys, recovery codes, or production data
  in issues, commits, logs, or screenshots.

Security reports are handled privately; see [SECURITY.md](SECURITY.md).

## Commit messages and pull requests

Commit messages and pull request titles follow
[Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/):

```text
type(scope): lowercase imperative summary
```

Use `feat`, `fix`, `docs`, `refactor`, `test`, `ci`, `build`, `chore`, `perf` or
`revert`. `scope` is optional and names the affected area, such as `web`, `tui`,
`cli`, `site`, `msbuild` or `deps`. Keep the summary in English, lowercase and
imperative, without a trailing period, and add a body when the change needs
context. Mark a breaking change with `!` after the type or scope, or with a
`BREAKING CHANGE:` footer. Release commits use `chore(release): <version>`.

Pull requests are squash-merged and the pull request title becomes the commit
subject, so the title follows the same format. Do not put tracking or work-item
numbers in commit messages or pull request titles.

## Repositories

- Application, installer, and operator documentation:
  [SealForgeProject/sealforge](https://github.com/SealForgeProject/sealforge)
- Public website: [SealForgeProject/site](https://github.com/SealForgeProject/site)

## Licensing

By contributing, you agree that your contribution is licensed under the
repository's license. Preserve third-party notices and do not add material you
cannot redistribute.
