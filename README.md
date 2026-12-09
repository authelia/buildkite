[logo]: https://www.authelia.com/images/branding/title.png "Authelia"
[![alt text][logo]](https://www.authelia.com/)

# authelia/buildkite
[![Docker Pulls](https://img.shields.io/docker/pulls/authelia/buildkite.svg)](https://hub.docker.com/r/authelia/buildkite/) [![Docker Stars](https://img.shields.io/docker/stars/authelia/buildkite.svg)](https://hub.docker.com/r/authelia/buildkite/)

The [buildkite agent](https://buildkite.com/docs/agent/v3) is a small, reliable and cross-platform build runner that makes it easy to run automated builds on your own infrastructure. Its main responsibilities are polling buildkite.com for work, running build jobs, reporting back the status code and output log of the job, and uploading the job's artifacts.

This custom image is based on the `docker:dind` to provide docker-in-docker alongside Buildkite to support the automated integration test cases run for Authelia's CI process.
The image will be re-built if any updates are made to the base `docker:dind` image.

This image shamelessly utilises the fine work by the team over at [LinuxServer.io](https://www.linuxserver.io/), credits to their [alpine baseimage](https://github.com/linuxserver/docker-baseimage-alpine/).

## Usage

Here are some example snippets to help you get started creating a container.

An example `docker-compose.yml` has also been provided in the repo which includes three nodes and a local registry cache.

### docker

```
docker create \
  --name=buildkite1 \
  -e AGENT_CONTAINER=buildkite1 \
  -e BUILDKITE_AGENT_NAME=named-node-1 \
  -e BUILDKITE_AGENT_TOKEN=tokenhere \
  -e BUILDKITE_AGENT_TAGS=tags=here,moretags=here \
  -e BUILDKITE_AGENT_PRIORITY=priorityhere \
  -e DOCKERD_ENABLED=false \
  -e DOCKER_GID=971 \
  -e DOCKER_HOST=unix:///var/run/docker.sock \
  -e SUITE_SLOT=1 \
  -e SUITE_TMP=/buildkite/tmp/1 \
  -e PUID=1000 \
  -e PGID=1000 \
  -e TZ=Australia/Melbourne \
  -v /buildkite/.cache:/buildkite/.cache \
  -v /buildkite/.git-credentials:/buildkite/.git-credentials \
  -v /buildkite/.gitconfig:/buildkite/.gitconfig \
  -v /buildkite/.gnupg:/buildkite/.gnupg \
  -v /buildkite/.go:/buildkite/.go \
  -v /buildkite/.local/share/pnpm/store:/buildkite/.local/share/pnpm/store \
  -v /buildkite/.sign:/buildkite/.sign \
  -v /buildkite/.ssh:/buildkite/.ssh \
  -v /buildkite/.tools:/buildkite/.tools \
  -v /buildkite/builds:/buildkite/builds \
  -v /buildkite/hooks:/buildkite/hooks \
  -v /buildkite/tmp/1:/buildkite/tmp/1 \
  -v /buildkite/tmp/1:/tmp \
  -v /var/run/docker.sock:/var/run/docker.sock \
  --group-add 971 \
  --restart unless-stopped \
  --privileged \
  authelia/buildkite
```
### docker-compose

Compatible with docker-compose v2 schemas.

```
---
version: "2.1"
services:
  buildkite1:
    image: authelia/buildkite
    container_name: buildkite1
    privileged: true
    group_add:
      - "971"
    volumes:
      - /buildkite/.cache:/buildkite/.cache
      - /buildkite/.git-credentials:/buildkite/.git-credentials
      - /buildkite/.gitconfig:/buildkite/.gitconfig
      - /buildkite/.gnupg:/buildkite/.gnupg
      - /buildkite/.go:/buildkite/.go
      - /buildkite/.local/share/pnpm/store:/buildkite/.local/share/pnpm/store
      - /buildkite/.sign:/buildkite/.sign
      - /buildkite/.ssh:/buildkite/.ssh
      - /buildkite/.tools:/buildkite/.tools
      - /buildkite/builds:/buildkite/builds
      - /buildkite/hooks:/buildkite/hooks
      - /buildkite/tmp/1:/buildkite/tmp/1
      - /buildkite/tmp/1:/tmp
      - /var/run/docker.sock:/var/run/docker.sock
    restart: unless-stopped
    environment:
      - AGENT_CONTAINER=buildkite1
      - BUILDKITE_AGENT_NAME=named-node-1
      - BUILDKITE_AGENT_TOKEN=tokenhere
      - BUILDKITE_AGENT_TAGS=tags=here,moretags=here
      - BUILDKITE_AGENT_PRIORITY=priorityhere
      - DOCKERD_ENABLED=false
      - DOCKER_GID=971
      - DOCKER_HOST=unix:///var/run/docker.sock
      - SUITE_SLOT=1
      - SUITE_TMP=/buildkite/tmp/1
      - PUID=1000
      - PGID=1000
      - TZ=Australia/Melbourne
```

The bind mount sources are resolved by whichever daemon creates the container, so when the agent runs against the host daemon every path under `/buildkite` has to be identical on the host and inside the container.

## Parameters

Container images are configured using parameters passed at runtime (such as those above). These parameters are separated by a colon and indicate `<external>:<internal>` respectively. For example, `-p 8080:80` would expose port `80` from inside the container to be accessible from the host's IP on port `8080` outside the container.

|                     Parameter                     | Function                                                                                                                                                                                                                                                         |
|:-------------------------------------------------:|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|          `-e AGENT_CONTAINER=buildkite1`          | name of this agent container, consumed by the Authelia suites                                                                                                                                                                                                    |
|      `-e BUILDKITE_AGENT_NAME=named-node-1`       | [agent name](https://buildkite.com/docs/agent/v3/configuration) for buildkite agent on specified node                                                                                                                                                            |
|       `-e BUILDKITE_AGENT_TOKEN=tokenhere`        | [agent token](https://buildkite.com/docs/agent/v3/tokens) for specified pipeline                                                                                                                                                                                 |
| `-e BUILDKITE_AGENT_TAGS=tags=here,moretags=here` | [agent tags](https://buildkite.com/docs/agent/v3/cli-start#setting-tags) on specified node, tag=value comma separated                                                                                                                                            |
|          `-e BUILDKITE_AGENT_PRIORITY=1`          | [agent priority](https://buildkite.com/docs/agent/v3/prioritization)                                                                                                                                                                                             |
|            `-e DOCKERD_ENABLED=false`             | run against the host's docker daemon instead of starting the in-container one, requires the host socket to be mounted                                                                                                                                            |
|                `-e DOCKER_GID=971`                | gid of the `docker` group on the host, added as a supplementary group on the `buildkite` user so the mounted socket is writable                                                                                                                                  |
|   `-e DOCKER_HOST=unix:///var/run/docker.sock`    | daemon socket used by the agent and its build steps                                                                                                                                                                                                              |
|                 `-e SUITE_SLOT=1`                 | slot number for this agent on the host, consumed by the Authelia suites so concurrent runs cannot collide on compose project name, subnet or ports                                                                                                               |
|          `-e SUITE_TMP=/buildkite/tmp/1`          | temporary directory for this slot, mounted at the same path on the host and at `/tmp` in the container                                                                                                                                                           |
|                  `-e PUID=1000`                   | for UserID - see below for explanation                                                                                                                                                                                                                           |
|                  `-e PGID=1000`                   | for GroupID - see below for explanation                                                                                                                                                                                                                          |
|            `-e TZ=Australia/Melbourne`            | for setting timezone information, eg Australia/Melbourne                                                                                                                                                                                                         |
|              `-v /buildkite/.cache`               | set this location to share cache for go-build and golangci-lint between multiple node containers                                                                                                                                                                 |
|         `-v /buildkite/.git-credentials`          | git credentials used for authenticated clones and pushes                                                                                                                                                                                                         |
|            `-v /buildkite/.gitconfig`             | git configuration for the `buildkite` user                                                                                                                                                                                                                       |
|              `-v /buildkite/.gnupg`               | GnuPG keyring used to sign commits and tags                                                                                                                                                                                                                      |
|                `-v /buildkite/.go`                | $GOPATH, set this location to share cache between multiple node containers                                                                                                                                                                                       |
|      `-v /buildkite/.local/share/pnpm/store`      | set this location to share pnpm cache between multiple node containers                                                                                                                                                                                           |
|               `-v /buildkite/.sign`               | signing material used by the release steps                                                                                                                                                                                                                       |
|               `-v /buildkite/.ssh`                | SSH `id_rsa` and `ida_rsa.pub` stored here for [GitHub cloning](https://buildkite.com/docs/agent/v3/ssh-keys)                                                                                                                                                    |
|              `-v /buildkite/.tools`               | toolchain (go, goreleaser, grype, syft) published out of the image on start so the crossbuild container can mount it                                                                                                                                             |
|              `-v /buildkite/builds`               | agent build checkouts                                                                                                                                                                                                                                            |
|               `-v /buildkite/hooks`               | Directory used to provide [agent based hooks](https://buildkite.com/docs/agent/v3/hooks) `/buildkite/hooks/environment` is used to provide secrets in to Buildkite such as `DOCKER_USERNAME` `DOCKER_PASSWORD` and `GITHUB_TOKEN` for publish and clean up steps |
|               `-v /buildkite/tmp/1`               | per slot temporary directory, also mounted at `/tmp`                                                                                                                                                                                                             |
|             `-v /var/run/docker.sock`             | host docker socket, required when `DOCKERD_ENABLED=false`                                                                                                                                                                                                        |

## User / Group Identifiers

When using volumes (`-v` flags) permissions issues can arise between the host OS and the container, we avoid this issue by allowing you to specify the user `PUID` and group `PGID`.

Ensure any volume directories on the host are owned by the same user you specify and any permissions issues will vanish like magic.

In this instance `PUID=1000` and `PGID=1000`, to find yours use `id user` as below:

```
  $ id username
    uid=1000(dockeruser) gid=1000(dockergroup) groups=1000(dockergroup)
```

## Version
- **09/12/2026:** Allow pnpm install scripts so npm 12 installs the native pnpm binary
- **09/12/2026:** Update buildkite agent (v4.18.0), helm (v4.3.3), kubectl (v1.37.4) and pnpm (v12.28.0)
- **07/12/2026:** Update buildkite agent (v4.16.0), gh (v2.106.1), goreleaser (v2.20.5), helm (v3.22.2), pnpm (v12.26.0), shellcheck (v0.12.0) and typos (v1.53.0)
- **01/12/2026:** Update buildkite agent (v4.14.0) and pnpm (v12.25.1)
- **27/11/2026:** Update buildkite agent (v4.13.0), gh (v2.106.0), kubectl (v1.37.3) and pnpm (v12.23.0)
- **21/11/2026:** Update buildkite agent (v4.12.0), buildx (v0.39.1), gh (v2.105.0), goreleaser (v2.20.3), grype (v0.122.1), helm (v4.3.2), pnpm (v12.21.0), scorecard (v5.7.0), syft (v1.57.2) and typos (v1.52.2)
- **10/11/2026:** Update buildkite agent (v4.10.2), buildx (v0.38.2), codecov (v11.3.2), gh (v2.103.3), goreleaser (v2.20.0), grype (v0.121.3), kubectl (v1.37.2), pnpm (v12.18.0), reviewdog (v0.21.3), syft (v1.57.1) and typos (v1.52.1)
- **21/10/2026:** Update buildkite agent (v4.7.0), buildx (v0.38.1), gh (v2.102.1), golangci-lint (v2.15.0), grype (v0.121.0), pnpm (v12.14.0) and syft (v1.55.0)
- **16/10/2026:** Update buildkite agent (v4.6.0) and helm (v4.3.1)
- **14/10/2026:** Update buildkite agent (v4.4.0), goreleaser (v2.18.3), pnpm (v12.11.2) and scorecard (v5.6.0)
- **08/10/2026:** Update buildkite agent (v4.3.0), buildx (v0.38.0), chart-testing (v3.15.0), grype (v0.120.1), pnpm (v12.10.1), syft (v1.54.1) and typos (v1.51.1)
- **08/10/2026:** Switch gotestsum to the authelia fork (v1.13.0-authelia.1)
- **02/10/2026:** Update buildkite agent (v4.1.0) and syft (v1.54.0)
- **01/10/2026:** Update buildkite agent (v4.0.9), buildx (v0.37.2), gh (v2.102.0), golangci-lint (v2.14.0), kubectl (v1.37.1), pnpm (v12.8.1) and typos (v1.50.3)
- **24/09/2026:** Update buildkite agent (v4.0.6), kubectl (v1.37.1) and pnpm (v12.6.0)
- **21/09/2026:** Update buildkite agent (v4.0.4), goreleaser (v2.18.2), grype (v0.119.0), pnpm (v12.5.1), reviewdog (v0.21.2) and syft (v1.52.0)
- **16/09/2026:** Update buildkite agent (v4.0.3), buildx (v0.37.1), gh (v2.101.0), pnpm (v12.4.2), reviewdog (v0.21.1), typos (v1.50.2) and add scorecard (v5.5.0)
- **10/09/2026:** Update buildkite agent (v4.0.2) and helm (v4.3.0)
- **09/09/2026:** Add reuse and replace the deprecated codecov uploader with the codecov CLI (v11.3.1)
- **07/09/2026:** Update buildkite agent (v4.0.1), buildx (v0.37.0), gh (v2.100.0), goreleaser (v2.18.1), pnpm (v12.3.4) and typos (v1.50.1)
- **01/09/2026:** Update buildkite agent (v3.137.2), golangci-lint (v2.13.2), grype (v0.118.0), kubectl (v1.37.0), pnpm (v11.24.0), syft (v1.51.1) and typos (v1.50.0)
- **24/08/2026:** Update buildkite agent (v3.137.1), goreleaser (v2.18.0) and pnpm (v11.23.0)
- **21/08/2026:** Update gh (v2.98.0), golangci-lint (v2.13.1) and kubectl (v1.36.4)
- **20/08/2026:** Update golangci-lint (v2.13.0) and pnpm (v11.22.0)
- **15/08/2026:** Move the s6-overlay user bundle to /etc/s6-overlay/user-bundles.d
- **15/08/2026:** Update gotestsum (v1.13.0) and helm (v4.2.4)
- **13/08/2026:** Add docker outside of docker support via DOCKERD_ENABLED and publish the toolchain to /buildkite/.tools
- **12/08/2026:** Update buildkite agent (v3.137.0), buildx (v0.36.1), gh (v2.97.0), goreleaser (v2.17.1), grype (v0.117.0), kubectl (v1.36.3), pnpm (v11.21.0), s6-overlay (v3.2.3.2), syft (v1.51.0) and typos (v1.49.0)
- **12/07/2026:** Update buildkite agent (v3.132.0), buildx (v0.35.0), gh (v2.96.0), goreleaser (v2.17.0), grype (v0.115.0), helm (v4.2.3), kubectl (v1.36.2), pnpm (v11.11.0), syft (v1.46.0) and typos (v1.48.0)
- **10/06/2026:** Update buildkite agent (v3.127.2), grype (v0.114.0), pnpm (v11.5.2) and syft (v1.45.1)
- **05/06/2026:** Update gh (v2.93.0), grype (v0.113.0), pnpm (v11.5.1), syft (v1.45.0) and typos (v1.47.2)
- **26/05/2026:** Update buildkite agent (v3.127.1), buildx (v0.34.1), goreleaser (v2.16.0), pnpm (v11.3.0) and typos (v1.46.3)
- **15/05/2026:** Update buildx (v0.34.0), helm (v4.2.0) and pnpm (v11.1.2)
- **13/05/2026:** Update buildkite agent (v3.127.0), kubectl (v1.36.1) and pnpm (v11.1.1)
- **11/05/2026:** Update gh (v2.92.0), pnpm (v11.0.9), s6-overlay (v3.2.3.0) and typos (v1.46.1)
- **08/05/2026:** Update buildkite agent (v3.126.0) and pnpm (v11.0.8)
- **07/05/2026:** Update golangci-lint (v2.12.2) and pnpm (v10.33.4)
- **04/05/2026:** Update buildkite agent (v3.125.0) and golangci-lint install path
- **04/05/2026:** Update golangci-lint (v2.12.1), grype (v0.112.0), syft (v1.44.0) and typos (v1.46.0)
- **28/04/2026:** Update buildkite agent (v3.124.0), goreleaser (v2.15.4), grype (v0.111.1), kubectl (v1.36.0), pnpm (v10.33.2), syft (v1.43.0) and typos (v1.45.2)
- **15/04/2026:** Update goreleaser (v2.15.3) and add shellcheck (v0.11.0)
- **14/04/2026:** Update buildkite agent (v3.123.0) and typos (v1.45.1)
- **10/04/2026:** Update grype (v0.111.0)
- **09/04/2026:** Update buildkite agent (v3.122.0), helm (v4.1.4) and syft (v1.42.4)
- **02/04/2026:** Update typos (v1.45.0)
- **01/04/2026:** Update buildkite agent (v3.121.0), buildx (v0.33.0), goreleaser (v2.15.2) and add typos
- **25/03/2026:** Update buildkite agent (v3.120.3) and pnpm (v10.33.0)
- **23/03/2026:** Update golangci-lint (v2.11.4), grype (v0.110.0), kubectl (v1.35.3) and syft (v1.42.3)
- **19/03/2026:** Update buildkite agent (v3.120.1)
- **17/03/2026:** Update buildkite agent (v3.120.0), helm (v4.1.3) and pnpm (v10.32.1)
- **11/03/2026:** Update buildkite agent (v3.119.2), golangci-lint (v2.11.3), goreleaser (v2.14.3), grype (v0.109.1), pnpm (v10.32.0) and syft (v1.42.2)
- **08/03/2026:** Update golangci-lint (v2.11.2), goreleaser (v2.14.2) and pnpm (v10.31.0)
- **06/03/2026:** Update buildkite agent (v3.119.1) and buildx (v0.32.1)
- **03/03/2026:** Update buildkite agent (v3.118.1), goreleaser (v2.14.1), kubectl (v1.35.2) and pnpm (v10.30.3)
- **21/02/2026:** Update buildkite agent (v3.118.0), golangci-lint (v2.10.1), grype (v0.109.0), pnpm (v10.30.1) and syft (v1.42.1)
- **15/02/2026:** Fix frozen version resolution in the updater
- **14/02/2026:** Update buildkite agent (v3.117.0), golangci-lint (v2.9.0), grype (v0.108.0), helm (v4.1.1), kubectl (v1.35.1), pnpm (v10.29.3) and syft (v1.42.0)
- **31/01/2026:** Update buildkite agent (v3.116.0), buildx (v0.31.1), golangci-lint (v2.8.0), goreleaser (v2.13.3), grype (v0.107.0), helm (v4.1.0), kubectl (v1.35.0), s6-overlay (v3.2.2.0), pnpm (v10.28.2) and syft (v1.41.1)
- **08/12/2025:** Update buildkite agent (v3.115.2), goreleaser (v2.13.1), grype (v0.104.2), helm (v4.0.4), pnpm (v10.26.1) and syft (v1.38.2)
- **08/12/2025:** Update buildkite agent (v3.114.1), buildx (v0.30.1), golangci-lint (v2.7.2), goreleaser (v2.13.0), grype (v0.104.1), helm (v4.0.1), pnpm (v10.24.0) and syft (v1.38.0)
- **17/11/2025:** Update buildkite agent (v3.112.0), buildx (v0.30.0), golangci-lint (v2.6.2), grype (v0.103.0), helm (v4.0.0), pnpm (v10.22.0) and syft (v1.37.0)
- **29/10/2025:** Update buildkite agent (v3.110.0), chart-testing (v3.14.0), goreleaser (v2.12.7) and pnpm (v10.20.0)
- **06/10/2025:** Update buildkite agent (v3.108.0), buildx (v0.29.1), goreleaser (v2.12.5) and pnpm (v10.18.0)
- **01/10/2025:** Update buildx (v0.29.0) and goreleaser (v2.12.4)
- **27/09/2025:** Update buildkite agent (v3.107.2), golangci-lint (v2.5.0), goreleaser (v2.12.3) and pnpm (v10.17.1)
- **19/09/2025:** Update buildkite agent (v3.107.0), goreleaser (v2.12.2) and pnpm (v10.17.0)
- **16/09/2025:** Update buildkite agent (v3.106.0), add goreleaser (v2.12.1) and grype (v1.33.0)
- **16/09/2025:** Update buildkite agent (v3.105.0), helm (v3.19.0), pnpm (v10.16.1), and add syft (v1.33.0)
- **08/09/2025:** Update buildkite agent (v3.104.0), pnpm (v10.15.1), buildx (v0.27.0), reviewdog (v0.21.0), add apt and remove gitleaks
- **26/08/2025:** Add .editorconfig and update Dockerfile to use RUN Heredoc syntax
- **26/08/2025:** Revert helm to v3.18.4
- **26/08/2025:** Pull authelia/crossbuild container in dockersetup script
- **26/08/2025:** Update pnpm (v10.15.0), buildx (v0.27.0), helm (v3.18.6) and remove eslint, musl-cc
- **15/08/2025:** Update buildkite agent (v3.103.1), golangci-lint (v2.4.0), pnpm (v10.14.0), helm (v3.18.5), kubectl (v1.33.4)
- **24/07/2025:** Update buildkite agent (v3.103.0), buildx (v0.26.1), golangci-lint (v2.3.0) and add gitleaks (v8.28.0)
- **12/07/2025:** Update buildkite agent (v3.102.0), pnpm (v10.13.1), golangci-lint (v2.2.2), helm (v3.18.4)
- **04/07/2025:** Update buildkite agent (v3.101.0)
- **02/07/2025:** Update buildkite agent (v3.100.1), pnpm (v10.12.4), buildx (v0.25.0), musl-cross (20250520), s6-overlay (v3.2.1.0), golangci-lint (v2.2.1), chart-testing (v3.13.0), helm (v3.18.3), kubectl (v1.33.2)
- **04/05/2025:** Update buildkite agent (v3.97.0), pnpm (v10.10.0), buildx (v0.23.0), helm (v3.17.3), kubectl (v1.33.0)
- **11/03/2025:** Update buildkite agent (v3.93.1), pnpm (v10.6.2), buildx (v0.21.2), golangci-lint (v1.64.6)
- **17/02/2025:** Update pnpm (v10.4.1), musl-cross (20250206)
- **16/02/2025:** Update buildkite agent (v3.92.1), pnpm (v10.4.0), golangci-lint (v1.64.5), helm (v3.17.1), kubectl (v1.32.2)
- **08/02/2025:** Update buildkite agent (v3.91.0), pnpm (v10.2.1)
- **23/01/2025:** Update buildkite agent (v3.90.0), pnpm (v9.15.4), buildx (v0.20.1), golangci-lint (v1.63.4), reviewdog (v0.20.3), chart-testing (v3.12.0), helm (v3.17.0), kubectl (v1.32.1)
- **04/12/2024:** Update buildkite agent (v3.87.1), pnpm (v9.14.4), buildx (v0.19.1), musl-cross (20241103), s6-overlay (v3.2.0.2), golangci-lint (v1.62.2), helm (v3.16.3), kubectl (v1.31.3)
- **19/10/2024:** Fix buildx setup and container permissions
- **10/10/2024:** Update buildkite agent (v3.83.1), pnpm (v9.12.1)
- **01/10/2024:** Update dockerd service to ensure cgroups are handled appropriately and clean up service dependencies
- **26/09/2024:** Swap musl cross-compilers to musl-cross/musl-cross
- **26/09/2024:** Update buildkite agent (v3.82.1), pnpm (v9.11.0), s6 (v3.2.0.0), reviewdog (v0.20.2), kubectl (v1.31.1), remove chromedriver and pin chromium to alpine 3.19
- **16/09/2024:** Downgrade kubectl (v1.31.0)
- **15/09/2024:** Update buildkite agent (v3.81.0), pnpm (v9.10.0), buildx (v0.17.1), golangci-lint (v1.61.0), helm (v3.16.1), kubectl (v1.31.1)
- **08/09/2024:** Update buildkite agent (v3.80.0), pnpm (v9.9.0), golangci-lint (v1.60.3), helm (v3.15.4), chart-testing (v3.11.0)
- **14/08/2024:** Update buildkite agent (v3.77.0), pnpm (v9.7.0), golangci-lint (v1.60.1), reviewdog (v0.20.1), buildx (v0.16.2), helm (v3.15.3), kubectl (v1.30.1)
- **10/06/2024:** Update buildkite agent (v3.73.1), pnpm (v9.2.0), golangci-lint (v1.59.1), reviewdog (v0.17.5), buildx (v0.14.1), helm (v3.15.1), kubectl (v1.30.1)
- **19/04/2024:** Update buildkite agent (v3.70.0), pnpm (v9.0.4), buildx (v0.14.0), kubectl (v1.31.0)
- **19/04/2024:** Use custom cr version
- **17/04/2024:** Fix ESLint version
- **17/04/2024:** Update pnpm (v9.0.1), golangci-lint (v1.57.2), reviewdog (v0.17.3), helm (v3.14.4), kubectl (v1.29.4)
- **13/04/2024:** Update buildkite agent (v3.69.0), pnpm (v8.15.6)
- **19/03/2024:** Update buildx (v0.13.1), reviewdog (v0.17.2)
- **13/03/2024:** Update buildkite agent (v3.66.0)
- **06/03/2024:** Update buildkite agent (v3.65.0), pnpm (v8.15.4), buildx (v0.13.0), helm (v3.14.2), kubectl (v1.29.2)
- **18/02/2024:** Update buildkite agent (v3.63.0), pnpm (v8.15.3), golangci-lint (v1.56.2), reviewdog (v0.17.1), helm (v3.14.1), kubectl (v1.29.1)
- **22/01/2024:** Fix user and group creation
- **17/01/2024:** Fix python dependencies
- **14/01/2024:** Update buildkite agent (v3.61.0), pnpm (v8.14.1), buildx (v0.12.1), reviewdog (v0.16.0), helm (v3.13.3), kubectl (v1.29.0)
- **06/12/2023:** Update buildkite agent (v3.60.1)
- **06/12/2023:** Update buildkite agent (v3.60.0), pnpm (v8.11.0), buildx (v0.11.2), s6-overlay (v3.1.6.2), helm (v3.13.2), kubectl (v1.28.4)
- **05/11/2023:** Update buildkite agent (v3.58.0), pnpm (v8.10.2), golangci-lint (v1.55.2), chart-testing (v3.10.1), chart-releaser (v1.6.1), helm (v3.13.1), kubectl (v1.28.3)
- **09/10/2023:** Update buildkite agent (v3.56.0), pnpm (v8.8.0), helm (v3.13.0), kubectl (v1.28.2)
- **17/09/2023:** Update buildkite agent (v3.55.0), pnpm (v8.7.5), golangci-lint (v1.54.2), reviewdog (v0.15.0), kubectl (v1.28.1)
- **18/08/2023:** Update buildkite agent (v3.52.0), ct (v3.9.0), cr (v1.6.0), helm (v3.12.3), kubectl (v1.28.0)
- **13/08/2023:** Update buildkite agent (v3.50.4), buildx (v0.11.2), pnpm (v8.6.12), golangci-lint (v1.54.1)
- **26/06/2023:** Update buildkite agent (v3.49.0), pnpm (v8.6.4), buildx (v0.11.0), golangci-lint (v1.53.3), reviewdog (v0.14.2), helm (v3.12.1) and kubectl (v1.27.3)
- **31/05/2023:** Update buildkite agent (v3.47.0), buildx (v0.10.5), pnpm (v8.6.0)
- **05/05/2023:** Update buildkite agent (v3.46.0), s6-overlay (v3.1.5.0)
- **03/05/2023:** Update s6-overlay (v3.1.4.2), pnpm (v8.4.0)
- **09/04/2023:** Update pnpm (v8.1.1)
- **07/04/2023:** Update golangci-lint (v1.52.2), ct (v3.8.0), helm (v3.11.2), kubectl (v1.26.3)
- **28/02/2023:** Update buildkite agent (v3.45.0), golangci-lint (v1.52.0), pnpm (v7.30.0)
- **19/03/2023:** Update buildkite agent (v3.45.0), golangci-lint (v1.52.0), pnpm (v7.30.0)
- **28/02/2023:** Update buildkite agent (v3.44.0), s6-overlay (v3.1.4.1), golangci-lint (v1.51.2)
- **03/02/2023:** Update buildkite agent (v3.43.1), pnpm (v7.26.3), buildx (v0.10.2), s6-overlay (v3.1.3.0), golangci-lint (v1.51.0), ct (v3.7.1), cr (v1.5.0), helm (v3.11.0), kubectl (v1.26.1)
- **07/12/2022:** Fix pnpm store path
- **09/09/2022:** Update buildx (v0.9.1), s6-overlay (v3.1.2.1), golangci-lint (v1.49.0), kubectl (v1.25.0)
- **12/08/2022:** Update to master tag of buildkit
- **07/08/2022:** Update pnpm (v7.9.0), golangci-lint (v1.48.0), ct (v3.7.0), helm (v3.9.2), kubectl (v1.24.3)
- **22/07/2022:** Update buildkite agent (v3.38.0), golangci-lint (v1.47.2)
- **12/07/2022:** Update buildkite agent (v3.37.0)
- **30/06/2022:** Update s6-overlay to v3.1.1.2.
- **21/06/2022:** Update s6-overlay to v3.1.1.0.
- **06/04/2022:** Update buildkite agent (v3.36.1), golangci-lint (v1.46.2)
- **06/05/2022:** Update s6-overlay to v3.1.0.1.
- **06/05/2022:** Add node tooling via npm instead of pnpm
- **04/05/2022:** Update reviewdog v0.14.1
- **16/04/2022:** Update reviewdog (v0.14.1-beta2, forked)
- **16/04/2022:** Update buildkite agent (v3.35.2)
- **16/04/2022:** Update reviewdog (v0.14.1-beta1, forked)
- **06/04/2022:** Update buildkite agent (v3.35.1)
- **30/03/2022:** Revert buildx to v0.7.1.
- **28/03/2022:** Update chart-releaser (v1.4.0).
- **25/03/2022:** Update golangci-lint (v1.45.2).
- **25/03/2022:** Update buildkite agent (v3.35.0).
- **24/03/2022:** Update golangci-lint (v1.45.1).
- **24/03/2022:** Update golangci-lint (v1.45.0).
- **18/03/2022:** Update buildkite agent (v3.34.1), pnpm (v6.32.3), buildx (v0.8.0), golangci-lint (v1.44.2),
  reviewdog (v0.14.0), chart-testing (v3.5.1), helm (v3.8.1), kubectl (v1.23.5).
- **01/02/2022:** Revert s6-overlay to v2.2.0.3.
- **01/02/2022:** Bump s6-overlay to v3.0.0.2.
- **01/02/2022:** Revert s6-overlay to v2.2.0.3.
- **29/01/2022:** Update buildx and s6-overlay to v0.7.1 and v3.0.0.2 respectively.
- **29/01/2022:** Update golangci-lint, reviewdog, chart-testing, chart-releaser, helm, and kubectl to v1.44.0, v0.13.1,
  v3.5.0, v1.3.0, v3.8.0, and 1.23.3 respectively.
- **05/11/2021:** Update pnpm and golangci-lint v6.16 and v1.43.0
- **07/10/2021:** Add codecov uploader
- **30/09/2021:** Update buildkite-agent to v3.33.3
- **29/09/2021:** Update buildkite-agent to v3.33.2
- **29/09/2021:** Replace yarn with pnpm
- **28/09/2021:** Update buildkite-agent, helm and kubectl to v3.33.0, v3.7.0 and v1.22.2 respectively
- **21/09/2021:** Fix docker socket permissions issue on restart
- **20/09/2021:** Add musl cross-compilers for hardened binaries
- **16/09/2021:** Add buildx and set as default docker build command
- **15/09/2021:** Add /buildkite/.go/bin directory to $PATH
- **07/09/2021:** Update golangci-lint to v1.42.1
- **02/09/2021:** Update buildkite-agent to v3.32.3 and golangci-lint to v1.42.0
- **26/08/2021:** Update environment hook example
- **04/08/2021:** Add crun OCI runtime
- **02/08/2021:** Update buildkite-agent to v3.32.0 and helm to v3.6.3
- **23/07/2021:** Update reviewdog to v0.13.0 and kubectl to v1.21.3
- **07/07/2021:** Update buildkite-agent to v3.31.0
- **06/07/2021:** Add markdownlint cli and update helm to v3.6.2
- **28/06/2021:** Update reviewdog to v0.12.0
- **21/06/2021:** Update golangci-lint to v1.41.1, helm to v3.6.1, and kubectl to v1.21.2
- **17/06/2021:** Update golangci-lint to v1.41.0
- **01/06/2021:** Update buildkite-agent to v3.30.0, helm to v3.6.0, kubectl to v1.21.1, chart-testing to v3.4.0, and
  chart-releaser to v1.2.1
- **27/04/2021:** Remove crun OCI runtime
- **27/04/2021:** Change entrypoint to dockerd to prevent TLS cert generation issue
- **22/04/2021:** Update buildkite-agent to v3.29.0 (and helm/kubectl to latest)
- **24/03/2021:** Update buildkite-agent to v3.28.1
- **04/03/2021:** Add Helm Chart Tools (helm, ct, cr, yamllint, yamale) and Refactor Layers
- **18/02/2021:** Update s6 to v2.2.0.3
- **18/02/2021:** Update golangci-lint to v1.37.0
- **11/02/2021:** Update buildkite-agent to v3.27.0
- **11/02/2021:** Include conventional-changelog-cli package for releases
- **02/02/2021:** Update s6 to v2.2.0.1
- **12/01/2021:** Update golangci-lint to v1.35.2
- **29/12/2020:** Update golangci-lint to v1.34.1
- **29/12/2020:** Include eslint package for frontend coverage
- **19/12/2020:** Install ruby bundler from alpine package repos
- **17/12/2020:** Include crun OCI runtime and set as Docker default
- **04/12/2020:** Update buildkite-agent to v3.26.0
- **24/11/2020:** Update golangci-lint to v1.33.0
- **18/11/2020:** Include nyc package for frontend coverage
- **10/11/2020:** Update golangci-lint to v1.32.2
- **26/10/2020:** Update s6 and reviewdog to v2.1.0.2 and v0.11.0 respectively
- **19/10/2020:** Update buildkite-agent to v3.24.0
- **19/10/2020:** Update s6 to v2.1.0.0
- **15/09/2020:** Update golangci-lint to v1.31.0
- **15/09/2020:** Update buildkite-agent to v3.23.1
- **06/09/2020:** Update buildkite-agent to v3.23.0
- **03/09/2020:** Update golangci-lint and reviewdog to v1.30.0 and v0.10.2 respectively
- **24/07/2020:** Update golangci-lint to v1.29.0
- **13/07/2020:** Update golangci-lint to v1.28.3
- **30/06/2020:** Update reviewdog to v0.10.1
- **19/06/2020:** Update buildkite-agent to v3.22.1
- **02/06/2020:** Include gnu variant of find
- **15/05/2020:** Update buildkite-agent to v3.22.0
- **14/05/2020:** Update golangci-lint to v1.27.0
- **08/05/2020:** Update reviewdog to v0.10.0
- **08/05/2020:** Update buildkite-agent to v3.21.1
- **05/05/2020:** Update buildkite-agent to v3.21.0
- **02/05/2020:** Update golangci-lint to v1.26.0
- **28/04/2020:** Update golangci-lint to v1.25.1
- **23/04/2020:** Update golangci-lint to v1.25.0
- **06/04/2020:** Include golangci-lint and reviewdog
- **02/04/2020:** Update chromium and chromedriver to 80.0.3987.132-r2
- **10/03/2020:** Set $BUNDLE_PATH for ruby
- **09/03/2020:** Include gnu variant of sed
- **28/02/2020:** Include ruby and bundler to generate doc website with Jekyll
- **12/02/2020:** Update buildkite-agent to v3.20.0
- **30/01/2020:** Update buildkite-agent to v3.19.0
- **29/01/2020:** Update buildkite-agent to v3.18.0
- **15/01/2020:** Include `/buildkite/hooks/environment` example and clarify hooks explanation
- **07/01/2020:** Pin chromium and chromedriver to 77.0.3865.120-r0
- **07/01/2020:** Include tar and zstd packages
- **19/12/2019:** Initial release
