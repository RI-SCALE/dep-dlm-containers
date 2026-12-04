# FTS3 server and REST on the FTS egi branches with DEP DLM's token fixes
# (FTS-2678: opt-in RFC 8707 resource=; fts-rest-flask#3: issuer verbatim,
# masked client_secret) and the davix/gfal2 SigV4 header signing.
FROM almalinux:9 AS builder

# FTS_VERSION: upstream base of the egi branches (the image's readable tag)
# DAVIX_COMMIT: upstream, SigV4 header signing (cern-fts/davix#150)
# GFAL2_COMMIT: fork, SIGV4_HEADER_MODE (cern-fts/gfal2#28)
# FTS3_COMMIT: fork, egi + FTS-2678, egi schema, token-daemon backports from 3.14.x (nramosga/fts3 dep-egi-token-fixes)
# FTS_REST_COMMIT: fork, egi + #3, managed tokens by default for testing (nramosga/fts-rest-flask dep-egi-token-fixes)
ARG FTS_VERSION=3.14.1
ARG DAVIX_COMMIT=3198e7fee2ccbd60ba36d8408eb112f8445e99b8
ARG GFAL2_COMMIT=bb4f21123a1353f7fc66d45785c9b6f699d1efd8
ARG FTS3_COMMIT=1a578c6da777f51a359c944147b3955e2759af16
ARG FTS_REST_COMMIT=a0a401592760a634f9767e37b743a60ca5e192a0

RUN dnf install -y epel-release && \
    /usr/bin/crb enable && \
    dnf install -y \
    cmake gcc gcc-c++ make git python3 python3-pip \
    openssl-devel boost-devel glib2-devel \
    json-c-devel pugixml-devel \
    openldap-devel xrootd-client-devel libssh2-devel \
    libuuid-devel cryptopp-devel jsoncpp-devel \
    protobuf-devel cppzmq-devel doxygen \
    mysql-devel systemd-devel nlohmann-json-devel \
    curl-devel gtest-devel libxml2-devel gsoap-devel \
    libdirq-devel activemq-cpp-devel globus-gsi-credential-devel \
    soci-devel soci-mysql-devel gridsite-devel voms-devel \
    httpd-devel swig python3-devel \
    && dnf clean all

RUN git clone https://github.com/cern-fts/davix.git /tmp/davix && \
    git -C /tmp/davix checkout "${DAVIX_COMMIT}" && \
    cmake -S /tmp/davix -B /tmp/davix/build -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_INSTALL_PREFIX=/usr -DENABLE_THIRD_PARTY_COPY=ON && \
    cmake --build /tmp/davix/build -j"$(nproc)" && \
    cmake --install /tmp/davix/build && \
    rm -rf /tmp/davix

RUN git clone https://github.com/mgajek-cern/gfal2.git /tmp/gfal2 && \
    git -C /tmp/gfal2 checkout "${GFAL2_COMMIT}" && \
    cmake -S /tmp/gfal2 -B /tmp/gfal2/build -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_INSTALL_PREFIX=/usr \
      -DPLUGIN_DCAP=OFF -DPLUGIN_GRIDFTP=OFF -DPLUGIN_SFTP=OFF -DPLUGIN_SRM=OFF \
      -DPLUGIN_XROOTD=ON -DPLUGIN_HTTP=ON -DPLUGIN_FILE=ON -DSKIP_TESTS=TRUE && \
    cmake --build /tmp/gfal2/build -j"$(nproc)" && \
    cmake --install /tmp/gfal2/build && \
    rm -rf /tmp/gfal2

# egi (v3.14.1) appends /usr itself (DefineInstallationPaths.cmake), so prefix is /
RUN git clone https://gitlab.cern.ch/nramosga/fts3.git /tmp/fts3 && \
    git -C /tmp/fts3 checkout "${FTS3_COMMIT}" && \
    cmake -S /tmp/fts3 -B /tmp/fts3/build -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_INSTALL_PREFIX=/ -DALLBUILD=ON && \
    cmake --build /tmp/fts3/build -j"$(nproc)" && \
    cmake --install /tmp/fts3/build && \
    rm -rf /tmp/fts3

