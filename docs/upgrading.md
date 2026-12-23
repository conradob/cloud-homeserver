# Upgrading the stack

How to move the VPS stack (`/var/opt/cloud-homeserver`) to newer versions
without losing data. Last full pass: 2026-12-23.

## Version policy

| Image | Tag | Why |
|---|---|---|
| `traefik` | exact (`v3.8.3`) | Proxy for everything; bump deliberately after reading the [migration guide](https://doc.traefik.io/traefik/migrate/v3/). |
| `nextcloud` | major (`35`) | Nextcloud refuses to skip majors. `latest` can jump two majors after a long gap and leave the instance unbootable. |
| `mariadb` | minor line (`12.3`) | Must stay inside the range the Nextcloud major supports (NC 35: MariaDB ≤ 12.3). `latest` is 13.x. |
| everything else | `latest` | Stateless, or apps that migrate their own DB on start (Sonarr/Radarr/Jellyfin/Authelia). |

`MARIADB_AUTO_UPGRADE=1` runs `mariadb-upgrade` whenever the server version
changes. Without it, the unattended 11.6 → 12.3 bump left `mysql.proc` stale, and
`mariadb-dump --routines` failed.

The MariaDB datadir lives on local disk (`data/mariadb`), **not** on the CIFS
Storage Box. CIFS can't honour `fsync`: InnoDB aborted on
`fdatasync() returned 9`, and Aria system tables failed with "Bad file descriptor".
The old copy is still at `/mnt/media/nextcloud_db` and is no longer used.

## Procedure

```bash
cd /var/opt/cloud-homeserver
B=data/_upgrade-backup-$(date +%Y%m%d); mkdir -p $B

# 1. Back up: one logical dump per database (+ Nextcloud config)
for db in mysql nextcloud photoprism; do
  docker exec mysql_db sh -c "mariadb-dump -uroot -p\"\$MYSQL_ROOT_PASSWORD\" --single-transaction --databases $db" | gzip > $B/db-$db.sql.gz
done
docker exec nextcloud tar czf - -C /var/www/html config > $B/nextcloud-config.tgz

# 2. Pull and recreate
cd compose
docker compose pull --ignore-buildable
docker compose build --pull
docker compose up -d
```

### Nextcloud major upgrades

1. Go to the newest point release of the **current** major first. Use a
   temporary override with `image: nextcloud:<current>`:
   `docker compose -f compose.yaml -f /tmp/override.yaml up -d nextcloud`
2. Check that the store has releases for the next major for every app in
   `occ app:list --shipped=false`.
3. Bump the tag in `compose.yaml` to the next major and `up -d nextcloud`. The
   image entrypoint runs `occ upgrade`.
4. After it finishes:
   ```bash
   occ(){ docker exec -u www-data nextcloud php occ "$@"; }
   occ maintenance:mode --off
   occ db:add-missing-indices && occ db:add-missing-columns && occ db:add-missing-primary-keys
   occ maintenance:repair --include-expensive
   occ app:update --all
   occ setupchecks
   ```
5. Check the MariaDB range the new major supports before bumping `mariadb`.

### Jellyfin major upgrades

- Stop the container and tar `data/jellyfin` first. 10.11 → 12 changes the DB
  schema, and the only way back is a restore.
- Move non-bundled plugins out of `data/jellyfin/plugins/` before starting the
  new version. Then reinstall the build whose `targetAbi` matches, from
  <https://repo.jellyfin.org/files/plugin/manifest.json>. Settings in
  `plugins/configurations/` are kept.
- 12.0 needs a full library scan after the upgrade to restore alternate versions.
  The scheduled scan does this, or start one from Dashboard → Scheduled Tasks.

### Verify

```bash
D=<your-domain>
for h in "" auth. next. jellyfin. sonarr. radarr. deluge. jackett. org. t3-1. t3-2.; do
  printf '%-10s ' "${h:-root}"; curl -s -o /dev/null -w '%{http_code}\n' "https://${h}${D}/"
done   # 302 → Authelia for protected hosts, 200 auth., 302 → /login for next./jellyfin.
docker exec wireguard wg show wg0 latest-handshakes
```

## Host OS: Debian 12 → 13 (trixie)

Bookworm left regular security support in June 2026. It still gets LTS updates,
but the target is trixie. This needs `sudo`, so run it interactively from a
console you can recover from (Hetzner Console / rescue system), ideally after
taking a server snapshot in the Hetzner Cloud UI.

```bash
# phase 1: finish bookworm
sudo apt update && sudo apt full-upgrade && sudo apt --purge autoremove
sudo reboot

# phase 2: release upgrade
sudo sed -i 's/bookworm/trixie/g' /etc/apt/sources.list /etc/apt/sources.list.d/*.list
sudo apt update
sudo apt upgrade --without-new-pkgs
sudo apt full-upgrade          # keep local versions of sshd_config etc. when asked
sudo apt --purge autoremove
sudo reboot

# after reboot
cat /etc/debian_version        # 13.x
docker compose -f /var/opt/cloud-homeserver/compose/compose.yaml ps
```

The Docker repo (`docker.list`) also moves to `trixie stable` through the `sed`.
The CIFS mounts in `/etc/fstab` have no `nofail`, so if the Storage Box is
unreachable at boot, the boot waits for it. Check that both `/mnt/media` and
`/mnt/personal` are mounted before you start the stack.
