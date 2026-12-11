# R9s Setup — Rusternetes on AlmaLinux 10

> **Scope:** Reproducible notes for the single-node Rusternetes lab built on AlmaLinux 10, using the all-in-one Rusternetes binary, Redis as the storage backend, Docker Engine as the container runtime, and the Rusternetes-provided `kubectl` CLI.
>
> **Checkpoint covered:** Fresh AlmaLinux preparation through successful `kubectl` access and basic cluster inspection. This document intentionally stops **before creating the first Nginx Pod/Deployment**.
>
> **Accuracy note:** The user confirmed the release build, Redis authentication, Rusternetes startup, API health checks, Node query, kubeconfig, and `kubectl` command were working. The CNI/runtime-networking fallback warning was investigated but was not conclusively resolved. Pod networking, Services, DNS, and workload lifecycle therefore remain unverified at this checkpoint.

---

## 1. Lab overview

### 1.1 Target environment

| Item | Lab configuration |
|---|---|
| Operating system | AlmaLinux 10 VM |
| Deployment shape | Single-node, all-in-one Rusternetes process |
| Source repository | `https://github.com/calfonso/rusternetes` |
| Local source path | `~/kubernetes-lab/rusternetes` |
| Storage backend | Redis; `redis` Cargo feature enabled |
| Redis container | `rusternetes-redis` |
| Redis image | `redis:7.4-alpine` |
| Redis host endpoint | `127.0.0.1:6379` (loopback-only published port) |
| Redis persistent volume | `rusternetes-redis-data` |
| Container runtime | Docker Engine through `/var/run/docker.sock` |
| Rusternetes API | `127.0.0.1:6443` |
| API protocol | HTTP; TLS was not enabled in the launch command |
| Node name seen in `kubectl` | `node-1` |
| CNI config path | `/etc/cni/net.d/10-rusternetes.conflist` |
| CNI binary directory | `/opt/cni/bin` |
| kubeconfig | `~/.kube/config` |
| kubectl executable | `~/.local/bin/kubectl` symlink to the repository build output |

### 1.2 What is running?

Rusternetes all-in-one mode runs its control-plane and node components inside one Rust process. Redis is a separate Docker container. Docker Engine is the runtime used by the embedded kubelet for workload containers. The launch command includes `--disable-proxy`, so do **not** assume the embedded kube-proxy is active.

```mermaid
flowchart TB
    K[kubectl CLI] -->|HTTP :6443| API[Rusternetes API server]
    subgraph P[One Rusternetes process]
      API
      SCH[Scheduler]
      CM[Controller manager]
      KL[Kubelet]
      KP[Kube-proxy disabled by --disable-proxy]
      API <--> SCH
      API <--> CM
      API <--> KL
    end
    API <--> R[(Redis :6379\nPersistent cluster state)]
    KL -->|Docker API over Unix socket| D[Docker Engine]
    D --> C[Future Pod containers]
    KL -.-> CNI[CNI binaries + CNI config]
    CNI -.-> NET[Pod network: not yet proven]
```

The conceptual control loop for a workload is:

```mermaid
sequenceDiagram
    participant U as kubectl
    participant A as API server
    participant R as Redis
    participant S as Scheduler
    participant C as Controller manager
    participant K as Kubelet
    participant D as Docker Engine
    U->>A: Submit API request
    A->>R: Read/write cluster state
    R-->>A: Stored resource/state
    S->>R: Observe unscheduled Pod
    S->>R: Write scheduling decision
    C->>R: Reconcile desired state
    K->>R: Observe Pod assigned to node
    K->>D: Create/start container using Docker API
    D-->>K: Container state
    K->>R: Report observed Pod status
    A-->>U: API response/resource status
```

This sequence is architectural, not evidence that a workload has already been tested. The Nginx deployment is intentionally outside the scope of this document.

---

## 2. Fresh AlmaLinux 10 dependencies

The list distinguishes build dependencies encountered during this installation from runtime and operational dependencies. Package availability depends on enabled AlmaLinux repositories and CPU architecture.

### 2.1 Update OS and install base utilities

```bash
sudo dnf upgrade --refresh -y
sudo dnf install -y \
  git curl wget tar gzip unzip \
  iproute procps-ng util-linux \
  dnf-plugins-core
```

Verify:

```bash
git --version
curl --version
ip -Version
```

### 2.2 Install Rust and Cargo

The `rustup` installation attempt did not work in this lab. The successful route was the AlmaLinux/DNF packaged toolchain:

```bash
sudo dnf install -y rust cargo
rustc --version
cargo --version
```

The upstream project requires a modern Rust toolchain. If rebuilding against a different revision, inspect its `Cargo.toml` for the required edition or `rust-version` and verify that the installed compiler satisfies it.

### 2.3 Install Protocol Buffers compiler and development headers

The API-server build invokes Protocol Buffers tooling. Install both the compiler and the development package:

```bash
sudo dnf install -y protobuf-compiler protobuf-devel
protoc --version
rpm -q protobuf-compiler protobuf-devel
```

Two separate build errors occurred:

- `protoc` not found: the compiler executable was missing.
- `google/protobuf/any.proto` not found after `protoc` was installed: the Protobuf include/development files were missing. Installing `protobuf-devel` resolved this stage.

