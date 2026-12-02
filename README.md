# Ubuntu runtime base

**Prepare a shell-free final image for software built on Ubuntu.**

`mwaeckerlin/ubuntu-scratch` supplies the users, groups, home directories and environment variables shared by the mwaeckerlin image family. It starts from Docker's empty `scratch` image; the application, dynamic loader and required libraries come from the build stage.

It is [mwaeckerlin/scratch](https://github.com/mwaeckerlin/scratch) for software built on Ubuntu: the same users, groups and variables, with the package commands of `apt` instead of `apk`. Use it where the runtime artifacts need the glibc of Ubuntu and cannot run on Alpine's musl.

An earlier build was recorded at approximately 11kB. Image size varies between builds and architectures.

## Image authors

Use this **runtime base** for the final stage of a multi-stage build on Ubuntu. It sets `USER` to `${RUN_USER}`, so derived images inherit the unprivileged user `somebody`. It contains no shell, package manager, libraries or tools. Copy the C library, dynamic loader and every required library from the build stage with the application.

Build the application in [mwaeckerlin/ubuntu-very-base](https://github.com/mwaeckerlin/ubuntu-very-base), which provides Ubuntu and its tools for build stages.

### Build arguments

- `lang` to set language, defaults to `en_US.UTF-8`

### Environment variables

Derived images reference these variables to share the family's users and package commands. Keep their names and values consistent with the base image.

#### Runtime user

Use these variables for user name, group and home:

- `RUN_USER`: set to `somebody`
- `RUN_GROUP`: set to `somebody`
- `RUN_HOME`: set to `/home/somebody`

If you need to share data on volumes between containers, and if you therefore must have a predefined group id, then use the following:

  - `SHARED_GROUP_NAME`: set to `shared-access`
  - `SHARED_GROUP_ID`: set to `500`

The users have the ids of [mwaeckerlin/scratch](https://github.com/mwaeckerlin/scratch): `somebody` uid 100 gid 1000, `coder` uid 101 gid 1001, so a volume is shared between images of both families. The default user `ubuntu` of the Ubuntu image is removed.

#### Build helpers

Use these variables in `RUN` commands in your docker file. E.g. install package `gcc` (the GNU Compiler Collection) using: `RUN apt-get update && $PKG_INSTALL gcc`, or give the run user access to path `/target`: `RUN $ALLOW_USER /target`

  - `PKG_INSTALL`: set to `apt-get install --no-install-recommends --no-install-suggests -y`; needs the package lists of `apt-get update`
  - `PKG_REMOVE`: set to `apt-get autoremove --purge -y --allow-remove-essential`
  - `PKG_SEARCH`: set to `apt-cache search`
  - `PKG_CLEANUP1`: removes the downloaded packages, set to `apt-get clean`
  - `PKG_CLEANUP2`: removes the package manager and its keys, set to `dpkg --purge --force-remove-essential --force-depends apt ubuntu-keyring`
  - `ALLOW_USER`: give access to a path to `$RUN_USER`, set to `chown -R ${RUN_USER}:${RUN_GROUP}`
  - `ALLOW_BUILD`: give access to a path to `$BUILD_USER`, set to `chown -R ${BUILD_USER}:${BUILD_GROUP}`

Use these variables for user name, group and home at build time, use `$RUN_USER` at run time:

  - `BUILD_USER`: set to `coder`
  - `BUILD_GROUP`: set to `coder`
  - `BUILD_HOME`: set to `/home/coder`

Internally used system variables:

  - `LANG`: set to build argument `${lang}`, normally set to `en_US.UTF-8`; the image carries no locale data, so a glibc program falls back to the locale `C` unless its final stage copies `/usr/lib/locale/locale-archive` from a build stage that ran `locale-gen`
  - `PS1`: coloured shell prompt containing the user, container name, host and working directory; used by build images that add a shell

### Publication

The shared workflow of [mwaeckerlin/scratch](https://github.com/mwaeckerlin/scratch#publishing-on-docker-hub) builds, tests and publishes the image for `linux/amd64` and `linux/arm64` on every push to `master` and on a manual start. Its hourly check at minute 17 also builds when a parent image or download changes, the published image is a week old, or the tag for the `package.json` version is missing. The repository needs the secret `DOCKERHUB_TOKEN`.

## Development

```bash
npm run build
npm test
```

`npm test` does not build the image itself; it tests the image of the last `npm run build`. It runs the docs contract (every feature in [FEATURES.md](FEATURES.md) has a test in [TESTS.md](TESTS.md)), the pipeline contract (no npm script of the tests builds an image), the image contract (no shell, no busybox, no perl) and the config contract (users, groups, variables, the language build argument, and the package commands run on Ubuntu).

The architecture is described in [ARCHITECTURE.md](ARCHITECTURE.md); `npm run build:doc` renders its diagrams with PlantUML.
