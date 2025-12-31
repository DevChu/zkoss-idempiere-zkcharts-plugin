# Building the iDempiere ZK Charts Components Example Plugin
By default, iDempiere uses ZK CE as its UI framework. To use ZK Charts, an additional ZK Charts plugin is required. This document provides a step-by-step guide on how to build the `org.idempiere.zkcharts.example` plugin from the `zkoss-idempiere-zkcharts-plugin` repository.

For general iDempiere plugin development guidelines, refer to the [iDempiere Wiki](https://wiki.idempiere.org/en/Developing_Plug-Ins_-_Get_your_Plug-In_running).

## Introduction

This repository demonstrates how to create an iDempiere plugin that uses ZK Charts components.

We assume readers:
- Know the iDempiere basics
- Know the ZK framework basics

With this project you can:
- Build a ZK plugin with ZK Charts components and install it into iDempiere
- Follow the example project to create your own plugin with ZK Charts components

Building iDempiere plugins requires having the iDempiere core libraries available as a local p2 repository. This guide will walk you through the process of setting up the necessary dependencies and building the plugin.

## Prerequisites

Before you begin, ensure you have the following tools installed:

-   **Git:** For cloning the iDempiere repository.
-   **Maven:** For building the projects.
-   **Java Development Kit (JDK):** Version 17 or higher.
-   **iDempiere Runtime**: An active instance (e.g., [Official Docker Image](https://hub.docker.com/r/idempiereofficial/idempiere)).

## Step-by-step Guide

### 1. Clone iDempiere Core

The first step is to clone the main iDempiere project, which provides the core libraries needed to build the plugins.

```bash
# Clone version 12 of the iDempiere project
git clone --branch release-12 https://github.com/idempiere/idempiere.git idempiere
```

This will create a directory named `idempiere` containing the iDempiere source code.

### 2. Build iDempiere Core

This creates a local p2 repository at `idempiere/org.idempiere.p2/target/repository`.

```bash
cd idempiere
mvn clean install
```

### 3. Point the examples to your absolute core paths

The target platform files contain variable references that must be converted to absolute paths.

Edit these two files in a text editor:
- `idempiere/org.idempiere.p2.targetplatform/org.idempiere.p2.targetplatform.target`
- `idempiere/org.idempiere.p2.targetplatform/org.idempiere.p2.targetplatform.mirror.target`

Find the line containing:
```
${project_loc:org.idempiere.p2.targetplatform}
```

Replace it with the full absolute path to your directory, for example:
```
/Users/yourname/parent-folder/idempiere/org.idempiere.p2.targetplatform
```

### 4. Clone this Repository

Clone this repository into the same parent folder as iDempiere Core so both directories are siblings:

```bash
git clone https://github.com/DevChu/zkoss-idempiere-zkcharts-plugin.git
```

Your directory structure should look like:
```
parent-folder/
├── idempiere/
└── zkoss-idempiere-zkcharts-plugin/
```

### 5. Add a ZK Charts fragment

Since we want the web UI to load ZK Charts widgets (e.g., from zkex and zkmax), use the fragment project `org.idempiere.zkcharts.fragment`:

1) Build the fragment:
```bash
cd zkoss-idempiere-zkcharts-plugin/org.idempiere.zkcharts.fragment
mvn clean -U -DskipTests -am verify
```
   This runs the dependency-copy step and produces `org.idempiere.zkcharts.fragment/target/org.idempiere.zkcharts.fragment-<version>.jar`.
2) Install the fragment into your OSGi runtime (for example via Felix Web Console, or by placing the jar in the plugins directory) and restart the server so the host bundle (`org.adempiere.ui.zk`) resolves with the fragment on its classpath.
3) Confirm the fragment is active; the ZK Charts widgets (defined in the embedded `zkcharts` lang-addons) should render without “widget class required” errors.

#### What is in `org.idempiere.zkcharts.fragment`?

