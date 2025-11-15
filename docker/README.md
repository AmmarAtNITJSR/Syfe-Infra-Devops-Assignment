# Docker Images

This directory contains the custom Dockerfiles for the project components.

## Nginx (OpenResty with Lua)

The `nginx/Dockerfile` builds a custom OpenResty image with Lua support, compiled with the following options as required:
- `--with-pcre-jit`
- `--with-ipv6`
- `--without-http_redis2_module`
- `--with-http_iconv_module`
- `--with-http_postgres_module`
- `-j8`

It includes a basic `nginx.conf` for proxying requests to the WordPress service.

## WordPress

The `wordpress/Dockerfile` is based on the official `wordpress:6.4.3-php8.2-apache` image and includes additional PHP extensions like `zip` and `gd` for better production readiness.

## MySQL

For the MySQL database, the standard official MySQL Docker image will be used in the Kubernetes deployment for simplicity and stability, as no custom requirements were specified for the database image.
