# Examples: Platform and clusters

Status: Draft
Code: `kubevirt-csi/`, `platform-baseline/`, `policy-checks/`, `multi-env/`, `talos-apps/`
Verified against: main @ 34709ad

Covers: the KubeVirt CSI driver, a baseline of platform components, policy
checks, one inventory for several environments and clusters, and Talos.

Rules from other files that apply: [checks.md](checks.md) EX-1 and EX-2a (when a script fails and when it runs), [checks.md](checks.md) EX-12 and EX-6 (deploy to kind, stop on a broken pod),
[supply-chain.md](supply-chain.md) EX-3 and EX-3a (pins), [supply-chain.md](supply-chain.md) EX-4 (verify generators before the compile),
[applications.md](applications.md) EX-17 (verify the recipes of the fetch inventory).

## KubeVirt CSI driver

`kubevirt-csi/` runs the KubeVirt CSI driver that the kubevirt generator
renders, end to end on one kind cluster. The kind cluster is the infra
cluster. It runs KubeVirt, CDI and one VM, and that VM runs a single-node
k3s cluster, the tenant. A PVC in the tenant becomes a DataVolume in the
infra cluster, which KubeVirt hotplugs into the VM as a disk.

One Kapitan project compiles two targets with the kubevirt generator,
pinned by version and digest in `inventory/classes/generators.yml` and
verified and pulled as in EX-4. Target `infra` renders the KubeVirt CR,
the VM `tenant` and the driver's controller with its RBAC into the
namespace `tenant`. Target `tenant` renders the node plugin, the CSIDriver
and the default StorageClass `kubevirt`, whose volumes use kind's
`standard` class in the infra cluster. The snapshot controller stays off,
because the check takes no snapshot.

The generator renders neither the operators nor a CDI CR. `check` applies
the KubeVirt and CDI operators from their release manifests, pinned by
version and sha256. `infra.yaml` holds what else the infra cluster needs:
the namespace `tenant`, the CDI CR of the pinned release and the Service
`tenant-api`, through which the controller reaches the tenant API.

The VM boots the Debian 13 containerdisk, pinned as
`13@sha256:<digest>`. quay.io/containerdisks publishes date tags in two
schemes, so Renovate follows the digest of `13`. Its cloud-init script
downloads k3s by version and sha256, starts it and annotates the node with
the VM's name and namespace, which the driver reads to find the VM to
hotplug into. `check` reads the admin kubeconfig over `virtctl ssh` with a
key pair it creates per run and passes to the VM through
`accessCredentials`, and reaches the tenant API from the host through
`virtctl port-forward`.

`check` applies the tenant side before the infra side, because the
controller's kubeconfig Secret is built from the token Secret that the
tenant's token controller fills. It applies the tenant Namespace first and
the ServiceAccount `kubevirt-csi-controller-sa` before the rest, because
the token controller deletes a token Secret whose ServiceAccount does not
exist yet (generator README, Prerequisites).

It applies the two operator manifests server-side. The CRD `kubevirts` of
KubeVirt 1.10.0 exceeds the 262144 bytes that the last-applied annotation
of a client-side apply may hold.

CDI has no StorageProfile entry for kind's `rancher.io/local-path`
provisioner, and the driver's DataVolumes name no access mode. `check`
therefore patches the StorageProfile `standard` with `ReadWriteOnce` and
`Filesystem`. Without the patch the DataVolumes stay Pending.