If `protobuf-devel` is not visible in enabled repositories, enable AlmaLinux CRB and retry:

```bash
sudo dnf config-manager --set-enabled crb
sudo dnf makecache
sudo dnf install -y protobuf-devel
```

### 2.4 Install OpenSSL development files and pkg-config

The workspace build failed in `openssl-sys` because OpenSSL development files and pkg-config metadata were missing. The successful fix was:

```bash
sudo dnf install -y openssl-devel pkgconf-pkg-config
openssl version
pkg-config --modversion openssl
rpm -q openssl-devel pkgconf-pkg-config
```

This is a native build dependency, not a Redis or runtime connectivity issue.

### 2.5 Install Docker Engine

Use Docker's AlmaLinux-specific package repository:

```bash
sudo dnf install -y dnf-plugins-core
sudo dnf config-manager --add-repo https://download.docker.com/linux/alma/docker-ce.repo
sudo dnf install -y \
  docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin
```

Enable and start Docker:

```bash
sudo systemctl enable --now docker
sudo systemctl is-active docker
sudo docker version
sudo docker info
sudo docker run --rm hello-world
```

Expected service state: `active`.

**Docker socket security:** `/var/run/docker.sock` was owned by `root:docker` with restrictive permissions. The `mone` account was not in the `docker` group, so ordinary-user access failed while root access worked. Running Rusternetes with `sudo` was the working lab solution. Do not use `chmod 777 /var/run/docker.sock`. Membership in the Docker group is effectively root-level access and should be treated as a privileged grant.

### 2.6 Install CNI plugin binaries

CNI plugin executables were installed under `/opt/cni/bin`; the lab used the Linux AMD64 bundle for CNI plugins v1.10.0. Confirm the architecture first:

```bash
uname -m
```

For `x86_64`:

```bash
mkdir -p /tmp/cni-download
cd /tmp/cni-download
curl -fL -o cni-plugins-linux-amd64-v1.10.0.tgz \
  https://github.com/containernetworking/plugins/releases/download/v1.10.0/cni-plugins-linux-amd64-v1.10.0.tgz

echo 'ce8603d6a1bd448efba5bd6dc44f38dce349f821aa57e1bb354b52628ebf1853  cni-plugins-linux-amd64-v1.10.0.tgz' | sha256sum -c -
sudo install -d -m 0755 /opt/cni/bin
sudo tar -C /opt/cni/bin -xzf cni-plugins-linux-amd64-v1.10.0.tgz
sudo ls -lah /opt/cni/bin
```