- Purpose: OSGi fragment that attaches both ZK Charts jars to `org.adempiere.ui.zk`, exposing lang-addons, widgets, and resources from zkcharts for supporting components.
- Key files:
  - `META-INF/MANIFEST.MF`: `Fragment-Host: org.adempiere.ui.zk`, `Bundle-ClassPath: ., lib/zkcharts.jar`.
  - `build.properties`: includes `META-INF/`, `lib/zkcharts.jar` so they are packaged inside the fragment.
  - `pom.xml`: eclipse-plugin packaging; EE eval repository; dependency-copy execution to fetch `zkcharts` into `lib/` (version-stripped).
  - `lib/zkcharts.jar`: ZK Charts binaries with `metainfo/zk/lang-addon.xml` and widget resources.
  - `target/`: built outputs (`org.idempiere.zkcharts.fragment-<version>.jar`, generated manifest, p2 metadata).
 
License Note: 
ZK Charts is commercially licensed. This project uses the Evaluation Repository, which allows you to try ZK Charts at no cost. When you are ready to use ZK Charts in production, please obtain a valid license from ZK Framework and switch to the official ZK Charts repository to access the licensed ZKCharts components.

### 6. Use ZK ZK Charts components in your own plugin (e.g., `org.idempiere.zkcharts.example`)
 
1) Ensure the ZK Charts fragment (`org.idempiere.zkcharts.fragment`) is installed and active in the runtime; restart the server so `org.adempiere.ui.zk` resolves with the fragment on its classpath.
2) If your build cannot see the zkcharts jar, add a dependency-copy step similar to the fragment (pulling the zkcharts jar into `lib/`) or add the ZKCharts bundle to your target platform so Tycho can resolve it.
3) In ZUL, once the fragment is active, you can directly use ZK Charts components (e.g., `<charts .../>`) because the lang-addon from the fragment registers them. See `org.idempiere.zkcharts.example/src/web/sample.zul` for an example using ZK Charts widgets.
4) Build your plugin.
```bash
cd zkoss-idempiere-zkcharts-plugin/org.idempiere.zkcharts.example
mvn clean verify
```
Artifacts are written to `target/`.

### 7. Deploy it to iDempiere

1) Startup iDempiere Runtime.
2) In the Apache Felix Web Console (eg. `https://localhost:8443/osgi/system/console/`), open the **Bundles** page and use **Install/Start** to deploy the plugin and fragment.
3) Restart iDempiere Runtime to reload the fragment.
4) In **Bundles**, confirm both bundles are **Active** (not only **Resolved**).
5) Login via the SuperUser account.
6) Type "ZK Charts" in the left-top textbox and click "ZK Charts Example" to open the plugin.
7) See the ZK Charts component.

---

## Appendix: Why Fragment is Needed

### The Technical Reason

| Constraint | Explanation |
|------------|-------------|
| **OSGi classloaders** | Each OSGi bundle has its own classloader - bundles are isolated |
| **ZK's lang-addon.xml** | ZK discovers components via `metainfo/zk/lang-addon.xml` using the **host bundle's classloader** |
| **Fragment behavior** | A fragment shares the **same classloader** as its host bundle |

**Result**: To make `org.adempiere.ui.zk` "see" the ZK Charts widgets (`zkcharts.jar`), those JARs must be on its classloader. A **fragment** is the only OSGi-compliant way to inject resources into another bundle's classloader without modifying the host.

### Architecture Flow

```
ZK Charts widgets need to be discovered by ZK's classloader
    ↓
ZK runs inside org.adempiere.ui.zk bundle
    ↓
OSGi bundles have isolated classloaders
    ↓
Only a FRAGMENT can share the host's classloader
    ↓
Therefore: Fragment is required
```

### References

- [OSGi vogella blog](https://vogella.com/blog/osgi-bundles-fragments-dependencies/) - "A fragment is loaded in the same classloader as the host"
- [bnd Fragment-Host docs](https://bnd.bndtools.org/heads/fragment_host.html) - "A fragment is a bundle that is attached to a host bundle"
- [iDempiere Wiki - Make ZK WebApp OSGi](https://wiki.idempiere.org/en/Make_Zk_WebApp_OSGi) - iDempiere OSGi architecture
