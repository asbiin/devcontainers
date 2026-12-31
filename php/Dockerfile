# Update the VARIANT arg in docker-compose.yml to pick a PHP version: 8, 8.0, 8.1
ARG VARIANT=8
FROM mcr.microsoft.com/devcontainers/php:${VARIANT}

# Install packages
RUN set -eux; \
    \
    apt-get update; \
    apt-get install -y --no-install-recommends \
        sqlite3 \
    ; \
    apt-get distclean

# Update args in docker-compose.yaml to set the UID/GID of the "vscode" user.
ARG USER_UID=1000
ARG USER_GID=$USER_UID
RUN if [ "$USER_GID" != "1000" ] || [ "$USER_UID" != "1000" ]; then \
        groupmod --gid $USER_GID vscode \
        && usermod --uid $USER_UID --gid $USER_GID vscode \
        && chmod -R $USER_UID:$USER_GID /home/vscode \
        && chmod -R $USER_UID:root /usr/local/share/nvm; \
    fi

# [Optional] Install a version of Node.js using nvm for front end dev
ARG INSTALL_NODE="true"
ARG NODE_VERSION="lts/*"
RUN if [ "${INSTALL_NODE}" = "true" ]; then bash -c "source /usr/local/share/nvm/nvm.sh && nvm install ${NODE_VERSION}"; fi

ARG pieVersion=1.6.4
ARG pieDigest=16e87b4e3870dc3045690afaf0b6833dab4af23b418cebd121aedb96ffe1946d
ARG ApcuVersion=5.2.0
ARG IgbinaryVersion=3.2.17RC1
ARG MemcachedVersion=3.4.0
ARG RedisVersion=6.3.0

RUN set -eux; \
    \
    savedAptMark="$(apt-mark showmanual)"; \
    \
    apt-get update; \
    apt-get install -y --no-install-recommends \
        libcurl4-openssl-dev \
        libfreetype6-dev \
        libgmp-dev \
        libicu-dev \
        libjpeg62-turbo-dev \
        liblz4-dev \
        libmemcached-dev \
        libpng-dev \
        libpq-dev \
        libssl-dev \
        libtool \
        libwebp-dev \
        libxml2-dev \
        libzip-dev \
        unzip \
    ; \
    \
    debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)"; \
    if [ ! -e /usr/include/gmp.h ]; then ln -s /usr/include/$debMultiarch/gmp.h /usr/include/gmp.h; fi;\
    docker-php-ext-configure intl; \
    docker-php-ext-configure gd --with-jpeg --with-freetype --with-webp; \
    docker-php-ext-configure gmp; \
    docker-php-ext-install -j$(nproc) \
        bcmath \
        intl \
        gd \
        gmp \
        mysqli \
        pdo_mysql \
        pdo_pgsql \
        soap \
        zip \
    ; \
	curl --proto '=https' -fsSL https://github.com/php/pie/releases/download/${pieVersion}/pie.phar -o /tmp/pie.phar; \
	echo "${pieDigest} /tmp/pie.phar" | sha256sum --strict --check -; \
    \
    php /tmp/pie.phar install --no-cache \
        apcu/apcu:${ApcuVersion} \
        igbinary/igbinary:${IgbinaryVersion} \
        php-memcached/php-memcached:${MemcachedVersion} \
        --enable-memcached-igbinary \
        phpredis/phpredis:${RedisVersion} \
        --enable-redis-igbinary --enable-redis-zstd --enable-redis-lz4 --with-liblz4=/usr \
    ; \
    rm -f /tmp/pie.phar; \
    docker-php-ext-enable \
        apcu \
        igbinary \
        memcached \
        redis \
    ; \
    \
# reset apt-mark's "manual" list so that "purge --auto-remove" will remove all build dependencies
    apt-mark auto '.*' > /dev/null; \
    apt-mark manual $savedAptMark; \
    ldd "$(php -r 'echo ini_get("extension_dir");')"/*.so \
		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' \
        | sort -u \
        | xargs -r dpkg-query --search \
        | cut -d: -f1 \
        | sort -u \
        | xargs -rt apt-mark manual; \
    \
    apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; \
    apt-get distclean

# Opcache
ENV PHP_OPCACHE_VALIDATE_TIMESTAMPS="0" \
    PHP_OPCACHE_MAX_ACCELERATED_FILES="20000" \
    PHP_OPCACHE_MEMORY_CONSUMPTION="192" \
    PHP_OPCACHE_MAX_WASTED_PERCENTAGE="10"
# Limits
ENV PHP_MEMORY_LIMIT="512M" \
    PHP_UPLOAD_LIMIT="512M"
RUN set -eux; \
    \
    # OPcache is built into PHP from 8.5 on, and an extension to enable before
    if ! php -r 'exit(extension_loaded("Zend OPcache") ? 0 : 1);'; then \
        docker-php-ext-enable opcache; \
    fi; \
    { \
        echo '[opcache]'; \
        echo 'opcache.enable=1'; \
        echo 'opcache.revalidate_freq=0'; \
        echo 'opcache.validate_timestamps=${PHP_OPCACHE_VALIDATE_TIMESTAMPS}'; \
        echo 'opcache.max_accelerated_files=${PHP_OPCACHE_MAX_ACCELERATED_FILES}'; \
        echo 'opcache.memory_consumption=${PHP_OPCACHE_MEMORY_CONSUMPTION}'; \
        echo 'opcache.max_wasted_percentage=${PHP_OPCACHE_MAX_WASTED_PERCENTAGE}'; \
        echo 'opcache.interned_strings_buffer=16'; \
        echo 'opcache.fast_shutdown=1'; \
    } > ${PHP_INI_DIR}/conf.d/opcache-recommended.ini; \
    \
    echo 'apc.enable_cli=1' >> ${PHP_INI_DIR}/conf.d/docker-php-ext-apcu.ini; \
    \
    { \
        echo 'apc.serializer=igbinary'; \
        echo 'session.serialize_handler=igbinary'; \
        echo 'session.upload_progress.enabled=0'; \
    } >> "${PHP_INI_DIR}/conf.d/docker-php-ext-igbinary.ini"; \
    \
    { \
        echo 'memory_limit=${PHP_MEMORY_LIMIT}'; \
        echo 'upload_max_filesize=${PHP_UPLOAD_LIMIT}'; \
        echo 'post_max_size=${PHP_UPLOAD_LIMIT}'; \
    } > ${PHP_INI_DIR}/conf.d/limits.ini;

RUN set -eux; \
    \
    a2enmod headers rewrite remoteip; \
    { \
        echo RemoteIPHeader X-Real-IP; \
        echo RemoteIPTrustedProxy 10.0.0.0/8; \
        echo RemoteIPTrustedProxy 172.16.0.0/12; \
        echo RemoteIPTrustedProxy 192.168.0.0/16; \
    } > "${APACHE_CONFDIR}/conf-available/remoteip.conf"; \
    a2enconf remoteip

# set apache config LimitRequestBody
ENV APACHE_BODY_LIMIT=1073741824
RUN set -eux; \
    \
    { \
        echo 'LimitRequestBody ${APACHE_BODY_LIMIT}'; \
    } > "${APACHE_CONFDIR}/conf-available/apache-limits.conf"; \
    a2enconf apache-limits

# Install yarn globally
RUN npm install -g --unsafe-perm yarn

# Install bun
RUN npm install -g --unsafe-perm bun
