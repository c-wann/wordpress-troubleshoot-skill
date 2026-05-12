---
name: wordpress-bugfix
description: >-
  Diagnose and fix WordPress site issues on Linux servers (nginx + PHP-FPM + MySQL) behind Azure Application Gateway or other reverse proxies. Use when the user wants to: (1) fix 502 Bad Gateway errors, (2) diagnose PHP fatal errors crashing WordPress, (3) deactivate plugins or themes via database when WP-Admin is inaccessible, (4) fix broken site visuals caused by wrong URL generation, (5) fix redirect loops, (6) fix nginx routing mismatches, (7) clear WordPress and nginx caches, (8) troubleshoot Azure App Gateway health probe failures. Triggers: "wordpress 502", "wordpress broken", "wordpress redirect loop", "wordpress plugin crash", "deactivate plugin via database", "wordpress wrong url", "wp-config fix", "nginx wordpress", "wordpress azure app gateway", "wordpress php error", "wordpress cache clear", "wordpress visual broken".
---

# WordPress Bugfix & Troubleshooting

## Quick Diagnosis Flow

```
502 Bad Gateway
  └─► Is nginx running?  → sudo systemctl status nginx
  └─► Is PHP-FPM running? → sudo systemctl status php*-fpm
  └─► Is MySQL running?  → sudo systemctl status mysql
  └─► Check error logs   → sudo tail -50 /var/log/nginx/error.log
                           sudo tail -50 /var/log/php*-fpm.log

Site loads but looks broken (no CSS/images)
  └─► Check asset URLs in page source — are they using wrong host/IP?
  └─► Check WP_HOME / WP_SITEURL in wp-config.php
  └─► Clear all caches (W3TC, nginx FastCGI)

Redirect loop
  └─► Check nginx server_name blocks — is the right domain matched?
  └─► Check wp-force-ssl or other redirect plugins
  └─► Check X-Forwarded-Proto handling in nginx + wp-config.php
```

---

## Must/Prefer/Avoid

### MUST DO
- Always check nginx error log AND PHP-FPM log together — the PHP fatal error is in the PHP log, but the 500 response is in nginx
- When WP-Admin is unreachable, deactivate plugins/themes directly in the MySQL `wp_options` table (`active_plugins` and `template`/`stylesheet`)
- After any wp-config.php or nginx change, always clear **both** the WordPress cache (W3TC/WP Super Cache files) AND the nginx FastCGI cache
- When behind a reverse proxy (Azure App Gateway, nginx proxy, CloudFlare), always hardcode `WP_HOME` and `WP_SITEURL` in wp-config.php — never use `$_SERVER['HTTP_HOST']` dynamically
- Always test nginx config before reloading: `sudo nginx -t && sudo nginx -s reload`

### PREFER
- Fix the underlying PHP version incompatibility rather than downgrading plugins long-term
- Use `wp-config.php` constants (`WP_HOME`, `WP_SITEURL`) over database values — they always take precedence
- Use `WP-CLI` (`wp plugin deactivate`, `wp cache flush`) when SSH access is available
- When sudo is broken (PAM conflict), use PHP CLI as the web user: `sudo -u www-data php -r "..."` or PHP's `proc_open("sudo -S cmd")` piping password via stdin

### AVOID
- Never set `WP_HOME`/`WP_SITEURL` dynamically from `$_SERVER['HTTP_HOST']` when behind a proxy — the proxy may not forward the Host header correctly
- Don't restart PHP-FPM/nginx without checking the config first — a broken config will take down all sites on the server
- Don't clear the nginx FastCGI cache with `rm -rf` on the whole `/var/cache/nginx/` — use `find /var/cache/nginx/ -type f -delete` to be safe

---

## 1. PHP Fatal Error → 500/502

**Symptom**: nginx error log shows `FastCGI sent in stderr: "PHP message: PHP Fatal error"`, site returns 500/502.

**Common causes**:
- Plugin/theme requires PHP version higher than installed (e.g., Elementor 3.9+ requires PHP 7.4+, server has PHP 7.2)
- Syntax error in a plugin file after update

**Diagnosis**:
```bash
sudo tail -100 /var/log/nginx/error.log | grep "PHP Fatal"
sudo tail -100 /var/log/php7.2-fpm.log | grep -i "fatal\|error"
php --version
```

**Fix options**:
1. Upgrade PHP (recommended)
2. Deactivate the offending plugin via DB (see section 2)
3. Downgrade the plugin to a compatible version (e.g., Elementor 3.8.x supports PHP 7.2)

**Downgrade plugin via WP-CLI**:
```bash
wp plugin install elementor --version=3.8.1 --force --allow-root
```