- EX-14: `kubevirt-csi/check` MUST fail unless a PVC of the tenant's
  StorageClass `kubevirt` is provisioned through the KubeVirt CSI driver
  and its pod reads back what it wrote.

  Provisioned through the driver means all of the following. The PVC is
  Bound to a PV of driver `csi.kubevirt.io`. The PV's volume handle names
  a DataVolume in the infra namespace `tenant` that carries the label
  `csi-driver/cluster: tenant` from `infra_cluster_labels` and has
  succeeded. The VMI `tenant` reports a hotplug volume of that name as
  Ready. The pod's `/data` is mounted from the device that the VMI names as
  the volume's target. A PVC bound by another provisioner, or a volume that
  never reaches the VM, fails one of these.

  `check` runs the same assertions against a second claim and fails unless
  they reject it. `tests/static-pvc.yaml` binds that claim to a hostPath
  PV of StorageClass `static`, which no provisioner serves, so the claim is
  Bound without the driver. The assertions must stop on the PV's driver.
  This takes seconds and needs no second cluster.

  The job's `timeout-minutes` is 20. In the first run of #60 the job took
  4 minutes 22 seconds on an ubuntu-24.04 runner, 1 minute 47 seconds of
  it waiting for KubeVirt and CDI to become Available.

  - Test: `examples` workflow, job `kubevirt-csi`; the negative case on
    `tests/static-pvc.yaml` in the same `check`
  - Since: #60

- EX-14a: `kubevirt-csi/check` MUST fail at once, naming KVM, when the host
  has no `/dev/kvm` or KubeVirt reports no allocatable
  `devices.kubevirt.io/kvm` on the kind node.

  KubeVirt does not emulate without KVM unless `useEmulation` is set, so
  without it the VM stays unscheduled and the check would wait out its
  timeouts. GitHub's ubuntu-24.04 runners expose `/dev/kvm`.

  - Test: `examples` workflow, job `kubevirt-csi` (partial: the missing
    case only by hand, on a host without `/dev/kvm`)
  - Since: #60

## Platform baseline

`platform-baseline/` backs the kadet-hub.org blog post on a cluster's
platform layer kept in one Kapitan inventory. The generators render what a
platform team configures: a private CA as cert-manager ClusterIssuers, a
Kyverno policy, a Prometheus and a Grafana with that Prometheus as its data
source, an External Secrets ClusterSecretStore, Velero's backup location
and schedule, and Argo CD's project and Applications. podinfo is the app on
top. Its target renders a Certificate, an ExternalSecret and a
ServiceMonitor next to the Deployment, and Argo CD deploys it.

The generators render custom resources only, not the operators that read
them. cert-manager comes from the kadet-hub recipe `cert-manager`, pinned
in the fetch inventory `fetch/targets/recipes.yml` and compiled into
`compiled/cert-manager/manifests`. kadet-hub publishes no recipe for the
other operators, so `check` installs them from their projects' release
artifacts: Kyverno's `install.yaml`, the Prometheus Operator's
`bundle.yaml`, External Secrets' `external-secrets.yaml` and the Grafana
Operator's `kustomize-cluster_scoped.yaml`, each pinned by version and
sha256, Argo CD's `install.yaml` at the commit of its tag as in EX-7, and
Velero through `velero install` with the server and AWS plugin images
pinned by digest. The manifests of the Prometheus Operator and of External
Secrets install into the namespace `default`, and `check` leaves them
there.

There is one target per component, `cert-manager`, `kyverno`,
`monitoring`, `external-secrets`, `velero` and `argocd`, and the target
`podinfo`. The class `platform` holds the values more than one resource
reads: domain, issuer, secret store, the secrets namespace, the Git
repository and the labels of app namespaces. The class `generators` pins
the generators. The kubernetes generator is missing from it, because the
recipe pins it and both would unpack into `lib/kubernetes`. `check` fails
when one generator is pinned at two digests. The recipe is written for the
omegaconf backend, which `.kapitan` selects.

podinfo's target publishes the Kapitan topic `argocd`, and the target
`argocd` turns each publisher into an Application in the project `apps`.
The Application syncs automatically, reads its path recursively, and
creates its namespace with `CreateNamespace=true` and the labels of
`platform.tenant_labels`. The project allows Namespace as the only
cluster-scoped kind, which `CreateNamespace=true` needs. The Kyverno
policy selects namespaces by the same labels. The ExternalSecret has the
sync wave `-1`, so Argo CD creates the Deployment once its Secret exists.
A pod that starts before the Secret waits with `CreateContainerConfigError`,
which EX-6 counts as broken when it lasts two polls. The certmanager generator 1.0.4 renders no annotations,
so the Certificate has no wave. A Secret volume that does not exist yet
keeps the pod in `ContainerCreating`, which EX-6 does not count.

