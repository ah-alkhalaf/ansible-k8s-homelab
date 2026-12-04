# CLAUDE.md

Notizen für Claude Code zu diesem Repo. Sprache im Repo: **Deutsch** (Task-Namen,
README, Kommentare) — neue Inhalte bitte ebenfalls auf Deutsch halten.

## Was dieses Repo ist

Ansible für einen **k3s-Lern-Cluster** aus 3 PCs (seit 2026-12-04):
1 Server `k8s-master` (.100) + 2 Agents `k8s-worker1/2` (.101/.102). Details im README.

Ziel des Users: **Kubernetes lernen**. Deshalb einfach halten (kein HA, keine Extras)
und Dienste (Hermes, Monitoring usw.) **nicht unaufgefordert installieren** — die will
der User selbst aufsetzen, um daraus zu lernen. Erklären statt abnehmen.

## Struktur

```
inventory/hosts.yml       Gruppen server, agents, k3s_cluster; k3s_version fest gepinnt
playbooks/k3s/00–03       sudo, ssd, grundsetup, k3s; cluster.yml = 01–03 (idempotent)
k8s/                      eigene Manifests des Users (Lernen) – nicht ungefragt befüllen
```

## Fakten zu den Hosts

- Master-User `k8s-master`, aber Home ist `/home/k8s`.
- Master: OS auf HDD (sdb, LVM), SSD `sda1` Label `k3s-data` → `/var/lib/rancher`.
  `/srv/files` (LVM `ubuntu-vg/data`, ~787 GB HDD) ist leer und frei.
- Alle: SSH nur per Key (`~/.ssh/id_ed25519`), NOPASSWD-sudo, UFW aktiv (LAN erlaubt).
- kubeconfig des Laptops: `~/.kube/homelab.yaml` (Kontext `homelab`);
  `~/.kube/config` ist Docker Desktop — nicht überschreiben.

## Konventionen

- Playbooks so schreiben, dass sie lesbar sind (Kommentare erklären das *Warum*).
- k3s-Einstellungen über `/etc/rancher/k3s/config.yaml`, nicht über Installer-Flags.
- Keine Secrets ins Repo (das Node-Token wird zur Laufzeit gelesen).
