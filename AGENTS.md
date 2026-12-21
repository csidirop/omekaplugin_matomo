# Repository guide

This is an Omeka Classic plugin for Matomo Analytics.

- [MatomoPlugin.php](MatomoPlugin.php): plugin hooks, configuration, and tracking output.
- [config-form.php](views/admin/config-form.php): admin settings form.
- [matomo.js](views/public/javascripts/matomo.js): public JavaScript tracker setup.
- [plugin.ini](plugin.ini): plugin metadata and Omeka compatibility.
- [.gitattributes](.gitattributes): files excluded from release archives.
- [README.md](README.md): installation, usage, and configuration.
- [roadmap.md](roadmap.md): task status and future features.
- [LICENSE](LICENSE): license terms.

## Commits and pull requests

- One task per branch and pull request, created from `main`. No unrelated
  cosmetic changes.
- Add explanatory comments or documentation for new code, explaining its purpose
  and any non-obvious behavior.
- Never mention local instances or their URLs, paths, or configuration in code,
  documentation, commits, or pull requests.
- Commits are signed off (`git commit -s`). Work materially shaped by an AI
  tool also carries an `Assisted-by` trailer before the sign-off, and no
  `Co-Authored-By` for the tool:

  ```
  Assisted-by: <ModelName> <Version> (<Vendor>)
  Signed-off-by: Jane Doe <jane@example.org>
  ```

## Releases

Follow [Omeka's addon release instructions](https://omeka.org/s/docs/developer/register_an_addon/).
Update the version in `plugin.ini` before tagging a release. Create the release
ZIP with Git's `archive` command so `.gitattributes` exclusions are applied
(replace `<VERSION>` and `<TAG>` with the release version and tag):

```sh
git archive --format=zip --prefix=Matomo/ --output=Matomo-<VERSION>.zip <TAG>
```

The ZIP must contain a single top-level `Matomo/` directory matching the
registered addon directory. Attach this ZIP to the GitHub release instead of
using GitHub's automatically generated source archive.