Two stand-ins replace what lives outside a cluster. `git-server.yaml` is
the Gitea of EX-7, and `check` pushes `compiled/podinfo` to it.
`s3-server.yaml` runs Versity's S3 gateway (versitygw, Apache-2.0) with its
posix backend, where a bucket is a directory, so `mkdir` creates Velero's
bucket. MinIO was considered. On 2026-11-04 neither `quay.io/minio/minio`
nor `docker.io/minio/minio` listed its tags to an anonymous client, so
there was no image to pin. `check` creates the gateway's keys, Velero's
credentials and the message in the secrets namespace with random values,
so none of them is in the repository.

- EX-18: `platform-baseline/check` MUST fail unless the recipe of the
  fetch inventory and every generator pass the checks of EX-17 and EX-4,
  and, deployed to a new kind cluster:

  - Argo CD reports the Application `podinfo` `Synced` at the pushed
    commit and `Healthy`, with one resource per file of
    `compiled/podinfo`, each `Synced`;
  - podinfo serves HTTPS with a certificate that verifies against the
    platform CA for `podinfo.<domain>`, and returns the message stored in
    the secrets namespace;
  - Kyverno denies a pod in namespace `podinfo` whose image has a tag and
    no digest, admits the same pod with the digest, and admits the
    tag-only pod in namespace `default` in a server-side dry run;
  - Prometheus answers `up{namespace="podinfo"}` with 1 for every series,
    and Grafana returns the same through its data source `prometheus`;
  - a changed message in the secrets namespace reaches podinfo's Secret
    within 120 seconds;
  - a Velero backup of the secrets namespace completes, the namespace is
    deleted, and a restore completes and brings back the Secret with the
    changed message.

  An Application whose path holds no manifest is `Synced` and `Healthy`
  too. The first local run passed that way, while the Application read
  only the top level of `podinfo/`, where the generators write a
  directory per namespace. `Healthy` covers the Certificate and the
  ExternalSecret, through Argo CD's built-in health checks for both
  kinds.

  The certificate check uses `curl --cacert` with the CA from the Secret
  of the CA Certificate, and `--resolve` to the port-forward, so the
  hostname is checked against the certificate without DNS. Velero backs up
  the secrets namespace because Git does not hold its content. Argo CD
  would recreate podinfo's namespace after a delete, so a restore of it
  would prove nothing. External Secrets also defines a kind `Grafana`, in
  `generators.external-secrets.io`, so `check` names the Grafana
  Operator's kinds with their group.

  The target `monitoring` sets `plugins.preinstall_auto_update` to
  `false`. Grafana 13.2.4 otherwise replaces its bundled plugin
  `prometheus` by a newer one at start. It unloads the plugin first and
  then fails to delete it, because the Grafana Operator runs the container
  with a read-only root filesystem. The data source proxy answers 404
  "Unable to find datasource plugin" from then on.

  `velero install` 1.18.4 names the plugin's init container
  `velero-velero-plugin-for-aws:v1-14-4` for an image given as
  `tag@digest`, which the API server rejects. `check` renders the install
  with `--dry-run -o json` and sets the name the CLI gives the same image
  without a digest.

  Related: EX-6, EX-7, EX-12

  - Test: `examples` workflow, job `platform-baseline`; `manual:` Renovate
    44.194.0 (`--platform=local --dry-run=lookup`, 2026-11-05) found every
    pin of `platform-baseline`, and with External Secrets set back to
    v2.13.0 proposed v2.14.0 with the sha256 of its `external-secrets.yaml`
  - Since: #135

- EX-18a: `platform-baseline/check` MUST fail unless compiling a copy of
  the inventory with another `platform.domain` changes exactly
  `compiled/cert-manager/issuers/cert-manager/platform-ca-cert.yml` and
  `compiled/podinfo/podinfo/podinfo-tls-cert.yml`.

  The domain is the root CA's common name in the target `cert-manager` and
  podinfo's DNS name in the target `podinfo`. The post shows the diff.

  - Test: `examples` workflow, job `platform-baseline`
  - Since: #135

## Policy checks

