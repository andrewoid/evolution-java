GitHub will run your Unit Tests, check the style of your code, and report test coverage.
Copy [java_gradle.yaml](git/.github/workflows/java_gradle.yaml)
and [checkstyle.xml](git/.github/workflows/checkstyle.xml) to
the `.github/workflows/` directory.
Copy [jacoco.gradle](git/.github/workflows/jacoco.gradle) to the project root,
next to `build.gradle`.

Add this line to `build.gradle`:

``` groovy
apply from: 'jacoco.gradle'
```
