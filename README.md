# DevSecOps, CI/CD & Kubernetes Demo

This repository contains the source files for the live demo from the **Software Engineering** (_Inginerie Software_) course, **Lecture 7 (DevSecOps)**.

Everything we ran live during the lecture is included here so you can spin up a real multi-node Kubernetes cluster on your own laptop (using **kind** + **Docker** or **Podman**), break things safely, and clean everything up when you're done. No cloud account or credit card required!

---

## What You'll Explore

1. **Part 1 — Kubernetes Basics (`kindnet` default networking):**
   * Spin up a 3-node local cluster and explore it visually with **Headlamp**.
   * Build up core primitives one by one: **`Pod`** → **`ConfigMap` + `Deployment`** → **`NodePort Service`** (including live load balancing across Pods).
2. **Part 2 — Microservices, eBPF Security & GitOps (Cilium + Argo CD):**
   * Deploy Google's 11-service **Online Boutique** app with **Cilium** (eBPF networking) and **Hubble UI** (live traffic map).
   * **Experiment A:** Exploit Kubernetes' flat default networking, then lock it down with a **`CiliumNetworkPolicy`**.
   * **Experiment B:** Enforce shift-left guardrails at the API server with a native **`ValidatingAdmissionPolicy`**.
   * **Experiment C:** Deploy via GitOps with **Argo CD** and watch it automatically revert manual configuration drift.
3. **Part 3 — Starter GitHub Actions CI/CD Workflow:**
   * A ready-to-adapt CI/CD + Trivy container scanning workflow ([`examples/github-actions-ci.yml`](examples/github-actions-ci.yml)) for your semester project.

---

## Repository Structure

```text
.
├── cilium/
│   └── values.yaml                        # Cilium Helm values (Hubble + Hubble UI enabled)
├── examples/
│   └── github-actions-ci.yml              # Starter GitHub Actions CI + Trivy scan workflow
├── kind/
│   ├── kind-config-basics.yaml            # Part 1 cluster: 3 nodes, default CNI, port 8081 -> 30080
│   └── kind-config-cilium.yaml            # Part 2 cluster: 3 nodes, default CNI disabled for Cilium
├── kubernetes/
│   ├── argocd/
│   │   └── 01-guestbook-app.yaml          # Part 2, Exp C: Argo CD Application with selfHeal: true
│   ├── basics/
│   │   ├── 01-pod.yaml                    # Step 1: Standalone Pod (nginx)
│   │   ├── 02-deployment.yaml             # Step 2: ConfigMap + Deployment (shows Pod name & IP)
│   │   └── 03-service.yaml                # Step 3: NodePort Service load-balancing across Pods
│   ├── metrics-server/                    # Metrics Server + kind TLS patch (for Headlamp CPU/RAM graphs)
│   ├── online-boutique/                   # Pre-downloaded Online Boutique manifests
│   └── security/
│       ├── 01-attacker-pod.yaml           # BusyBox pod (app: rogue-adservice) for Exp A
│       ├── 02-redis-network-policy.yaml   # Exp A: CiliumNetworkPolicy locking down redis-cart:6379
│       ├── 03-admission-policy.yaml       # Exp B: ValidatingAdmissionPolicy (CEL) blocking root/privileged pods
│       └── 04-bad-pod.yaml                # Exp B: Intentionally insecure Pod rejected by the API server
└── README.md
```

---

## Prerequisites

Install these tools on your machine before starting:

