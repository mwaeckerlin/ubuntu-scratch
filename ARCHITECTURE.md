# ubuntu-scratch Architecture

- **Subject:** the runtime base image `mwaeckerlin/ubuntu-scratch`, as the repository builds and publishes it
- **Audience:** developers who build an image on it, maintainers of the image family
- **Basis:** `Dockerfile`, `docker-compose.yml`, `tests/`, `.github/workflows/docker.yml`, [FEATURES.md](FEATURES.md), [README.md](README.md)
- **Date:** 2026-12-01

## 1. Introduction and Goals

`mwaeckerlin/ubuntu-scratch` is the [final stage](#final-stage) of every image of the family whose [build stage](#build-stage) runs on the [Linux distribution](#linux-distribution) with the GNU C library. It holds the users, groups and variables of `mwaeckerlin/scratch` and nothing else: no shell, no package manager, no library.

### 1.1 Requirements Overview

An image author copies the application, GNU C library, dynamic loader and required libraries into this unprivileged, [headless](#headless) runtime base. [FEATURES.md](FEATURES.md) lists the supported behaviour.

![User story](ubuntu-scratch-user-story.svg)

<details>
<summary>PlantUML source</summary>

```plantuml
@startuml ubuntu-scratch-user-story
hide empty description
state "Build stage written" as build : FROM mwaeckerlin/ubuntu-very-base,\nprogram built
state "Runtime files collected" as collect : program, C library, loader,\nlibraries, chown with $ALLOW_USER
state "Final stage written" as final : FROM mwaeckerlin/ubuntu-scratch,\nCOPY --from=build
state "Image built" as image : ONBUILD sets LANG\nfrom the argument lang
state "Container runs" as run : as somebody, no shell
[*] --> build
build --> collect
collect --> final
final --> image : docker compose build
image --> run : docker run
run --> [*]
@enduml
```

</details>

| Feature | Requirement |
| --- | --- |
| F1 | `somebody` (100:1000) and `coder` (101:1001) exist with their homes and `/usr/sbin/nologin`; the image runs as `somebody`; the user `ubuntu` is gone. |
| F2 | The group `shared-access` with id 500 contains `somebody`. |
| F3 | `RUN_*`, `BUILD_*`, `SHARED_GROUP_*`, `PKG_*`, `ALLOW_USER` and `ALLOW_BUILD` are set, with the package commands of `apt`. |
| F4 | `LANG` defaults to `en_US.UTF-8`; a derived image sets another one with the build argument `lang`. |
| F5 | `PS1` shows the container name from `CONTAINERNAME`. |
| F6 | No shell, no busybox, no scripting language. |
| F7 | The image is published for amd64 and arm64. |

### 1.2 Quality Goals

| Priority | Goal | Measure |
| --- | --- | --- |
| 1 | Security | The base image sets `USER somebody` and contains no shell, interpreter or package manager. |
| 2 | Compatibility with `mwaeckerlin/scratch` | The same users, ids, shell and variables, so volumes are shared between images of both families. |
| 3 | Minimal size | About 11kB; everything else comes from the [build stage](#build-stage) of the derived image. |

### 1.3 Stakeholders

| Role | Expectation |
| --- | --- |
| Developer of a derived image | Variables in place of written-out users, groups and package commands; a [final stage](#final-stage) that starts non-root. |
| Operator of a derived image | Files on a volume keep their owner across images of both families. |
| Maintainer | One build, one test run and one publication for both architectures. |

## 2. Architecture Constraints

| Constraint | Source |
| --- | --- |
| The image is a runtime base and never a [build stage](#build-stage); the build-only counterpart is `mwaeckerlin/ubuntu-very-base`. | README, "Image authors" |
| The ids and the shell of the users are those of `mwaeckerlin/scratch`. | `Dockerfile`, README |
| The users come from the tools of the [Linux distribution](#linux-distribution) in a stage of their own, because the image itself has none. | `Dockerfile` |
| The build runs through `npm run build`, which calls `docker compose build`. | `package.json` |
| The workflow runs on `master` only. | `.github/workflows/docker.yml` |

## 3. Context and Scope

### 3.1 Business Context

![Business context](ubuntu-scratch-context.svg)

<details>
<summary>PlantUML source</summary>

```plantuml
@startuml ubuntu-scratch-context
skinparam componentStyle rectangle
actor "Developer of a derived image" as dev
rectangle "mwaeckerlin" {
  component "mwaeckerlin/ubuntu-scratch" as img
  component "mwaeckerlin/ubuntu-very-base" as vb
}
component "[[#linux-distribution Linux distribution]]" as dist
component "[[#image-registry Image registry]]" as reg
dist --> img : user tools at build time
img --> vb : users, groups, variables
img --> reg : published
dev --> reg : FROM mwaeckerlin/ubuntu-scratch
@enduml
```

</details>

| Partner | Exchange |
| --- | --- |
| [Linux distribution](#linux-distribution) | The image `ubuntu` supplies `groupadd`, `useradd`, `usermod` and `userdel` to the stage `user`; nothing of it reaches the image except `/etc/passwd`, `/etc/group` and the two homes. |
| `mwaeckerlin/ubuntu-very-base` | Copies `/etc/passwd`, `/etc/group` and the home of `somebody` from this image, so its [build stages](#build-stage) know the same users. |
| [Image registry](#image-registry) | Receives the published image; a derived image names it in `FROM`. |
| Developer of a derived image | Uses the variables in `RUN` lines and the [final stage](#final-stage). |

### 3.2 Technical Context

| Interface | Detail |
| --- | --- |
| Build argument | `lang`, default `en_US.UTF-8`, read by `ONBUILD ARG lang` in a derived image |
| Environment | `CONTAINERNAME`, `RUN_USER`, `RUN_GROUP`, `RUN_HOME`, `BUILD_USER`, `BUILD_GROUP`, `BUILD_HOME`, `LANG`, `SHARED_GROUP_NAME`, `SHARED_GROUP_ID`, `PS1`, `PKG_INSTALL`, `PKG_REMOVE`, `PKG_SEARCH`, `PKG_CLEANUP1`, `PKG_CLEANUP2`, `ALLOW_USER`, `ALLOW_BUILD` |
| User | `USER somebody` |
| Files | `/etc/passwd`, `/etc/group`, `/home/somebody`, `/home/coder` |

## 4. Solution Strategy

| Decision | Reason | Feature |
| --- | --- | --- |
| The variables stand in a stage `environment` on `scratch`, shared by the stage that creates the users and by the image. | The commands of the stage `user` and the image read the same names and values. | F3 |
| The users are created with the tools of the [Linux distribution](#linux-distribution), and only their files are copied into the image. | The image has no tool, and the files are what a program reads. | F1, F6 |
| `useradd` gets `--uid 100` and `--uid 101` and `--shell /usr/sbin/nologin`. | `useradd` would choose 999 and 998 and `/bin/sh`, and the ids of `mwaeckerlin/scratch` would differ. | F1 |
| `ONBUILD ARG lang` and `ONBUILD ENV LANG=${lang:-${LANG}}` | A derived image sets the language with a build argument and keeps the default without one. | F4 |

## 5. Building Block View

### 5.1 Stages

![Stages](ubuntu-scratch-blocks.svg)

<details>
<summary>PlantUML source</summary>

```plantuml
@startuml ubuntu-scratch-blocks
skinparam componentStyle rectangle
rectangle "mwaeckerlin" {
  rectangle "mwaeckerlin/ubuntu-scratch" {
    component "stage ubuntu\nFROM ubuntu" as ubuntu
    component "stage environment\nFROM scratch" as env
    component "stage user" as user
    component "stage production" as prod
  }
}
env --> user : FROM
ubuntu --> user : COPY --from=ubuntu / /
env --> prod : FROM
user --> prod : passwd, group, homes
@enduml
```

</details>

| Building block | Responsibility |
| --- | --- |
| Stage `ubuntu` | The image `ubuntu` of the [Linux distribution](#linux-distribution) as a source of tools. |
| Stage `environment` | `FROM scratch` with every variable of 3.2. |
| Stage `user` | Copies the stage `ubuntu` over `environment`, removes the user and group `ubuntu`, creates the group `shared-access` with id 500, `somebody` with uid 100 in the group `somebody` and in `shared-access`, and `coder` with uid 101 in the group `coder`, both with a home and `/usr/sbin/nologin`. |
| Stage `production` | The image: `environment` plus `/etc/passwd`, `/etc/group`, `/home/somebody` owned by `somebody`, `/home/coder` owned by `coder`, `USER somebody` and the `ONBUILD` lines. |

### 5.2 Variables

`PKG_INSTALL`, `PKG_REMOVE`, `PKG_SEARCH`, `PKG_CLEANUP1` and `PKG_CLEANUP2` hold the commands of `apt` and `dpkg` as text; they run in a [build stage](#build-stage) on the [Linux distribution](#linux-distribution), never in this image. `ALLOW_USER` is `chown -R somebody:somebody`, `ALLOW_BUILD` is `chown -R coder:coder`. `PS1` shows user, `CONTAINERNAME` and host name in colour.

## 6. Runtime View

### 6.1 Build of a Derived Image

![Build of a derived image](ubuntu-scratch-derived-build.svg)

<details>
<summary>PlantUML source</summary>

```plantuml
@startuml ubuntu-scratch-derived-build
participant "Developer" as dev
participant "[[#container-engine Container engine]]" as eng
participant "build stage\nmwaeckerlin/ubuntu-very-base" as build
participant "final stage\nmwaeckerlin/ubuntu-scratch" as final
dev -> eng : docker compose build
eng -> build : RUN $PKG_INSTALL …, build the program
eng -> final : ONBUILD ARG lang, ENV LANG
eng -> final : COPY --from=build program and libraries
final --> dev : image, USER somebody
@enduml
```

</details>

### 6.2 Start of a Derived Container

The [container engine](#container-engine) starts the program of the derived image as `somebody` with the environment of 3.2. A process in the container finds no `/bin/sh`, no `/bin/bash`, no `/bin/busybox` and no `/usr/bin/perl`. `LANG` names a locale whose data the image does not carry; a program built on the GNU C library falls back to the locale `C` unless the derived image copies `/usr/lib/locale/locale-archive` from a [build stage](#build-stage) that ran `locale-gen`.

## 7. Deployment View

Architecture tags include the GitHub run ID: `latest-run<run-id>-amd64` and `latest-run<run-id>-arm64`. Other image variants use the same pattern. These staging tags remain in the registry after publication; the published runtime tags keep their existing names.

![Build and publication](ubuntu-scratch-publish.svg)

<details>
<summary>PlantUML source</summary>

```plantuml
@startuml ubuntu-scratch-publish
left to right direction
node "CI service" [[#ci-service]] {
  node "runner amd64" as amd
  node "runner arm64" as arm
  node "job deploy" as deploy
}
node "[[#image-registry Image registry]]" as reg
amd --> reg : push latest-run<run-id>-amd64
arm --> reg : push latest-run<run-id>-arm64
deploy --> reg : join into all tags
@enduml
```

</details>

`.github/workflows/docker.yml` calls the shared workflow `mwaeckerlin/scratch/.github/workflows/docker-image.yml@master` on pushes to `master`, every hour at minute 17 and on a manual start. The hourly run builds for changed sources, a missing version tag or an image at least seven days old. Each native architecture runner builds, tests and pushes the image; the `deploy` job joins both under `latest`, `<YYYYMMDD>`, `<version>` and `<version>-<YYYYMMDD>`. The version comes from `package.json`, and publication uses the secret `DOCKERHUB_TOKEN`.

## 8. Cross-cutting Concepts

### 8.1 Security

The image switches to `somebody`, so every derived image starts unprivileged unless it changes `USER`. Neither user has a login shell. The image is [headless](#headless), which `tests/image-contract.sh` measures from outside by starting each interpreter as the entry point.

### 8.2 Shared Volumes

`somebody` 100:1000 and `coder` 101:1001 match `mwaeckerlin/scratch`; the group `shared-access` with id 500 lets containers of different images write to one volume.

### 8.3 Tests

`npm test` runs `tests/docs-contract.sh` (every feature has a test), `tests/image-contract.sh` (no `sh`, `bash`, `busybox`, `perl`) and `tests/config-contract.sh`. The config contract reads the environment and the user with `docker image inspect`, copies `/etc/passwd`, `/etc/group` and `/home` out of a created container that never starts, builds a child with `--build-arg lang=de_CH.UTF-8`, and runs the package commands in a build on `ubuntu`: search, install, remove, the two cleanups, and no `apt-get` afterwards.

## 9. Architecture Decisions

| Decision | Alternatives | Reason |
| --- | --- | --- |
| Base on `scratch` with copied account files | `FROM ubuntu` with packages removed | Nothing of the distribution reaches the image but the account files. |
| Fixed uids 100 and 101 | Ids `useradd` chooses | The ids of `mwaeckerlin/scratch`, so both families share volumes. |
| Package commands of `apt` as variables | Commands written out in every Dockerfile | A Dockerfile of the family reads the same variable names on both distributions. |

## 10. Quality Requirements

### 10.1 Quality Scenarios

| Scenario | Expected result | Test |
| --- | --- | --- |
| A shell is started as entry point. | The start fails, for `sh`, `bash`, `busybox` and `perl`. | `tests/image-contract.sh` |
| The image is inspected. | `User` is `somebody`; every variable has its documented value. | `tests/config-contract.sh` › runs_as_somebody, env_* |
| The account files are read. | `somebody:x:100:1000:` and `coder:x:101:1001:` with `/usr/sbin/nologin`, no `ubuntu`, `shared-access:x:500` with `somebody`. | `tests/config-contract.sh` › ids_*, no_user_ubuntu, shared_group_500_with_somebody |
| A child is built with `lang=de_CH.UTF-8`. | Its `LANG` is `de_CH.UTF-8`. | `tests/config-contract.sh` › child_lang_build_arg |

[TESTS.md](TESTS.md) lists every test with its feature.

## 11. Risks and Technical Debt

| Risk | Consequence | State |
| --- | --- | --- |
| The image carries no locale data. | A program of a derived image runs in the locale `C` unless its [final stage](#final-stage) copies `locale-archive`. | Documented in the README. |
| A derived image misses a library of its program. | The program does not start; the image has no tool to look for the cause. | The README asks the derived image to copy the C library, the loader and every library. |

## 12. Glossary

### 12.1 Terms

| Term | Definition |
| --- | --- |
| <a id="build-stage"></a>Build stage | A stage of a multi-stage `Dockerfile` that compiles or installs and is not shipped. |
| <a id="final-stage"></a>Final stage | The last stage of a multi-stage `Dockerfile`, the one the image consists of. |
| <a id="headless"></a>Headless | Without a shell, busybox or scripting language in the image. |

### 12.2 Logical Designations

<table>
<tr><th>Logical designation</th><th>Description</th><th>Company in the UK</th><th>Company in Switzerland</th></tr>
<tr><td><a id="linux-distribution"></a>Linux distribution</td><td>The image <code>ubuntu</code> with the GNU C library and the user tools; Ubuntu</td><td colspan="2">Canonical Ltd.</td></tr>
<tr><td><a id="container-engine"></a>Container engine</td><td>Builds the image and starts derived containers; Docker Engine with BuildKit</td><td colspan="2">Docker, Inc.</td></tr>
<tr><td><a id="image-registry"></a>Image registry</td><td>Receives the published image and serves it to <code>FROM</code>; Docker Hub</td><td colspan="2">Docker, Inc.</td></tr>
<tr><td><a id="ci-service"></a>CI service</td><td>Runs the workflow on native amd64 and arm64 runners; GitHub Actions</td><td colspan="2">GitHub, Inc.</td></tr>
</table>
