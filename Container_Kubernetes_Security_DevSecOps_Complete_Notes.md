# Container Security, Kubernetes Security & DevSecOps

## Complete Beginner-to-Intermediate Teaching Notes

**Audience:** Class 11 / early undergraduate Computer Science students\
**Format:** Theory, architecture diagrams, command-line demonstrations,
YAML examples, practical assignments and capstone project\
**Core principle:** **Security ≠ Tools. Security = Design.**

------------------------------------------------------------------------

## Table of Contents

1.  [Learning objectives and security
    mindset](#1-learning-objectives-and-security-mindset)
2.  [What container security means](#2-what-container-security-means)
3.  [Security starts with Git and source
    code](#3-security-starts-with-git-and-source-code)
4.  [Dockerfile security](#4-dockerfile-security)
5.  [Image building and vulnerability
    scanning](#5-image-building-and-vulnerability-scanning)
6.  [Image signing and software supply-chain
    security](#6-image-signing-and-software-supply-chain-security)
7.  [Container registry security](#7-container-registry-security)
8.  [CI/CD pipeline security gates](#8-cicd-pipeline-security-gates)
9.  [Kubernetes security
    fundamentals](#9-kubernetes-security-fundamentals)
10. [Pod and workload security](#10-pod-and-workload-security)
11. [Kubernetes RBAC and identity](#11-kubernetes-rbac-and-identity)
12. [Kubernetes network security](#12-kubernetes-network-security)
13. [Kubernetes Secrets management](#13-kubernetes-secrets-management)
14. [Admission control and policy
    enforcement](#14-admission-control-and-policy-enforcement)
15. [Runtime security and Linux
    isolation](#15-runtime-security-and-linux-isolation)
16. [Resource protection and
    availability](#16-resource-protection-and-availability)
17. [Audit logging, monitoring and
    observability](#17-audit-logging-monitoring-and-observability)
18. [Incident response and recovery](#18-incident-response-and-recovery)
19. [End-to-end secure delivery
    architecture](#19-end-to-end-secure-delivery-architecture)
20. [Security checklist](#20-security-checklist)
21. [Hands-on labs](#21-hands-on-labs)
22. [Capstone project](#22-capstone-project)
23. [Suggested lesson plan](#23-suggested-lesson-plan)
24. [Corrections to common
    misconceptions](#24-corrections-to-common-misconceptions)
25. [Glossary](#25-glossary)
26. [Official references](#26-official-references)

------------------------------------------------------------------------

# 1. Learning objectives and security mindset

By the end of this module, students should be able to:

-   Explain container security across build time, deployment time and
    runtime.
-   Identify security weaknesses in source code, dependencies and
    Dockerfiles.
-   Build a smaller, maintainable image using a non-root user and
    multi-stage builds.
-   Explain vulnerability identifiers, severity and exploitability.
-   Scan an image and interpret findings without assuming that a scan
    proves safety.
-   Explain image signatures, SBOMs and build provenance.
-   Describe registry access controls and immutable image references.
-   Design security gates in a CI/CD pipeline.
-   Explain Kubernetes identities, RBAC, workload security and network
    policies.
-   Apply basic Pod security settings and resource limits.
-   Explain Secrets handling, admission control, runtime detection and
    audit logs.
-   Describe a basic incident response process.

## The central principle

> Container security is not simply scanning images. It is controlling
> what enters the software supply chain, what is allowed to run, what
> permissions it receives, what it can communicate with, and how
> suspicious behaviour is detected and contained.

Security is a design property that must be maintained throughout the
software lifecycle.

## Three security stages

``` mermaid
flowchart LR
    A["Build-time security"] --> B["Deployment-time security"] --> C["Runtime security"]
    A1["Source code<br/>Dependencies<br/>Dockerfile<br/>Image build"] --> A
    B1["Signatures<br/>Registry<br/>Identity<br/>Admission policies"] --> B
    C1["Least privilege<br/>Network isolation<br/>Detection<br/>Incident response"] --> C
```

-   **Build time:** establish trust in the source, dependencies, build
    process and artifact.
-   **Deployment time:** verify that the artifact and configuration
    satisfy policy.
-   **Runtime:** constrain workload behaviour and detect unexpected
    activity.

------------------------------------------------------------------------

# 2. What container security means

Container security is the set of practices and controls used to protect
container images, registries, container runtimes, workloads, host
systems and orchestration platforms.

Three desired outcomes:

1.  Only authorized and sufficiently trusted code is built.
2.  Only verified and policy-compliant images are deployed.
3.  Running workloads receive only the permissions and connectivity they
    need.

A container is not a complete virtual machine. In common Linux container
architectures, containers share the host kernel and use kernel isolation
mechanisms. Therefore, host security, runtime configuration and workload
isolation all matter.

## Container security lifecycle

``` mermaid
flowchart TD
    A["Developer writes code"] --> B["Git repository"]
    B --> C["Build and test"]
    C --> D["Container image"]
    D --> E["Scan, SBOM and sign"]
    E --> F["Container registry"]
    F --> G["Deployment policy checks"]
    G --> H["Kubernetes workload"]
    H --> I["Runtime monitoring"]
    I --> J["Incident response and improvement"]
    J -. feedback .-> B
```

## Threats to understand

  -----------------------------------------------------------------------
  Threat                  Example                 Relevant control
  ----------------------- ----------------------- -----------------------
  Malicious source change Unauthorized code       Review, branch
                          enters a branch         protection

  Leaked credential       API key committed to    Secret scanning,
                          Git                     rotation

  Vulnerable dependency   Old library has a known SCA, patching
                          flaw                    

  Unsafe image            Image contains          Minimal image, scanning
                          unnecessary tools or    
                          packages                

  Image substitution      Attacker replaces an    Signing, digest
                          image reference         pinning, admission
                                                  verification

  Excessive privilege     Container runs          Non-root, capability
                          privileged without need restrictions

  Lateral movement        Compromised Pod reaches NetworkPolicy,
                          unrelated services      segmentation

  Secret exposure         Workload can read       RBAC, secret scoping
                          credentials it does not 
                          need                    

  Resource exhaustion     Workload consumes all   Requests, limits,
                          node memory             quotas

  Runtime compromise      Unexpected shell or     Runtime detection,
                          process execution       response
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 3. Security starts with Git and source code

Security begins before an image is built. Source code, dependencies and
repository permissions influence the security of every later artifact.

## Common source-code risks

-   Passwords, tokens and API keys committed to a repository.
-   Vulnerable third-party libraries.
-   Unreviewed changes entering a protected branch.
-   Malicious or compromised dependencies.
-   Unauthorized changes to build workflows.
-   Sensitive files accidentally included in a build context.

## Source security controls

  -----------------------------------------------------------------------
  Control                             Meaning
  ----------------------------------- -----------------------------------
  Branch protection                   Restricts direct changes to
                                      important branches

  Pull request review                 Requires review before merging

  Secret scanning                     Detects credentials in source
                                      history or current files

  SAST                                Static Application Security
                                      Testing; examines code for insecure
                                      patterns

  SCA                                 Software Composition Analysis;
                                      identifies third-party components
                                      and known vulnerabilities

  DAST                                Dynamic Application Security
                                      Testing; tests a running
                                      application

  Commit signing                      Helps verify the identity
                                      associated with a commit

  Least privilege                     Limits repository and workflow
                                      permissions
  -----------------------------------------------------------------------

### Practical exercise

1.  Create a practice Git repository.
2.  Add a harmless dummy credential to a test file.
3.  Run a secret-scanning tool such as Gitleaks.
4.  Observe the finding.
5.  Remove the dummy credential and understand why rotating a real
    exposed credential is necessary.
6.  Protect the main branch and require pull requests.

Never use a real password, production token or cloud credential in a
classroom exercise.

------------------------------------------------------------------------

# 4. Dockerfile security

A Dockerfile describes how an image is built. It influences the
packages, files, users, permissions and commands present in the
resulting image.

A Dockerfile is not merely a list of build instructions; it is part of
the application's security posture.

## What a Dockerfile can define

-   Base image.
-   Operating-system packages.
-   Application dependencies.
-   Application source files.
-   Build instructions.
-   Environment configuration.
-   User and group.
-   Runtime command.

Every unnecessary package, executable, permission or file can increase
the attack surface.

## 4.1 Use a maintained and appropriate base image

Examples include:

-   Minimal Debian-based images.
-   Alpine-based images.
-   Distroless images.
-   Organization-approved golden images.

Minimal images can reduce unnecessary packages and executables. They are
not automatically secure. The image must be maintained, patched,
compatible with the application and scanned.

Distroless images contain only the application and its runtime
dependencies, rather than a general-purpose shell environment and
package manager. This can reduce the available attack surface, but does
not eliminate vulnerabilities.

## 4.2 Pin image references deliberately

Avoid relying on a moving `latest` tag in production:

``` dockerfile
FROM ubuntu:latest
```

Prefer a deliberate version:

``` dockerfile
FROM ubuntu:24.04
```

For reproducible artifact selection, pin a verified digest:

``` dockerfile
FROM ubuntu:24.04@sha256:REPLACE_WITH_VERIFIED_DIGEST
```

A tag is a named reference and may be moved. A digest identifies
specific content. Digest pinning must be paired with a process for
regularly updating to patched images.

## 4.3 Run as a non-root user

If no alternative user is configured, a container commonly runs as root
inside its container user namespace.

Root inside a normal container is not automatically unrestricted root on
the host. However, unnecessary root privileges increase risk,
particularly when combined with privileged mode, dangerous capabilities,
host mounts or runtime/kernel weaknesses.

Example:

``` dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt \
    && useradd --system --uid 10001 appuser

COPY --chown=appuser:appuser . .

USER 10001:10001

CMD ["python", "app.py"]
```

The application must be tested to ensure it can read required files and
write only to intended locations.

## 4.4 Use multi-stage builds

Build environments often need compilers, headers and development tools.
Production runtime environments usually do not.

``` mermaid
flowchart TD
    A["Builder stage"] --> B["Compile or package application"]
    B --> C["Copy required output"]
    C --> D["Minimal runtime stage"]
    D --> E["Final image"]
    A1["Compiler<br/>Build tools<br/>Development dependencies"] --> A
    D1["Application<br/>Runtime libraries<br/>Required assets"] --> D
```

Multi-stage builds keep build-only dependencies out of the final image
when the Dockerfile is designed correctly.

## 4.5 Never bake secrets into images

Do not put passwords or tokens in Dockerfile instructions:

``` dockerfile
# BAD EXAMPLE — never use real credentials
ENV DATABASE_PASSWORD=example-password
```

Do not copy `.env` files or private keys into the image.

Removing a secret in a later Dockerfile layer does not reliably remove
it from earlier layers. Use BuildKit secret mounts for build-time
credentials and a suitable secret-management mechanism for runtime
credentials.

## 4.6 Use `.dockerignore`

Example:

``` text
.git
.env
*.pem
*.key
secrets/
node_modules/
__pycache__/
*.log
```

This prevents unnecessary or sensitive files from entering the Docker
build context. Adapt the file to the actual application; do not blindly
exclude required files.

## 4.7 Additional Dockerfile practices

-   Copy only required files.
-   Install only required packages.
-   Pin application dependencies where appropriate.
-   Prefer explicit commands and predictable build steps.
-   Keep base images maintained.
-   Avoid embedding credentials.
-   Use non-root execution.
-   Use multi-stage builds where appropriate.
-   Rebuild regularly to receive security fixes.

## 4.8 Example multi-stage Dockerfile

This is an educational Python example. It assumes `app.py` and
`requirements.txt` exist.

``` dockerfile
# Build dependencies
FROM python:3.12-slim AS builder

WORKDIR /build
COPY requirements.txt .

RUN pip install --no-cache-dir --prefix=/install -r requirements.txt


# Runtime image
FROM python:3.12-slim

WORKDIR /app

COPY --from=builder /install /usr/local
COPY app.py .

RUN useradd --system --uid 10001 appuser

USER 10001:10001

EXPOSE 8000

CMD ["python", "app.py"]
```

This example still needs a maintained and appropriately pinned base
image, dependency review, image scanning and runtime hardening.
Multi-stage builds do not automatically make an image secure.

Reference: [Docker Build Best
Practices](https://docs.docker.com/build/building/best-practices/).

------------------------------------------------------------------------

# 5. Image building and vulnerability scanning

A successful image build does not prove that the image is secure.

Images may contain:

-   Operating-system packages.
-   Application libraries.
-   Third-party dependencies.
-   System utilities.
-   Configuration files.
-   Application binaries.

Any component can contain a vulnerability or insecure configuration.

## 5.1 Important vulnerability terminology

  -----------------------------------------------------------------------
  Term                                Definition
  ----------------------------------- -----------------------------------
  Vulnerability                       A weakness that could affect
                                      confidentiality, integrity or
                                      availability

  CVE                                 Common Vulnerabilities and
                                      Exposures; a public identifier for
                                      a documented vulnerability

  Exploit                             A method or code that takes
                                      advantage of a vulnerability

  Exploitability                      Whether the weakness can
                                      realistically be exploited in a
                                      given context

  CVSS                                Common Vulnerability Scoring
                                      System; a framework for assessing
                                      severity

  Zero-day                            A vulnerability exploited before an
                                      effective fix is available,
                                      commonly before public disclosure
  -----------------------------------------------------------------------

**CVE does not equal exploit.** An exploit may exist before a CVE is
assigned or publicly disclosed. A CVE does not automatically mean that a
particular application is exploitable.

Assess: - Affected package and version. - Whether the vulnerable
component is present. - Whether the affected functionality is
reachable. - Runtime configuration and privileges. - Available patches
or mitigations. - Severity and exploit intelligence.

## 5.2 Scanning tools

  -----------------------------------------------------------------------
  Tool                                Typical use
  ----------------------------------- -----------------------------------
  Trivy                               Images, filesystems, dependencies,
                                      configuration and secrets

  Grype                               Vulnerability scanning of images
                                      and filesystems

  Aqua Security products              Commercial cloud-native security
                                      capabilities

  Hadolint                            Dockerfile linting; not a
                                      vulnerability scanner

  Syft                                Software Bill of Materials
                                      generation
  -----------------------------------------------------------------------

## 5.3 Example scan commands

Build a practice image:

``` bash
docker build -t student-app:v1 .
```

Scan it with Trivy:

``` bash
trivy image student-app:v1
```

Scan with Grype:

``` bash
grype student-app:v1
```

Generate an SBOM using Syft:

``` bash
syft student-app:v1 -o table
```

Tool syntax and output can change by release. Consult the official
documentation for the installed version.

## 5.4 Vulnerability remediation workflow

``` mermaid
flowchart TD
    A["Build image"] --> B["Run vulnerability scan"]
    B --> C["Finding detected?"]
    C -->|No| D["Record result and continue policy checks"]
    C -->|Yes| E["Identify package and affected version"]
    E --> F["Assess applicability and severity"]
    F --> G["Patch, upgrade or mitigate"]
    G --> H["Rebuild image"]
    H --> I["Scan again"]
    I --> J["Document result"]
```

A scan is evidence about known findings at a point in time. It is not
proof that an image is safe.

------------------------------------------------------------------------

# 6. Image signing and software supply-chain security

After an image is built, teams need confidence about its origin and
integrity.

## 6.1 Image signing

A digital signature helps establish: - Which identity or key signed an
artifact. - Whether the signature verifies against the artifact. -
Whether the artifact corresponds to the signed content.

Cosign is a tool in the Sigstore ecosystem.

Example using a locally managed key pair:

``` bash
# Sign an image
cosign sign --key cosign.key \
  registry.example.com/student-app:v1

# Verify an image
cosign verify --key cosign.pub \
  registry.example.com/student-app:v1
```

This is an illustrative key-based workflow. Sigstore also supports
keyless signing. Follow current Cosign documentation for registry
authentication, signature storage and verification policy.

Signing helps detect unauthorized substitution or modification when
verification is correctly enforced. It does not remove vulnerabilities.
Compromised signing credentials or an untrusted build identity can
undermine trust.

## 6.2 SBOM --- Software Bill of Materials

An SBOM is an inventory of software components included in an artifact.

It may identify: - Operating-system packages. - Libraries. -
Frameworks. - Dependency versions. - Component relationships.

Why it matters: if a vulnerability is announced in a library, an
organization can use SBOM data to help determine which applications
include the affected component.

## 6.3 Build provenance

Provenance describes where and how an artifact was produced.

It may include: - Source repository. - Source revision. - Build system
identity. - Build process and parameters. - Artifact identity.

## 6.4 Compare the concepts

  Concept              Question answered
  -------------------- ----------------------------------------------------------
  SBOM                 What components are in the software?
  Signature            Who signed this artifact, and does verification succeed?
  Provenance           Where and how was the artifact built?
  Vulnerability scan   What known issues were detected?

Useful references: - [Sigstore](https://docs.sigstore.dev/) -
[Cosign](https://docs.sigstore.dev/cosign/overview/) - [SLSA
framework](https://slsa.dev/)

------------------------------------------------------------------------

# 7. Container registry security

A container registry stores and distributes images.

Examples: - Docker Hub. - GitHub Container Registry (GHCR). - Amazon
Elastic Container Registry (ECR). - Google Artifact Registry. - Azure
Container Registry (ACR). - Private self-hosted registries.

A registry is an important security boundary between build systems and
runtime environments.

## 7.1 Understand registry, repository, tag and digest

Example:

``` text
ghcr.io/company/student-app:v1
```

  Part            Meaning
  --------------- --------------------
  `ghcr.io`       Registry hostname
  `company`       Namespace or owner
  `student-app`   Image repository
  `v1`            Tag

Tags are generally mutable references. A digest identifies specific
content.

Example:

``` text
ghcr.io/company/student-app@sha256:REPLACE_WITH_REAL_DIGEST
```

Use a real digest obtained from the registry or image tooling. Do not
copy placeholder values.

## 7.2 Registry security controls

  -----------------------------------------------------------------------
  Control                             Purpose
  ----------------------------------- -----------------------------------
  Private repositories                Restrict visibility

  Strong authentication               Verify users and systems

  RBAC                                Restrict push, pull and
                                      administration

  Read-only production access         Prevent runtime identities from
                                      modifying artifacts

  Vulnerability scanning              Identify known image issues

  Immutable tags                      Prevent tag replacement where
                                      supported

  Digest pinning                      Reference exact artifact content

  Audit logs                          Track activity

  Retention policies                  Remove obsolete artifacts safely
  -----------------------------------------------------------------------

A private registry does not automatically make its images trustworthy.
Access control, scanning, signatures, provenance and deployment policy
solve different problems.

------------------------------------------------------------------------

# 8. CI/CD pipeline security gates

A CI/CD pipeline should not blindly deploy every successful build.
Security checks should be integrated into the delivery process.

## 8.1 Recommended pipeline stages

  -----------------------------------------------------------------------
  Stage                   Check                   Purpose
  ----------------------- ----------------------- -----------------------
  Source                  Branch protection and   Control changes
                          review                  

  Source                  Secret scanning         Detect exposed
                                                  credentials

  Code                    SAST                    Identify insecure code
                                                  patterns

  Dependencies            SCA                     Identify vulnerable
                                                  libraries

  Dockerfile              Linting                 Detect unsafe build
                                                  patterns

  Build                   Trusted build process   Control artifact
                                                  creation

  Image                   Vulnerability scan      Find known issues

  Image                   SBOM generation         Record components

  Image                   Signing and provenance  Establish artifact
                                                  trust

  Policy                  Policy evaluation       Enforce requirements

  Registry                Authorized publishing   Control distribution

  Deployment              Signature and digest    Deploy approved
                          verification            artifacts

  Runtime                 Monitoring and          Identify unexpected
                          detection               behaviour
  -----------------------------------------------------------------------

## 8.2 Example security-gate logic

``` mermaid
flowchart TD
    A["Developer opens pull request"] --> B["Review and branch checks"]
    B --> C["Secret scan"]
    C --> D["SAST and dependency scan"]
    D --> E["Dockerfile lint"]
    E --> F["Build image"]
    F --> G["Image scan"]
    G --> H["Generate SBOM and provenance"]
    H --> I["Sign image"]
    I --> J["Policy checks"]
    J --> K["Publish approved image"]
    K --> L["Deployment verification"]
    L --> M["Deploy"]
    C -->|Failure| X["Block and investigate"]
    D -->|Failure| X
    G -->|Policy failure| X
    J -->|Failure| X
```

## 8.3 Pipeline secrets

Do not hardcode credentials in workflow YAML.

Bad:

``` yaml
# BAD EXAMPLE
env:
  CLOUD_SECRET: "example-secret"
```

Better: - Use the CI platform's protected secret store. - Prefer
short-lived identity federation such as GitHub Actions OIDC where
supported. - Give workflows minimum permissions. - Separate build and
deployment identities. - Rotate exposed credentials.

Build-time secrets and application runtime secrets are different. A
build process should not automatically receive every production
credential.

## 8.4 DevSecOps

DevSecOps integrates security into development and operations instead of
treating security as a final inspection.

``` mermaid
flowchart LR
    A["Plan"] --> B["Code"]
    B --> C["Build"]
    C --> D["Test"]
    D --> E["Scan"]
    E --> F["Release"]
    F --> G["Deploy"]
    G --> H["Operate"]
    H --> I["Monitor"]
    I -. feedback .-> A
```

Security checks are continuous and proportionate to risk.

------------------------------------------------------------------------

# 9. Kubernetes security fundamentals

Kubernetes orchestrates containerized workloads. It provides security
mechanisms, but administrators must configure them appropriately.

## 9.1 Managed and self-managed Kubernetes

Examples of managed Kubernetes: - Google Kubernetes Engine (GKE). -
Amazon Elastic Kubernetes Service (EKS). - Azure Kubernetes Service
(AKS).

A managed provider operates significant portions of the control-plane
infrastructure, depending on the service and configuration. Customers
still have responsibility for workload security, identities, access,
network policy, Secrets, images, applications and configuration.

Managed Kubernetes does not mean fully managed application security.

## 9.2 Six security pillars

  Pillar                Main question
  --------------------- -----------------------------------------------
  Identity and access   Who can access the cluster and API?
  Workload security     What can a Pod or container do?
  Network security      Which workloads can communicate?
  Secrets management    How are credentials protected?
  Policy enforcement    Which configurations are permitted?
  Runtime detection     What happens when suspicious activity occurs?

## 9.3 Kubernetes API request path

``` mermaid
flowchart TD
    A["kubectl / API client"] --> B["Authentication"]
    B --> C["Authorization (RBAC and other authorizers)"]
    C --> D["Admission control"]
    D --> E["API validation and processing"]
    E --> F["Persist desired state"]
    F --> G["Controllers and scheduler act"]
```

This is a simplified conceptual flow. Actual API request processing
contains additional stages and implementation details.

------------------------------------------------------------------------

# 10. Pod and workload security

A Pod is Kubernetes' smallest deployable workload unit. It may contain
one or more containers.

Containers in the same Pod share: - A network namespace and Pod IP. -
Port space and localhost communication. - Volumes that are explicitly
mounted by multiple containers.

They do not automatically share every filesystem or all storage.

Containers in one Pod should generally belong to the same trust
boundary. Avoid placing unrelated workloads with different trust
requirements in one Pod.

## 10.1 Pod security context

A SecurityContext defines security-related settings at Pod or container
level.

  -----------------------------------------------------------------------
  Setting                             Purpose
  ----------------------------------- -----------------------------------
  `runAsNonRoot`                      Require non-root execution

  `runAsUser`                         Set process UID

  `runAsGroup`                        Set process GID

  `readOnlyRootFilesystem`            Prevent writes to the container
                                      root filesystem

  `allowPrivilegeEscalation`          Control privilege escalation

  `capabilities`                      Add or drop Linux capabilities

  `seccompProfile`                    Restrict system calls

  `privileged`                        Control privileged container
                                      execution
  -----------------------------------------------------------------------

## 10.2 Hardened educational Pod example

The following example uses an unprivileged NGINX image and a non-root
identity. Test the selected image and settings in your environment. A
read-only root filesystem may require explicit writable temporary or
cache volumes for a particular application.

``` yaml
apiVersion: v1
kind: Pod
metadata:
  name: secure-nginx
  labels:
    app: secure-nginx
spec:
  automountServiceAccountToken: false

  securityContext:
    runAsNonRoot: true
    runAsUser: 101
    runAsGroup: 101
    seccompProfile:
      type: RuntimeDefault

  containers:
    - name: nginx
      image: nginxinc/nginx-unprivileged:stable
      ports:
        - name: http
          containerPort: 8080

      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop:
            - ALL

      resources:
        requests:
          cpu: 100m
          memory: 64Mi
        limits:
          cpu: 500m
          memory: 256Mi
```

Apply and inspect:

``` bash
kubectl apply -f secure-nginx.yaml
kubectl get pod secure-nginx
kubectl describe pod secure-nginx
kubectl logs secure-nginx
```

## 10.3 Linux capabilities

Linux capabilities divide traditional root privileges into smaller
units.

Examples: - `NET_ADMIN`: network administration operations. -
`SYS_ADMIN`: broad collection of system-administration privileges. -
`NET_RAW`: raw and packet socket operations.

A restrictive baseline is:

``` yaml
securityContext:
  capabilities:
    drop:
      - ALL
```

Add back only capabilities that are explicitly required and justified.

## 10.4 Read-only root filesystem

A read-only root filesystem prevents the application from modifying its
container root filesystem. Applications that need temporary files should
receive narrowly scoped writable volumes.

Benefits: - Limits modification of system files. - Makes some
persistence techniques harder. - Encourages explicit writable paths. -
Reduces unnecessary write access.

## 10.5 Pod Security Standards

Kubernetes defines three Pod Security Standards:

  -----------------------------------------------------------------------
  Standard                            Meaning
  ----------------------------------- -----------------------------------
  Privileged                          Broadly unrestricted; intended only
                                      for workloads that genuinely
                                      require it

  Baseline                            Prevents known privilege-escalation
                                      configurations while supporting
                                      common workloads

  Restricted                          Stronger hardening requirements for
                                      workload security
  -----------------------------------------------------------------------

Pod Security Admission can enforce these standards at namespace level.

Example:

``` bash
kubectl label namespace default \
  pod-security.kubernetes.io/enforce=restricted
```

This affects admission of new Pods in the namespace; it does not
automatically rewrite existing Pods. The example may cause existing
application manifests to be rejected when recreated if they do not meet
the Restricted standard.

Reference: [Kubernetes Pod Security
Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/).

------------------------------------------------------------------------

# 11. Kubernetes RBAC and identity

RBAC means Role-Based Access Control. It defines which authenticated
identities can perform which actions on Kubernetes resources.

Examples: - Administrator: manages cluster resources. - Developer:
manages permitted application resources. - Viewer: reads selected
resources. - Controller identity: accesses only resources required for
its function.

## 11.1 Four RBAC objects

  Object               Purpose
  -------------------- -------------------------------------------------
  Role                 Defines permissions within a namespace
  ClusterRole          Defines cluster-wide or reusable permissions
  RoleBinding          Grants a Role or ClusterRole within a namespace
  ClusterRoleBinding   Grants a ClusterRole at cluster scope

## 11.2 Example: read-only Pod access

Create `pod-reader-role.yaml`:

``` yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: default
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
```

Create `pod-reader-binding.yaml`:

``` yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: developer-pod-reader
  namespace: default
subjects:
  - kind: User
    name: developer1
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

Apply:

``` bash
kubectl apply -f pod-reader-role.yaml
kubectl apply -f pod-reader-binding.yaml
```

The identity must be recognized by the cluster's configured
authentication system. The RoleBinding does not create a user account.

Check permissions:

``` bash
kubectl auth can-i get pods --as=developer1 -n default
kubectl auth can-i delete pods --as=developer1 -n default
```

Expected results for an identity with only this Role:

``` text
yes
no
```

The impersonation check itself requires suitable permissions for the
operator running `kubectl auth can-i --as`.

## 11.3 ServiceAccounts

A ServiceAccount is an identity for processes running inside Kubernetes.

Examples: - Application needs to read a specific Kubernetes resource. -
Controller needs to watch Pods. - Automation process needs restricted
API access.

Do not automatically mount ServiceAccount credentials into every Pod.

``` yaml
spec:
  automountServiceAccountToken: false
```

If API access is required, create a dedicated ServiceAccount and grant
minimum permissions.

**Golden rule:** Give users and workloads only the permissions they
require.

Reference: [Kubernetes
RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/).

------------------------------------------------------------------------

# 12. Kubernetes network security

Kubernetes networking often permits broad Pod-to-Pod communication
unless network policies or other controls restrict it.

A compromised Pod may otherwise be able to reach workloads that it does
not need to access.

## 12.1 NetworkPolicy

NetworkPolicy can control: - Ingress: traffic entering selected Pods. -
Egress: traffic leaving selected Pods. - Pod-to-Pod communication. -
Namespace-scoped communication. - Selected external traffic, subject to
policy and implementation details.

The cluster network plugin must support and enforce NetworkPolicy.

## 12.2 Three-tier example

``` mermaid
flowchart TD
    U["Users / permitted ingress"] --> F["Frontend Pod"]
    F --> B["Backend Pod"]
    B --> D["Database Pod"]
    F -. "Direct database access denied" .-> D
    D -. "Unnecessary outbound access denied" .-> X["External network"]
```

Expected communication:

  Source              Destination        Expected
  ------------------- ------------------ ----------------------
  Permitted ingress   Frontend           Allow
  Frontend            Backend            Allow
  Backend             Database           Allow
  Frontend            Database           Deny
  Database            External network   Deny unless required

## 12.3 Example: restrict database ingress

This policy allows ingress to database Pods only from backend Pods
selected by label in the same namespace, on TCP port 5432.

``` yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: database-restriction
  namespace: default
spec:
  podSelector:
    matchLabels:
      app: database

  policyTypes:
    - Ingress

  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: backend
      ports:
        - protocol: TCP
          port: 5432
```

This policy does not define egress restrictions. Design ingress and
egress requirements separately. Also ensure that labels and namespaces
match the intended architecture.

## 12.4 Additional concepts

-   Network segmentation.
-   Ingress and egress filtering.
-   DNS restrictions.
-   Service-to-service communication.
-   Zero-trust networking.
-   Service mesh.
-   Mutual TLS (mTLS).

**Principle:** A workload should communicate only with the services it
needs.

Reference: [Kubernetes Network
Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/).

------------------------------------------------------------------------

# 13. Kubernetes Secrets management

Applications often need: - Database passwords. - API keys. - Cloud
credentials. - TLS certificates. - Access tokens.

These are sensitive values and should not be committed to source
repositories or baked into images.

## 13.1 Kubernetes Secret example

``` yaml
apiVersion: v1
kind: Secret
metadata:
  name: database-secret
  namespace: default
type: Opaque
stringData:
  username: appuser
  password: CHANGE-ME-USE-A-SECURE-SECRET-INJECTION-METHOD
```

This is an illustrative manifest. Do not store real production
credentials in a source-controlled YAML file.

## 13.2 Base64 is not encryption

Kubernetes Secret data may be represented using Base64 encoding. Base64
is an encoding format, not encryption.

Example:

``` bash
echo -n "password123" | base64
```

Output:

``` text
cGFzc3dvcmQxMjM=
```

Anyone can decode it.

## 13.3 Secret security controls

  Control                   Purpose
  ------------------------- ----------------------------------------------------
  RBAC                      Restrict who can read Secrets
  Encryption at rest        Protect stored Secret data
  External secret manager   Centralize credential management
  Short-lived credentials   Reduce exposure duration
  Rotation                  Replace credentials periodically or after exposure
  Audit logging             Track access
  Limited mounting          Expose credentials only to required workloads

Kubernetes Secrets are not automatically encrypted in etcd in every
configuration. Configure encryption at rest and protect access to the
API and backing datastore.

## 13.4 External secret-management systems

Examples: - HashiCorp Vault. - AWS Secrets Manager. - Google Secret
Manager. - Azure Key Vault. - Secrets Store CSI Driver.

A workload should receive only the credentials it needs. Avoid giving
every Pod access to every Secret.

Reference: [Kubernetes
Secrets](https://kubernetes.io/docs/concepts/configuration/secret/).

------------------------------------------------------------------------

# 14. Admission control and policy enforcement

RBAC asks:

**Is this identity authorized to make this API request?**

Admission control asks:

**Does the requested object comply with the cluster's admission
policies?**

Permission to create a Pod does not mean permission to create any
possible Pod configuration.

## 14.1 Admission flow

``` mermaid
flowchart TD
    A["API request"] --> B["Authentication"]
    B --> C["Authorization"]
    C --> D["Mutating admission"]
    D --> E["Validating admission"]
    E --> F["API validation and persistence"]
    C -->|Denied| X["Reject"]
    E -->|Denied| X
```

This is a simplified view of API request processing.

## 14.2 Example policies

An organization may require: - Containers run as non-root. - Privileged
containers are prohibited. - Images come from approved registries. -
Images have valid signatures. - Resource requests and limits are
defined. - Only approved capabilities are enabled.

## 14.3 Policy tools

  -----------------------------------------------------------------------
  Tool                                Purpose
  ----------------------------------- -----------------------------------
  Pod Security Admission              Enforces Pod Security Standards

  Kyverno                             Kubernetes policy management

  OPA Gatekeeper                      Policy enforcement using Open
                                      Policy Agent

  ValidatingAdmissionPolicy           Native Kubernetes admission policy
                                      mechanism
  -----------------------------------------------------------------------

Policy tools should be configured, tested and operated carefully. Start
with audit or warning modes where appropriate before enforcing policies
across a production cluster.

------------------------------------------------------------------------

# 15. Runtime security and Linux isolation

An image may be scanned, signed and approved, yet the application can
behave unexpectedly after it starts.

Image scanning examines known properties of an artifact. Runtime
security examines what happens while the workload executes.

## 15.1 Examples of suspicious behaviour

-   Unexpected shell execution.
-   Unexpected process creation.
-   Unauthorized file modifications.
-   Unexpected network connections.
-   Attempts to access sensitive host resources.
-   Suspicious privilege escalation.
-   Unexpected credential access.

## 15.2 Runtime security tools

  -----------------------------------------------------------------------
  Tool                                Purpose
  ----------------------------------- -----------------------------------
  Falco                               Detects suspicious runtime activity
                                      using rules and event data

  Tracee                              Observes and detects Linux runtime
                                      activity using eBPF

  Commercial runtime security         Provide additional detection,
  platforms                           response and policy features
  -----------------------------------------------------------------------

Official projects: - [Falco](https://falco.org/docs/) -
[Tracee](https://github.com/aquasecurity/tracee)

## 15.3 What is eBPF?

eBPF stands for Extended Berkeley Packet Filter. It is a Linux kernel
technology that allows programs to execute in a controlled kernel
environment and observe or interact with selected system events.

Security uses include observing: - Process execution. - System calls. -
Network activity. - File operations. - Security-relevant events.

Students should first understand why runtime events matter before
attempting eBPF programming.

## 15.4 Container isolation technologies

  -----------------------------------------------------------------------
  Technology                          Purpose
  ----------------------------------- -----------------------------------
  Linux namespaces                    Isolate process and system-resource
                                      views

  cgroups                             Control and account for resource
                                      usage

  seccomp                             Restrict system calls

  AppArmor                            Mandatory access-control profiles

  SELinux                             Mandatory access control

  gVisor                              Additional application-kernel
                                      isolation

  Kata Containers                     Lightweight virtual-machine
                                      isolation for containers
  -----------------------------------------------------------------------

Containers commonly share the host kernel. Host kernel patching and
correct isolation configuration are therefore important.

------------------------------------------------------------------------

# 16. Resource protection and availability

Security also includes protecting service availability.

A compromised or badly configured workload might consume excessive CPU,
memory, storage or network resources and affect other applications.

## 16.1 Resource requests and limits

Example:

``` yaml
resources:
  requests:
    cpu: "100m"
    memory: "128Mi"
  limits:
    cpu: "500m"
    memory: "256Mi"
```

-   **Requests:** resources Kubernetes uses when scheduling a Pod.
-   **Limits:** maximum resource usage enforced through runtime and
    kernel mechanisms. CPU and memory have different enforcement
    behaviour.

## 16.2 Other controls

-   ResourceQuota.
-   LimitRange.
-   PodDisruptionBudget.
-   Horizontal Pod Autoscaler.
-   Node resource isolation.
-   Storage quotas and monitoring.

## 16.3 Denial-of-service examples

-   Memory exhaustion.
-   CPU exhaustion.
-   Excessive process creation.
-   Storage exhaustion.
-   Network bandwidth exhaustion.

A workload should not be allowed to consume unlimited cluster resources.

------------------------------------------------------------------------

# 17. Audit logging, monitoring and observability

A running cluster needs visibility into both health and
security-relevant activity.

## 17.1 Audit logs

Kubernetes audit logs record API activity.

Questions they can help answer: - Who created a Pod? - Who deleted a
Deployment? - Who accessed a Secret? - Who changed a RoleBinding? - Who
modified a NetworkPolicy?

Audit policy determines which events and request details are recorded.
Protect logs because they may contain sensitive metadata.

## 17.2 Monitoring vs logging vs auditing vs runtime detection

  Concept             Question
  ------------------- ------------------------------------
  Monitoring          Is the system healthy?
  Logging             What happened inside the system?
  Auditing            Who performed an action, and when?
  Runtime detection   Is suspicious activity happening?

## 17.3 Common tools

  Tool            Purpose
  --------------- ------------------------------------------
  Prometheus      Metrics collection
  Grafana         Dashboards and visualization
  Falco           Runtime threat detection
  Loki            Log aggregation
  OpenTelemetry   Telemetry instrumentation and collection

## 17.4 Example investigation

Suppose a developer deletes a production database Pod.

Investigate: 1. Which identity performed the action? 2. When did it
happen? 3. Which API request was made? 4. Was the action authorized? 5.
Was the action expected? 6. What was the impact? 7. How should the
system recover?

------------------------------------------------------------------------

# 18. Incident response and recovery

Security does not end when an alert fires. Teams need a documented
process to investigate, contain and recover.

## Incident response lifecycle

``` mermaid
flowchart TD
    A["Preparation"] --> B["Detection"]
    B --> C["Containment"]
    C --> D["Eradication"]
    D --> E["Recovery"]
    E --> F["Lessons learned"]
    F -. improve controls .-> A
```

### 1. Preparation

-   Backups.
-   Monitoring.
-   Access controls.
-   Incident contacts and procedures.
-   Tested recovery plans.

### 2. Detection

-   Identify suspicious activity.
-   Confirm whether the alert is meaningful.
-   Determine affected workloads and systems.

### 3. Containment

-   Isolate affected workloads where appropriate.
-   Restrict access.
-   Prevent further damage.
-   Preserve evidence.

### 4. Eradication

-   Remove malicious components.
-   Patch the weakness.
-   Rotate exposed credentials.
-   Correct insecure configuration.

### 5. Recovery

-   Deploy verified artifacts.
-   Restore data where required.
-   Confirm application health.
-   Monitor for recurrence.

### 6. Lessons learned

-   Identify root cause.
-   Improve policies and automation.
-   Document findings.
-   Test the improved controls.

Do not automatically delete a suspicious Pod before considering evidence
preservation and investigation requirements.

------------------------------------------------------------------------

# 19. End-to-end secure delivery architecture

This is the central architecture students should understand.

``` mermaid
flowchart TD
    DEV["Developer"] --> GIT["Git / GitHub"]
    GIT --> SRC["Source security<br/>Review, secret scan, SAST, SCA"]
    SRC --> DF["Dockerfile security<br/>Base image, user, dependencies"]
    DF --> BUILD["Trusted image build"]
    BUILD --> SCAN["Image scan"]
    SCAN --> SBOM["SBOM and provenance"]
    SBOM --> SIGN["Image signing"]
    SIGN --> REG["Container registry"]
    REG --> VERIFY["Deployment verification<br/>Digest, signature, policy"]
    VERIFY --> K8S["Kubernetes cluster"]

    K8S --> RBAC["RBAC and identities"]
    K8S --> POD["Hardened Pods"]
    K8S --> NET["Network policies"]
    K8S --> SEC["Secrets and admission policies"]

    RBAC --> RUN["Runtime workloads"]
    POD --> RUN
    NET --> RUN
    SEC --> RUN

    RUN --> DETECT["Runtime detection"]
    DETECT --> OBS["Logs, metrics and audit"]
    OBS --> IR["Incident response"]
    IR -. feedback .-> GIT
```

## Security control mapping

  Layer                 Main controls
  --------------------- -------------------------------------------------------
  Source                Reviews, branch protection, secret scanning
  Build                 Trusted builders, dependency checks
  Image                 Minimal image, scanning, SBOM, signature
  Registry              Authentication, authorization, digest references
  CI/CD                 Security gates, protected secrets, least privilege
  Kubernetes identity   RBAC, ServiceAccounts
  Pod                   Non-root, seccomp, capabilities, read-only filesystem
  Network               NetworkPolicy and segmentation
  Secrets               Encryption, limited access, rotation
  Admission             Pod Security Admission and policy engines
  Runtime               Detection and isolation
  Operations            Audit logs, monitoring, incident response

------------------------------------------------------------------------

# 20. Complete security checklist

Use this as a practical verification checklist. A checked item should
mean that the control was implemented and verified, not merely
discussed.

## Source code security

-   [ ] No hardcoded credentials.
-   [ ] Branch protection enabled.
-   [ ] Pull request reviews enabled.
-   [ ] Dependencies checked.
-   [ ] Secret scanning enabled.

## Dockerfile security

-   [ ] Maintained base image selected.
-   [ ] Image version or digest controlled.
-   [ ] Non-root user configured.
-   [ ] No secrets embedded.
-   [ ] Multi-stage build used where useful.
-   [ ] Unnecessary packages removed.
-   [ ] `.dockerignore` configured.
-   [ ] Dependencies maintained.

## Image security

-   [ ] Image vulnerability scan completed.
-   [ ] Findings assessed and remediated or documented.
-   [ ] SBOM generated.
-   [ ] Image signature created.
-   [ ] Provenance recorded where supported.

## Registry security

-   [ ] Authentication enabled.
-   [ ] Push permissions restricted.
-   [ ] Production access controlled.
-   [ ] Digests used for critical deployment references.
-   [ ] Audit logs available.

## CI/CD security

-   [ ] Source checks enabled.
-   [ ] SAST and dependency checks configured.
-   [ ] Dockerfile linting configured.
-   [ ] Image scanning enabled.
-   [ ] Signing and policy checks enabled.
-   [ ] Pipeline secrets protected.
-   [ ] Workflow permissions minimized.

## Kubernetes workload security

-   [ ] Non-root execution.
-   [ ] Privilege escalation disabled.
-   [ ] Unneeded capabilities dropped.
-   [ ] Read-only root filesystem where possible.
-   [ ] Seccomp configured.
-   [ ] Resource requests and limits defined.

## Kubernetes access security

-   [ ] RBAC follows least privilege.
-   [ ] ServiceAccounts restricted.
-   [ ] Unused token mounting disabled.
-   [ ] Pod Security Standards enforced.

## Network and secrets

-   [ ] NetworkPolicies configured and enforced.
-   [ ] Secret access restricted.
-   [ ] Encryption at rest configured.
-   [ ] Credential rotation process defined.

## Runtime and operations

-   [ ] Runtime monitoring enabled.
-   [ ] Audit logging configured.
-   [ ] Backups tested.
-   [ ] Incident response process documented.

------------------------------------------------------------------------

# 21. Hands-on labs

Use an isolated local lab or approved sandbox. Students should not run
intentionally insecure workloads on public or production infrastructure.

## Lab 1 --- Inspect a container

Objectives: - Understand images and containers. - Inspect container
processes. - Understand container configuration.

Commands:

``` bash
docker version
docker info
docker images
docker ps -a
docker run --rm hello-world
```

Questions: 1. What is an image? 2. What is a container? 3. What is the
difference between `docker ps` and `docker images`? 4. Why does a
container use the host kernel in a typical Linux setup?

## Lab 2 --- Compare root and non-root execution

Build two practice images: one using the default user and one with a
dedicated non-root user.

Inspect:

``` bash
docker image inspect student-app:v1
docker run --rm student-app:v1 id
```

Questions: 1. Which UID runs the application? 2. Why should an
application not need root unnecessarily? 3. Does container root
automatically mean host root?

## Lab 3 --- Scan an image

``` bash
trivy image student-app:v1
```

Students should record: - Package name. - Installed version. -
Vulnerability identifier. - Severity. - Fixed version if available. -
Whether the finding is relevant to the application's use.

Do not treat every finding as equally exploitable.

## Lab 4 --- Generate an SBOM

``` bash
syft student-app:v1 -o table
```

Students should identify: - Operating-system packages. - Application
libraries. - Component versions.

## Lab 5 --- Sign and verify an image

Use Cosign in a practice registry or approved lab.

``` bash
cosign sign --key cosign.key REGISTRY/OWNER/IMAGE:TAG
cosign verify --key cosign.pub REGISTRY/OWNER/IMAGE:TAG
```

Students should explain the difference between image scanning and image
signing.

## Lab 6 --- Apply Kubernetes workload security

Apply the secure Pod example from Section 10.

``` bash
kubectl apply -f secure-nginx.yaml
kubectl get pods
kubectl describe pod secure-nginx
kubectl logs secure-nginx
```

Investigate any admission rejection or application failure. Do not
simply remove security settings to make the Pod run; determine which
setting caused the problem and whether the workload can be adapted
safely.

## Lab 7 --- RBAC

Apply the Role and RoleBinding from Section 11.

``` bash
kubectl auth can-i get pods --as=developer1 -n default
kubectl auth can-i delete pods --as=developer1 -n default
```

Explain why the identity can read Pods but cannot delete them.

## Lab 8 --- NetworkPolicy

1.  Deploy frontend, backend and database practice Pods.
2.  Label each Pod.
3.  Apply the database NetworkPolicy.
4.  Test permitted and denied communication.
5.  Confirm that the CNI actually enforces the policy.

## Lab 9 --- CI/CD security pipeline

Build a GitHub Actions workflow that: 1. Checks out source. 2. Runs
secret scanning. 3. Runs a dependency scan. 4. Lints the Dockerfile. 5.
Builds the image. 6. Scans the image. 7. Generates an SBOM. 8. Signs and
publishes an approved image using protected credentials.

Use minimum workflow permissions and never expose real secrets in logs.

## Lab 10 --- Runtime investigation

In an isolated lab: 1. Run a test application. 2. Configure a runtime
detection tool. 3. Observe normal application behaviour. 4. Trigger a
safe test event. 5. Inspect the alert. 6. Explain how the team would
investigate and contain the event.

------------------------------------------------------------------------

# 22. Capstone project --- Secure a complete application

**Objective:** Students build a simple application, secure its image,
deploy it into Kubernetes and monitor it.

## Required workflow

  -----------------------------------------------------------------------
  Step                    Student activity        Expected evidence
  ----------------------- ----------------------- -----------------------
  1                       Create Git repository   Source repository

  2                       Write a deliberately    Initial baseline
                          insecure practice       
                          Dockerfile              

  3                       Identify weaknesses     Security review

  4                       Create a hardened       Non-root, controlled
                          Dockerfile              build

  5                       Build image             Image artifact

  6                       Scan image              Vulnerability report

  7                       Generate SBOM           Component inventory

  8                       Sign image              Signature verification

  9                       Push to registry        Published artifact

  10                      Create CI/CD pipeline   Automated checks

  11                      Deploy to Kubernetes    Running application

  12                      Configure RBAC          Restricted identity

  13                      Apply NetworkPolicy     Restricted
                                                  communication

  14                      Apply SecurityContext   Restricted Pod
                                                  privileges

  15                      Configure monitoring    Logs and health
                                                  evidence

  16                      Present security review Explanation of design
                                                  decisions
  -----------------------------------------------------------------------

## Deliberately insecure challenge

Give students a practice configuration containing these mistakes:

-   Container runs as root.
-   Image uses an uncontrolled base reference.
-   Database password is hardcoded.
-   Container runs in privileged mode without justification.
-   No resource limits.
-   Everyone has cluster-admin access.
-   All Pods can communicate unnecessarily.
-   Images are deployed without verification.

Students must identify each weakness, explain the potential impact,
implement a safer alternative and demonstrate that the alternative
works.

## Suggested assessment rubric

  Assessment                                      Weight
  ------------------------------------------- ----------
  Understanding of concepts                          20%
  Dockerfile and image hardening                     20%
  CI/CD and supply-chain controls                    20%
  Kubernetes workload and identity security          20%
  Network, monitoring and incident response          10%
  Documentation and presentation                     10%
  **Total**                                     **100%**

------------------------------------------------------------------------

# 23. Suggested lesson plan

For Class 11 students, teach the concepts progressively. Do not
introduce every tool at once.

  Lesson   Topic
  -------- --------------------------------------------
  1        Introduction to container security
  2        Git and source-code security
  3        Dockerfile security
  4        Secure image construction
  5        Vulnerability scanning and CVEs
  6        Image signing and supply-chain security
  7        Container registry security
  8        CI/CD security gates
  9        Kubernetes security architecture
  10       Pod and workload security
  11       Linux capabilities and SecurityContext
  12       Kubernetes RBAC and identity
  13       NetworkPolicy and network isolation
  14       Secrets management
  15       Admission control and policy enforcement
  16       Runtime security and eBPF
  17       Monitoring, auditing and incident response
  18       Complete secure deployment project

## Recommended teaching method

A useful starting ratio:

-   25% theory and concepts.
-   25% instructor demonstration.
-   50% student hands-on practice.

For each lesson: 1. Explain what the technology is. 2. Explain why it
exists. 3. Explain the problem it solves. 4. Show a real-world use case.
5. Demonstrate it. 6. Let students perform it independently. 7. Give a
short assignment. 8. Ask students to explain what they did and why.

Teach the problem before the tool that solves it.

------------------------------------------------------------------------

# 24. Corrections to common misconceptions

  -----------------------------------------------------------------------
  Incorrect or incomplete statement   More accurate explanation
  ----------------------------------- -----------------------------------
  Every exploit starts as a CVE.      Exploits can exist before a CVE is
                                      assigned or publicly disclosed.

  Running as root exposes host files  Container root is not automatically
  automatically.                      host root. Risk increases with
                                      privileged mode, dangerous
                                      capabilities, host mounts and
                                      isolation failures.

  Alpine or Distroless means secure.  Minimal images reduce attack
                                      surface but still require
                                      maintenance and vulnerability
                                      management.

  Image signing prevents registry     Signing helps verify authenticity
  compromise.                         and integrity, but compromised
                                      signing credentials can undermine
                                      trust.

  A Pod shares all files and volumes. Containers share a Pod network
                                      namespace; volumes are shared only
                                      when explicitly mounted.

  Kubernetes is insecure by default.  Kubernetes provides security
                                      mechanisms; administrators must
                                      configure and operate them
                                      appropriately.

  A scan proves an image is safe.     Scanning identifies known issues;
                                      it cannot prove that software is
                                      safe.

  Tags are immutable.                 Tags are generally mutable. Digests
                                      identify specific image content.

  Base image pinning guarantees       Pinning improves reproducibility;
  security.                           images still need patching and
                                      updating.

  Kubernetes Secrets are encrypted    Base64 is encoding, not encryption.
  because they are Base64 encoded.    Configure encryption at rest and
                                      restrict access.

  RBAC validates every workload       RBAC authorizes identities;
  configuration.                      admission policies validate or
                                      mutate requested objects.

  Resource limits are only            They also help reduce
  performance settings.               resource-exhaustion risk and
                                      protect availability.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 25. Glossary

  -----------------------------------------------------------------------
  Term                                Meaning
  ----------------------------------- -----------------------------------
  Container                           Isolated process environment using
                                      operating-system kernel features

  Image                               Packaged filesystem and metadata
                                      used to create containers

  Dockerfile                          Instructions used to build a
                                      container image

  Registry                            Service that stores and distributes
                                      images

  Tag                                 Named image reference that can be
                                      mutable

  Digest                              Content-addressed image identifier

  CVE                                 Common Vulnerabilities and
                                      Exposures

  CVSS                                Common Vulnerability Scoring System

  SAST                                Static Application Security Testing

  DAST                                Dynamic Application Security
                                      Testing

  SCA                                 Software Composition Analysis

  SBOM                                Software Bill of Materials

  Provenance                          Information about where and how an
                                      artifact was produced

  Signature                           Cryptographic evidence used to
                                      verify artifact authenticity and
                                      integrity

  CI/CD                               Continuous Integration and
                                      Continuous Delivery/Deployment

  DevSecOps                           Integration of security into
                                      development and operations

  Pod                                 Smallest deployable Kubernetes
                                      workload unit

  RBAC                                Role-Based Access Control

  ServiceAccount                      Kubernetes identity for workloads

  NetworkPolicy                       Kubernetes API resource for Pod
                                      network traffic controls

  SecurityContext                     Pod or container security
                                      configuration

  Admission control                   API request policy and
                                      mutation/validation stage

  seccomp                             Secure computing facility for
                                      restricting system calls

  eBPF                                Extended Berkeley Packet Filter

  Runtime security                    Controls and detection applied
                                      while software is executing

  Audit log                           Record of security-relevant actions

  Incident response                   Process to investigate, contain and
                                      recover from security incidents

  Least privilege                     Giving an identity or workload only
                                      the permissions it requires

  Attack surface                      Exposed components and interfaces
                                      that could be targeted

  Blast radius                        Scope of damage possible after a
                                      compromise
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 26. Official references

Use official documentation as the primary source for commands,
configuration fields and version-specific behaviour.

## Docker

-   [Docker Build Best
    Practices](https://docs.docker.com/build/building/best-practices/)
-   [Docker Engine Security](https://docs.docker.com/engine/security/)
-   [Docker Build
    Secrets](https://docs.docker.com/build/building/secrets/)
-   [Docker Multi-stage
    Builds](https://docs.docker.com/build/building/multi-stage/)

## Kubernetes

-   [Kubernetes Security
    Concepts](https://kubernetes.io/docs/concepts/security/)
-   [Kubernetes Security
    Checklist](https://kubernetes.io/docs/concepts/security/security-checklist/)
-   [Pod Security
    Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/)
-   [Pod Security
    Admission](https://kubernetes.io/docs/concepts/security/pod-security-admission/)
-   [RBAC
    Authorization](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)
-   [Network
    Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
-   [Kubernetes
    Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
-   [Admission
    Controllers](https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/)
-   [Resource Management for Pods and
    Containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
-   [Kubernetes
    Auditing](https://kubernetes.io/docs/tasks/debug/debug-cluster/audit/)

## Software supply-chain security

-   [Sigstore Documentation](https://docs.sigstore.dev/)
-   [Cosign Documentation](https://docs.sigstore.dev/cosign/overview/)
-   [SLSA Framework](https://slsa.dev/)
-   [Trivy Documentation](https://trivy.dev/latest/)
-   [Grype](https://github.com/anchore/grype)
-   [Syft](https://github.com/anchore/syft)
-   [Falco Documentation](https://falco.org/docs/)
-   [Tracee](https://github.com/aquasecurity/tracee)

## Linux security and isolation

-   [Linux
    Capabilities](https://man7.org/linux/man-pages/man7/capabilities.7.html)
-   [Linux
    Namespaces](https://man7.org/linux/man-pages/man7/namespaces.7.html)
-   [Linux cgroups](https://docs.kernel.org/admin-guide/cgroup-v2.html)
-   [seccomp](https://man7.org/linux/man-pages/man2/seccomp.2.html)

------------------------------------------------------------------------

# Final takeaway

> A secure container is not simply an image without vulnerabilities. It
> is an application built from trusted source code, packaged with
> controlled dependencies, verified before deployment, executed with
> minimum privileges, isolated from unnecessary resources, and
> continuously monitored throughout its lifecycle.

The objective is not to collect security tools. The objective is to
design a system in which trust is established, permissions are limited,
failures are contained, and suspicious behaviour can be detected and
investigated.

**Security ≠ Tools. Security = Design.**
