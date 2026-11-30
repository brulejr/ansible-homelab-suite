wavelog
=======

Deploys [Wavelog](https://www.wavelog.org/), a web logbook for amateur radio
(QSOs, awards, LoTW, eQSL, QRZ and Club Log sync), as one Docker Compose
stack: Wavelog's own image (PHP and Apache, with its cron manager built in)
and MariaDB. The compose file is adapted from the one in Wavelog's
[Docker guide](https://docs.wavelog.org/getting-started/installation/docker/),
with bind mounts under `wavelog_root_dir` instead of volumes.

First install
-------------

Wavelog sets itself up through its web installer, which creates the
database tables and the first user. The role doesn't pre-seed it.

1. Deploy. MariaDB creates the database and its user, with
   `wavelog_db_password`.
2. Open `https://<wavelog_fqdn>/install` at its final address, since the
   installer builds `base_url` from the address it was opened at.
3. On the *Database* tab, the host is `wavelog_db_container_name`
   (`wavelog-db`), and the name, user and password are `wavelog_db_name`,
   `wavelog_db_user` and `wavelog_db_password`.
4. On the *First User* tab, create the admin account.
5. Deploy again. This sets `base_url`, `local_url` and `proxy_ips` in
   `config.php` (see below).

The installer writes `config.php` and `database.php` to `wavelog_config_dir`.
When both exist, the image locks the installer at its next start. The
database password is in `database.php` in plain text, so the role keeps
the directory from other users on the host (mode 0770).

Settings the role keeps
-----------------------

After the install, every deploy sets these lines in `config.php`. Anything
else there is left as the installer or Admin left it.

| Variable | `config.php` key | Why |
| --- | --- | --- |
| `wavelog_base_url` | `base_url` | links and redirects use the public address |
| `wavelog_local_url` | `local_url` | the cron manager calls its jobs inside the container, not through the proxy, where forward-auth would turn them away |
| `wavelog_proxy_ips` | `proxy_ips` | Wavelog trusts `X-Forwarded-For` only from these (Docker's private ranges, where Traefik is) |

Set `wavelog_manage_config: false` to leave `config.php` alone.

Sign-in
-------

Wavelog has its own accounts. It can also sign people in from an OpenID
Connect access token that a proxy such as OAuth2 Proxy forwards in a header
(`auth_header_enable` and `sso.php`; see Wavelog's
[third-party authentication](https://docs.wavelog.org/admin-guide/configuration/thirdparty-authentication/)
guide). Authelia's forward-auth doesn't forward such a token, so the role
doesn't set that up. Behind Traefik's forward-auth, people pass Authelia
first and then sign in to Wavelog.

Forward-auth also covers Wavelog's API (`/index.php/api/...`). Logging
programs that post QSOs with an API key, such as WaveLogGate, can't get
through it.

Scheduled jobs
--------------

The image's cron calls Wavelog's cron manager every minute, which runs the
enabled jobs on their own schedules: LoTW, QRZ, Club Log, HRDLog and eQSL
sync, and the monthly reference-data updates. Turn them on and off under
*Admin → Cron Manager*.

Upgrades and backups
--------------------

Both images are pinned. To upgrade, set `wavelog_image` to a newer release
tag and deploy. Wavelog upgrades its database the next time it's opened.
Back up first: everything is under `wavelog_root_dir`. For a consistent copy
of the database, use
`docker exec wavelog-db mariadb-dump -u wavelog -p wavelog > wavelog.sql`.
