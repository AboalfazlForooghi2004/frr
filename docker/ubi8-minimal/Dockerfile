# This stage builds an rpm from the source
ARG UBI8_MINIMAL_VERSION
FROM registry.access.redhat.com/ubi8/ubi-minimal:${UBI8_MINIMAL_VERSION} as ubi8-minimal-builder

RUN rpm --import https://repo.almalinux.org/almalinux/RPM-GPG-KEY-AlmaLinux-8

ADD docker/ubi8-minimal/almalinux.repo /etc/yum.repos.d/almalinux.repo

# ubi8-minimal comes with broken tzdata package installed, so we need to remove them
# and later reinstall it again: https://bugzilla.redhat.com/show_bug.cgi?id=1668185
RUN rpm --quiet -e --nodeps tzdata >/dev/null 2>&1

# Keep the list of dependencies alphabetically sorted for easier maintenance
RUN microdnf --disableplugin=subscription-manager --setopt=install_weak_deps=0 install \
    autoconf \
    automake \
    bison \
    c-ares-devel \
    cpio \
    flex \
    git \
    gnupg2 \
    groff \
    json-c-devel \
    libcap-devel \
    libssh-devel \
    libtool \
    make \
    net-snmp-devel \
    openssl \
    pam-devel  \
    pcre-devel \
    pcre2-devel \
    pkgconfig \
    platform-python-devel \
    protobuf-c-devel \
    python3-devel \
    python3-pytest \
    python3-sphinx \
    readline-devel \
    rpm-build \
    systemd-devel \
    texinfo \
    tzdata \
    && microdnf --disableplugin=subscription-manager clean all

# Verify the repository signing key against the fingerprint published at
# https://rpm.frrouting.org/ before importing it. Extract only the key from
# the repository RPM; do not install the unverified repository package.
RUN set -eu; \
    tmp=$(mktemp -d); \
    curl -fsSL https://rpm.frrouting.org/repo/frr-stable-repo.el8.noarch.rpm -o "$tmp/repo.rpm"; \
    rpm2cpio "$tmp/repo.rpm" > "$tmp/repo.cpio"; \
    (cd "$tmp" && cpio -id --no-absolute-filenames './etc/pki/rpm-gpg/RPM-GPG-KEY-FRR' < repo.cpio); \
    key="$tmp/etc/pki/rpm-gpg/RPM-GPG-KEY-FRR"; \
    mkdir -m 700 "$tmp/gnupg"; \
    gpg --batch --homedir "$tmp/gnupg" --with-colons --show-keys "$key" > "$tmp/keyinfo"; \
    fingerprint=$(awk -F: '$1=="pub"{n++;p=1;next} $1=="fpr" && p{print $10;p=0} END{if(n!=1)exit 1}' "$tmp/keyinfo"); \
    test "$fingerprint" = 7AB8AC624CBA356CB6216D48F66B5A9140673A87; \
    mkdir -p /etc/pki/rpm-gpg; \
    cp "$key" /etc/pki/rpm-gpg/RPM-GPG-KEY-FRR; \
    rm -rf "$tmp"

# Use an isolated RPM database so only the pinned FRR key can authenticate
# these packages. Require a signature as well as a successful digest check.
RUN set -eu; \
    export LC_ALL=C; \
    tmp=$(mktemp -d); \
    mkdir "$tmp/rpmdb"; \
    rpm --dbpath "$tmp/rpmdb" --initdb; \
    rpm --dbpath "$tmp/rpmdb" --import /etc/pki/rpm-gpg/RPM-GPG-KEY-FRR; \
    rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-FRR; \
    for pkg in libyang-3.13.6 libyang-devel-3.13.6 librtr-0.8.0 librtr-devel-0.8.0; do \
        file="$tmp/$pkg-1.el8.x86_64.rpm"; \
        curl -fsSL "https://rpm.frrouting.org/repo/el8/extras/x86_64/$pkg-1.el8.x86_64.rpm" -o "$file"; \
        result=$(rpm --dbpath "$tmp/rpmdb" --checksig --verbose "$file"); \
        printf '%s\n' "$result"; \
        printf '%s\n' "$result" | grep -Eq '^[[:space:]]+Header V4 RSA/SHA256 Signature, key ID 40673a87: OK$'; \
        rpm -i "$file"; \
    done; \
    rm -rf "$tmp"

COPY . /src

ARG PKGVER

