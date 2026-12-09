FROM docker:dind

LABEL org.opencontainers.image.authors="Authelia Team <team@authelia.com>"

ARG ARCH="amd64"
ARG ARCH_ALT="x86_64"
ARG BUILDKITE_VERSION="{{ index .Versions "buildkite agent" }}"
ARG BUILDX_VERSION="{{ .Versions.buildx }}"
ARG CODECOV_VERSION="{{ .Versions.codecov }}"
# Authelia fork
ARG CR_VERSION="{{ index .Versions "chart-releaser" }}"
ARG CT_VERSION="{{ index .Versions "chart-testing" }}"
ARG GH_VERSION="{{ .Versions.gh }}"
ARG GOLANGCILINT_VERSION="{{ index .Versions "golangci-lint" }}"
ARG GORELEASER_VERSION="{{ .Versions.goreleaser }}"
# Authelia fork
ARG GOTESTSUM_VERSION="{{ .Versions.gotestsum }}"
ARG GRYPE_VERSION="{{ .Versions.grype }}"
ARG HELM_VERSION="{{ .Versions.helm }}"
ARG KUBECTL_VERSION="{{ .Versions.kubectl }}"
ARG OVERLAY_VERSION="{{ index .Versions "s6-overlay" }}"
ARG PNPM_VERSION="{{ .Versions.pnpm }}"
ARG REVIEWDOG_VERSION="{{ .Versions.reviewdog }}"
ARG SCORECARD_VERSION="{{ .Versions.scorecard }}"
ARG SHELLCHECK_VERSION="{{ .Versions.shellcheck }}"
ARG SYFT_VERSION="{{ .Versions.syft }}"
ARG TYPOS_VERSION="{{ .Versions.typos }}"

ENV \
	PATH="$PATH:/buildkite/.go/bin" \
	PS1="$(whoami)@$(hostname):$(pwd)$ " \
	HOME="/buildkite" \
	S6_CMD_WAIT_FOR_SERVICES_MAXTIME="0" \
	TERM="xterm"

ENV \
	BUILDKITE_AGENT_CONFIG="/buildkite/buildkite-agent.cfg" \
	GOPATH="/buildkite/.go"

RUN <<EOF
	set -eo pipefail
	echo "**** Install Essential Packages ****"
	apk add --no-cache \
		curl \
		sed \
		tar
EOF

RUN <<EOF
	set -eo pipefail
	echo "**** Install Buildkite ****"
    mkdir -p /buildkite/builds /buildkite/hooks /buildkite/plugins
    curl -sSfL -o /usr/local/bin/ssh-env-config.sh "https://raw.githubusercontent.com/buildkite/docker-ssh-env-config/master/ssh-env-config.sh"
    chmod +x /usr/local/bin/ssh-env-config.sh
    curl -sSfL -o buildkite-agent.tar.gz "https://github.com/buildkite/agent/releases/download/v${BUILDKITE_VERSION}/buildkite-agent-linux-${ARCH}-${BUILDKITE_VERSION}.tar.gz"
    tar xf buildkite-agent.tar.gz
    sed -i 's/token=/#token=/g' buildkite-agent.cfg
    sed -i 's/\$HOME\/.buildkite-agent/\/buildkite/g' buildkite-agent.cfg
    mv buildkite-agent.cfg /buildkite/buildkite-agent.cfg
	mv buildkite-agent /usr/local/bin/buildkite-agent
EOF

RUN <<EOF
	set -eo pipefail
	echo "**** Install Authelia CI pre-requisites ****"
    echo "@edge http://dl-cdn.alpinelinux.org/alpine/edge/community" >> /etc/apk/repositories
	apk add --no-cache \
		apt \
		bash \
		ca-certificates \
		coreutils \
		chromium \
		crun \
		docker-compose \
		findutils \
		g++ \
		gettext \
		git \
		go@edge \
		jq \
		libc6-compat \
		libstdc++ \
		make \
		nodejs \
		npm \
		openssh-client \
		perl \
		py3-pip \
		py3-wheel \
		yamllint \
		python3 \
		reuse \
		rsync \
		shadow \
		sudo \
		tzdata \
		zlib-dev \
		zstd
EOF