`policy-checks/` backs the kadet-hub.org blog post on policy checks of
Kapitan's compiled output in a pull request, compared with the same
policies at admission. One Kapitan project renders podinfo with the
kubernetes generator in two targets. `compliant` pins the image by tag and
digest, sets requests and a memory limit, uses the generator's
`security_profile: restricted` and gets a PodDisruptionBudget.
`noncompliant` uses the tag `latest`, sets no resources, runs the
container privileged and has no PodDisruptionBudget. Its image carries no
digest, unlike EX-3a asks, because nothing pulls it: the cluster sees it
in a server-side dry run only.

The Kyverno policies come from kyverno/policies, which publishes no
release or tag, only a release branch per Kyverno minor version. `check`
downloads the repository's archive at the commit `KYVERNO_POLICIES_COMMIT`,
the head of `release-1.20` when it was pinned, and uses the ValidatingPolicy
versions: `best-practices-vpol/disallow-latest-tag`,
`best-practices-vpol/require-pod-requests-limits` and every policy under
`pod-security-vpol/baseline` and `pod-security-vpol/restricted`, 21 files at
that commit. They ship with `validationActions: [Audit]`. The ClusterPolicy
versions in `best-practices/` and `pod-security/` were not chosen, because
the Kyverno CLI 1.19.2 warns that `kyverno.io/v1 ClusterPolicy is
deprecated and will be removed in a future release`.

Renovate moves the commit along the branch with `datasource=github-digest`
through the `_COMMIT` match string of EX-3, and never to another branch.
The pull request that moves Kyverno to a new minor version has to move the
branch in the comment of the pin. `check` fails until it does, and when the
CLI version the workflow installs differs from the `install.yaml` version
in `check`.

conftest runs `policy/compiled.rego` with `--combine`, so one evaluation
reads every file of a target. One rule requires every image to be pinned
by digest. The other requires, for every Deployment with more than one
replica, a PodDisruptionBudget in its namespace whose selector matches the
Deployment's pod labels, which takes two files at once.

- EX-27: `policy-checks/check` MUST fail unless `kapitan compile` exits 0
  for both targets and logs the generator's warnings for `noncompliant`'s
  tag and resources, and:

  - `kyverno apply` with the policies and `--resource` for every file of
    `compliant` exits 0;
  - the same for `noncompliant` exits non-zero and reports
    `disallow-latest-tag`, `require-requests-limits`,
    `disallow-privileged-containers` and `restrict-seccomp-strict` for the
    Deployment `web`;
  - `kyverno apply` with `--resource=compiled` applies the policies to 0
    resources and exits 0;
  - `conftest test --combine` with `policy/` exits 0 for
    `compiled/compliant`, and non-zero for `compiled/noncompliant` with the
    findings for the image digest and the PodDisruptionBudget.

  The CLI counts the violation of a policy in `Audit` as a failure unless
  `--audit-warn` is set. Kyverno derives rules for Deployments and the
  other pod controllers from the Pod policies, so the CLI judges the
  Deployment's pod template. `--resource` reads the files of a directory,
  not those of its subdirectories, and Kapitan writes a target's objects
  into a subdirectory per namespace. `check` therefore names every file.

  `noncompliant`'s pod sets no seccomp profile, which the Pod Security
  Standards' restricted profile forbids. `restrict-seccomp-strict` on
  `release-1.19` read a missing `seccompProfile` as `RuntimeDefault` and
  passed the pod. On `release-1.20` it reports the pod.

  - Test: `examples` workflow, job `policy-checks`; `manual:` with the
    resources removed from `compliant`, `check` failed on
    `require-requests-limits`, and with `privileged: false` in
    `noncompliant`, it failed because Kyverno no longer reported
    `disallow-privileged-containers`; `manual:` the CLI 1.19.2 printed the
    ClusterPolicy deprecation warning for
    `best-practices/disallow-latest-tag` (2026-11-05); `manual:` Renovate
    44.216.6 (`--platform=local --dry-run=lookup`, 2026-11-05) proposed
    282e77f on `renovate/kyverno-policies-digest` with the policies pin set
    back to 790d5e5, and v1.19.2 and v0.71.1 with the sha256 of their
    linux x86_64 archives with the CLI at v1.19.1 and conftest at v0.71.0
  - Since: #148; `restrict-seccomp-strict` reported: #246

