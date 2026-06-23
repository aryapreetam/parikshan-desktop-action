# Parikshan Desktop E2E Action

A GitHub Action that installs headless display dependencies and runs Parikshan Desktop E2E tests in a virtual framebuffer (`xvfb`).

This action runs your desktop application E2E tests on Linux runners without requiring a physical monitor or graphical window server. On macOS and Windows runners, it executes the command directly without modifications.

## Capabilities

* Installs virtual framebuffer dependencies (`xvfb` and `libgbm1`) on Linux runners.
* Runs your test command wrapped in `xvfb-run` on Linux.
* Runs your test command directly on macOS and Windows runners.
* Supports custom Gradle working directories.

## Setup

Before using this action, make sure your workflow checks out the repository, sets up Java, and configures Gradle.

```yaml
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '21'
      - uses: gradle/actions/setup-gradle@v3
```

## Usage

Specify the Gradle command to execute via the `command` input.

```yaml
      - name: Run Desktop E2E
        uses: aryapreetam/parikshan-desktop-action@v1
        with:
          command: './gradlew :composeApp:e2eDesktopTest --tests "sample.app.SelectorScenarios.testTaskList"'
```

### Configuration Options

| Input | Description | Default | Required |
|---|---|---|---|
| `command` | The Gradle test task command to run. | *None* | **Yes** |
| `working-directory` | Path to the directory containing `gradlew`. | `.` | No |

## Links

* [Parikshan Main Repository](https://github.com/aryapreetam/parikshan)
* [Parikshan Website](https://aryapreetam.github.io/parikshan)
