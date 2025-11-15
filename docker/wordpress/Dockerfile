# Use the official WordPress image as a base
FROM wordpress:6.4.3-php8.2-apache

# Install necessary extensions for a production-grade setup (e.g., for image processing)
RUN apt-get update && apt-get install -y \
    libzip-dev \
    libpng-dev \
    libjpeg-dev \
    libfreetype6-dev \
    && rm -rf /var/lib/apt/lists/*

# Install and enable required PHP extensions
RUN docker-php-ext-install zip gd

# Clean up
RUN apt-get clean && rm -rf /var/lib/apt/lists/*

# The base image already handles the WordPress setup and entrypoint.
# No further customization is strictly needed for a basic setup.
