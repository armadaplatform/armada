FROM docker.io/ubuntu:20.04

# Set up container's timezone
RUN DEBIAN_FRONTEND="noninteractive" apt-get update && apt-get install -y tzdata

RUN apt-get update && \
    apt-get upgrade -y && \
    apt-get install -y --no-install-recommends \
        g++ \
        gcc \
        git \
        libc6-dev \
        libffi-dev \
        make \
        python3 \
        rpm \
        ruby-dev \
        tar \
        xz-utils

# Pin the Focal amd64 libarchive fix and verify both Debian packages before installation.
RUN set -eu; \
    if [ "$(dpkg --print-architecture)" = amd64 ]; then \
        version=3.4.0-2ubuntu1.5+getpatched1; \
        pool=https://repo.getpatched.dev/pool/main/l/libarchive; \
        cd /tmp; \
        /usr/lib/apt/apt-helper download-file "$pool/libarchive13_${version}_amd64.deb" libarchive13.deb \
            SHA256:f71baa49a963191c163a846104c6e269c94be66dbec4b7c71391c91c27bd6a06; \
        /usr/lib/apt/apt-helper download-file "$pool/libarchive-tools_${version}_amd64.deb" libarchive-tools.deb \
            SHA256:25ce1a83940c4e44d3df48e5947ceb993d377c9ba0dd21aaa17e82912c9b2ca4; \
        apt-get install -y --no-install-recommends ./libarchive13.deb ./libarchive-tools.deb; \
        rm libarchive13.deb libarchive-tools.deb; \
    else \
        apt-get install -y --no-install-recommends libarchive-tools; \
    fi

# install package builder
RUN gem install dotenv -v 2.8.1 && gem install fpm

COPY build_armada.py /usr/bin/build_armada
RUN chmod +x /usr/bin/build_armada

WORKDIR "/opt/armada"
VOLUME "/opt/armada"
ENTRYPOINT ["/usr/bin/build_armada"]
