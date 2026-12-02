# Navidrome

## What it is
Self-hosted music streaming server — subsonic-compatible, browser/app-based
access to a personal music library.

## Why I added it
To host music library locally and maintain digital independence.

## Deployment
- **Method**: Helm, chart `navidrome` from the `djjudas21` repo
  (`https://djjudas21.github.io/charts/`)
- **Namespace**: media
- **Exposed via**: Traefik IngressRoute — `music.codexasystems.net`,
  existing wildcard TLS cert.
- **Storage**: NFS share for media..
  mounted read-only at `/music`. Config on a 2Gi PVC at `/data`.

## Configuration notes
- `ND_SCANNER_PURGEMISSING: never` — prevents Navidrome from purging the
  library database when files appear missing (e.g. NAS mount not yet ready
  on startup). Files show as unavailable rather than being deleted.
- `ND_MUSICFOLDER: /music` — must match the NFS globalMounts path exactly
  (case-sensitive).
- Init container (`busybox`) blocks Navidrome startup until the NFS mount
  is confirmed live and non-empty. Prevents bad scan cascade on k3s restart.

## Gotchas / issues hit
- **NFS mount timing**: k3s crash caused Navidrome to restart before the NAS
  mount was ready. Navidrome scanned an empty mount, marked all files missing,
  and cascaded into Symfonium wiping its local offline cache on both devices.
  Fixed by: init container + `PurgeMissing: never`.
- **Mount path case sensitivity**: `ND_MUSICFOLDER` must exactly match the
  `globalMounts.path` value — `/music` not `/Music`.

## GitOps
Converted to ArgoCD management. One gotcha worth remembering: the
Application's `chart:` field takes the bare chart name (`navidrome`), not
the Helm-CLI-style `repoalias/chartname` (`djjudas21/navidrome`) — the repo
alias is redundant once `repoURL` is already specified separately, and
including it gets parsed as if it were the chart's actual name, which
doesn't exist under that string.

## Status
- [x] Running stable
- [x] TLS configured
- [x] ArgoCD-managed
- [ ] Backed up / persistent data protected — [confirm status]
- [ ] Monitored — general cluster-wide gap, not unique to this app
