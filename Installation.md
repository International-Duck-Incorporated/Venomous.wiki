<html><body>
<!--StartFragment--><html><head></head><body><h1>Installation</h1><p>Venomous is a <strong>Meteor Client addon</strong> for Minecraft 26.2. It is not a standalone client.</p><h2>Requirements</h2>
Component | Version
-- | --
Minecraft | 26.2
Fabric Loader | 0.19.3
Meteor Client | 26.2
Java | 25

<h2>Installing Venomous</h2><h3>1. Install Fabric</h3><p>Install a Fabric Loader profile for <strong>Minecraft 26.2</strong>.</p><p>Make sure the launcher is using <strong>Java 25</strong>.</p><h3>2. Install Meteor Client</h3><p>Download and install the Meteor Client build compatible with <strong>Minecraft 26.2</strong>.</p><p>Meteor Client is required for Venomous to load.</p><h3>3. Download Venomous</h3><p>Download the latest build from the <a href="https://github.com/International-Duck-Incorporated/Venomous/releases">Venomous releases</a>.</p><p>Nightly builds may also be available when development builds are published.</p><h3>4. Place the JAR</h3><p>Move the downloaded <code>Venomous-*.jar</code> file into your Minecraft <code>mods</code> folder.</p><p>On Windows, this is normally:</p><pre><code class="language-text">%appdata%\.minecraft\mods
</code></pre><p>Do not extract the JAR.</p><h3>5. Launch Minecraft</h3><p>Start Minecraft using your Fabric 26.2 installation.</p><p>If everything is installed correctly, Venomous will load alongside Meteor Client.</p><h2>Using Venomous</h2><p>Open Meteor's module menu and search for the Venomous modules.</p><p>Venomous modules are integrated directly into Meteor's module system, so they use Meteor's normal module settings and configuration system.</p><p>Some modules intentionally use a <code>v-</code> prefix to avoid name collisions with Meteor modules.</p><h2>Building From Source</h2><p>You can build Venomous yourself from the source repository.</p><h3>Requirements</h3><ul><li><p>Java 25</p></li><li><p>Gradle</p></li><li><p>Minecraft 26.2 development environment</p></li></ul><p>The repository includes the Gradle wrapper, so a separate Gradle installation is not required.</p><h3>Windows</h3><pre><code class="language-powershell">.\gradlew.bat build
</code></pre><h3>Linux / macOS</h3><pre><code class="language-bash">./gradlew build
</code></pre><p>The compiled JAR will be placed in:</p><pre><code class="language-text">build/libs/
</code></pre><h2>Troubleshooting</h2><h3>Venomous does not appear</h3><p>Check that:</p><ul><li><p>You are running Minecraft 26.2.</p></li><li><p>Fabric Loader is installed.</p></li><li><p>Meteor Client 26.2 is installed.</p></li><li><p>Venomous is inside the correct <code>mods</code> folder.</p></li><li><p>Minecraft is running Java 25.</p></li><li><p>You are not using an incompatible Meteor or Fabric version.</p></li></ul><h3>Minecraft crashes on startup</h3><p>Check the crash log and <code>latest.log</code>.</p><p>When reporting the issue, include your Minecraft, Fabric, Meteor, Venomous, and Java versions together with the relevant log output.</p><h3>A module does not work</h3><p>Venomous is currently <strong>WIP</strong>, and individual modules may have bugs or server-specific compatibility issues.</p><p>Check the module's documentation before reporting a problem.</p></body></html><!--EndFragment-->
</body>
</html># Installation

Venomous is a **Meteor Client addon** for Minecraft 26.2. It is not a standalone client.

## Requirements

| Component     | Version    |
| ------------- | ---------- |
| Minecraft     | **26.2**   |
| Fabric Loader | **0.19.3** |
| Meteor Client | **26.2**   |
| Java          | **25**     |

## Installing Venomous

### 1. Install Fabric

Install a Fabric Loader profile for **Minecraft 26.2**.

Make sure the launcher is using **Java 25**.

### 2. Install Meteor Client

Download and install the Meteor Client build compatible with **Minecraft 26.2**.

Meteor Client is required for Venomous to load.

### 3. Download Venomous

Download the latest build from the [[Venomous releases](https://github.com/International-Duck-Incorporated/Venomous/releases)](https://github.com/International-Duck-Incorporated/Venomous/releases).

Nightly builds may also be available when development builds are published.

### 4. Place the JAR

Move the downloaded `Venomous-*.jar` file into your Minecraft `mods` folder.

On Windows, this is normally:

```text
%appdata%\.minecraft\mods
```

Do not extract the JAR.

### 5. Launch Minecraft

Start Minecraft using your Fabric 26.2 installation.

If everything is installed correctly, Venomous will load alongside Meteor Client.

## Using Venomous

Open Meteor's module menu and search for the Venomous modules.

Venomous modules are integrated directly into Meteor's module system, so they use Meteor's normal module settings and configuration system.

Some modules intentionally use a `v-` prefix to avoid name collisions with Meteor modules.

## Building From Source

You can build Venomous yourself from the source repository.

### Requirements

* Java 25
* Gradle
* Minecraft 26.2 development environment

The repository includes the Gradle wrapper, so a separate Gradle installation is not required.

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

## Troubleshooting

### Venomous does not appear

Check that:

* You are running Minecraft 26.2.
* Fabric Loader is installed.
* Meteor Client 26.2 is installed.
* Venomous is inside the correct `mods` folder.
* Minecraft is running Java 25.
* You are not using an incompatible Meteor or Fabric version.

### Minecraft crashes on startup

Check the crash log and `latest.log`.

When reporting the issue, include your Minecraft, Fabric, Meteor, Venomous, and Java versions together with the relevant log output.

### A module does not work

Venomous is currently **WIP**, and individual modules may have bugs or server-specific compatibility issues.

Check the module's documentation before reporting a problem.