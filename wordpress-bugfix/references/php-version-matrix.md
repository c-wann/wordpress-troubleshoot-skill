# Plugin PHP Version Compatibility Matrix

## Elementor

| Elementor Version | Min PHP | Max PHP Tested | Notes |
|---|---|---|---|
| 3.8.x | 7.0 | 8.0 | Last version supporting PHP 7.0–7.3 |
| 3.9.x – 3.x latest | 7.4 | 8.2 | |
| 4.x+ | 7.4 | 8.3 | Recommended PHP 8.x |

**Download specific version:**
```
https://downloads.wordpress.org/plugin/elementor.3.8.1.zip
```

## WooCommerce

| WooCommerce Version | Min PHP |
|---|---|
| 7.x | 7.4 |
| 8.x | 7.4 |
| 9.x | 7.4+ |

## Yoast SEO

| Version | Min PHP |
|---|---|
| 20.x+ | 7.2.5 |
| 21.x+ | 7.4 |

## WordPress Core

| WP Version | Min PHP | Recommended |
|---|---|---|
| 6.0–6.2 | 7.2.24 | 8.0+ |
| 6.3+ | 7.2.24 | 8.1+ |
| 6.5+ | 7.2.24 | 8.2+ |

## Upgrading PHP on Ubuntu 18.04

```bash
# Add Ondrej PPA (supports PHP 7.4, 8.x on Ubuntu 18.04)
sudo add-apt-repository ppa:ondrej/php
sudo apt update

# Install PHP 7.4
sudo apt install php7.4-fpm php7.4-mysql php7.4-xml php7.4-curl \
  php7.4-mbstring php7.4-zip php7.4-gd php7.4-intl php7.4-soap

# Update nginx to use new FPM socket
sudo sed -i 's/php7.2-fpm.sock/php7.4-fpm.sock/g' /etc/nginx/sites-enabled/*

# Test and reload
sudo nginx -t && sudo systemctl reload nginx
sudo systemctl restart php7.4-fpm

# Disable old PHP
sudo systemctl stop php7.2-fpm
sudo systemctl disable php7.2-fpm
```
