# Conventions

- **Commits:** use [Conventional Commits](https://www.conventionalcommits.org), for pull request titles too.
- **Branches:** name them `<type>/<short-topic>` with a commit type, such as `fix/safari-export`. Never start a name with `claude/`, even if a tool's default says so.
- **Tools and tasks:** use [mise](https://mise.jdx.dev). Pin tool versions and define tasks in `mise.toml`, and have workflows run the same tasks.
- **Releases:** use [release-please](https://github.com/googleapis/release-please). Do not bump versions, edit the changelog or create release tags by hand.
- **Workflows:** pin every action to a full commit SHA, with the version in a comment: `uses: owner/action@<sha> # v1.2.3`. Look the SHA up, never guess it.