Use the matching release asset for a different architecture. Installing CNI plugins does not prove Rusternetes can use CNI with the selected runtime; see [CNI fallback](#cni-plugins-installed-but-rusternetes-still-falls-back).

### 2.7 Dependency summary

| Dependency | Purpose | Lab status |
|---|---|---|
| `git` | Clone/update source | Installed |
| `rust`, `cargo` | Compile Rust workspace | Installed; DNF method worked |
| `protobuf-compiler` | `protoc` build step | Installed |
| `protobuf-devel` | Protobuf `.proto` include/development files | Installed after missing `any.proto` error |
| `openssl-devel` | OpenSSL headers and libraries for `openssl-sys` | Installed after build error |
| `pkgconf-pkg-config` | Allows build scripts to discover OpenSSL | Installed with OpenSSL fix |
| Docker Engine + CLI | Runtime used by kubelet | Installed and running |
| Docker Compose plugin | Optional for Compose mode; not required for this launch | Installed with Docker packages |
| CNI plugins | Plugin executables under `/opt/cni/bin` | Installed; CNI use not proven |
| Redis image | Redis storage service | Pulled as `redis:7.4-alpine` |

---

## 3. Obtain and understand the source repository

### 3.1 Clone and record the revision

```bash
mkdir -p ~/kubernetes-lab
cd ~/kubernetes-lab
git clone https://github.com/calfonso/rusternetes.git
cd ~/kubernetes-lab/rusternetes
```

Record the checkout details so the setup can be reproduced later:

```bash
git remote -v
git branch --show-current
git rev-parse HEAD
git status --short
```

The public `main` branch can change. Keep the commit SHA in your lab notes.

### 3.2 Repository folder structure

The upstream development guide describes a Cargo workspace containing 10 crates. This is a purpose-oriented overview; root-level files can differ between repository revisions.

```text
rusternetes/
├── Cargo.toml                  # Workspace/package manifests and features
├── Cargo.lock                  # Locked dependency versions
├── README.md                   # Project overview and quick starts
├── Makefile                    # Developer/build/test helper targets (where present)
├── crates/
│   ├── common/                 # Shared resource types, errors and utilities
│   ├── api-server/             # REST API, routing, handlers and watches
│   ├── storage/                # Storage abstraction and backend integration
│   ├── scheduler/              # Pod placement/scheduling decisions
│   ├── controller-manager/     # Controllers and reconciliation loops
│   ├── kubelet/                # Node agent; Docker container lifecycle via bollard
│   ├── kube-proxy/              # Service routing implementation (iptables path)
│   ├── kubectl/                # Rust command-line client
│   ├── cloud-providers/        # Cloud provider integrations
│   └── rusternetes/            # All-in-one executable
├── docs/
│   └── DEVELOPMENT.md          # Developer setup, crate map and build/test notes
├── scripts/                    # Bootstrap, certificate, conformance/helper scripts
├── Dockerfile*                 # Component/container image build definitions
├── docker-compose*.yml         # Docker Compose deployment variants (by revision)
├── compose*.yml                # Compose variants for runtimes/backends
└── target/                     # Generated Cargo build output; not source
```

Responsibilities and interactions:

- `crates/common`: common resource models such as Pod, Service and Deployment, shared error types and utilities.
- `crates/api-server`: receives Kubernetes-style API requests and exposes resource operations.
- `crates/storage`: keeps persistence behind a storage abstraction; the all-in-one binary selects Redis through a feature and runtime flag.
- `crates/scheduler`: finds unscheduled Pods and assigns nodes.
- `crates/controller-manager`: reconciliation loops compare desired and observed state and update resources.
- `crates/kubelet`: observes Pods assigned to its node and talks to the container runtime.
- `crates/kube-proxy`: manages Service routing when enabled and supported.
- `crates/kubectl`: builds the Rust CLI binary used in this lab.
- `crates/cloud-providers`: cloud-provider integrations.
- `crates/rusternetes`: builds the all-in-one `rusternetes` executable.

Inspect the exact tree in the local checkout instead of relying only on this overview:

```bash
cd ~/kubernetes-lab/rusternetes
find . -maxdepth 2 -type d \
  -not -path './.git*' \
  -not -path './target*' | sort
```


### 3.3 Deployment modes: this lab versus Compose

This lab did **not** start the full Compose-based multi-container cluster. It built and ran the all-in-one `rusternetes` executable directly on AlmaLinux. Redis was a separate Docker container. The embedded kubelet uses Docker's API to manage future workload containers.

There are two different deployment approaches:

- **All-in-one:** Multiple Rusternetes components run within one executable.
- **Compose-based:** Individual Rusternetes components run as separate containers managed by Docker Compose.

#### A. This lab: all-in-one deployment

```mermaid
flowchart LR
    subgraph Lab["This lab: all-in-one"]
      R["rusternetes process"] -->|"Redis protocol"| RD[("Redis container")]
      R -->|"Docker API"| DE["Docker Engine"]
      DE --> WC["Future workload containers"]
    end
```

In this architecture:

- Rusternetes runs directly on AlmaLinux as one executable.
- Its API server, scheduler, controller manager and embedded kubelet run within that executable.
- Redis runs separately as a Docker container and stores cluster state.
- Docker Engine runs on the host and manages future workload containers through its API.
- `kubectl` communicates with the Rusternetes API server.

#### B. Alternative: Compose-based deployment

```mermaid
flowchart TD
    subgraph Compose["Alternative: Compose deployment"]
      ET["etcd or Rhino/storage"]
      AS["API server container"]
      SC["Scheduler container"]
      CT["Controller manager container"]
      KL["Kubelet containers"]
      KP["Kube-proxy container"]

      AS <-->|"Storage operations"| ET
      SC --> AS
      CT --> AS
      KL --> AS
      KP --> AS
    end
```

In this architecture, the Rusternetes components are deployed as separate containers. Docker Compose manages their lifecycle, configuration, networking and dependencies.

Docker Compose is not Kubernetes itself. It is used to deploy the individual Rusternetes services.

#### C. Why we selected the all-in-one approach

We selected the all-in-one deployment because our initial objective was to establish a working single-node Rusternetes environment on AlmaLinux.

The reasons were:

1. **Simpler initial setup:** One executable is easier to build and launch.
2. **Fewer process boundaries:** We avoid introducing unnecessary inter-container communication during initial troubleshooting.
3. **Independent storage:** Redis remains separate, allowing us to verify storage connectivity independently.
4. **Docker integration:** The embedded kubelet communicates directly with Docker Engine through its API.
5. **Incremental validation:** We can verify Redis, the API server, node registration and Docker integration independently.

This was a deliberate choice for our initial lab, not a claim that all-in-one is inherently better than Compose.

| Characteristic | All-in-one | Compose |
|---|---|---|
| Rusternetes deployment | One executable | Multiple containers |
| Initial complexity | Lower | Higher |
| Component isolation | Limited | Greater |
| Troubleshooting | Fewer process boundaries | More service boundaries |
| Independent scaling | Limited | More flexibility |
| Deployment management | Binary and service configuration | Compose configuration |

**Important:** Do not mix the multi-container Compose bootstrap commands with this all-in-one lab unless intentionally changing the deployment architecture.

For this lab, continue using the all-in-one executable, the separate Redis container and the host Docker Engine.


---

## 4. Prepare Redis storage

### 4.1 Redis's role

Redis stores Rusternetes cluster state for this all-in-one instance. Redis is not the container runtime. Docker runs Redis as a container; the Rusternetes process connects to it over the Redis protocol at the host-loopback address.

### 4.2 Store the password in a protected file

The lab stored the Redis password in a user-owned environment file:

```bash
mkdir -p ~/.config/rusternetes
chmod 700 ~/.config/rusternetes
umask 077
cat > ~/.config/rusternetes/redis.env <<'REDIS_ENV_EOF'
REDIS_PASSWORD=REPLACE_WITH_YOUR_LONG_RANDOM_PASSWORD
REDIS_ENV_EOF
chmod 600 ~/.config/rusternetes/redis.env
```

Edit the placeholder locally. Never commit this file or paste the password into chat/logs. Load it when needed:

```bash
source ~/.config/rusternetes/redis.env
```

Redis URL shapes:

```text
redis://:PASSWORD@127.0.0.1:6379/0
redis://default:PASSWORD@127.0.0.1:6379/0
```

The password-only form was used in this lab. `default` is Redis's default ACL user; explicit username form is valid when that user is enabled. If the password contains URL-reserved characters (for example `@`, `:`, `/`, `?`, `#`, or `%`), URL-encode the password component before placing it in the URL.

### 4.3 Create persistent storage and start Redis

```bash
sudo docker volume create rusternetes-redis-data
```

The working container characteristics were:

- Name: `rusternetes-redis`
- Image: `redis:7.4-alpine`
- Host port published only on `127.0.0.1:6379`
- Persistent volume: `rusternetes-redis-data` mounted at `/data`
- AOF enabled with `appendfsync everysec`
- Password authentication enabled

Representative command for recreating that shape:

```bash
source ~/.config/rusternetes/redis.env
sudo docker run -d \
  --name rusternetes-redis \
  --restart unless-stopped \
  -p 127.0.0.1:6379:6379 \
  -v rusternetes-redis-data:/data \
  redis:7.4-alpine \
  redis-server --appendonly yes --appendfsync everysec \
    --requirepass "$REDIS_PASSWORD"
```

> **Secret-handling note:** Docker container configuration/inspect output can reveal command arguments. For a hardened deployment, move Redis configuration and secrets to a carefully permissioned mounted config or secret mechanism and review Docker metadata/log exposure. The command above records the lab's functional shape; it is not a complete production secret-management design.

### 4.4 Verify Redis before starting Rusternetes

Container state:

```bash
sudo docker ps --filter name=rusternetes-redis
```

Authenticated PING:

```bash
source ~/.config/rusternetes/redis.env
sudo docker exec \
  -e REDISCLI_AUTH="$REDIS_PASSWORD" \
  rusternetes-redis \
  redis-cli --user default PING
```

Expected:

```text
PONG
```

Check that the default ACL user is enabled:

```bash
sudo docker exec \
  -e REDISCLI_AUTH="$REDIS_PASSWORD" \
  rusternetes-redis \
  redis-cli --user default ACL GETUSER default
```

Inspect the `flags` entry; the lab returned `on`.

Check AOF configuration and runtime state:

```bash
sudo docker exec \
  -e REDISCLI_AUTH="$REDIS_PASSWORD" \
  rusternetes-redis \
  redis-cli --user default CONFIG GET appendonly

sudo docker exec \
  -e REDISCLI_AUTH="$REDIS_PASSWORD" \
  rusternetes-redis \
  redis-cli --user default INFO persistence \
  | grep -E 'aof_enabled|aof_last_write_status'
```

Expected indicators:

```text
appendonly
 yes

aof_enabled:1
aof_last_write_status:ok
```

Optional read/write smoke test; the key expires in 60 seconds:

```bash
sudo docker exec \
  -e REDISCLI_AUTH="$REDIS_PASSWORD" \
  rusternetes-redis \
  redis-cli --user default SET rusternetes:smoke-test OK EX 60

sudo docker exec \
  -e REDISCLI_AUTH="$REDIS_PASSWORD" \
  rusternetes-redis \
  redis-cli --user default GET rusternetes:smoke-test
```

This tests authentication and read-after-write independently of Rusternetes.

---

## 5. Build Rusternetes with Redis support

### 5.1 Why the Cargo feature matters

The Redis backend is optional at compile time. A generic build using default features does not guarantee the `rusternetes` executable contains Redis support. During this lab, a later plain `cargo build --release` produced a binary that rejected `redis` as a storage backend. Rebuilding the exact package with `--features redis` fixed it.

### 5.2 Build the all-in-one executable

From the repository root:

```bash
cd ~/kubernetes-lab/rusternetes
CARGO_BUILD_JOBS=2 cargo build -p rusternetes --release --features redis
```

Verify the binary:

```bash
ls -lh target/release/rusternetes
./target/release/rusternetes --help
```

Inspect the feature graph:

```bash
cargo tree -p rusternetes -e features | grep -i redis
```

### 5.3 Build/verify kubectl

The workspace release build produced the Rust CLI at:

```text
target/release/kubectl
```

Verify:

```bash
ls -lh target/release/kubectl
./target/release/kubectl --help
```

When only the CLI is needed, the documented workspace package is `rusternetes-kubectl`:

```bash
cargo build -p rusternetes-kubectl --release
```

### 5.4 Build lesson

The full release build completed after approximately 72 minutes in this lab. Build success alone does not tell you which optional features were enabled. Whenever Redis remains the selected backend, preserve this build command:

```bash
CARGO_BUILD_JOBS=2 cargo build -p rusternetes --release --features redis
```

---

## 6. CNI configuration installed during the lab

### 6.1 Host paths

```text
/opt/cni/bin/                          # CNI plugin executables
/etc/cni/net.d/10-rusternetes.conflist # CNI network configuration
```

The discussed configuration used a bridge named `cni0`, host-local IPAM with subnet `10.244.0.0/16`, `portmap` and `firewall` plugins. Its DNS section included `10.96.0.10` and `cluster.local` search domains.

### 6.2 Representative conflist

This reflects the configuration shared during troubleshooting. Verify the actual file on the VM before relying on it:

```json
{
  "cniVersion": "1.0.0",
  "name": "rusternetes",
  "plugins": [
    {
      "type": "bridge",
      "bridge": "cni0",
      "isGateway": true,
      "ipMasq": true,
      "hairpinMode": true,
      "ipam": {
        "type": "host-local",
        "ranges": [[{"subnet": "10.244.0.0/16"}]],
        "routes": [{"dst": "0.0.0.0/0"}]
      },
      "dns": {
        "nameservers": ["10.96.0.10"],
        "domain": "cluster.local",
        "search": ["svc.cluster.local", "cluster.local"],
        "options": ["ndots:5"]
      }
    },
    {
      "type": "portmap",
      "capabilities": {"portMappings": true},
      "snat": true
    },
    {"type": "firewall"}
  ]
}
```

Installed on the host using:

```bash
sudo install -d -m 0755 /etc/cni/net.d
sudo install -m 0644 /path/to/10-rusternetes.conflist \
  /etc/cni/net.d/10-rusternetes.conflist
```

### 6.3 Why CNI was not considered resolved

The Rusternetes kubelet code inspected during troubleshooting checks more than whether CNI binaries exist. It also checks whether the selected backend can join the kubelet-created network namespace. The backend capability method `joins_kubelet_netns()` caused the CNI usability check to reject CNI, reporting that network namespace isolation prevents CNI usage, and the runtime then emitted a fallback warning.

Therefore:

- CNI plugin executables were installed.
- A CNI conflist was installed.
- The Rusternetes CNI compatibility check still rejected CNI for the selected backend.
- Actual Pod IP allocation and Pod connectivity had not been tested.

Do not mark Pod networking healthy until a real Pod test proves IP assignment and connectivity.

---

## 7. Start the all-in-one Rusternetes process

### 7.1 Launch command used in the lab

Keep Redis running. In a terminal on AlmaLinux:

```bash
cd ~/kubernetes-lab/rusternetes
source ~/.config/rusternetes/redis.env
REDIS_URL="redis://:${REDIS_PASSWORD}@127.0.0.1:6379/0"

sudo env \
  DOCKER_HOST="unix:///var/run/docker.sock" \
  CONTAINER_RUNTIME=docker \
  RUST_LOG=debug \
  ./target/release/rusternetes \
  --container-runtime docker \
  --storage-backend redis \
  --redis-url "$REDIS_URL" \
  --bind-address 127.0.0.1:6443 \
  --disable-proxy \
  --log-level debug
```

This command:

- selects Docker as the container runtime through the flag and environment setting used in the lab;
- selects Redis storage;
- passes the Redis URL explicitly through `sudo env`;
- binds the API server to localhost only;
- disables the embedded kube-proxy;
- enables debug logging.

The process runs in the foreground. Keep the terminal open while operating the cluster. Press `Ctrl+C` to stop Rusternetes cleanly.

### 7.2 Security properties and limitations

This is a local lab configuration, not a production endpoint:

- API server bound to `127.0.0.1:6443`, not exposed to the LAN.
- TLS is not enabled; clients must use `http://`, not `https://`.
- The all-in-one guide documents development-oriented default auth behavior; do not assume production authentication/RBAC is enabled in this lab.
- Docker socket access is privileged. Rusternetes is run with `sudo` to access the socket and kubelet host paths.
- `--disable-proxy` means Service routing through embedded kube-proxy is not part of the verified configuration.

Do not change the bind address to `0.0.0.0` or expose port 6443 until TLS, authentication, authorization and firewall policy are configured and tested.

---

## 8. Configure kubectl once

### 8.1 Why the first kubeconfig attempts failed

The first `kubectl config set-cluster` command failed because `~/.kube/config` did not exist. Creating an empty file gave the path a file, but it was not valid kubeconfig content; subsequent commands complained about a missing `current-context`. The working fix was to write a complete kubeconfig containing cluster, context, current context and user entries.

### 8.2 Create a complete kubeconfig

Run as the normal AlmaLinux user, not with `sudo`:

```bash
mkdir -p ~/.kube
chmod 700 ~/.kube

cat > ~/.kube/config <<'KUBECONFIG_EOF'
apiVersion: v1
kind: Config
clusters:
- cluster:
    server: http://127.0.0.1:6443
  name: rusternetes
contexts:
- context:
    cluster: rusternetes
    user: rusternetes
  name: rusternetes
current-context: rusternetes
users:
- name: rusternetes
  user: {}
KUBECONFIG_EOF

chmod 600 ~/.kube/config
```

The endpoint is HTTP because TLS was not enabled in the Rusternetes launch command. `current-context` selects the context kubectl uses by default.

Inspect:

```bash
cat ~/.kube/config
```

### 8.3 Make the binary available as `kubectl`

Create a user-local symlink:

```bash
mkdir -p ~/.local/bin
ln -sf "$HOME/kubernetes-lab/rusternetes/target/release/kubectl" \
  ~/.local/bin/kubectl
```

Add `~/.local/bin` to PATH if it is not already present:

```bash
grep -q 'HOME/.local/bin' ~/.bashrc || \
  echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

Verify:

```bash
command -v kubectl
kubectl --help
kubectl config view
```

Expected command path:

```text
/home/mone/.local/bin/kubectl
```

The symlink must be recreated if you remove `target/`, move the repository, or build the project under a different path.

---

## 9. Verification flow completed before Nginx

Keep Rusternetes running in its foreground terminal. Use a second terminal for these checks.

### 9.1 Host and Docker

```bash
hostnamectl
nproc
free -h
df -h

sudo systemctl is-active docker
sudo docker info
sudo docker ps -a
sudo docker network ls
sudo test -S /var/run/docker.sock && echo 'Docker socket exists'
```

### 9.2 Redis

```bash
source ~/.config/rusternetes/redis.env
sudo docker ps --filter name=rusternetes-redis

sudo docker exec \
  -e REDISCLI_AUTH="$REDIS_PASSWORD" \
  rusternetes-redis redis-cli --user default PING

sudo docker exec \
  -e REDISCLI_AUTH="$REDIS_PASSWORD" \
  rusternetes-redis redis-cli --user default CONFIG GET appendonly

sudo docker exec \
  -e REDISCLI_AUTH="$REDIS_PASSWORD" \
  rusternetes-redis redis-cli --user default INFO persistence \
  | grep -E 'aof_enabled|aof_last_write_status'
```

### 9.3 Rusternetes API and listener

```bash
curl -i http://127.0.0.1:6443/healthz
curl -i http://127.0.0.1:6443/livez
curl -i http://127.0.0.1:6443/readyz
sudo ss -lntp | grep ':6443'
```

The user reported positive health checks. The listener should be restricted to `127.0.0.1:6443`.

### 9.4 Node and initial resources

```bash
kubectl get nodes
kubectl describe node node-1
kubectl get namespaces
kubectl get pods -A
```

The successful Node query returned:

```text
NAME     STATUS
node-1   True
```

The custom CLI's `True` output should not automatically be interpreted as the full standard `Ready` condition. Use `kubectl describe node node-1` and inspect the actual Node conditions. A healthy Kubernetes-style node normally has `Ready=True` and pressure conditions (`MemoryPressure`, `DiskPressure`, `PIDPressure`) false.

### 9.5 Process and logs

```bash
ps -ef | grep '[r]usternetes'
sudo journalctl -u docker --since '30 minutes ago' --no-pager
sudo docker logs --tail 100 rusternetes-redis
```

Review the Rusternetes foreground terminal for scheduler, controller-manager, kubelet, Docker API, Redis and CNI warnings. At this checkpoint the API was reachable, the Node was registered, Redis authentication worked and kubectl could query the cluster. This did **not** prove Pod creation, Pod networking, Service routing or DNS.

---

## 10. Troubleshooting encountered

| Symptom / error | Cause / meaning | Resolution or lesson |
|---|---|---|
| `protoc` not found | Protobuf compiler executable missing | Install `protobuf-compiler`; verify with `protoc --version`. |
| `google/protobuf/any.proto` not found | Compiler existed but development include files were missing | Install `protobuf-devel`; enable CRB if the package is not visible. |
| `openssl-sys` could not find OpenSSL | Native OpenSSL headers/libs and pkg-config metadata missing | Install `openssl-devel pkgconf-pkg-config`; check `pkg-config --modversion openssl`. |
| Docker socket `Permission denied` as `mone` | `/var/run/docker.sock` restricted to `root:docker`; user not in Docker group | Run the lab process with `sudo` and explicit `DOCKER_HOST=unix:///var/run/docker.sock`; do not make the socket world-writable. |
| `Error cleaning up orphaned containers ... hyper ... Connect` | Rusternetes could not reach Docker API through the Unix socket under the unprivileged account | Correct runtime selection and root socket access; set `DOCKER_HOST` and Docker runtime explicitly. |
| CSI plugin registration: cannot create `/var/lib/kubelet/plugins_registry` | Process lacked permission to create/use kubelet host directories | Root execution removed this permission warning in the lab. |
| CNI directory/plugin missing | CNI binaries and/or config were absent from expected host paths | Install plugins under `/opt/cni/bin` and config under `/etc/cni/net.d`. |
| CNI plugins found but namespace isolation prevents CNI; fallback warning | Rusternetes checked runtime namespace-joining capability, not just plugin presence; Docker backend capability did not satisfy the check in the examined code path | Not conclusively fixed. Do not claim Pod networking works. Investigate with source and a real Pod network test. |
| Redis `WRONGPASS` | Credentials/user rejected or URL pointed to the wrong Redis host | Test with authenticated `redis-cli`; use the actual local endpoint and stored password. The default user was `on`; authenticated PING returned `PONG`. |
| Redis `NOAUTH Authentication required` | Command attempted before successful authentication; may follow `WRONGPASS` | Fix the initial authentication failure; `NOAUTH` is usually a follow-on symptom. |
| `Unknown storage backend: redis` | Redis feature was not compiled into the executable currently being run | Rebuild with `cargo build -p rusternetes --release --features redis`. |
| kubectl GET to `https://localhost:6443` failed | Client used HTTPS while server was launched without TLS | Configure `http://127.0.0.1:6443`; do not enable HTTPS client-side unless server TLS is configured. |
| `Failed to read kubeconfig ... No such file` | `~/.kube/config` did not exist | Create `~/.kube` and write a complete kubeconfig. |
| `missing field current-context` | Existing file was empty or incomplete | Write a full config with `clusters`, `contexts`, `current-context` and `users`. |
| `bash: kubectl: command not found` | Binary existed under `target/release` but was not in PATH | Symlink into `~/.local/bin` and add that directory to PATH. |

### 10.1 Docker socket permission flow

```mermaid
flowchart TD
    PROC[Rusternetes as mone] --> SOCK{Can it open /var/run/docker.sock?}
    SOCK -->|No: permission denied| ERR[Docker API connect error]
    ROOT[Rusternetes launched with sudo] --> SOCK2{Root can open socket?}
    SOCK2 -->|Yes| API[Docker API reachable]
```

The Docker group can control the Docker daemon and should be treated as a highly privileged group. The lab used `sudo` rather than broadening socket permissions.

### 10.2 Redis authentication flow

```mermaid
flowchart TD
    APP[Rusternetes REDIS_URL] --> HOST{Correct host and port?}
    HOST -->|No| WRONGHOST[Wrong Redis instance]
    HOST -->|Yes| CREDS{Correct username/password?}
    CREDS -->|No| WRONGPASS[WRONGPASS]
    WRONGPASS --> NOAUTH[Later commands may return NOAUTH]
    CREDS -->|Yes| OK[Authenticated Redis session]
    OK --> PING[PING returns PONG]
```

### 10.3 HTTP/HTTPS mismatch

```mermaid
flowchart LR
    C[kubectl configured for HTTPS] -->|TLS handshake| S[Rusternetes HTTP listener]
    S -->|No TLS available| F[Request fails]
    C2[kubectl configured for HTTP] -->|Plain HTTP| S2[Rusternetes HTTP listener]
    S2 --> OK[API response]
```

---

## 11. Lifecycle commands

### 11.1 Start after a host reboot

Docker is enabled as a system service, and the Redis container was created with `--restart unless-stopped`. Rusternetes itself was launched in the foreground, so start it manually.

**Terminal 1 — Docker and Redis:**

```bash
sudo systemctl start docker
sudo docker start rusternetes-redis
sudo docker ps --filter name=rusternetes-redis
```

If Docker already restarted Redis, confirm it is running rather than attempting to create a second container. Check Redis authentication before starting Rusternetes:

```bash
source ~/.config/rusternetes/redis.env
sudo docker exec \
  -e REDISCLI_AUTH="$REDIS_PASSWORD" \
  rusternetes-redis redis-cli --user default PING
```

**Terminal 1 or a dedicated terminal — Rusternetes:**

```bash
cd ~/kubernetes-lab/rusternetes
source ~/.config/rusternetes/redis.env
REDIS_URL="redis://:${REDIS_PASSWORD}@127.0.0.1:6379/0"

sudo env \
  DOCKER_HOST="unix:///var/run/docker.sock" \
  CONTAINER_RUNTIME=docker \
  RUST_LOG=debug \
  ./target/release/rusternetes \
  --container-runtime docker \
  --storage-backend redis \
  --redis-url "$REDIS_URL" \
  --bind-address 127.0.0.1:6443 \
  --disable-proxy \
  --log-level debug
```

**Terminal 2 — kubectl:**

```bash
kubectl get nodes
kubectl get namespaces
kubectl get pods -A
```

### 11.2 Stop the lab

1. In the terminal running Rusternetes, press `Ctrl+C`.
2. Redis can remain running to preserve cluster state. Stop it only when intentionally shutting down the storage service:

```bash
sudo docker stop rusternetes-redis
```

Do not remove the Redis container or named volume as part of an ordinary stop/start cycle.

### 11.3 Inspect components

```bash
sudo systemctl status docker --no-pager
sudo docker ps
sudo docker logs --tail 100 rusternetes-redis
ps -ef | grep '[r]usternetes'
sudo ss -lntp | grep -E ':6379|:6443'
```

### 11.4 Rebuild after source changes

```bash
cd ~/kubernetes-lab/rusternetes
CARGO_BUILD_JOBS=2 cargo build -p rusternetes --release --features redis
```

Restart the foreground Rusternetes process after rebuilding. Do not replace the Redis-enabled executable with a default-feature-only build while Redis remains the selected backend.

### 11.5 Persistent data and destructive operations

The named volume `rusternetes-redis-data` contains persistent Redis data. Stopping or recreating the container does not automatically delete this named volume. Removing the volume destroys its data:

```bash
# DESTRUCTIVE — do not run during normal shutdown:
sudo docker volume rm rusternetes-redis-data
```

Before maintenance, take a Redis-consistent backup and verify that it can be restored. Do not assume that copying a live Docker volume directory with ordinary `cp` is a consistent database backup.

---

## 12. Verified state and outstanding work

| Area | State at this checkpoint | Evidence / caveat |
|---|---|---|
| AlmaLinux prerequisites | Installed | Build completed after native dependencies were added |
| Rust/Cargo | Installed | Release build completed |
| Protobuf compiler and headers | Installed | Both `protoc` and `any.proto` build issues addressed |
| OpenSSL development dependency | Installed | `openssl-sys` issue addressed |
| Docker Engine | Working | Daemon and socket accessible with required privileges |
| Redis container | Working | Authenticated PING returned `PONG` |
| Redis default ACL user | Enabled | `ACL GETUSER default` reported `on` |
| Redis AOF | Configured enabled | Verify with `CONFIG GET appendonly` and `INFO persistence` after restart/restore |
| Rusternetes Redis feature | Working after rebuild | Preserve `--features redis` in later builds |
| Rusternetes API | Working | User reported positive health checks; listener configured on loopback |
| Node registration | Working | `kubectl get nodes` returned `node-1` with status `True` |
| kubeconfig | Working | `kubectl get nodes` succeeded without `--server` |
| kubectl PATH | Working | `kubectl` resolved via `~/.local/bin` |
| Namespace query | Working | User confirmed command worked |
| Pod creation | Not yet tested | Scope stops before Nginx |
| Docker workload container creation | Not yet tested | No application workload created in this flow |
| CNI Pod networking | Unverified; fallback warning remains | Runtime namespace compatibility check rejected CNI |
| Service routing | Not verified; kube-proxy disabled | `--disable-proxy` in launch command |
| Cluster DNS | Not verified | DNS IP in CNI config does not prove a DNS service exists |
| TLS / remote API | Not configured | HTTP + loopback only; do not expose externally |

---

## 13. Next phase — first workload (not executed here)

After this baseline is saved, the next phase should be a deliberately small one-replica Nginx Deployment. Inspect each layer rather than treating `Running` as the only success condition.

```mermaid
flowchart TD
    A[Create Nginx Deployment] --> B[API stores Deployment]
    B --> C[Controller creates ReplicaSet and Pod]
    C --> D[Scheduler assigns node-1]
    D --> E[Kubelet observes assigned Pod]
    E --> F[Docker pulls image and creates container]
    F --> G[Pod status and IP reported]
    G --> H[Test process and HTTP response]
    H --> I[Test Pod networking separately]
```

Proposed commands for that next phase (not run in this document):

```bash
kubectl create deployment nginx --image=nginx:1.27 --replicas=1
kubectl get deployments
kubectl get pods -o wide
kubectl describe pod -l app=nginx
kubectl logs deployment/nginx
sudo docker ps
```

Do not advance to Services, DNS or multiple replicas until the single Pod has a valid container state, an assigned IP and tested connectivity. The CNI fallback warning remains unresolved and kube-proxy is disabled in the present launch command.

---

## 14. References

These upstream references were consulted for workspace structure, feature flags, all-in-one behavior and Docker installation. The exact local checkout should still be verified using `git rev-parse HEAD` and local file inspection.

1. [Rusternetes repository README](https://github.com/calfonso/rusternetes/blob/main/README.md)
2. [Rusternetes Development Guide](https://github.com/calfonso/rusternetes/blob/main/docs/DEVELOPMENT.md)
3. [Rusternetes All-in-One Binary guide](https://calfonso.github.io/rusternetes/guide/all-in-one.html)
4. [Rusternetes Installation guide — Cargo features](https://calfonso.github.io/rusternetes/guide/installation.html)
5. [Docker Engine installation for AlmaLinux](https://docs.docker.com/engine/install/almalinux/)
6. [CNI plugins releases](https://github.com/containernetworking/plugins/releases)

---

## 15. Quick reference — daily commands

```bash
# Check Redis
source ~/.config/rusternetes/redis.env
sudo docker ps --filter name=rusternetes-redis
sudo docker exec -e REDISCLI_AUTH="$REDIS_PASSWORD" \
  rusternetes-redis redis-cli --user default PING

# Start Rusternetes in a dedicated foreground terminal
cd ~/kubernetes-lab/rusternetes
REDIS_URL="redis://:${REDIS_PASSWORD}@127.0.0.1:6379/0"
sudo env DOCKER_HOST="unix:///var/run/docker.sock" \
  CONTAINER_RUNTIME=docker RUST_LOG=debug \
  ./target/release/rusternetes \
  --container-runtime docker \
  --storage-backend redis \
  --redis-url "$REDIS_URL" \
  --bind-address 127.0.0.1:6443 \
  --disable-proxy --log-level debug

# From another terminal
kubectl get nodes
kubectl get namespaces
kubectl get pods -A

# Stop Rusternetes: Ctrl+C in its foreground terminal
# Stop Redis only when intentionally stopping the storage service:
sudo docker stop rusternetes-redis
```
