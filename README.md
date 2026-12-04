# Kubernetes Lern-Homelab (k3s)

Ein einfacher Kubernetes-Cluster aus 3 alten PCs, zum Lernen.

```
        k8s-master  192.168.44.100   k3s server  ← steuert den Cluster (Control Plane)
          /                \                       k3s-Daten auf der SSD (/var/lib/rancher)
 k8s-worker1 .101      k8s-worker2 .102          k3s agents ← führen die Pods aus
```

| Knoten | CPU | RAM | Platten |
|---|---|---|---|
| k8s-master | i5-4690, 4 Kerne | 15 GB | SSD 233 GB → `/var/lib/rancher` (k3s), HDD 1 TB → System + `/srv/files` (leer, frei) |
| k8s-worker1 | i3-2120T, 2C/4T | 15 GB | SSD 56 GB |
| k8s-worker2 | i3-2120T, 2C/4T | 15 GB | SSD 56 GB |

## Was k3s schon mitbringt

| Komponente | Wofür |
|---|---|
| containerd | Container-Laufzeit |
| Flannel | Pod-Netzwerk zwischen den Knoten (Pods: `10.42.0.0/16`, Services: `10.43.0.0/16`) |
| CoreDNS | DNS im Cluster (`<service>.<namespace>.svc.cluster.local`) |
| Traefik | Ingress-Controller (HTTP/HTTPS von außen auf Services) |
| ServiceLB | einfacher LoadBalancer: `type: LoadBalancer` bekommt die Knoten-IPs |
| local-path | Speicher: PersistentVolumes als Ordner auf dem Knoten |
| metrics-server | `kubectl top nodes` / `kubectl top pods` |

## Vom Laptop aus arbeiten

```bash
export KUBECONFIG=~/.kube/homelab.yaml   # Kontext "homelab"
kubectl get nodes
kubectl get pods -A
```

Tipp: die Zeile in `~/.bashrc` eintragen. Oder beide Configs zusammen nutzen:
`export KUBECONFIG=~/.kube/config:~/.kube/homelab.yaml` und mit
`kubectl config use-context homelab` / `docker-desktop` wechseln.

## Eigene Manifests (`k8s/`)

Hier kommen deine Kubernetes-YAMLs hin. Beispiel:

```bash
kubectl apply -f k8s/nginx-deployment.yml
kubectl get pods -o wide
kubectl delete -f k8s/nginx-deployment.yml
```

## Playbooks (`playbooks/k3s/`)

| Playbook | Was es macht |
|---|---|
| `00-sudo.yml` | sudo ohne Passwort – nur nach einer Neuinstallation, einmalig mit `--ask-become-pass` |
| `01-ssd.yml` | Formatiert die Master-SSD (Label `k3s-data`) und hängt sie unter `/var/lib/rancher` ein. Ist sie schon formatiert, passiert nichts. |
| `02-grundsetup.yml` | Updates, Swap aus, `/etc/hosts`, Firewall (UFW), SSH nur per Key |
| `03-k3s.yml` | Installiert k3s (Version im Inventory), verbindet die Worker, holt die kubeconfig |
| `cluster.yml` | 01 bis 03 nacheinander |

```bash
ansible k3s_cluster -m ping                        # sind alle erreichbar?
ansible-playbook playbooks/k3s/02-grundsetup.yml   # z.B. Updates einspielen
```

Die k3s-Einstellungen jedes Knotens stehen in `/etc/rancher/k3s/config.yaml`.

## Firewall

Auf allen Knoten UFW: eingehend alles blockiert, außer SSH, Heimnetz `192.168.44.0/24`
und das Cluster-interne Netz (10.42/10.43). Aus dem Heimnetz ist also jeder Port erreichbar.

## Cluster komplett entfernen

```bash
ansible server -b -m command -a /usr/local/bin/k3s-uninstall.sh
ansible agents -b -m command -a /usr/local/bin/k3s-agent-uninstall.sh
```
