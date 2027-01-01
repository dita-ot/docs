# Sample DITA-OT plug-in with a Gradle test build

This sample is a small DITA-OT plug-in, `com.example.html5-testing`, together with a Gradle build that tests it. The
plug-in adds one transformation type, `html5-testing`: HTML5 output with a custom stylesheet.

The build uses the [`io.github.jyjeanne.dita-ot-gradle`](https://github.com/jyjeanne/dita-ot-gradle) Gradle plugin,
version 2.8.8. That Gradle plugin is maintained outside the DITA-OT project. The DITA-OT plug-in does not depend on it:
only the build does. Gradle is one way to automate the tests; other build tools or scripts can run the same steps.

The DITA-OT documentation explains this sample step by step in the topics _Testing plug-ins_, _Testing plug-ins with
Gradle_, _Testing plug-ins against several DITA-OT versions_ and _Gradle task types for DITA-OT_.

## Layout

```
com.example.html5-testing
├── plugin.xml                Plug-in configuration file
├── build_html5-testing.xml   Ant script for the transformation type
├── css
│   └── sample.css            Stylesheet copied to the output
├── test-content              Test maps and topics
│   ├── sample.ditamap
│   └── topics
├── build.gradle              Build script that installs and tests the plug-in
├── settings.gradle
├── gradle.properties
└── ci
    └── dita-ot-matrix.yml    GitHub Actions matrix across DITA-OT versions
```

Only `plugin.xml`, `build_html5-testing.xml` and `css/` go into the plug-in ZIP file. The test content and the build
files stay in the repository.

## Tasks

The task types come from the Gradle plugin. The task names are defined in `build.gradle`.

| Task             | Task type                 | What it does                                                                                 |
| ---------------- | ------------------------- | -------------------------------------------------------------------------------------------- |
| `downloadDitaOt` | `DitaOtDownloadTask`      | Downloads the DITA-OT version given by `-PditaOtVersion` (default 4.4.2)                     |
| `packagePlugin`  | `Zip` (Gradle)            | Packages the plug-in as `build/plugin/com.example.html5-testing.zip`                         |
| `installPlugin`  | `DitaOtInstallPluginTask` | Installs the ZIP file into the downloaded DITA-OT, replacing an earlier install              |
| `validateDita`   | `DitaOtValidateTask`      | Validates the test content with the downloaded DITA-OT, after the plug-in is installed       |
| `checkLinks`     | `DitaLinkCheckTask`       | Checks the links in the test content and fails the build if one is broken                    |
| `transform`      | `DitaOtTask`              | Transforms the test content with `html5-testing` into `build/output/html5-testing-<version>` |
| `dev`            | (aggregate)               | Runs all of the tasks above                                                                  |

## Running the build

Java 17 or later is required. The sample has no Gradle wrapper of its own. Run it with the wrapper at the root of the
documentation repository, which is the `docsrc` directory in a DITA-OT installation:

```
./gradlew -p samples/plugins/com.example.html5-testing dev
```

On Windows, use `gradlew.bat`. To test another DITA-OT version, add `-PditaOtVersion=<version>`, for example
`-PditaOtVersion=4.2.3`. To list the tasks, run `./gradlew -p samples/plugins/com.example.html5-testing tasks --group dita`.

To start your own plug-in project from this sample, copy this directory and add a Gradle wrapper to it, either with
`gradle wrapper` or by copying `gradlew`, `gradlew.bat` and `gradle/wrapper` from the root of the documentation
repository. Then run `./gradlew dev` in your project.

## CI matrix across DITA-OT versions

`ci/dita-ot-matrix.yml` runs `./gradlew dev` once for each DITA-OT version in its matrix (4.2.3 and 4.4.2). To use it,
copy it to `.github/workflows/` in a plug-in repository that has `build.gradle` and a Gradle wrapper at its root, and
edit the version list to match the DITA-OT versions that your plug-in supports.

The DITA-OT version is part of the output directory name, so that Gradle does not reuse the output of one version as
the result for another.

## Windows: paths with spaces

With version 2.8.8 of the Gradle plugin on Windows, `installPlugin` fails if the project path contains spaces. Move the
repository to a path without spaces, or map it to a drive letter and run the build from there:

```
subst X: "C:\path with spaces\docs"
cd /d X:\
gradlew.bat -p samples\plugins\com.example.html5-testing dev
```
