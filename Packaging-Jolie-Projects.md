# This page is outdated and will be replaced by the documentation on JPM

# Preparation

Install:
- Node.js (basic framework).
- Yarn (for package management).
- Yeoman (for archetypes/templates).

# Yeoman Template for Simple Jolie Project

```
.yarnrc: containing "--modules-folder packages"
packages.json: should contain all that npm init usually asks for
main.ol: containing service <name-of-main-service> { main { nullProcess } }
```

# Yeoman Template for Java Service

```
.yarnrc: containing "--modules-folder packages"
packages.json: should contain all that npm init usually asks for, PLUS a prepare block for calling maven and copying in lib/ the jar.
.npmignore: should ignore all the java stuff
main.ol: containing service <name-of-main-service> { init { loadLibrary@Runtime( "lib/name-of-jar.jar" )() } main { nullProcess } }
src/main/java: the usual maven stuff
pom.xml: the usual maven stuff, which also copies the artifact jars in lib/
```
