# Contributing

Thanks for your interest. These defaults apply to every public repository of the
`dsdevq` account. They are copied from
[lifekit-hq/.github](https://github.com/lifekit-hq/.github); a repository's own
`CONTRIBUTING.md`, if present, wins.

## Ground rules

- **Keep a change to one repository.** If your change needs to touch two repos at once,
  open an issue first.
- **Behavior changes ship a test.** Name the regression test after the behavior it pins.
- **No secrets, ever.** A PR containing a credential, token, or personal data will be closed.

## Standards

- Commit subjects and pull request titles follow
  [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) 1.0.0.
- A README follows the [Standard Readme](https://github.com/RichardLitt/standard-readme/blob/main/spec.md)
  spec.

## Issues

- Search existing issues first.
- Bug reports: use the bug template. Include what you ran, what you expected, what
  happened, and the version/commit.
- Feature ideas: use the feature template. Describe the problem before the solution.

## Pull requests

1. Fork, branch from the default branch, and keep the branch focused on one change.
2. Match the surrounding code style; each repository's linter config is the authority.
3. Fill in the PR template: what changed, what layer it touches, how it was tested.
4. CI must be green before review.

## Security

Do not open public issues for vulnerabilities - see [SECURITY.md](SECURITY.md).