RUN echo '%_smp_mflags %( echo "-j$(/usr/bin/getconf _NPROCESSORS_ONLN)"; )' >> /root/.rpmmacros \
    && cd /src \
    && ./bootstrap.sh \
    && ./configure \
	--enable-multipath=256 \
        --enable-rpki \
        --enable-snmp \
        --enable-numeric-version \
        --with-pkg-extra-version="_git$PKGVER" \
    && make dist \
    && cd / \
    && mkdir -p /rpmbuild/{SOURCES,SPECS} \
    && cp /src/frr*.tar.gz /rpmbuild/SOURCES \
    && cp /src/redhat/frr.spec /rpmbuild/SPECS \
    && rpmbuild \
        --define "_topdir /rpmbuild" \
        -ba /rpmbuild/SPECS/frr.spec

# This stage installs frr from the rpm
FROM registry.access.redhat.com/ubi8/ubi-minimal:${UBI8_MINIMAL_VERSION}
ARG FRR_IMAGE_TAG
ARG FRR_RELEASE
ARG FRR_NAME
ARG FRR_VENDOR
LABEL name=$FRR_NAME \
      vendor=$FRR_VENDOR \
      version=$FRR_IMAGE_TAG \
      release=$FRR_RELEASE

ADD docker/ubi8-minimal/almalinux.repo /etc/yum.repos.d/almalinux.repo

RUN rpm --import https://repo.almalinux.org/almalinux/RPM-GPG-KEY-AlmaLinux-8

# Keep the list of dependencies alphabetically sorted for easier maintenance
RUN microdnf --disableplugin=subscription-manager --setopt=install_weak_deps=0 install \
    c-ares \
    initscripts \
    net-snmp-agent-libs \
    net-snmp-libs \
    openssl \
    pcre2 \
    protobuf-c \
    python3 \
    shadow-utils \
    systemd \
    && microdnf --disableplugin=subscription-manager clean all

COPY --from=ubi8-minimal-builder /etc/pki/rpm-gpg/RPM-GPG-KEY-FRR /etc/pki/rpm-gpg/RPM-GPG-KEY-FRR

# Use an isolated RPM database so only the pinned FRR key can authenticate
# these packages. Require a signature as well as a successful digest check.
RUN set -eu; \
    export LC_ALL=C; \
    tmp=$(mktemp -d); \
    mkdir "$tmp/rpmdb"; \
    rpm --dbpath "$tmp/rpmdb" --initdb; \
    rpm --dbpath "$tmp/rpmdb" --import /etc/pki/rpm-gpg/RPM-GPG-KEY-FRR; \
    rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-FRR; \
    for pkg in libyang-3.13.6 librtr-0.8.0; do \
        file="$tmp/$pkg-1.el8.x86_64.rpm"; \
        curl -fsSL "https://rpm.frrouting.org/repo/el8/extras/x86_64/$pkg-1.el8.x86_64.rpm" -o "$file"; \
        result=$(rpm --dbpath "$tmp/rpmdb" --checksig --verbose "$file"); \
        printf '%s\n' "$result"; \
        printf '%s\n' "$result" | grep -Eq '^[[:space:]]+Header V4 RSA/SHA256 Signature, key ID 40673a87: OK$'; \
        rpm -i "$file"; \
    done; \
    rm -rf "$tmp"

COPY --from=ubi8-minimal-builder /rpmbuild/RPMS/ /pkgs/rpm/

# Install packages and create FRR files and folders. Be sure to own the config / PID files
RUN rpm -i /pkgs/rpm/x86_64/*.rpm \
    && rm -rf /pkgs \
    && rm -rf /mnt/rootfs/var/cache/* /mnt/rootfs/var/log/dnf* /mnt/rootfs/var/log/yum.* \
    && mkdir -p /var/run/frr \
    && chown -R frr:frr /etc/frr /var/run/frr

# There is no package for tini, add it manually
ENV TINI_VERSION v0.19.0
ADD https://github.com/krallin/tini/releases/download/${TINI_VERSION}/tini /sbin/tini
RUN chmod +x /sbin/tini

# Simple init manager for reaping processes and forwarding signals
ENTRYPOINT ["/sbin/tini", "--"]

# Default CMD starts watchfrr
COPY docker/ubi8-minimal/docker-start /usr/lib/frr/docker-start
CMD ["/usr/lib/frr/docker-start"]