# The fork may lack upstream tags, so setuptools_scm gets the version.
RUN git clone https://gitlab.cern.ch/nramosga/fts-rest-flask.git /tmp/fts-rest-flask && \
    git -C /tmp/fts-rest-flask checkout "${FTS_REST_COMMIT}" && \
    export SETUPTOOLS_SCM_PRETEND_VERSION="${FTS_VERSION}" && \
    pip3 install --no-cache-dir setuptools_scm && \
    pip3 install --no-cache-dir -r /tmp/fts-rest-flask/requirements.in && \
    pip3 install --no-cache-dir cryptography && \
    pip3 install --no-cache-dir --no-deps -e /tmp/fts-rest-flask && \
    mkdir -p /usr/libexec/fts3rest && \
    cp /tmp/fts-rest-flask/src/fts3rest/fts3rest.wsgi /usr/libexec/fts3rest/fts3rest.wsgi

FROM almalinux:9 AS runtime

RUN dnf install -y epel-release && \
    /usr/bin/crb enable && \
    dnf install -y \
    python3 python3-pip \
    openssl glib2 openldap \
    xrootd-client libssh2 libuuid cryptopp jsoncpp \
    protobuf zeromq libxml2 gsoap \
    libdirq activemq-cpp globus-gsi-credential \
    soci-mysql gridsite voms voms-clients \
    python3-mysqlclient mysql cronie \
    httpd mod_ssl python3-mod_wsgi \
    boost-thread boost-filesystem boost-system \
    boost-chrono boost-date-time boost-regex \
    boost-iostreams boost-atomic boost-timer \
    boost-program-options pugixml \
    gfal2-util-scripts python3-gfal2 gfal2-plugin-http \
    && dnf clean all

RUN pip3 install --no-cache-dir "sqlalchemy<2.0" pymysql cryptography

COPY --from=builder /usr/sbin/fts_* /usr/sbin/
COPY --from=builder /usr/lib64/libgfal_transfer* /usr/lib64/
COPY --from=builder /usr/lib64/libfts* /usr/lib64/
COPY --from=builder /usr/lib64/libdavix* /usr/lib64/
COPY --from=builder /usr/lib64/libgfal2* /usr/lib64/
COPY --from=builder /usr/lib64/gfal2-plugins/ /usr/lib64/gfal2-plugins/
COPY --from=builder /usr/bin/gfal-* /usr/bin/
COPY --from=builder /usr/etc/gfal2.d/ /etc/gfal2.d/
COPY --from=builder /usr/share/fts/ /usr/share/fts/
COPY --from=builder /usr/share/fts-mysql/ /usr/share/fts-mysql/
COPY --from=builder /usr/libexec/fts3rest/ /usr/libexec/fts3rest/
COPY --from=builder /tmp/fts-rest-flask /tmp/fts-rest-flask
COPY --from=builder /usr/local/lib/python3.9/site-packages /usr/local/lib/python3.9/site-packages
COPY --from=builder /usr/local/lib64/python3.9/site-packages /usr/local/lib64/python3.9/site-packages
COPY --from=builder /usr/local/bin /usr/local/bin

RUN useradd -r -m -u 9003 fts3 && \
    mkdir -p /var/log/fts3 /var/log/fts3rest /etc/fts3 /var/lib/fts3 \
             /etc/grid-security/certificates /etc/gfal2.d /usr/etc && \
    ln -s /etc/gfal2.d /usr/etc/gfal2.d && \
    touch /var/log/fts3/fts3server.log /var/log/fts3rest/fts3rest.log && \
    chown -R fts3:fts3 /var/log/fts3 /var/log/fts3rest /var/lib/fts3 && \
    chmod +x /usr/share/fts/fts-database-upgrade.py

# Disable default httpd configs that conflict
RUN for f in ssl autoindex userdir welcome zgridsite; do : > "/etc/httpd/conf.d/$f.conf"; done && \
    echo "ServerName fts" >> /etc/httpd/conf/httpd.conf

COPY files/fts3rest.conf /etc/httpd/conf.d/fts3rest.conf
COPY files/fts-activemq.conf /etc/fts3/fts-activemq.conf
COPY --chmod=0755 files/wait-for-it.sh files/logshow /usr/local/bin/
COPY --chmod=0755 files/docker-entrypoint.sh /docker-entrypoint.sh

RUN cp /etc/pki/ca-trust/extracted/pem/tls-ca-bundle.pem /etc/grid-security/certificates/ca-bundle.pem && \
    openssl rehash /etc/grid-security/certificates

# Certificates come at runtime (volume mounts or Kubernetes secrets):
#   /etc/grid-security/hostcert.pem (0644), hostkey.pem (0600), certificates/
EXPOSE 8446 8449
ENTRYPOINT ["/docker-entrypoint.sh"]
