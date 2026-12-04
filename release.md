# Release Instructions

- Ensure `changelog.md` has all relevant changes from git history
- Update [the README](readme.md) for the release.
  - Set the Bevy version in `[dependencies]`.
  - Replace the Git dependency with the `bevy_spine` version to publish.
  - Replace the unreleased entry in the version table with the release version.
- Run `cargo publish`
- Create the GitHub release
