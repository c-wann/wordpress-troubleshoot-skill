# Complete nginx + WordPress Config Template

## Single WordPress Site (Behind Azure App Gateway / Reverse Proxy)

### `/etc/nginx/sites-enabled/yoursite.com` (HTTP → HTTPS redirect)

```nginx
server {
    listen 80;
    server_name yoursite.com www.yoursite.com;
    return 301 https://www.yoursite.com$request_uri;
}
```

### `/etc/nginx/sites-enabled/yoursite.com.ssl` (HTTPS / WordPress)

```nginx
fastcgi_cache_path /var/cache/nginx/yoursite levels=1:2 keys_zone=YOURSITE_CACHE:16m inactive=60m max_size=256m;

server {
    listen 443 ssl;
    server_name yoursite.com www.yoursite.com;

    ssl_certificate /etc/letsencrypt/live/yoursite.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/yoursite.com/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

    root /var/www/yoursite.com;
    index index.php index.html;

    # Cache skip conditions
    set $skip_cache 0;
    if ($request_method = POST)          { set $skip_cache 1; }
    if ($query_string != "")             { set $skip_cache 1; }
    if ($request_uri ~* "(/wp-admin/|/xmlrpc.php|wp-login.php|/feed/|index.php)") { set $skip_cache 1; }
    if ($http_cookie ~* "comment_author|wordpress_[a-f0-9]+|wp-postpass|wordpress_logged_in") { set $skip_cache 1; }

    location / {
        try_files $uri $uri/ /index.php?$args;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/var/run/php/php7.4-fpm.sock;
        fastcgi_param HTTPS on;
        fastcgi_cache YOURSITE_CACHE;
        fastcgi_cache_valid 200 60m;
        fastcgi_cache_bypass $skip_cache;
        fastcgi_no_cache $skip_cache;
        add_header X-Cache $upstream_cache_status;
    }

    location ~ /\.ht { deny all; }
}
```

### `/etc/nginx/sites-enabled/000-default-80` (App Gateway health probe)

```nginx
server {
    listen 80 default_server;
    server_name _;
    root /var/www/yoursite.com;
    index index.php;

    location / { try_files $uri $uri/ /index.php?$args; }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/var/run/php/php7.4-fpm.sock;
        fastcgi_param HTTPS on;
    }

    location ~ /\.ht { deny all; }
}
```

---

## wp-config.php — Reverse Proxy Additions

Add these lines **before** `/* That's all, stop editing! */`:

```php
// === Reverse Proxy / Azure App Gateway Fix ===

// Always use the correct public URL (never dynamic HTTP_HOST)
define('WP_HOME',    'https://yoursite.com');
define('WP_SITEURL', 'https://yoursite.com');

// Tell WordPress HTTPS is active (SSL terminated at proxy)
if (!empty($_SERVER['HTTP_X_FORWARDED_PROTO']) && $_SERVER['HTTP_X_FORWARDED_PROTO'] === 'https') {
    $_SERVER['HTTPS'] = 'on';
}

// Optionally force the host (prevents IP-based URL generation)
// $_SERVER['HTTP_HOST'] = 'yoursite.com';
```

---

## Next.js / Node.js App Behind App Gateway

```nginx
server {
    listen 80;
    server_name yourdomain.com www.yourdomain.com;

    set $is_https 0;
    if ($http_x_forwarded_proto = "https") { set $is_https 1; }

    location / {
        if ($is_https = 0) {
            return 301 https://www.yourdomain.com$request_uri;
        }
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host www.yourdomain.com;
        proxy_set_header X-Forwarded-Proto https;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_cache_bypass $http_upgrade;
    }
}
```