- EX-27a: `policy-checks/check` MUST fail unless, in a new kind cluster
  with Kyverno from the `install.yaml` of the CLI's version and the same
  policies:

  - a server-side dry run of `noncompliant`'s Deployment is rejected with
    the three policies of EX-27 once every policy's `validationActions` is
    `[Deny]`, and admitted after the policies are applied again as
    shipped;
  - `compliant`'s objects apply under `[Deny]` and its Deployment becomes
    available (EX-12);
  - `kubectl run --privileged` of `podinfo:latest` is rejected with
    `disallow-privileged-containers`.

  The dry run takes the Deployment through admission without creating it,
  so nothing pulls the `latest` image. Kyverno takes a changed
  `validationActions` within seconds, and `check` repeats the dry run for
  up to a minute until the result changes. The denied run comes first, so
  the admitted one shows Kyverno auditing and not a webhook that is not
  configured yet.

  Before the first dry run `check` waits for each policy's condition
  `WebhookConfigured`, not for its `ready`. From Kyverno 1.20 a policy is
  `ready` only once the reports controller may read every resource it
  matches. The pod-security policies of `release-1.20` match
  `pods/ephemeralcontainers`, which the reports controller's ClusterRole
  in `install.yaml` 1.20.0 does not grant, so `ready` stays false while
  admission already enforces them.

  Not tested: the workflow template `.github/workflows/policy.yml`, which
  needs a repository whose root the consumer workflow compiles; whether the
  consumer workflow's output rules (registry SEC-12) stop `noncompliant` on
  its privileged container before the policy job runs; Kyverno's policy
  reports; Kubernetes' built-in Pod Security Admission.

  Related: EX-4, EX-6, EX-12

  - Test: `examples` workflow, job `policy-checks`; `manual:` on kind with
    Kyverno 1.20.0, 17 of 21 policies stayed `ready: false` with
    `RBACPermissionsGranted` False for `pods/ephemeralcontainers`, the
    `WebhookConfigured` wait passed and a privileged `podinfo:latest`
    Deployment was denied (2026-12-07)
  - Since: #148; `WebhookConfigured` wait: #246

## One inventory, three environments, two clusters

`multi-env/` backs the kadet-hub.org blog post on one app in dev, stage
and prod from one Kapitan inventory, with dev and stage on one cluster and
prod on another. The app is the recipe `miniflux`, a feed reader with a
PostgreSQL of its own, pinned in the fetch inventory
`fetch/targets/recipes.yml`. `check` verifies and pulls the recipe and the
generator it pins as `argocd-cmp/check` does.

Each target includes three classes in this order: `common`, one of
`env/dev`, `env/stage` and `env/prod`, and one of `cluster/a` and
`cluster/b`. A later class overrides an earlier one. `common` includes the
recipe and sets what every environment runs, with prod's resources: the
refs, one set per target, `BASE_URL` from the env class's `hostname`, the
storage class of the database's claim from the cluster class's
`cluster.storage_class`, and a readiness probe that the recipe lacks. The
env classes set `hostname` and the replicas,
and `env/dev` sets smaller resources. The cluster classes set the cluster's
name and storage class. dev and stage share the cluster `multienv-a`, so the
target `dev` sets the namespace `miniflux-dev`. Apart from that, a target
names its classes and itself.

kind's StorageClass `standard` deletes a volume with its claim.
`storage-class.yaml` stands in for the prod cluster's class `local-retain`,
which keeps it, and `check` applies it to `multienv-b`. The recipe sets no
security context, and PostgreSQL's image starts as root, so the namespaces
enforce the Pod Security level `baseline`.

