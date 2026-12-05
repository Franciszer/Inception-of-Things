# Inception of Things

Kubernetes labs from the École 42 curriculum: K3s clusters on Vagrant VMs, Traefik ingress, and GitOps delivery with K3d and Argo CD.

## Overview

Three self-contained environments driven by shell provisioning and a Makefile, rebuildable on a local machine. The first two run on Vagrant and VirtualBox; the third on Docker-backed K3d.

## What each part does

**p1 — Two-node K3s.** Two Ubuntu 22.04 VirtualBox VMs on a host-only network: a 2 vCPU / 2 GB server and a 1 vCPU / 1 GB agent. The server installs K3s and publishes its node token into the synced `/vagrant` folder; the agent polls for it and joins over the API port.

**p2 — Workload and ingress.** One K3s VM with bundled Traefik and CoreDNS. The manifest defines an `iot` namespace, a ConfigMap, a one-replica echo-server Deployment with a readiness probe and resource limits, a ClusterIP Service, and a Traefik Ingress on a `nip.io` hostname for host-header routing. The VM address is rendered in at provisioning time.

**p3 — K3d and Argo CD.** A K3d cluster with one server and three agents on host port 80. Argo CD is installed from its upstream manifest; a declarative `Application` then syncs a workload from an external Git repository into `dev` with automated sync, pruning and self-healing. UI and app use `kubectl port-forward`.

**bonus** — placeholder only.

## Highlights

- Multi-VM Vagrant topology with host-only networking, fixed resources and per-machine providers.
- K3s join automated end to end: token shared through the synced folder, agent retrying until present.
- Traefik ingress with `nip.io` wildcard DNS for host-based routing.
- GitOps through a declarative Argo CD `Application` with auto-sync, prune and self-heal.
- Guarded, bounded shell: `systemctl`/`swapon` checks and retry/timeout waits keep provisioning from hanging.
- Makefile targets wrapping cluster creation, namespace cleanup and destruction.

## Prerequisites

Vagrant, VirtualBox, `kubectl`; Docker and `k3d` for p3, whose setup targets Linux via `apt-get`/`sudo`.

## Running

```bash
cd p1 && vagrant up
cd p2 && vagrant up
cd p3 && make
cd p3 && make clean
cd p3 && make fclean
```

`vagrant status` lists node names for `vagrant ssh`.

## Verification

- **p1:** `kubectl get nodes` shows two Ready nodes.
- **p2:** `kubectl -n iot get deploy,po,svc,ing` shows the Deployment at 1/1 and the Ingress host; `curl -H 'Host: echo.<vm-ip>.nip.io' http://<vm-ip>/` returns the echo JSON with the ConfigMap message. `p2/output.log` records this.
- **p3:** `kubectl -n argocd get pods` and `get application` show Argo CD health and sync state; `kubectl -n dev get all` shows the workload.

## Notes

- `p1/scripts/server.sh` and `worker.sh` are standalone variants unused by `vagrant up`; they fetch the token over SSH and hardcode other names.
- `launch_k3d.sh` fixes the cluster name while `make fclean` deletes one named after the current user, so it may miss; `confs/argocd/ingress.yaml` is an Argo CD `Application`, not an Ingress.
- p3 depends on the external repository and path in that `Application`; the admin password comes from the cluster secret, never the repo.
