<html><body>
<!--StartFragment--><html><head></head><body><h1>Development</h1><p>Venomous is an open-source <strong>Fabric mod project</strong> that integrates directly with <strong>Meteor Client</strong>.</p><p>The project uses Gradle with Kotlin DSL and targets Minecraft 26.2.</p><h2>Development Environment</h2>
Component | Version
-- | --
Java | 25
Minecraft | 26.2
Fabric Loader | 0.19.3
Meteor Client | 26.2-SNAPSHOT
Gradle | 9.6.1

<h2>License</h2><p>Venomous is licensed under the <strong>GNU General Public License v3.0 or later</strong>.</p><p>See the repository <a href="https://github.com/International-Duck-Incorporated/Venomous/blob/main/LICENSE">LICENSE</a> for the full license.</p></body></html><!--EndFragment-->
</body>
</html># Development

Venomous is an open-source **Fabric mod project** that integrates directly with **Meteor Client**.

The project uses Gradle with Kotlin DSL and targets Minecraft 26.2.

## Development Environment

| Component     | Version           |
| ------------- | ----------------- |
| Java          | **25**            |
| Minecraft     | **26.2**          |
| Fabric Loader | **0.19.3**        |
| Meteor Client | **26.2-SNAPSHOT** |
| Gradle        | **9.6.1**         |

The repository includes the Gradle wrapper, so a separate Gradle installation is not required.

## Project Structure

```text
src/
├── main/
│   ├── java/
│   │   └── net/venomous/meteoraddon/
│   │       ├── mixin/
│   │       ├── modules/
│   │       │   ├── combat/
│   │       │   ├── detection/
│   │       │   ├── esp/
│   │       │   ├── exploit/
│   │       │   ├── fun/
│   │       │   ├── misc/
│   │       │   ├── movement/
│   │       │   ├── network/
│   │       │   ├── player/
│   │       │   ├── render/
│   │       │   ├── utility/
│   │       │   └── world/
│   │       └── utils/
│   └── resources/
└── test/
```

`ModuleRegistry.java` is responsible for registering Venomous modules with Meteor.

## Building

Clone the repository and run the Gradle wrapper from the project root.

### Windows

```powershell
.\gradlew.bat build
```

### Linux / macOS

```bash
./gradlew build
```

The compiled JAR will be placed in:

```text
build/libs/
```

## Testing

Venomous includes automated JUnit tests covering areas such as:

* Module registration
* Module structure
* Compatibility utilities
* Rotation and placement behaviour
* AntiVanish logic
* Anticheat-related logic
* Movement mathematics
* Mixin configuration
* Build scripts
* Metadata and licensing

Run the test suite with:

```powershell
.\gradlew.bat test
```

or:

```bash
./gradlew test
```

## Continuous Integration

GitHub Actions is used to build and test the project automatically.

Changes should pass the CI checks before being merged.

## Adding a Module

Modules are organized by category under:

```text
src/main/java/net/venomous/meteoraddon/modules/
```

Create the module in the appropriate category, then register it in:

```text
ModuleRegistry.java
```

The project contains tests that validate the registered module set against the source tree, helping detect modules that have been added but not registered.

## Module Names

Meteor registers modules globally.

A Venomous module must therefore not reuse a conflicting Meteor module name. Modules that genuinely collide with Meteor use a `v-` prefix.

Do not add the prefix automatically. Check for an actual name collision first.

## Rotation and Packet Timing

Modules that perform an interaction while using Meteor's rotation system need to account for packet ordering.

Actions performed from the callback of `Rotations.rotate(...)` can execute during the movement packet `Post` phase. Venomous therefore provides the `PreRotate` utility for modules that need the action to occur during the appropriate `Pre` phase.

This is particularly important for placement-related modules.

## Code Style

Keep changes focused and consistent with the existing project structure.

Prefer:

* Readable code
* Small, focused changes
* Existing Meteor and Fabric APIs where appropriate
* Tests for regressions and non-trivial behaviour
* Clear commit messages

Avoid committing generated files, IDE-specific files, or unrelated changes.

## Pull Requests

When submitting a pull request:

1. Explain what changed.
2. Explain why it changed.
3. Include relevant tests.
4. Mention compatibility considerations.
5. Include reproduction steps when fixing a bug.

Pull requests should target the appropriate development branch and should not contain unrelated changes.

## Reporting Development Bugs

For bugs involving module behaviour, include:

* Minecraft version
* Meteor version
* Venomous version or commit
* Java version
* Module configuration
* Steps to reproduce
* Relevant logs or crash output

## Useful Files

| File                        | Purpose                                      |
| --------------------------- | -------------------------------------------- |
| `build.gradle.kts`          | Gradle build configuration                   |
| `gradle/libs.versions.toml` | Project dependency and version definitions   |
| `settings.gradle.kts`       | Gradle project configuration                 |
| `ModuleRegistry.java`       | Module registration                          |
| `fabric.mod.json`           | Fabric metadata                              |
| `venomous.mixins.json`      | Mixin configuration                          |
| `src/test/`                 | Automated tests                              |
| `DEV_NOTES.md`              | Development notes and implementation history |

## License

Venomous is licensed under the **GNU General Public License v3.0 or later**.

See the repository [[LICENSE](https://github.com/International-Duck-Incorporated/Venomous/blob/main/LICENSE)](https://github.com/International-Duck-Incorporated/Venomous/blob/main/LICENSE) for the full license.