- EX-28: `multi-env/check` MUST fail unless the recipe and the generator
  pass the checks of EX-17 and EX-4, and, deployed to the kind clusters the
  inventory names, each target runs with these values:

  | Target | Cluster | Namespace | Replicas | Memory limit | Hostname | Storage class |
  |---|---|---|---|---|---|---|
  | dev | `multienv-a` | `miniflux-dev` | 1 | 128Mi | `news.dev.example.com` | `standard` |
  | stage | `multienv-a` | `miniflux` | 2 | 256Mi | `news.stage.example.com` | `standard` |
  | prod | `multienv-b` | `miniflux` | 3 | 256Mi | `news.example.com` | `local-retain` |

  `check` takes each target's cluster and namespace from `kapitan inventory
  --flat`. It reads the memory limit from `memory.max` in the cgroup of
  every miniflux container and the storage class from the database's
  claim. For the hostname it logs in as the admin and reads the Google
  Reader API endpoint from miniflux's page `/integrations`, which miniflux
  builds from `BASE_URL`. It reads the login page whole before it takes the
  first CSRF field, as EX-17 describes for `grep -q`: `head -1` at the end
  of a pipe exits after one line, and under `pipefail` a `sed` that still
  writes then fails the pipe with SIGPIPE. The hostnames are under
  `example.com`, which RFC 2606 reserves.

  `check` applies PostgreSQL first and waits for it, because miniflux exits
  while it cannot connect. It then starts miniflux with one replica, and
  applies the target's replicas once that pod is ready, as the recipe's
  README asks. miniflux 2.3.4 runs its migrations at every start without a
  lock (`Migrate` in `internal/database/database.go`). Replicas that start
  together on an empty database run them at the same time, and the others
  fail with an error such as `pq: column "readeck_push_enabled" of
  relation "integrations" already exists`, exit and start again. Pods that
  start after the first one is ready find the schema migrated.

  The recipe 1.0.0 gives miniflux no readiness probe, so a pod counted as
  ready once its container ran. `rollout status` then returned while a pod
  that would lose the race was still migrating, and a CI run of #150 found
  2 of prod's 3 replicas ready. `common` adds a readiness probe on
  miniflux's `/healthcheck`, which answers once the HTTP server runs, after
  the migrations. `rollout status` then waits until miniflux has migrated.

  Not tested: an Ingress or Gateway for the hostnames, because kind runs
  no controller that would serve them, and the reclaim of a volume after
  its claim is deleted.

  Related: EX-6, EX-12

  - Test: `examples` workflow, job `multi-env`; `manual:` with
    `hostname: news.prod.example.com` in `env/prod.yml`, the guard
    passed and `check` failed on the API endpoint of prod's miniflux
  - Since: #150; login page read whole: #189

- EX-28a: `multi-env/check` MUST fail unless, in a copy of the project,
  `METRICS_COLLECTOR: 1` under `components.miniflux.env` changes the
  compiled output of dev alone when added to `env/dev.yml`, then of stage
  alone when added to `env/stage.yml`, then of prod alone when added to
  `env/prod.yml`, and moving it from the three env classes into
  `common.yml` changes no compiled file.

  Each step compiles without `--reveal` and compares `compiled/` with the
  step before through `diff -r`, which `check` prints. The registry's
  compile-diff actions show the same difference per target on a pull
  request (EX-25) and are not run on `multi-env`. The value is not
  deployed.

  - Test: `examples` workflow, job `multi-env`
  - Since: #150

- EX-28b: `multi-env/check` MUST fail unless `guard` accepts prod's
  compiled output against stage's, refuses it after the step of EX-28a
  that adds the value to `env/stage.yml` and names the field, and accepts it
  again after the step for `env/prod.yml`.

  `guard` reads the objects of both directories by kind and name and
  compares them field by field. A list item is addressed by its `name` or
  `metadata.name` when every item of its list has one and no two share it.
  Otherwise it is addressed by its index, because two volume mounts of one
  volume would hide each other by name. Two objects of the same kind and name in one directory fail for
  the same reason. Every differing field must be listed in
  `guard-allowed.txt`, otherwise `guard` exits 1. That file allows prod's
  replicas, its `BASE_URL` and the storage class of its database's claim.
  Ref tokens count as equal, because each target has refs of its own and
  the token names the ref's path and hash. An empty directory fails.

  With the guard, stage cannot run ahead of prod in Git: a change to stage
  outside the allowed fields reaches prod in the same commit, and the order
  of the deploys decides which runs first.

  - Test: `examples` workflow, job `multi-env`; `manual:` a Deployment
    with two volume mounts of one volume whose first mount path differs
    between the directories: exit 1 naming `volumeMounts[0].mountPath`
    (exit 0 with the first version of `guard` in #150)
  - Since: #150

- EX-28c: `multi-env/check` MUST fail when a miniflux pod of any target has
  restarted once all three targets are deployed.

  Until #188, `check` applied stage's 2 and prod's 3 replicas at once on
  the empty database. In each of the 34 passing runs of the job on
  7 November 2026, on `main` and on pull requests, one of stage's two pods
  restarted once or twice, and in 17 of them one or two of prod's three
  pods restarted once. dev, with one replica, restarted in none. A pod
  that restarts waits with `CrashLoopBackOff`, which EX-6 counts as broken
  on two polls in a row, and in run 42377634282 on `main` that stopped the
  check. The restart count fails the check directly instead of leaving it
  to when EX-6 polls.

  - Test: `examples` workflow, job `multi-env`; `manual:` on kind
    `v1.37.0` with the one-replica step left out, `check` failed EX-28c
    with a pod of stage at 2 restarts and one of prod at 1; with the step,
    all six pods were at 0 and `check` passed
  - Since: #188

## Talos and the app on top

`talos-apps/` backs the kadet-hub.org blog post on a Talos cluster whose
machine configs and workloads come from one Kapitan inventory. The target
`talos` renders the configs of the control plane node `cp-1` and the
worker `worker-1` with the talos generator, pinned in
`inventory/classes/generators.yml`. The target `blackbox-exporter` renders
the recipe `blackbox-exporter`, pinned in the fetch inventory
`fetch/targets/recipes.yml`. With the kubernetes generator that the recipe
pins, it adds the exporter's Namespace and an egress NetworkPolicy. The
recipe is written for the omegaconf backend, which `.kapitan` selects.

The class `cluster` holds the values both targets read: the node network,
the pod CIDR and the Service CIDR. The target `talos` gives the nodes
addresses in the first and passes the other two to Talos as `podSubnets`
and `serviceSubnets`. The NetworkPolicy lets the exporter reach DNS and
every address outside the three networks. The exporter connects to
whatever target a request names, so without the policy anyone who can
reach it can make it probe the Kubernetes API, the nodes and every pod.

Talos runs flannel as its CNI, and flannel enforces no NetworkPolicy. The
class `talos.cluster` sets `kubeNetworkPoliciesEnabled`, with which Talos
1.14 deploys kube-network-policies next to flannel. The secrets are refs as
in `talos-machine-config` (EX-1): `check` creates a bundle with `talosctl
gen secrets` on every run, writes it to refs with the base64 backend and
compiles with `--reveal`. Neither the refs nor the compiled configs are
committed.

`check` boots both configs as Talos containers in Docker and deploys the
exporter to that cluster, not to kind as EX-12 says, because the policy
has to fit the networks of the cluster the configs describe. `talosctl
cluster create docker` 1.14.5 generates its own configs and accepts only
patches to them. `check` therefore starts one container per node with the
options of talosctl's docker provisioner (`pkg/provision/providers/docker/node.go`
at v1.14.5): privileged, a read-only root filesystem, tmpfs on `/run`,
`/system` and `/tmp`, volumes on `/var`, `/system/state` and `/opt`,
`PLATFORM=container` and the config base64-encoded in `USERDATA`. The
Docker network gets the node network and gateway of the inventory, and
each container the address of its node. `check` bootstraps etcd on cp-1
with a talosconfig from the same secrets bundle.

Talos in a container needs `hostDNS` with `forwardKubeDNSToHost`, which
`talosctl validate --mode container` requires and `talos.cluster` sets as
`talosctl gen config` does. The configs set no nameserver. In Docker, Talos
takes the one from the container's `resolv.conf`, and a nameserver of the
inventory would replace it. Flannel's bridge needs the kernel module
`br_netfilter` on the host, which the runner image does not load
(Talos' GitHub Actions guide loads it the same way). Without it, a pod
gets no answer from a Service whose pod runs on the same node. In a
local run without the module, both CoreDNS pods ran on the exporter's
node, and its lookups through the Service `kube-dns` timed out while a
lookup sent to a CoreDNS pod's address was answered. `check` stops at
once when the module is missing, and the job loads it.

- EX-29: `talos-apps/check` MUST fail unless the recipe and the
  generators pass the checks of EX-17 and EX-4, both machine configs pass
  `talosctl validate --mode metal` and `--mode container`, another pod CIDR
  in the class `cluster` changes exactly `cp-1.yaml`, `worker-1.yaml` and
  the exporter's NetworkPolicy, and, with the configs booted as Talos
  containers in Docker:

  - both nodes become Ready, and their addresses, their pod CIDRs and the
    Service `kubernetes` lie in the networks of `cluster`;
  - the exporter reaches the control plane endpoint, the Service
    `kubernetes` and a CoreDNS pod without its NetworkPolicy and none of
    them with it, and reaches `https://github.com/` with and without it;
  - with the NetworkPolicy of the compile with another pod CIDR, the
    exporter reaches the CoreDNS pod again and still not the endpoint.

  The exporter probes through the API server's service proxy, with the
  module `tcp_connect` inside the cluster and `http_2xx` outside it. A
  probe result counts once two probes in a row return it, within a minute.
  kube-network-policies applies a new policy after a short delay, and a
  single lost probe must not count as blocked. The diff is compiled without
  `--reveal`, so it holds ref tokens and no secret.

  In container mode Talos runs an install sequence without phases, so
  neither the install disk nor the installer image is used. It takes the
  address and default route of `eth0` from the config's LinkConfig
  (`talosctl get addressspecs` reports the layer `configuration`), but
  Docker assigns the same address, so the boot does not show that the link
  config alone would bring the node up on hardware.

  Not tested: the install to a disk, a physical link, a second control
  plane node, an egress policy on a CNI other than flannel with
  kube-network-policies, and traffic from the exporter to the address of
  its own node. cp-1 keeps its control plane taint, so the exporter runs
  on worker-1 and the probe of the endpoint leaves the node.

  Related: EX-1, EX-4, EX-6, EX-12

  - Test: `examples` workflow, job `talos-apps`
  - Since: #149

