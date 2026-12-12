# Examples: Checks and CI

Status: Draft
Code: `*/check`, `gvisor-ci/run`, `apiserver-dry-run/dry-run`, `first-platform/inventory/classes/shop.yml`, `helm-vs-terraform/inventory/classes/uploads.yml`, `.github/workflows/examples.yml`, `.github/workflows/compile-diff.yml`, `.github/workflows/compile-diff-comment.yml`
Verified against: main @ 34709ad

Covers: what each `check` script proves, when CI runs it, how a deploy to kind
stops on a broken pod, the withdrawn recipes, and the compile diff.

Rules from other files that apply: [supply-chain.md](supply-chain.md) EX-3 and EX-3a (pins), [supply-chain.md](supply-chain.md) EX-4 (verify generators before the compile).

Each folder holds the runnable part of one kadet-hub.org blog post or
guide. A post or guide states results: identical manifests from three
tools, documents the API server rejects, a verified and schema-valid
compile. Those results depend on tool
versions, generator releases and the signed index, all of which move after
the post is published. The repository therefore checks every claim on a
schedule instead of trusting the state on the publishing day.

## Checks

- EX-1: Each example folder MUST have a script that exits non-zero when the
  post's claim no longer holds.

  The script checks the claim itself, not only that the tools ran:
  `same-app` diffs the Helm, Helmfile, Kustomize and Pulumi renderings
  against Kapitan's, `config-tools` diffs its three renderings,
  `apiserver-dry-run` expects exactly the five broken documents to be
  rejected and the four valid ones to be created, `gvisor-ci` compares the
  escape scripts' output inside and outside the sandbox and across Docker
  runtimes (EX-1a), `verify-oci` fails
  on an index or attestation mismatch, and `first-platform` and `bitnami`
  fail on such a mismatch and on any kubeconform finding.
  `talos-machine-config` fails on such a mismatch, on a node config that
  `talosctl validate --mode metal` rejects, when the nameserver or NTP
  server set once in the class `talos.cluster` is missing from a node's
  config, when dropping the class `talos.patches.worker-1-nvme` changes any
  file but `worker-1.yaml`, and when a control plane endpoint without
  scheme passes `talosctl validate`.

  `talos-machine-config/check` creates the cluster secrets with
  `talosctl gen secrets` on every run, writes them to Kapitan refs with the
  base64 backend and compiles with `--reveal`. Without it the configs hold
  ref tokens, which are not valid base64, and `talosctl validate` rejects
  them. It also rejects a cluster CA document that is not PEM. A base64
  value that is not a certificate passes elsewhere in the main config
  document (checked with talosctl v1.14.5), so validation does not prove
  the certificates are real. Neither the refs nor the compiled configs are
  committed.

  `helm-vs-terraform` compiles one inventory into an OpenTofu root module
  (terraform-aws generator) and Kubernetes manifests (kubernetes
  generator). It fails unless the bucket name and region planned by
  `tofu plan` equal the app's ConfigMap data, both before and after the
  two values are changed in the target alone. Its `terraform-only` module
  writes the same ConfigMap with Terraform's own providers; the script
  fails unless `kubernetes_config_map_v1` and `helm_release` plan without
  a cluster, the `helm_release` plan carries the values but no rendered
  manifest, and `kubernetes_manifest` and the helm provider's `manifest`
  experiment fail to plan without one. A guide quotes these results, so a
  provider release that changes them fails the job.

  `argocd-vs-flux` fails unless EX-7 and EX-8 hold, `helm-mutate` unless
  EX-9 and EX-10 hold, `cert-manager-mutate` unless EX-11 holds,
  `first-platform` and `helm-vs-terraform` unless EX-12 holds,
  `kubevirt-csi` unless EX-14 and EX-14a hold, `open-webui-searxng`
  unless EX-17 holds, `platform-baseline` unless EX-18 and EX-18a hold,
  `immich-cnpg` unless EX-19 holds, `pihole-powerdns` unless EX-20 holds,
  `helmfile-vs-kapitan` unless EX-21 holds, `timoni-vs-kapitan` unless
  EX-22 to EX-22b hold, `kcl-vs-kapitan` unless EX-23 to EX-23b hold,
  `argocd-cmp` unless EX-24 holds, `sso-keycloak` unless EX-32 and
  EX-32a hold, `openbao-refs` unless EX-35 and EX-35a hold. `sso-keycloak/check` leaves the deploy to a Chainsaw test
  and the logins to a Playwright script and fails when either fails.

  Before the diff, `same-app` drops the `app.kubernetes.io/managed-by`
  label, which names the tool, and `initialDelaySeconds: 0`, the API
  default: the Pulumi provider omits zero-valued fields, Kapitan's
  generator writes it. `same-app` and `config-tools` also drop a Service
  port's `appProtocol`: the kubernetes generator derives it from the port
  name since 1.4.0, the other tools leave it unset.

  - Test: `examples` workflow, one job per folder
  - Since: 237f674