**Downgrade plugin manually** (when no WP-CLI):
```bash
cd /var/www/yoursite.com/wp-content/plugins
sudo mv elementor elementor-backup
sudo wget -O /tmp/elementor.zip https://downloads.wordpress.org/plugin/elementor.3.8.1.zip
sudo unzip /tmp/elementor.zip -d .
sudo chown -R www-data:www-data elementor
```

---

## 2. Deactivate Plugin/Theme via Database

Use when WP-Admin is inaccessible (500 error) and you need to deactivate a plugin or switch themes.

**Deactivate specific plugins**:
```bash
mysql -u DB_USER -p'DB_PASS' DB_NAME -e "
SELECT option_value FROM wp_options WHERE option_name='active_plugins'\G"

# Then update — remove specific plugin(s) by editing the serialized array
# Easiest with PHP:
php -r "
\$m = new mysqli('localhost','DB_USER','DB_PASS','DB_NAME');
\$r = \$m->query(\"SELECT option_value FROM wp_options WHERE option_name='active_plugins'\");
\$row = \$r->fetch_assoc();
\$plugins = unserialize(\$row['option_value']);
\$plugins = array_filter(\$plugins, function(\$p) {
    return strpos(\$p, 'elementor') === false; // remove elementor plugins
});
\$plugins = array_values(\$plugins);
\$m->query(\"UPDATE wp_options SET option_value='\".\$m->real_escape_string(serialize(\$plugins)).\"' WHERE option_name='active_plugins'\");
echo 'Done. Active: '.count(\$plugins).PHP_EOL;
"
```

**Switch theme via DB** (when theme causes fatal error):
```bash
mysql -u DB_USER -p'DB_PASS' DB_NAME -e "
UPDATE wp_options SET option_value='twentytwentythree'
WHERE option_name IN ('template','stylesheet');"
```

**Find DB credentials**:
```bash
grep -E "DB_NAME|DB_USER|DB_PASSWORD|DB_HOST" /var/www/SITE/wp-config.php
```

---

## 3. Wrong URLs / Broken Visuals Behind Reverse Proxy

**Symptom**: Site loads (200 OK) but CSS/JS/images are broken. Inspecting source shows assets using server IP (`https://10.x.x.x/`) or wrong port instead of the domain name.

**Root cause**: `wp-config.php` uses dynamic `$_SERVER['HTTP_HOST']` for `WP_HOME`/`WP_SITEURL`, but the reverse proxy sends requests to the backend without the correct `Host` header.

**Diagnosis**:
```bash
# Check what wp-config.php uses for site URL
grep -n "WP_HOME\|WP_SITEURL\|HTTP_HOST" /var/www/SITE/wp-config.php
```

**Fix — hardcode in wp-config.php**:
```php
// Add BEFORE "That's all, stop editing!" line
define('WP_HOME', 'https://yourdomain.com');
define('WP_SITEURL', 'https://yourdomain.com');

// Azure App Gateway / load balancer HTTPS detection
if (!empty($_SERVER['HTTP_X_FORWARDED_PROTO']) && $_SERVER['HTTP_X_FORWARDED_PROTO'] === 'https') {
    $_SERVER['HTTPS'] = 'on';
}
```

**Fix — nginx (pass correct headers to PHP-FPM)**:
```nginx
location ~ \.php$ {
    fastcgi_pass unix:/var/run/php/php7.4-fpm.sock;
    fastcgi_param HTTPS on;                          # tell WP it's HTTPS
    fastcgi_param HTTP_HOST yourdomain.com;          # force correct host
    include snippets/fastcgi-php.conf;
}
```

**After fixing wp-config.php — always clear cache**:
```bash
# W3 Total Cache
sudo find /var/www/SITE/wp-content/cache/ -type f -not -name 'index.html' -delete

# nginx FastCGI cache
sudo find /var/cache/nginx/ -type f -delete
```

---

## 4. Nginx Server Block Routing Issues

**Symptom**: HTTPS requests for `site-a.com` return content from `site-b.com`, or the wrong PHP errors appear.

**Root cause**: nginx matches server blocks by `server_name`. If a domain doesn't have a matching HTTPS (port 443) block, requests fall through to the `default_server` or alphabetically first block.

**Diagnosis**:
```bash
# List all enabled server blocks and their listen/server_name
grep -r "listen\|server_name" /etc/nginx/sites-enabled/ | grep -v "^Binary"

# Test which block handles a specific domain
curl -sI -k https://SERVER_IP -H "Host: yourdomain.com" | head -5
```

**Fix — add missing HTTPS server block**:
```nginx
server {
    listen 443 ssl;
    server_name yourdomain.com www.yourdomain.com;

    ssl_certificate /etc/letsencrypt/live/yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/yourdomain.com/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;

    root /var/www/yourdomain.com;
    index index.php;

    location / { try_files $uri $uri/ /index.php?$args; }
    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php7.4-fpm.sock;
        include snippets/fastcgi-php.conf;
        fastcgi_param HTTPS on;
    }
}
```

