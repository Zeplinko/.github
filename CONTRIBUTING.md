# Contributing to Zeplinko

Thanks for helping. This guide applies to every repository in the [Zeplinko organization](https://github.com/Zeplinko) that doesn't have a contributing guide of its own. Where a repository's README says something more specific, such as how to build it, follow the README.

## Ways to help

- **Report a bug or ask for a feature.** Open an issue in the project's repository. For a bug, include the version you use, what you expected, what happened, and the smallest code that shows it.
- **Improve the code or the docs.** Pick an open issue, or open one first to talk the change through.
- **Review pull requests.** Comments from people who use a project are always useful.

Please don't report security vulnerabilities in public issues. Report them privately through **Security › Report a vulnerability** in the affected repository. Its **Security** tab shows the policy that applies: the repository's own, or this organization's [default security policy](SECURITY.md).

## Making a change

1. **Start from an issue.** Every change is tracked by one. For anything larger than a small fix, wait for a maintainer to agree on the approach before you write a lot of code.
2. **Branch from the default branch.** That is `develop` in most repositories, and `main` in a few. Name the branch after the issue, for example `12-add-list-overload`.
3. **Keep the change focused.** One pull request solves one issue, with tests for new behaviour and for bug fixes.
4. **Write commit messages as `<type>: #<issue> | <description>`**, for example `fix: #85 | Resolve the warnings in the TryTest class`. Common types are `feature`, `fix`, `docs`, `test`, `refactor` and `build`.
5. **Build and test before you push**, as the repository's README describes. Java projects use the Maven wrapper and format code with Spotless: where the repository has a `Makefile`, `make build` formats the code and builds the project and `make test` runs the tests; otherwise run `./mvnw clean package`. Repositories that hold only documentation have nothing to build.
6. **Open a pull request against the default branch.** Link the issue, say what changed and how you tested it. CI runs on every pull request and must pass.

A maintainer reviews every pull request. Once it is approved and CI passes, a maintainer merges it, and the change ships with the project's next release.

## Licensing

Each repository states its license in its `LICENSE` file. By contributing, you agree that your contribution is released under that license.

## Code of Conduct

Everyone who takes part in a Zeplinko space follows the [Zeplinko Code of Conduct](CODE_OF_CONDUCT.md), which adopts the [Contributor Covenant, version 2.1](https://www.contributor-covenant.org/version/2/1/code_of_conduct/). Report concerns to **conduct@zeplinko.org**.

## Proposing a new project

To bring a project to Zeplinko, open a [project proposal](https://github.com/Zeplinko/zeplinko-site/issues/new?template=project-proposal.yml).