- EX-1a: `gvisor-ci/check` MUST also run the three escape scripts under
  `docker run` with the default runtime and under `docker run
  --runtime=runsc`, every other option equal, and MUST fail unless both
  runtimes run the `fork_exec` child and both read the image's own
  `/etc/passwd`, and the two runtimes report a different kernel from
  `uname`.

  The post contrasts gVisor with a plain container, but the three defences
  run unconfined and under rootless `runsc`, never under Docker. Running
  the same scripts under Docker shows that swapping runc for runsc, with no
  other change, leaves what the scripts do unchanged: the child still runs
  and the read still returns the image's `/etc/passwd` under both. What
  differs is the kernel the process talks to, which `uname` reports as the
  host kernel under runc and as gVisor's own under runsc; the network and
  the spawn are bounded by `--network=none` and the trace, not by the
  runtime swap. `check` does not assert the cost figures or the raw-IP
  result, which vary by runner; the post quotes them from the run it cites.

  The comparison needs the `runsc` runtime registered in the Docker daemon,
  which the workflow does with `runsc install` and a daemon restart. That
  takes root, as the gate's trace runtime does, so the post's rootless
  `runsc ... do` form does not use it.

  - Test: `examples` workflow, job `gvisor-ci`; `gvisor-ci/check`
  - Since: #39

