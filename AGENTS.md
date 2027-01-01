# AGENTS.md

Guidance for AI coding agents working in this repository. It applies to human contributors too.

## What this repo is

Source for the [DITA Open Toolkit documentation](https://www.dita-ot.org/dev/). The content is authored in DITA XML (`.dita`, `.ditamap`), not Markdown. Work happens on the `develop` branch (PRs target `develop` or `release/*`); commits must be signed off (see [Commits](#commits)). See [CONTRIBUTING](.github/CONTRIBUTING.md).

## Commands

Formatting requires Node.js (see `.nvmrc` for the version). Run `npm install` first, which also installs a `simple-git-hooks` pre-commit hook that runs Prettier and Stylelint on staged files via `nano-staged`.

```bash
npm run check          # prettier --check + stylelint (what CI runs)
npm run format         # prettier --write on css, dita*, json, md, scss, xml, yaml, yml
npx prettier --check path/to/file.dita   # single file
```

Building output requires Java and a local DITA-OT installation. There is no need to install Gradle; use the wrapper. `-PditaHome` points at the toolkit; for a clone of `dita-ot/dita-ot` use its `src/main` directory:

```bash
./gradlew -PditaHome=/path/to/dita-ot          # default task `dist`: PDF + HTML
./gradlew -PditaHome=/path/to/dita-ot html     # HTML5 only
./gradlew -PditaHome=/path/to/dita-ot pdf
./gradlew -PditaHome=/path/to/dita-ot site     # website flavor (org.dita-ot.html plug-in must be installed)
```

Other Gradle tasks: `autoGenerate` (only the generated files), `htmlhelp`, `all`, `cleanOutput`. Output goes to `out/` (`site` writes to `build/site/`). When this repo sits inside a toolkit checkout, output goes to `<ditaHome>/doc` instead. Override either with `-PoutputDir`.

There is no automated test suite; "test" means a clean DITA-OT build plus `npm run check`.

## Architecture

**Map hierarchy.** There are three root maps: `userguide.ditamap` (HTML), `userguide-book.ditamap` (PDF), and `site.ditamap` (website). The HTML and website maps pull in `resources/common-toc.ditamap`, which nests the section maps: `topics/*.ditamap` (intro, installing, publishing, using-plugins, troubleshooting), `parameters/parameters.ditamap`, and `reference/reference.ditamap`. The PDF bookmap lists those section maps itself, so a change to the top-level structure has to be made in both places. Per-format filtering is done with DITAVAL files in `resources/` (`html.ditaval`, `pdf.ditaval`, `site.ditaval`).

**Keys, not hrefs.** Topics are referenced by key (`keyref`) rather than path. Topic keys are defined in `resources/source-files.ditamap`, external URLs in `resources/external-links.ditamap`, and reusable variables in `resources/key-definitions.ditamap`, which also pulls in the other two. When adding a topic, add its key to `source-files.ditamap` (keep the existing order) and reference it with `keyref` in the appropriate map. `resources/common-resources.ditamap` is `resource-only` and aggregates the key definitions, relationship table, and subject schemes.

**Generated files (git-ignored).** Several files are produced at build time, so maps reference files that do not exist in a fresh clone. Saxon XSLT (`XsltTransformTask` in `build.gradle`, stylesheets in `resources/*.xsl`) generates these from the toolkit's own config:

- `topics/error-messages.xml` ← `config/messages.xml`
- `parameters/all-parameters.dita`, `parameters/parameters-*.dita` ← `config/plugins.xml`
- `extension-points/all-extension-points.dita`, `extension-points-in-*.dita` ← `config/plugins.xml`
- `samples/properties/template.properties` ← `config/plugins.xml`

The build also writes `platform.ditaval`, a platform filter chosen by host OS.

Don't edit generated files. Hand-authored files live alongside them in `parameters/` and `extension-points/` (such as `*-details.dita` and `extension-points-by-plugin.dita`). The `ditaHomeSrc` property can point generation at a different toolkit build than the one used for rendering (CI renders with the latest release and generates content from the develop build).

**Versioning.** `resources/key-definitions.ditamap` holds the `release` (major.minor) and `maintenance-version` keys used throughout the docs; bump these on release. The `DITA_OT_VERSION` values in `.github/actions/render/action.yml` and `.github/workflows/release.yml` are updated by a PR that the release workflow opens.

**Release notes.** `release-notes/index.dita` is the stub for the upcoming release; finished releases are `release-notes/rel*.dita`. Entries are compiled from closed issues in the `Next` milestone of `dita-ot/dita-ot`; comments in the stub link to the query for each category.

**Git subrepos.** `reference/markdown` and `resources/theme` are mirrors of GitHub wiki repos managed with [`git subrepo`](https://github.com/ingydotnet/git-subrepo). Don't hand-edit their `.gitrepo` files.

**CI** (`.github/workflows`): `deploy.yml` renders `develop` into `dita-ot/website`; `preview.yml` builds Netlify previews for PRs from branches in this repository (not forks); `prettier.yml` runs `npm run check`; `release.yml` builds the website docs for a release.

## Conventions

- Prettier (with `@prettier/plugin-xml`) formats DITA/XML: 120 columns, 2-space indent, `xmlWhitespaceSensitivity: strict`. `.prettierrc.yml` sets other widths for some files.
- Keep `<!-- prettier-ignore-start -->` regions and comment markers such as `<!-- ↓ branch-filter ↓ -->` and `<!-- ↓ excerpt-version ↓ -->`; topics pull in the marked ranges as code samples.
- Each DITA file carries the license comment header `This file is part of the DITA Open Toolkit project. See the accompanying LICENSE file for applicable license.`; keep it on new files.
- Project coding guidelines and Git workflow are in the [docs wiki](https://github.com/dita-ot/docs/wiki/Coding-guidelines).

## Commits

- Identify code generated by an AI or LLM agent in the commit author or a co-author trailer. Name the specific model that prepared the commit, such as `Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>`, not just the product (`Claude`, `Codex`, `Cursor`). Use the model actually used for that commit, which may differ between commits.
- Every commit must have a [Developer Certificate of Origin](https://developercertificate.org/) (DCO) sign-off by a human who confirms that the contribution follows it. An AI or LLM agent cannot sign off a commit.
  - An agent may add the human's `Signed-off-by` trailer (`git commit -s`, using the configured Git user) only when that person has explicitly reviewed the changes in the current agent session and then instructed the agent to commit. The sign-off is the person's certification, not the agent's; an agent never signs off under its own name.
  - Without that review and instruction (for example, if the person only asked for the work to be done), commit without a sign-off or don't commit, and tell them that the sign-off is still needed.
- Put the agent's `Co-Authored-By` trailer _before_ the human's `Signed-off-by` trailer, to reflect the order of work: the agent prepares the change, then the human gives the final approval. Include `Co-Authored-By` in the commit message, so that `git commit -s` adds the sign-off after it. Check the order again after amending or rewording a commit.

  ```text
  Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
  Signed-off-by: Jane Doe <jane.doe@example.com>
  ```