* **Container engine:** [Docker Desktop](https://www.docker.com/products/docker-desktop/) (Windows/macOS) or Docker Engine (Linux) — *Linux Podman users, see the note below*.
* **Kubernetes tools:**
  * [`kind`](https://kind.sigs.k8s.io/docs/user/quick-start/#installation) (runs Kubernetes nodes as containers)
  * [`kubectl`](https://kubernetes.io/docs/tasks/tools/) (Kubernetes CLI)
  * [`helm`](https://helm.sh/docs/intro/install/) (Kubernetes package manager, used to install Cilium in Part 2)
* **Cluster UI:** [`Headlamp`](https://headlamp.dev/) desktop app *(replaces the deprecated/archived `kubernetes-dashboard`)*.

> **Memory tip:** Part 1 is very lightweight (~1–2 GB RAM). Part 2 runs Cilium, Hubble, Metrics Server, Online Boutique, and Argo CD (~4–6 GB RAM recommended). If using Docker Desktop on Windows/macOS, make sure at least 6 GB RAM is allocated to Docker in Settings → Resources.

<details>
<summary><strong>Linux Podman users: read this before running the commands</strong></summary>

1. Tell `kind` to use Podman in every terminal tab:
   ```bash
   export KIND_EXPERIMENTAL_PROVIDER=podman
   ```
2. Verify **cgroups v2** is active (required for `kind` + Cilium):
   ```bash
   podman info --format 'cgroups={{.Host.CgroupsVersion}} rootless={{.Host.Security.Rootless}}'
   ```
3. If multi-node `kind` hits `inotify` limits:
   ```bash
   sudo sysctl -w fs.inotify.max_user_watches=524288 fs.inotify.max_user_instances=8192
   ```
4. **Part 1** works fine with rootless Podman. **Part 2 (Cilium)** needs **rootful Podman** because Linux blocks mounting `/sys/fs/bpf` and loading eBPF programs inside rootless user namespaces (`mount: /sys/fs/bpf: permission denied`). For Part 2 on Podman:
   * If UFW is enabled on your host, allow traffic on Podman's `podman1` bridge so worker nodes can reach `aardvark-dns` (port `53`) and `control-plane:6443`:
     ```bash
     sudo ufw allow in on podman1
     sudo ufw route allow in on podman1
     sudo ufw route allow out on podman1
     sudo ufw reload
     ```
   * Create the Part 2 cluster with `sudo` and write a user-owned kubeconfig:
     ```bash
     sudo KIND_EXPERIMENTAL_PROVIDER=podman kind create cluster \
       --config kind/kind-config-cilium.yaml \
       --kubeconfig /tmp/lecture-demo.kubeconfig
     sudo chown "$USER:$USER" /tmp/lecture-demo.kubeconfig
     export KUBECONFIG=/tmp/lecture-demo.kubeconfig
     ```
   * Delete it afterwards with `sudo KIND_EXPERIMENTAL_PROVIDER=podman kind delete cluster --name lecture-demo` (and optionally `sudo podman system prune -a --volumes -f`).

</details>

---

## Part 1: Kubernetes Basics (`lecture-basics`)

In Part 1, you'll create a plain 3-node cluster with default networking (`kindnet`), inspect its control plane, and build up **Pod → ConfigMap + Deployment → Service**.

### 1. Create the Cluster & Inspect the Control Plane

```bash
kind create cluster --config kind/kind-config-basics.yaml
kubectl get nodes
kubectl get pods -A
```

**What to notice:**
* `lecture-basics-control-plane` and two workers (`lecture-basics-worker`, `lecture-basics-worker2`) are just containers running on your machine (`docker ps` to verify!).
* Inside the `kube-system` namespace, you'll see the core Kubernetes components we discussed: `kube-apiserver`, `etcd`, `kube-scheduler`, `kube-controller-manager`, `coredns`, `kube-proxy`, and `kindnet`.

Launch **Headlamp** (`headlamp &` or open the app) and select the **`kind-lecture-basics`** context to see a visual map of your Nodes and Pods.

### 2. Step 1 — Standalone `Pod` (`01-pod.yaml`)

Inspect [`kubernetes/basics/01-pod.yaml`](kubernetes/basics/01-pod.yaml), then apply it:

```bash
kubectl apply -f kubernetes/basics/01-pod.yaml
kubectl get pods -o wide
```

Forward a local port directly to the Pod and visit <http://localhost:8080>:

```bash
kubectl port-forward pod/hello-pod 8080:80
```

Press `Ctrl+C`, then delete the Pod:

```bash
kubectl delete -f kubernetes/basics/01-pod.yaml
kubectl get pods
```

**What to notice:** Nothing recreates `hello-pod`. Standalone Pods are **not** self-healing—if a node crashes or a Pod is deleted, it's gone for good.

### 3. Step 2 — `ConfigMap` + `Deployment` (`02-deployment.yaml`)

Inspect [`kubernetes/basics/02-deployment.yaml`](kubernetes/basics/02-deployment.yaml). Notice how it pairs:
* A **`ConfigMap`** (`hello-nginx-config`) that customizes `nginx` to print the responding **Pod Name** (`$hostname`) and **Pod IP** (`$server_addr`), and sets `keepalive_timeout 0;` so each browser refresh opens a fresh TCP connection.
* A **`Deployment`** (`hello-app`, `replicas: 2`) that manages Pods through a `ReplicaSet`.

Apply it and inspect the hierarchy (`Deployment` → `ReplicaSet` → `Pods`):

```bash
kubectl apply -f kubernetes/basics/02-deployment.yaml
kubectl get configmaps
kubectl get deployments
kubectl get replicasets
kubectl get pods -o wide
```

**Test self-healing** (grab one Pod name from `kubectl get pods`, or delete it from Headlamp):

```bash
kubectl delete pod <hello-app-pod-name>
kubectl get pods -w
```

*(Press `Ctrl+C` once the replacement Pod reaches `Running`. That's the Deployment reconciliation loop restoring desired state!)*

**Test horizontal scaling:**

```bash
kubectl scale deployment/hello-app --replicas=4
kubectl get pods -o wide
```

Look at the `NODE` column (or check Headlamp): Kubernetes schedules the 4 replicas across both worker nodes.

### 4. Step 3 — `Service` & Load Balancing (`03-service.yaml`)

Pod IPs are ephemeral—they change whenever a Pod is replaced. Inspect [`kubernetes/basics/03-service.yaml`](kubernetes/basics/03-service.yaml), which defines a `NodePort` Service (`30080`, mapped to `localhost:8081` in [`kind/kind-config-basics.yaml`](kind/kind-config-basics.yaml)), then apply it:

```bash
kubectl apply -f kubernetes/basics/03-service.yaml
kubectl get svc hello-svc
kubectl get endpointslices -l kubernetes.io/service-name=hello-svc
```

> **Why `NodePort` instead of `kubectl port-forward svc/hello-svc`?**
> `kubectl port-forward` picks a *single* backing Pod when it starts and tunnels everything there—it does not load balance. Routing through `NodePort` goes through `kube-proxy`, so requests genuinely distribute across all 4 Pods!

Open **<http://localhost:8081>** in your browser and hit **Refresh (`F5`)** several times—you'll see a different **Pod Name** and **Pod IP** answer!

Or test from your terminal with `curl`:

```bash
for i in $(seq 1 6); do curl -s http://localhost:8081/txt; done
```

### 5. Clean Up Part 1

Delete the Part 1 cluster before moving to Part 2:

```bash
kind delete cluster --name lecture-basics
```

---

## Part 2: Microservices, eBPF Security & GitOps (`lecture-demo`)

In Part 2, you'll spin up a cluster with **Cilium** (eBPF CNI) and **Hubble** (live network observability), deploy **Online Boutique**, and run three DevSecOps experiments.

### 1. Create the Cluster & Install Cilium + Hubble

```bash
kind create cluster --config kind/kind-config-cilium.yaml
```

Add the Cilium Helm repo and install Cilium with Hubble UI enabled:

```bash
helm repo add cilium https://helm.cilium.io/
helm repo update cilium

helm install cilium cilium/cilium \
  --namespace kube-system \
  --values cilium/values.yaml
```

Wait for Cilium and Hubble UI to finish starting:

```bash
kubectl rollout status daemonset/cilium -n kube-system
kubectl rollout status deployment/hubble-ui -n kube-system
```

### 2. Install Metrics Server (for Headlamp CPU/Memory Graphs)

```bash
kubectl apply -f kubernetes/metrics-server/metric-server-components.yaml
kubectl patch deployment metrics-server -n kube-system \
  --type strategic \
  --patch-file kubernetes/metrics-server/metric-server-patch.yaml
```

### 3. Deploy Online Boutique & the Simulated Compromised Pod

```bash
kubectl apply -f kubernetes/online-boutique/kubernetes-manifests.yaml
kubectl apply -f kubernetes/security/01-attacker-pod.yaml
kubectl get pods -w
```

*(Wait until all Pods are `Running`, then press `Ctrl+C`.)*

### 4. Open Headlamp, Online Boutique & Hubble UI

Open **Headlamp** and switch to the **`kind-lecture-demo`** context to inspect all 11 microservices and live CPU/memory metrics.

In two separate terminal tabs, start port-forwards for the web store and Hubble UI *(if port `8080` is already in use on your machine, change `8080:80` to `8082:80`)*:

```bash
# Tab 1: Online Boutique
kubectl port-forward -n default svc/frontend 8080:80
```

```bash
# Tab 2: Hubble UI
kubectl port-forward -n kube-system svc/hubble-ui 12000:80
```

Open in your browser:
* **Online Boutique:** <http://localhost:8080> — browse products and add an item to your cart so traffic flows through `cartservice` → `redis-cart`.
* **Hubble UI:** <http://localhost:12000> — select the `default` namespace in the top-left dropdown to see the live eBPF service dependency graph!

---

### Experiment A — Flat Network Exploit & eBPF Lock-Down

By default, **Kubernetes networking is completely flat**: any Pod can connect to any other Pod. Pretend an attacker compromised a non-payment pod (`rogue-adservice`, defined in [`01-attacker-pod.yaml`](kubernetes/security/01-attacker-pod.yaml)).

1. **Test unauthorized access to the shopping cart Redis database:**
   ```bash
   kubectl exec rogue-adservice -- sh -c 'printf "PING\r\nDBSIZE\r\n" | nc -w 2 redis-cart 6379'
   ```
   You'll see `+PONG` and `:<count>`—an unrelated container just queried Redis directly!

2. **Apply a zero-trust `CiliumNetworkPolicy`:**
   Inspect [`kubernetes/security/02-redis-network-policy.yaml`](kubernetes/security/02-redis-network-policy.yaml), which restricts ingress to `redis-cart:6379` **only** from Pods with label `app: cartservice`, then apply it:
   ```bash
   kubectl apply -f kubernetes/security/02-redis-network-policy.yaml
   ```

3. **Retry the unauthorized call:**
   ```bash
   kubectl exec rogue-adservice -- sh -c 'printf "PING\r\n" | nc -w 3 redis-cart 6379'
   ```
   The connection now times out! Check **Hubble UI** (<http://localhost:12000>): you'll see `rogue-adservice → redis-cart` highlighted in **red (`DROPPED`)**, while `cartservice → redis-cart` stays **green (`FORWARDED`)** and adding items to your cart still works.

---

### Experiment B — Shift-Left Admission Control (`ValidatingAdmissionPolicy`)

What if someone tries to deploy a privileged container running as `root`? Instead of catching it after it starts, Kubernetes can reject it right at `kube-apiserver`.

1. **Inspect and apply [`kubernetes/security/03-admission-policy.yaml`](kubernetes/security/03-admission-policy.yaml)** (native CEL rules blocking `privileged: true` and `runAsUser: 0` outside system namespaces):
   ```bash
   kubectl apply -f kubernetes/security/03-admission-policy.yaml
   ```

2. **Try deploying [`kubernetes/security/04-bad-pod.yaml`](kubernetes/security/04-bad-pod.yaml):**
   ```bash
   kubectl apply -f kubernetes/security/04-bad-pod.yaml
   ```
   The API server rejects the Pod immediately with both `DevSecOps Policy Violation` messages—no container is ever scheduled.

---

### Experiment C — GitOps & Drift Self-Healing with Argo CD

Now try managing deployments via GitOps instead of manual `kubectl apply`.

1. **Install Argo CD:**
   ```bash
   kubectl create namespace argocd
   kubectl apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
   kubectl rollout status deployment/argocd-server -n argocd --timeout=180s
   ```

2. **Get the initial `admin` password and open the Argo CD UI:**
   ```bash
   kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
   kubectl port-forward -n argocd svc/argocd-server 8443:443
   ```
   Open **<https://localhost:8443>** (accept the local self-signed TLS warning) and log in as `admin`.

3. **Deploy the sample GitOps `Application`:**
   Inspect [`kubernetes/argocd/01-guestbook-app.yaml`](kubernetes/argocd/01-guestbook-app.yaml) (which tracks [`argoproj/argocd-example-apps`](https://github.com/argoproj/argocd-example-apps) with `selfHeal: true`), then apply it:
   ```bash
   kubectl apply -f kubernetes/argocd/01-guestbook-app.yaml
   ```
   In the Argo CD UI, watch `guestbook` sync automatically from GitHub and turn **Green / Synced**.

4. **Trigger configuration drift and watch Argo CD heal it:**
   Simulate someone making an unapproved manual change directly in the cluster:
   ```bash
   kubectl scale deployment/guestbook-ui -n guestbook --replicas=5
   kubectl get pods -n guestbook -w
   ```
   Argo CD detects `OutOfSync` and immediately scales `guestbook-ui` right back down to `1` replica to match Git! *(Press `Ctrl+C` to stop watching.)*

---

### Clean Up Part 2

When you're finished, stop your `port-forward` tabs (`Ctrl+C`) and delete the cluster so nothing stays running on your laptop:

```bash
kind delete cluster --name lecture-demo
```

---

## Part 3: GitHub Actions Starter for Your Final Project

If your semester project is hosted on GitHub, you can set up a real CI pipeline in ~5 minutes using [`examples/github-actions-ci.yml`](examples/github-actions-ci.yml):

1. Copy [`examples/github-actions-ci.yml`](examples/github-actions-ci.yml) into `.github/workflows/ci.yml` in your project repository.
2. Replace the `Run automated tests` command with your project's test runner (`npm test`, `pytest`, `mvn test`, `go test ./...`, etc.).
3. **Quick wins to turn on in GitHub:**
   * **Branch Protection:** *Settings → Rules → Rulesets* on `main` — require Pull Requests and passing CI checks before merging.
   * **Secrets Hygiene:** Store API keys and DB passwords in *Settings → Secrets and variables → Actions* (never commit `.env` files!).
   * **Free Container Registry:** Push SHA-tagged images to `ghcr.io` using the built-in `${{ secrets.GITHUB_TOKEN }}`.
   * **Dependency Alerts:** Enable **Dependabot** under *Settings → Code security* alongside **Trivy** container scanning.

---

## Further Reading & References

* **Architecture & Reality Checks:**
  * [The Majestic Monolith — DHH](https://m.signalvnoise.com/the-majestic-monolith/)
  * [Amazon Prime Video: Scaling up the audio/video monitoring service and reducing costs by 90% (Archived)](https://web.archive.org/web/20230504124055/https://www.primevideotech.com/video-streaming/scaling-up-the-prime-video-audio-video-monitoring-service-and-reducing-costs-by-90)
* **Kubernetes & Cloud-Native Tools:**
  * [The Illustrated Children's Guide to Kubernetes (CNCF)](https://www.cncf.io/phippy/the-illustrated-childrens-guide-to-kubernetes/)
  * [Kubernetes Official Documentation](https://kubernetes.io/docs/home/) · [Gateway API](https://gateway-api.sigs.k8s.io/)
  * [kind (Kubernetes in Docker)](https://kind.sigs.k8s.io/) · [Headlamp UI](https://headlamp.dev/)
  * [eBPF.io](https://ebpf.io/) · [Cilium](https://cilium.io/) · [Hubble Observability](https://docs.cilium.io/en/stable/observability/hubble/)
  * [Argo CD (GitOps)](https://argo-cd.readthedocs.io/) · [Online Boutique (`microservices-demo`)](https://github.com/GoogleCloudPlatform/microservices-demo)
* **CI/CD & Supply-Chain Security:**
  * [GitHub Actions Docs](https://docs.github.com/en/actions) · [GitHub Container Registry (`ghcr.io`)](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)
  * [Trivy Security Scanner](https://trivy.dev/) · [Sigstore / Cosign](https://www.sigstore.dev/) · [Distroless Container Images](https://github.com/GoogleContainerTools/distroless)