- EX-1b: The `gvisor-ci` job MUST print the runner's swap with
  `swapon --show` before anything runs under `runsc`.

  A memory limit under runsc is not enforced on a host with swap
  (google/gvisor#15756). The rootless run sets none, so the runner's memory
  and swap are the cap, and the log shows how much that is.

  - Test: manual: the `Show swap` step in the job log
  - Since: #108

- EX-2: CI MUST run every example's script on every push to `main`,
  weekly and on a manual run.

  - Test: `examples` workflow, `push`, `schedule` and `workflow_dispatch`
    triggers
  - Since: 237f674; pull requests moved to EX-2a in #161

- EX-2a: On a pull request, CI MUST run the script of every example
  folder the pull request changes and of every example that reads a file
  it changes. A change to `.github/workflows/examples.yml` MUST run every
  job whose block it changes, and every job and example that names a
  top-level `env` variable whose value it changes. A change to that file
  outside `env` and `jobs`, or to the job `changes`, MUST run every
  script.

  The job `changes` diffs the pull request's merge commit against its
  first parent, the base branch, and lists the folders. Each example's job
  runs only when its folder is on that list. `ci` counts the others as
  skipped (EX-16), and so does Renovate before it merges (EX-3h). A new
  example's job therefore needs `needs: changes` and the `if` on its
  folder, or it runs on every pull request.

  The workflow's top-level `env` holds the versions and checksums of the
  tools. A job installs the tools it names, and a script can also read a
  variable from the environment it inherits, as `same-app/check` reads
  `PULUMI_KUBERNETES_SHA256`. `changes` therefore compares the workflow of
  the base with that of the merge commit, both as JSON from `yq`, which
  drops comments. It lists the jobs whose block differs, the jobs whose
  block names a changed variable, and the folders of the files that name
  one (`git grep -w`). A pin that every job installs, such as uv or oras,
  still runs every job. No example reads another file under `.github/`.
  `compile-diff.yml` starts its own workflow (EX-25), and
  `request-review.yml` has nothing to test. No example reads `docs/` or a
  file at the root of the repository, so a change there runs none. The
  one file an example reads from another folder is
  `argocd-vs-flux/git-server.yaml`, which `helm-mutate` deploys as its Git
  server, so a change to it runs `helm-mutate` too. `advisories` runs on a
  pull request that changes a lock file (EX-3f), `pins` on a Renovate
  branch that changes a pin it checks (EX-3).

  Before this, any change under `.github/` ran every job. Replayed over the
  150 pull requests merged from 2026-10-22 to 2026-11-13, the first push
  of each started 1819 example and `advisories` job runs, with the matrix
  jobs counted per entry. The rules above start 451. A Renovate update of
  OpenTofu runs `helm-vs-terraform` alone instead of all 35 example jobs.

  A breaking change outside the repository, such as a new generator
  release or index, shows up on the next push to `main` or in the weekly
  run, no longer on an unrelated pull request.

  - Test: `examples` workflow, job `changes`; `manual:` on #161, which
    changes the workflow, `changes` listed every folder; on #162, which
    changed only `verify-oci/`, `changes`, `verify-oci`, `advisories` and
    `ci` ran, the rest was skipped and `ci` passed; `manual:` the replay of
    `changes` over the 150 pull requests above, and on the pull request
    that introduced the `env` and `jobs` comparison, a draft pull request
    changing only `README.md` ran `changes` and `ci`
  - Since: #161; `env` and `jobs` comparison, `advisories` and `pins` on
    their inputs: this change

- EX-34: A newer commit of a pull request MUST cancel the runs that an
  older commit of the same pull request started in `examples` and
  `compile-diff`. Runs on any other event MUST NOT be cancelled.

  Both workflows set `concurrency` to the group
  `<workflow>-<pull request number>` with `cancel-in-progress: true`. A run
  on another event takes its run ID as the group, so every push to `main`
  runs to the end (EX-2). A cancelled `compile-diff` run gets no comment,
  because `compile-diff-comment` posts only for the pull request's current
  head.

  - Test: manual: on the pull request that introduced this, the second
    commit of a draft pull request cancelled the runs of the first
  - Since: this change

- EX-16: The `ci` job of the `examples` workflow MUST fail unless every
  other job of the run succeeded or was skipped.

  It runs on every trigger with `if: always()` and is the one check the
  `main` ruleset requires, so the ruleset need not change when a job is
  added. A job left out of its `needs` is not gated.

  The diagram shows which scripts a run starts and how `ci` decides.

  ```mermaid
  flowchart TD
    accTitle: Job selection and verdict of the examples workflow
    accDescr: A push to main, the weekly run and a manual run start every script. On a pull request the job changes selects the jobs. The job ci fails unless every other job succeeded or was skipped. The job pins, which needs a Renovate branch as well, and the cancelled runs of EX-34 are left out.
    run["Run of the examples workflow"] --> trigger{"Pull request?"}
    trigger -->|"no (EX-2)"| all["Every script runs"]
    trigger -->|"yes (EX-2a)"| diff["changes diffs the merge commit against the base branch"]
    diff --> whole{"examples.yml changed outside env and jobs, or in the job changes?"}
    whole -->|yes| all
    whole -->|no| list["changes lists the folders and jobs the pull request affects"]
    list --> listed{"Job on the list?"}
    listed -->|yes| script["The job runs"]
    listed -->|no| skip["The job is skipped"]
    all --> ci{"Every other job succeeded or was skipped? (EX-16)"}
    script --> ci
    skip --> ci
    ci -->|yes| pass["ci passes"]
    ci -->|no| fail["ci fails"]
  ```

  - Test: `examples` workflow, job `ci`; `manual:` it failed on #88 while
    `advisories` failed
  - Since: #88

- EX-36: CI MUST fail when `docs/specs/` defines an ID more than once.

  Two branches can add the same ID in two files and merge without a
  conflict. The job `specs` runs on every trigger. On a pull request it
  reads the merge commit. Two pull requests that are checked at the same
  time and then both merged fail on the push to `main`.

  - Test: `examples` workflow, job `specs`; `manual:` it exits 1 and names
    both lines when EX-17 is also defined in `secrets.md`
  - Since: this change

- EX-12: CI MUST deploy every workload that an example renders to run to
  a new kind cluster and fail unless the workload becomes ready.

  kubeconform and an API server accept manifests that the kubelet cannot
  run, such as a readiness probe on a port the app does not listen on.
  `argocd-vs-flux`, `helm-mutate`, `cert-manager-mutate`,
  `kubevirt-csi`, `open-webui-searxng`, `platform-baseline`,
  `immich-cnpg`, `pihole-powerdns`, `helmfile-vs-kapitan`, `argocd-cmp`
  and `openbao-refs` deploy their workloads under EX-7, EX-10, EX-11,
  EX-14, EX-17, EX-18, EX-19, EX-20, EX-21, EX-24 and EX-35.
  `first-platform/check` deploys `compiled/prod/apps` (Namespace,
  Deployment, Service, PodDisruptionBudget), `helm-vs-terraform/check`
  the Deployment, Service and ConfigMap of its first compile. Both create
  the namespace with `pod-security.kubernetes.io/enforce=restricted`,
  wait for `rollout status` of `deploy/web` and stop on a broken pod as
  in EX-6.

  The rest of `first-platform`'s output is not deployed. Its Certificates
  need cert-manager and an ACME server that reaches the hostnames, its
  CiliumNetworkPolicy needs Cilium as the CNI, and its Argo CD
  Application points to a Git server that does not exist. `dev` differs
  from `prod` only in replicas and the PodDisruptionBudget.

  The other examples have no workload of their own to deploy. `same-app`,
  `config-tools`, `timoni-vs-kapitan` and `kcl-vs-kapitan` render the
  placeholder images `ghcr.io/example/*`
  (EX-3a), `apiserver-dry-run` sends its documents to an API server
  without a kubelet, `talos-machine-config` renders node configs, and
  `verify-oci` and `gvisor-ci` render no manifests. `bitnami` renders a
  CloudNativePG Cluster with the name, namespace, image, instances,
  storage and bootstrap that the `postgresql` recipe had before it moved
  to kadet-hub/recipes (EX-5).

  podinfo listens on 9898 unless `--port` is set. Both classes start it
  as its chart does, `command: [./podinfo, --port=8080]`, on the
  container port that the readiness probe and, in `first-platform`, the
  CiliumNetworkPolicy use. `args` alone replaces the image's `CMD`, the
  only start command it has. The image names its user `app`, which the
  kubelet cannot verify against the restricted profile's `runAsNonRoot`,
  so both classes set `runAsUser: 65534`.

  Nothing runs `apiserver-dry-run`'s documents, but readers copy them.
  `manifests/web.yaml` therefore uses port 80, on which `nginx:1.29`
  listens, as container port and Service `targetPort`.

  Related: EX-6

  - Test: `examples` workflow, jobs `first-platform` and
    `helm-vs-terraform`; the other deploys as in EX-7, EX-10 and
    EX-11; `manual:` `docker run --rm nginx:1.29 grep listen
    /etc/nginx/conf.d/default.conf` prints the port of
    `apiserver-dry-run/manifests/web.yaml`
  - Since: #34; `apiserver-dry-run` port: #36

## Recipes

`recipes/` replaced the most-starred Bitnami charts with inventory classes
for kadet-hub generators, each deployed to a kind cluster by CI. All of
them moved to kadet-hub/recipes, which proves them and which kadet-hub.org
shows under `/recipes/`.

- EX-5: Withdrawn. A recipe moved to kadet-hub/recipes once it could be
  proven there, with its project's own chart as source or, where the
  project ships none, designed on the project's image (DEC-10 and DEC-11
  in kadet-hub/recipes), and was then removed here. `valkey`, the replacement for Bitnami's redis
  chart, moved to
  [kadet-hub/recipes `valkey`](https://github.com/kadet-hub/recipes/tree/main/valkey),
  built on valkey-io's chart. Valkey stands in for Redis because Redis 8
  and later are licensed RSALv2, SSPLv1 or AGPLv3, while Valkey stays
  BSD-3-Clause and speaks the same protocol. `mysql` moved to
  [kadet-hub/recipes `mysql`](https://github.com/kadet-hub/recipes/tree/main/mysql),
  designed on Oracle's image, because MySQL ships no chart for a single
  server. `mongodb` moved to
  [kadet-hub/recipes `mongodb`](https://github.com/kadet-hub/recipes/tree/main/mongodb)
  for the same reason, designed on MongoDB Inc's image.
  `external-dns-powerdns` moved to
  [kadet-hub/recipes `external-dns-powerdns`](https://github.com/kadet-hub/recipes/tree/main/external-dns-powerdns),
  rebuilt from external-dns's own chart, with PowerDNS as
  [`powerdns`](https://github.com/kadet-hub/recipes/tree/main/powerdns),
  designed on PowerDNS's image. `kafka` moved to
  [kadet-hub/recipes `kafka`](https://github.com/kadet-hub/recipes/tree/main/kafka),
  designed on Strimzi's image, with the Strimzi operator as
  [`strimzi`](https://github.com/kadet-hub/recipes/tree/main/strimzi),
  rebuilt from Strimzi's chart. `postgresql` moved to
  [kadet-hub/recipes `postgresql`](https://github.com/kadet-hub/recipes/tree/main/postgresql),
  rebuilt from CloudNativePG's chart `cluster`, with the CloudNativePG
  operator as
  [`cnpg`](https://github.com/kadet-hub/recipes/tree/main/cnpg),
  rebuilt from the project's chart. `rabbitmq` moved to
  [kadet-hub/recipes `rabbitmq`](https://github.com/kadet-hub/recipes/tree/main/rabbitmq),
  designed on RabbitMQ's image, with the RabbitMQ Cluster Operator as
  [`rabbitmq-cluster-operator`](https://github.com/kadet-hub/recipes/tree/main/rabbitmq-cluster-operator),
  rebuilt from its release manifest. `keycloak` moved to
  [kadet-hub/recipes `keycloak`](https://github.com/kadet-hub/recipes/tree/main/keycloak),
  designed on Keycloak's image, with the Keycloak Operator as
  [`keycloak-operator`](https://github.com/kadet-hub/recipes/tree/main/keycloak-operator),
  rebuilt from the project's chart.

  - Test: none
  - Since: #8, #20; images by tag and digest: #32; valkey moved: #66;
    mysql moved: #68; mongodb moved: #70; external-dns-powerdns moved: #74; kafka moved: #77;
    postgresql moved: #78; rabbitmq moved: #79; keycloak moved and withdrawn: #81

- EX-5a: Withdrawn. The operators are prerequisites of the recipes that
  need them in kadet-hub/recipes (DEC-13 there), each a recipe of its own.
  OQ-7, on verifying Keycloak's signatures in the operator class and in
  `recipes/check`, went with them.

  - Test: none
  - Since: #21; OQ-4 decided: #22; Keycloak 26.8.1 re-push: #61;
    kafka moved: #77; postgresql moved: #78; rabbitmq moved: #79;
    keycloak moved and withdrawn: #81

- EX-5b: Withdrawn. The `mysql` recipe moved to kadet-hub/recipes, whose
  RCP-16 keeps it on MySQL's 9.7 LTS line with the same package rule.

  - Test: none
  - Since: #32; withdrawn: #68

- EX-6: A check that deploys to a kind cluster MUST fail within about a
  minute once a pod is broken.

  A pod is broken when one of its containers waits with
  `CrashLoopBackOff`, `ImagePullBackOff`, `CreateContainerConfigError` or
  `InvalidImageName`, or has restarted more
  than three times, on two polls in a row. One poll is not enough:
  Argo CD's server waits with `CreateContainerConfigError` for the
  `argocd-redis` Secret until the redis pod's init container has created
  it, and the watcher stopped a healthy install on that in CI. Two polls
  did not always cover that wait; EX-7 therefore starts those pods only
  once the Secret exists. Each such `check` polls the pods of all
  namespaces every 10 seconds from the creation of the kind cluster until
  Chainsaw ends, so a broken pod also stops the operator installs. On the
  first broken pod it prints the pod's description and its containers'
  logs and stops the command `check` waits for, an operator's `rollout
  status` or `wait`, or Chainsaw.
  The watch sits in `check` because Chainsaw runs the operations of a test
  one after another and has none that runs beside an assert.

  The diagram shows how the watch decides that a pod is broken.

  ```mermaid
  flowchart TD
    accTitle: The watch for broken pods
    accDescr: The watch polls the pods of all namespaces every 10 seconds and stops the check when the same pod is broken on two polls in a row. The timeout of a rollout status or wait is left out.
    poll["Poll the pods of all namespaces every 10 seconds"] --> broken{"A container waits with one of the four reasons, or restarted more than three times?"}
    broken -->|no| ended{"Chainsaw or check ended?"}
    broken -->|yes| twice{"Same pod broken on the poll before?"}
    twice -->|no| ended
    ended -->|no| poll
    ended -->|yes| done["The watch ends"]
    twice -->|yes| print["Print the pod's description and its containers' logs"]
    print --> stop["Stop the rollout status, the wait or Chainsaw"]
    stop --> fail["check fails"]
  ```

  When a `rollout status` or `wait` of an operator times out, `check` prints the
  namespace's events sorted by time, `kubectl get pods -o wide`, and the
  description and logs of every pod that is not ready. Without them the
  timeout names only the Deployments that did not become available.

  Every apply, of an operator as of the compiled output,
  is repeated for up to a minute until the API server accepts it. A webhook
  can refuse connections for a few seconds after its rollout reports done,
  because the deployment's readiness probe checks another port: the
  RabbitMQ Cluster Operator's probe is `/readyz` on 8081 while its webhook
  listens on 9443, and cert-manager's webhook rejected the Certificates of
  the RabbitMQ operator's manifest in CI ("failed calling webhook
  webhook.cert-manager.io") right after `rollout status` returned. `kubectl
  apply` is idempotent, so a repeat changes nothing that already exists. A
  server-side dry run, used before, cannot pass for a manifest that creates
  its own Namespace and so always waited the full minute.

  `sso-keycloak` leaves the applies and waits to Chainsaw. Its apply
  timeout of one minute repeats a refused apply as `check` does elsewhere.
  A failed step's `catch` prints the events of each namespace the step
  deploys to and the description and last 50 log lines of its pods.

  `ErrImagePull` alone does not count as broken: a registry hiccup causes
  it once, and a pull that keeps failing turns into `ImagePullBackOff`
  seconds later.

  - Test: `examples` workflow, the jobs that deploy to kind; the
    fail-fast path by hand, with a non-existent image tag in one of their
    classes
  - Since: #8, #10, #13, #16, #17, #20, #31; operators from the compiled target: #21;
    rabbitmq moved: #79; recipes moved: #81

## Compile diff

The registry's compile-diff actions compile the base and the merge commit
of a pull request in the consumer sandbox and post the difference of
`compiled/` as one comment (kadet-hub/registry
[`docs/specs/compile-diff.md`](https://github.com/kadet-hub/registry/blob/main/docs/specs/compile-diff.md)).
`first-platform` is a consumer project with its own
`.kapitan-sandbox.yaml`, so this repository runs them on it.
`compile-diff.yml` compiles every pull request that touches
`first-platform/` with read permissions and uploads the diff;
`compile-diff-comment.yml` posts it through `workflow_run`, which GitHub
runs from the default branch only.

- EX-25: A pull request that changes `first-platform/` MUST get one comment
  with the diff of first-platform's `compiled/` between its base and its
  merge commit, edited on every push.

  The pull request that adds the two workflows gets no comment, because the
  comment workflow is not on the default branch yet. Its compile run
  uploads the artifact the comment would show.

  `compile-diff` also runs when its own workflow file changes, since no
  other workflow starts on that file.

  - Test: manual: the `compile-diff` run of the pull request that added this
    uploads a `dev.diff` with the replica change; the comment on the first
    pull request after the merge
  - Since: #143; its own file in `paths`: this change

## Open questions

- OQ-2: `apiserver-dry-run/check` validates against the Kubernetes schemas
  from the default kubeconform location, which tracks the `master` branch of
  yannh/kubernetes-json-schema. The schema version it names,
  `-kubernetes-version 1.37.1`, is set by hand.
- OQ-5: `apiserver-dry-run/crds/` holds the Gateway API v1.6.3 CRDs as a
  committed copy of the release asset, which Renovate cannot replace.
  Should `check` download them by version and sha256 instead, although the
  post's workflow template reads them from the folder?

## Inventory

| Path | Content |
|---|---|
| `.github/workflows/examples.yml` | One job per example, tool versions, sha256 and images in `env`; job `changes` (EX-2a), `pins` (EX-3), `advisories` (EX-3f), `specs` (EX-36), `ci` (EX-16); `concurrency` (EX-34) |
| `.github/workflows/compile-diff.yml`, `.github/workflows/compile-diff-comment.yml` | compile diff of `first-platform` on pull requests, pinned to a registry commit (EX-25) |
| `apiserver-dry-run/.github/workflows/dry-run.yml`, `first-platform/.github/workflows/compile.yml` | Templates shown in the posts; GitHub does not run them here |
| `talos-machine-config/` | One Kapitan project, target `lab` with three Talos nodes; `check` verifies the generator, fills the refs, compiles and runs `talosctl validate` |
| `helm-vs-terraform/providers/.terraform.lock.hcl`, `helm-vs-terraform/terraform-only/.terraform.lock.hcl` | Provider hashes; the first is copied into the compiled root module |
