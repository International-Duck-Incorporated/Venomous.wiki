# FAQ

## What is Venomous?

Venomous is an addon for **Meteor Client 26.2** that adds a large collection of additional modules.

It is not a standalone Minecraft client.

## What Minecraft version does Venomous support?

The current target is **Minecraft 26.2**.

Using another Minecraft version is not supported unless a build explicitly states otherwise.

## What Meteor Client version do I need?

Venomous currently targets **Meteor Client 26.2**.

A compatible Meteor installation is required for Venomous to load.

## What Java version is required?

Venomous is built for **Java 25**.

## Does Venomous work without Meteor?

No.

Venomous is an addon and depends on Meteor Client.

## Where do I install Venomous?

Place the Venomous `.jar` in your Minecraft `mods` folder alongside Fabric and Meteor Client.

See [[Installation]] for the complete setup.

## Why do some modules start with `v-`?

The `v-` prefix is used when a Venomous module would otherwise have the same registered name as a Meteor module.

Meteor registers modules globally, so reusing a conflicting name can replace the existing Meteor module. The prefix prevents that collision.

Not every Venomous module uses the prefix.

## Why doesn't a module work on a particular server?

Some modules depend on server behaviour, plugins, anticheat systems, packet handling, or other server-specific conditions.

A module working on one server does not guarantee that it will work the same way elsewhere.

## Are all modules stable?

No.

Venomous is currently **WIP**. Some modules are experimental and bugs or compatibility issues are expected.

## Where can I find module settings?

Module settings are available through Meteor's normal module configuration interface.

Detailed documentation is being added to the [[Module Reference]].

## Can I report bugs?

Yes.

Open an issue in the [[GitHub issue tracker](https://github.com/International-Duck-Incorporated/Venomous/issues)](https://github.com/International-Duck-Incorporated/Venomous/issues).

Include your Minecraft version, Meteor version, Venomous version or commit, Java version, operating system, relevant logs, and steps to reproduce the problem.

## Can I build Venomous myself?

Yes.

The repository includes the Gradle wrapper.

On Windows:

```powershell
.\gradlew.bat build
```

On Linux or macOS:

```bash
./gradlew build
```

The resulting JAR is placed in `build/libs/`.

## Is Venomous open source?

Yes.

The source code is available in the [[Venomous GitHub repository](https://github.com/International-Duck-Incorporated/Venomous)](https://github.com/International-Duck-Incorporated/Venomous).

## What license does Venomous use?

Venomous is licensed under the **GNU General Public License v3.0 or later**.

See the repository's [[LICENSE](https://github.com/International-Duck-Incorporated/Venomous/blob/main/LICENSE)](https://github.com/International-Duck-Incorporated/Venomous/blob/main/LICENSE) for the complete license text.

## Where can I download Venomous?

Downloads are published through the [[GitHub Releases](https://github.com/International-Duck-Incorporated/Venomous/releases)](https://github.com/International-Duck-Incorporated/Venomous/releases) page.

Development and nightly builds may also be published there.