RUN <<EOF
	set -eo pipefail
	cd /tmp
	echo "**** Add Python Packages ****"
	pip install yamale --break-system-packages
	echo "**** Add pnpm ****"
	npm add --global --allow-scripts=pnpm pnpm@${PNPM_VERSION}
	echo "**** Add s6 overlay ****"
	curl -sSfL -o s6-overlay-noarch.tar.xz "https://github.com/just-containers/s6-overlay/releases/download/v${OVERLAY_VERSION}/s6-overlay-noarch.tar.xz"
	curl -sSfL -o s6-overlay.tar.xz "https://github.com/just-containers/s6-overlay/releases/download/v${OVERLAY_VERSION}/s6-overlay-${ARCH_ALT}.tar.xz"
	tar -C / -Jpxf s6-overlay-noarch.tar.xz
	tar -C / -Jpxf s6-overlay.tar.xz
	echo "**** Add k8s/helm tools ****"
	curl -SsLf -o ct.tar.gz "https://github.com/helm/chart-testing/releases/download/v${CT_VERSION}/chart-testing_${CT_VERSION}_linux_${ARCH}.tar.gz"
	curl -SsLf -o cr.tar.gz "https://github.com/authelia/chart-releaser/archive/refs/tags/v${CR_VERSION}.tar.gz"
	curl -sSLf -o helm.tar.gz "https://get.helm.sh/helm-v${HELM_VERSION}-linux-${ARCH}.tar.gz"
	curl -sSLfO "https://dl.k8s.io/release/v${KUBECTL_VERSION}/bin/linux/${ARCH}/kubectl"
	tar xfz ct.tar.gz -C /tmp
	tar xfz cr.tar.gz -C /tmp
	tar xfz helm.tar.gz -C /tmp
	cd chart-releaser-${CR_VERSION}
	go mod download
	go build -o /tmp/cr ./cr
	cd /tmp
	chmod +x ct cr linux-${ARCH}/helm kubectl
	mv -t /usr/local/bin/ ct cr linux-${ARCH}/helm kubectl
	mkdir -p /etc/ct
	mv -t /etc/ct/ etc/chart_schema.yaml etc/lintconf.yaml
	echo "**** Patch CVE-2019-5021 ****"
	sed -i -e 's/^root::/root:!:/' /etc/shadow
	echo "**** Create buildkite user and make our folders ****"
	useradd -u 911 -U -d /buildkite -s /bin/false buildkite
	usermod -aG docker,wheel buildkite
	sed -i 's/# %wheel/%wheel/g' /etc/sudoers
	echo "**** Add buildx ****"
	mkdir -p /buildkite/.docker/cli-plugins
	curl -sSfL -o /buildkite/.docker/cli-plugins/docker-buildx "https://github.com/docker/buildx/releases/download/v${BUILDX_VERSION}/buildx-v${BUILDX_VERSION}.linux-amd64"
	chmod +x /buildkite/.docker/cli-plugins/docker-buildx
	docker buildx install
	echo "**** Install Linting tools ****"
	curl -sSfL "https://golangci-lint.run/install.sh" | sh -s -- -b /bin v${GOLANGCILINT_VERSION}
	curl -sSfL "https://raw.githubusercontent.com/reviewdog/reviewdog/master/install.sh" | sh -s -- -b /bin v${REVIEWDOG_VERSION}
	curl -sSfL -o typos.tar.gz "https://github.com/crate-ci/typos/releases/download/v${TYPOS_VERSION}/typos-v${TYPOS_VERSION}-${ARCH_ALT}-unknown-linux-musl.tar.gz"
	tar xfz typos.tar.gz -C /usr/local/bin ./typos
	curl -sSfL -o shellcheck.tar.xz "https://github.com/koalaman/shellcheck/releases/download/v${SHELLCHECK_VERSION}/shellcheck-v${SHELLCHECK_VERSION}.linux.${ARCH_ALT}.tar.xz"
	tar xfJ shellcheck.tar.xz -C /usr/local/bin --strip-components=1 shellcheck-v${SHELLCHECK_VERSION}/shellcheck
	npm add --global markdownlint-cli
	echo "**** Install Test tools ****"
	curl -sSfL -o gotestsum.tar.gz "https://github.com/authelia/gotestsum/releases/download/v${GOTESTSUM_VERSION}/gotestsum_${GOTESTSUM_VERSION}_linux_${ARCH}.tar.gz"
	tar xfz gotestsum.tar.gz -C /usr/bin gotestsum
	echo "**** Install Coverage tools ****"
	curl -sSfL -o /usr/local/bin/codecovcli "https://github.com/codecov/codecov-cli/releases/download/v${CODECOV_VERSION}/codecovcli_alpine_${ARCH_ALT}"
	chmod +x /usr/local/bin/codecovcli
	npm add --global nyc
	echo "**** Install Release tools ****"
	npm add --global conventional-changelog conventional-changelog-angular
	curl -sSfL -o gh.tar.gz "https://github.com/cli/cli/releases/download/v${GH_VERSION}/gh_${GH_VERSION}_linux_${ARCH}.tar.gz"
    tar xfz gh.tar.gz -C /usr/local/bin --strip-components=2 gh_${GH_VERSION}_linux_${ARCH}/bin/gh
	curl -sSfL -o goreleaser.apk https://github.com/goreleaser/goreleaser/releases/download/v${GORELEASER_VERSION}/goreleaser_${GORELEASER_VERSION}_x86_64.apk
	apk add --allow-untrusted goreleaser.apk
	curl -sSfL https://get.anchore.io/grype | sh -s -- -b /usr/local/bin v${GRYPE_VERSION}
	curl -sSfL https://get.anchore.io/syft | sh -s -- -b /usr/local/bin v${SYFT_VERSION}
	curl -sSfL -o scorecard.tar.gz "https://github.com/ossf/scorecard/releases/download/v${SCORECARD_VERSION}/scorecard_${SCORECARD_VERSION}_linux_${ARCH}.tar.gz"
	tar xfz scorecard.tar.gz -C /usr/local/bin scorecard
	echo "**** Cleanup ****"
	find /usr/local/bin/ -not -user root -exec chown root:root {} +
	rm -rf /tmp/* /buildkite/.pnpm-store
EOF

COPY --link root/ /

VOLUME /buildkite
ENTRYPOINT ["/init"]