**Fix — add safe default server** (for App Gateway health probes):
```nginx
# Named 000-default-XX so it loads first (alphabetically)
server {
    listen 443 ssl default_server;
    server_name _;
    ssl_certificate /path/to/cert.pem;
    ssl_certificate_key /path/to/key.pem;
    return 200 "OK";
    add_header Content-Type text/plain;
}
```

---

## 5. Azure App Gateway Specific Issues

### Health Probe Failing → 502

The App Gateway sends `GET /` to the backend pool on **HTTP port 80** without a `Host` header (or with the backend IP as host). If no default server returns 200, the health probe fails → all traffic returns 502.

**Fix**: Add a default HTTP server that returns 200:
```nginx
server {
    listen 80 default_server;
    server_name _;
    return 200 "OK";
    add_header Content-Type text/plain;
}
```

**Or** make the default server serve your WordPress site:
```nginx
server {
    listen 80 default_server;
    server_name _;
    root /var/www/yoursite.com;
    index index.php;
    location / { try_files $uri $uri/ /index.php?$args; }
    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php7.4-fpm.sock;
        include snippets/fastcgi-php.conf;
        fastcgi_param HTTPS on;
    }
}
```

### Redirect Loop with Next.js/Node.js Behind App Gateway

When nginx proxies to a Node.js app (port 3000) and the Node app redirects HTTP→HTTPS, a loop occurs because the App Gateway sends HTTPS requests to the backend as HTTP.

**Fix** — pass `X-Forwarded-Proto` to the upstream app:
```nginx
server {
    listen 80;
    server_name yourdomain.com www.yourdomain.com;

    # Detect if original request was HTTPS (App Gateway sets this)
    set $is_https 0;
    if ($http_x_forwarded_proto = "https") { set $is_https 1; }

    location / {
        if ($is_https = 0) {
            return 301 https://www.yourdomain.com$request_uri;
        }
        proxy_pass http://localhost:3000;
        proxy_set_header Host www.yourdomain.com;
        proxy_set_header X-Forwarded-Proto https;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

---

## 6. Sudo Broken / No Write Access to Web Files

**Symptom**: `sudo` prompts for password even with `NOPASSWD` in sudoers, or rejects the correct password. Web files are owned by `www-data` and the SSH user can't modify them.

**Workaround — PHP proc_open trick** (PHP CLI runs as the SSH user, can sudo):
```php
<?php
function sudo_run($cmd, $password) {
    $desc = [0=>['pipe','r'], 1=>['pipe','w'], 2=>['pipe','w']];
    $proc = proc_open("sudo -S $cmd", $desc, $pipes);
    fwrite($pipes[0], "$password\n");
    fclose($pipes[0]);
    $out = stream_get_contents($pipes[1]);
    $err = stream_get_contents($pipes[2]);
    proc_close($proc);
    return $out . $err;
}

echo sudo_run("cp /tmp/newfile.conf /etc/nginx/sites-enabled/mysite", "YourPassword");
echo sudo_run("nginx -s reload", "YourPassword");
```

**Workaround — run as www-data**:
```bash
sudo -u www-data wp plugin deactivate elementor --path=/var/www/site
```

---

## 7. Cache Clearing Checklist

When WordPress displays stale content or wrong URLs after a config change:

```bash
# 1. W3 Total Cache / WP Super Cache (disk files)
sudo find /var/www/SITE/wp-content/cache/ -type f -not -name 'index.html' -delete
sudo find /var/www/SITE/wp-content/cache/ -mindepth 1 -type d -empty -delete

# 2. nginx FastCGI cache
sudo find /var/cache/nginx/ -type f -delete    # path from fastcgi_cache_path in nginx.conf
# OR
sudo nginx -s reload    # flushes in-memory cache zones

# 3. PHP OPcache (if enabled)
php -r "opcache_reset();"
# OR: sudo systemctl restart php7.4-fpm

# 4. WP-CLI (if available)
wp cache flush --path=/var/www/SITE
wp rewrite flush --path=/var/www/SITE
```

---

## 8. Common WordPress DB Queries

```sql
-- Check site URL settings
SELECT option_name, option_value FROM wp_options
WHERE option_name IN ('siteurl', 'home', 'active_plugins', 'template', 'stylesheet');

-- List active plugins (serialized)
SELECT option_value FROM wp_options WHERE option_name = 'active_plugins';

-- Check for redirect plugins
SELECT option_name, option_value FROM wp_options
WHERE option_name LIKE '%redirect%' OR option_name LIKE '%force_ssl%';

-- Find all tables (useful when table prefix is unknown)
SHOW TABLES;
```

---

## References
- [references/php-version-matrix.md](references/php-version-matrix.md) — Plugin PHP compatibility
- [references/nginx-wordpress-template.md](references/nginx-wordpress-template.md) — Complete nginx config template
