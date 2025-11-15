# Use a base image with necessary build tools
FROM ubuntu:22.04

# Set environment variables
ENV OPENRESTY_VERSION 1.25.3.1
ENV LUAJIT_VERSION 2.1.0-beta3
ENV NGINX_PREFIX /opt/openresty

# Install dependencies for OpenResty and LuaJIT compilation
RUN apt-get update && apt-get install -y \
    build-essential \
    libpcre3 libpcre3-dev \
    zlib1g zlib1g-dev \
    libssl-dev \
    wget \
    git \
    libpq-dev \
    && rm -rf /var/lib/apt/lists/*

# Download and install OpenResty
WORKDIR /tmp
RUN wget https://openresty.org/download/openresty-$OPENRESTY_VERSION.tar.gz && \
    tar -xzvf openresty-$OPENRESTY_VERSION.tar.gz && \
    cd openresty-$OPENRESTY_VERSION && \
    ./configure --prefix=$NGINX_PREFIX \
        --with-pcre-jit \
        --with-ipv6 \
        --without-http_redis2_module \
        --with-http_iconv_module \
        --with-http_postgres_module \
        -j8 && \
    make && \
    make install && \
    rm -rf /tmp/*

# Add a simple Nginx configuration file
COPY nginx.conf $NGINX_PREFIX/nginx/conf/nginx.conf
COPY proxy.lua $NGINX_PREFIX/nginx/conf/proxy.lua

# Expose port 80
EXPOSE 80

# Start OpenResty
CMD ["/opt/openresty/nginx/sbin/nginx", "-g", "daemon off;"]