## Inventory

| Path | Content |
|---|---|
| `kubevirt-csi/` | One Kapitan project (targets `infra`, `tenant`) with the kubevirt generator pinned in `inventory/classes/generators.yml`, `infra.yaml`, the tenant workload in `tests/pvc.yaml`, the negative case's claim in `tests/static-pvc.yaml`; `check` (EX-14, EX-14a) |
| `platform-baseline/` | One Kapitan project on the omegaconf backend (targets `cert-manager`, `kyverno`, `monitoring`, `external-secrets`, `velero`, `argocd`, `podinfo`), the shared class `inventory/classes/platform.yml`, the cert-manager recipe pinned in `fetch/targets/recipes.yml`, the stand-ins `git-server.yaml` and `s3-server.yaml`; `check` (EX-18, EX-18a) |
| `policy-checks/` | One Kapitan project (targets `compliant`, `noncompliant`) with the kubernetes generator pinned in `inventory/classes/web.yml`, the conftest rules in `policy/compiled.rego`, the pull request workflow template `.github/workflows/policy.yml`; `check` (EX-27, EX-27a) |
| `multi-env/` | One Kapitan project on the omegaconf backend (targets `dev`, `stage`, `prod`; classes `common`, `env/*`, `cluster/*`), the recipe pinned in the fetch inventory `fetch/targets/recipes.yml`, `guard` with `guard-allowed.txt`, `storage-class.yaml`; `check` (EX-28 to EX-28c) |
| `talos-apps/` | One Kapitan project (targets `talos`, `blackbox-exporter`) on the omegaconf backend, the networks both read in `inventory/classes/cluster.yml`, the talos generator pinned in `inventory/classes/generators.yml`, the recipe pinned in `fetch/targets/recipes.yml`; `check` (EX-29) |
