# Changelog

## Unreleased

### Upgrade notes (action needed)

- **`server_name` in `apache_vhosts` no longer accepts `*`.** Apache `ServerName` does not support wildcards and the value names per-vhost log files. Use a real hostname (put wildcards in `server_aliases`), or a catch-all becomes `ServerName *` with a literal `*` in `/var/log/httpd/`.
- **Security headers now appear on redirects and error responses.** They moved from `Header set` to `Header always set`, so `30x`, `40x` and `5xx` responses now carry `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy` and `Permissions-Policy` too.
- **The HTTP-to-HTTPS redirect drops the client's port.** A request to a non-standard `apache_listen_http` previously redirected to `https://host:8080:8443/…` or back to the plain port. The `Location` now always carries only `apache_listen_https`.

### Added

- `--check` now works against an unprovisioned host: the module-disable `grep` and `httpd -t` are skipped when `httpd` is not installed yet, and `tls_provided.yml` reports a missing `python3-cryptography` instead of blaming a valid certificate.
- `server_aliases` entries are included automatically in `apache_tls_selfsigned_subject_alt_names` and the default `apache_letsencrypt_domains`, so a vhost answers on its aliases without extra variables.
- `restorecon` now runs on existing base paths derived from `apache_selinux_fcontexts`, with an optional per-entry `restore_path` for complex regex targets. Custom labels outside the document roots take effect without a manual relabel.
- Preflight assertions: `apache_listen_http` and `apache_listen_https` must be distinct ports 1–65535; `ssl_certificates` entries must carry `certificate.content` and `key.content`; `apache_blank_confs` names and vhost `server_name`s must be safe as file names (no `..`, no `*`); `tls_cert_path` and `tls_key_path` must be set together.
- `Validate role variables` now runs for every `apache_*` tag, so a targeted `--tags apache_config` run cannot bypass the path-traversal and input checks.
- Document-root directories are created `root:root 0755` only when missing. An existing `/srv/app` at `0750 root:apache` is left alone instead of being reset on every run.

### Fixed

- Cookie hardening: a `Set-Cookie` attribute whose name starts with `Secure` or `HttpOnly` (e.g. `SecureMode=0`) stopped the `Secure`/`HttpOnly` flags from being appended. The patterns now require a token boundary.
- PHP module stream switching recognised only a plain `[e]` flag, so a default-enabled stream (`[d][e]`) re-ran `dnf module enable` on every converge. It is idempotent now, and stream changes use `switch-to`.
- Relocated document roots given with a trailing slash (`/srv/app/`) produced an unmatched `/srv/app/(/.*)?` file-context rule. Trailing slashes are stripped before labelling.
- The `fapolicyd` trust scan checked `-name '* *'`, which misses spaces in parent directory names. It is `-path '* *'` now, so such files are reported and excluded from the trust file as intended.
- `Update fapolicyd trust` reported `changed` even with `fapolicyd` stopped; it now reports `changed` only when `fapolicyd-cli --update` actually ran.
- `tls_provided.yml` no longer hides missing-library and unexpected errors behind a false "the certificate is not valid PEM"; the underlying message is shown.
- README and example fixes: the `ssl_certificates` example uses `ansible_facts['fqdn']` (no deprecation warning), the tag list includes `apache` and `apache_assert`, and the Testing section mentions the inline `LAB_NODE`/`LAB_STORAGE` fallbacks.
- Molecule coverage: headers are asserted on a 404 as well as a 200, `SecureToken=1` cookies are tested, SELinux enforcing and the `httpd_sys_content_t` label on the relocated root are checked, firewalld's `public` zone ports are asserted, HTTPS is reached on the non-loopback address, and the SAN for a vhost alias is verified over TLS.
- Molecule `provided` scenario: the key-pair rejection fixture now names the certificate the vhost references (any other name tripped the "vhost must name an entry" check first), and the negative-test harness matches the rejection reason inside loop results, which report a generic "One or more items failed" in `msg`.
