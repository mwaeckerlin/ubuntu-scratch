- 2026-12-01 **1.0.9**
    - `npm test` tests the image of the build and no longer builds it once more; the second build resolved the parent images again, and when one had been published in between, the pipeline built the whole image a second time

- 2026-12-01 **1.0.8**
    - Publication diagrams show the run-specific architecture tags and explain that these staging tags remain in the registry. Runtime tags keep their existing names.

- 2026-12-01 **1.0.7**
    - A push never cancels a run that a person started by hand

- 2026-12-01 **1.0.6**
    - A push cancels the running pipeline of an earlier commit of the same branch

- 2026-12-01 **1.0.5**
    - Publication documentation includes the rebuild triggered by a missing version tag.

- 2026-12-01 **1.0.4**
    - Documentation explains the empty runtime base, required libraries, shared users and build helpers

- 2026-11-30 **1.0.3**
    - The architecture of the image is documented in `ARCHITECTURE.md`, with diagrams
    - The README names the build times the workflow runs: every push, a manual start, and the hourly check

- 2026-09-26 **1.0.2**
    - The build and publication run with read rights only, like every other image of the family

- 2026-09-26 **1.0.1**
    - The automatic build and publication on Docker Hub starts; before, GitHub refused to start it

- 2026-09-26 **1.0.0**
    - Runtime base without shell and tools, like `mwaeckerlin/scratch`, with the users, groups and variables of an Ubuntu system, so that files built on Ubuntu run in a headless final stage
    - The image is published for amd64 and arm64 under one tag, built and published automatically on every change and every week
