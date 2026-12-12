# Examples: Supply chain

Status: Draft
Code: `renovate.json`, `.github/workflows/examples.yml`, `.github/workflows/request-review.yml`
Verified against: main @ 34709ad

Covers: how tools, images, generators and locks are pinned, what Renovate
proposes and merges, advisories, and the review request.

Rules from other files that apply: [checks.md](checks.md) EX-2a (which jobs a pull request runs), [checks.md](checks.md) EX-16 (the one required check).

## Supply chain

- EX-3: Every tool the CI jobs download MUST be pinned by version and sha256,
  and every action by full commit SHA. Renovate MUST update every pin in the
  repository, with its digest wherever a datasource provides one.

  Renovate updates a version and its checksum or digest in the same pull
  request. Each pin uses one of four mechanisms:

  - Release asset: uv, oras, kubeconform, Helmfile, Pulumi and its
    Kubernetes plugin, etcd, tk, jb, Timoni, KCL, kind, chainsaw, talosctl,
    tofu and gVisor are GitHub release assets, and so are the install manifest of
    Flux and the CRDs of cert-manager and Prometheus Operator in
    `chart-vs-kapitan`, and the install manifests of Kyverno, the
    Prometheus Operator, External Secrets and the Grafana Operator and the
    velero CLI in `platform-baseline`. In `kubevirt-csi` the
    operator manifests of KubeVirt and CDI, virtctl and the k3s binary are
    release assets too. The k3s pin sits in the cloud-init script of
    `kubevirt-csi/inventory/targets/infra.yml`, which the comment manager
    reads as well. Their `# renovate:` comment names
    `datasource=github-release-attachments`, which hashes the matching
    asset of the new release. The pinned value MUST be the exact release
    tag, because the datasource looks the release up by it; URLs that need
    the bare number strip the `v` with `${X#v}`. The sha256 MUST be that of
    the downloaded file, not of a file inside it, or Renovate keeps the old
    hash without an error.
  - Image: kube-apiserver, kubectl and kustomize come from the Kubernetes
    project's images on registry.k8s.io, pinned as `tag@sha256:digest`
    with `datasource=docker`. The job copies the binary out with
    `docker create` and `docker cp`. The kube-apiserver and kubectl
    binaries are identical to the dl.k8s.io downloads; the kustomize binary
    is a separate build of the same version. The check scripts pin kind's
    node image and the redis image of EX-7 the same way, `gvisor-ci/run`
    the image of its sandbox rootfs, `platform-baseline/check` the Velero
    server and AWS plugin images, `timoni-vs-kapitan/check` the registry
    image of EX-22, `sso-keycloak/check` the Playwright image, from which
    it copies the browsers with `docker create` and `docker cp` (EX-32).
  - Commit: Argo CD's `install.yaml` and kubeconform's
    `openapi2jsonschema.py` are files in the projects' repositories, not
    release assets. They are fetched from raw.githubusercontent.com at the
    commit of the pinned tag, written `X_COMMIT=<sha> # <tag>` under a
    comment with `datasource=github-tags`, which updates tag and commit
    together, as for an action. No datasource hashes a file in a
    repository, so these two carry no sha256.
  - Check: helm, Node.js, and kube-apiserver and kubectl in the
    `apiserver-dry-run` workflow template, which downloads them from
    dl.k8s.io, have neither a release asset nor an image published by the
    project (the Docker Hub `node` image is built by Docker's Official
    Images program). Renovate bumps the version only. On a Renovate pull
    request that changes one of these pins, the `apiserver-dry-run`
    template or the job, the `pins` job compares each checksum with the publisher's
    (helm `.sha256sum`, Node.js `SHASUMS256.txt`, the dl.k8s.io binary)
    and fails with the line to paste.

  The release-asset, commit and version-only comments are separate match
  strings: `github-releases` and `github-tags` also return digests, a
  commit SHA, which they would write into a `_SHA256` field.

  Pins in Kapitan inventories and Kubernetes manifests are updated with
  `datasource=docker` by regex managers: generators through the org preset;
  recipes in the fetch inventories (`**/fetch/**/*.yml`) through the org
  preset as well, which reads them since kadet-hub/renovate-config#21;
  charts by version and the digest of their OCI artifact (podinfo in
  `helm-mutate`, cert-manager and trust-manager in `cert-manager-mutate`,
  podinfo and Valkey in the classes and in `helmfile/helmfile.yaml` of
  `helmfile-vs-kapitan`, whose digest pins Renovate's own helmfile manager
  skips as `unsupported-chart-type`); images wherever an `image:` or
  `image_name:` key or an `-image=` argument names one, by tag or by
  `tag@sha256:digest`, as
  `repository`, `tag` and `digest` values, or as a mutate `images` entry
  with `tag` and `digest`. A `tag` value may be quoted, for a tag that
  YAML would read as a number. `renovate.json` keeps only `**/node_modules/**`
  of the `ignorePaths` that `config:recommended` sets, because those skip
  `tests/` and with it the image pins of the Chainsaw tests. Package rules put what has to change together
  into one pull request: the chart and images of the cert-manager and
  trust-manager classes of `cert-manager-mutate`, so that a chart's CRDs
  never run with another operator version; kind and its
  node image; podinfo's chart and image; `@pulumi/kubernetes` and its
  plugin; the recipes of `immich-cnpg` and `pihole-powerdns`, which pin
  their includes, and those must stay at the digests the index lists
  (EX-19, EX-20); `open-webui` and `searxng` of `open-webui-searxng`,
  which both include valkey (EX-17); the velero CLI and the
  server image `platform-baseline/check` installs with it (EX-18); the
  charts of both sides of `helmfile-vs-kapitan`, outside the podinfo group
  (EX-21).

  The Playwright package that `sso-keycloak/check` runs drives only the
  Chromium build of its own release, which the Playwright image of the
  same version holds (EX-32). Renovate moves the PyPI pin and the image's
  tag in the group `sso-keycloak playwright` and creates its branch only
  once both have an update (`minimumGroupSize: 2`). The image on
  mcr.microsoft.com has no release timestamp, so without the group size
  its update would come three days before the package's (EX-3b). A digest
  update of the image stays outside the group.

  Two values follow another pin, and the pull request that changes that
  pin has to change them: the redis tag follows Argo CD's manifest (EX-7),
  so Renovate updates only the digest of the pinned tag, and
  the jsonnet sources of kube-prometheus-stack in `chart-vs-kapitan` follow
  the chart (EX-13a). CI fails when one no longer fits.

  The Kapitan side of `chart-vs-kapitan` follows its chart the same way
  for metrics-server and kube-prometheus-stack. Their image tags, and the
  version and sha256 of the Prometheus Operator CRDs that `check`
  downloads, are the ones the chart ships, and the pull request that moves
  the chart sets them. Renovate proposes neither a tag nor a CRD version
  for them. It still updates the digest of a pinned image tag. Grouping
  them with the chart would not keep the two sides equal, because Renovate
  moves each image to its newest tag. On 2026-10-22 the former group
  `kube-prometheus-stack` held Prometheus v3.15.1 alone, while chart
  92.11.0 ships v3.15.0. EX-13 fails when an image tag of metrics-server
  or cert-manager, or the content of cert-manager's CRDs, differs from the
  chart's. The comparison of kube-prometheus-stack does not look at
  versions (OQ-6).

  cert-manager releases its chart, the CRDs that `check` downloads and the
  controller, cainjector, webhook and ACME solver images under one
  version, so the newest tag of each image is the chart's. Renovate moves
  these six pins in the group `chart-vs-kapitan cert-manager` and creates
  the group's branch only once all six have an update
  (`minimumGroupSize: 6`). The CRDs are a GitHub release asset and wait
  three days (EX-3b). The chart and the images on quay.io do not, so for
  three days the group has five updates and no branch. Digest updates of
  the chart and the images stay outside the group, and a rebuilt tag
  still gets its own pull request.

  A newer cert-manager release within those three days leaves the group
  with the chart and images of the newer release and the CRDs of the
  older one. EX-13 fails on this when the CRDs of the two releases differ.
  When they are equal and the pull request is merged as it is, the CRD pin
  stays one release behind until the next release, because one update
  stays below the group size.

  Two pins are updated by hand, because Renovate has no manager for
  them: the Kubernetes API schemas that `timoni mod vendor k8s` wrote into
  the Timoni module of `timoni-vs-kapitan` (EX-22), and the `k8s` module
  in `kcl-vs-kapitan/kcl/kcl.mod` with its checksum in `kcl.mod.lock`
  (EX-23).

  Kapitan and Python packages are pinned by version through uv or with
  `==` in the scripts' `uv run --with` and `uvx`, which a regex manager
  updates with `datasource=pypi`; npm packages through `package-lock.json`;
  jsonnet libraries through `jsonnetfile.lock.json`, whose entry follows a
  branch and which Renovate's lock file maintenance (EX-3d) refreshes with
  `jb update`. `talosctl` is pinned by the sha256 that the Siderolabs
  release lists in `sha256sum.txt`. The `first-platform` workflow template
  pins the registry's reusable workflow by the commit of `main`, for which
  the registry publishes no release tag; Renovate follows `main` with
  `datasource=github-digest`. `gh`, `jq`, `curl`, `openssl`, `python3`,
  `certutil` and `docker` come from the runner image. Kapitan 0.36.3 with
  the `omegaconf` extra MUST be installed with `omegaconf==2.4.0.dev4`:
  omegaconf 2.4.0 breaks its OmegaConf backend (kapicorp/kapitan#1621).

  Kapitan 0.36.3 requires `cryptography<49`. `first-platform/pyproject.toml`
  lifts that to `cryptography>=50.0.0` with uv's `override-dependencies`,
  for GHSA-g6cj-pr64-35w5, GHSA-jwv3-5hgf-82ww and GHSA-m2h6-j472-rp4c, as
  the registry's gate does (registry GI-16). The override goes once a
  Kapitan release allows 50 (kapicorp/kapitan#1632). Kapitan uses
  cryptography only for the key pairs of its ref functions. A reader who
  copies `first-platform` copies the override with it. The scripts'
  `uv run --with kapitan==0.36.3` resolve without it and stay below 49.

  Pulumi's Kubernetes provider plugin is pinned by the `@pulumi/kubernetes`
  version in `same-app/pulumi/package-lock.json` and by version and sha256
  of its linux-amd64 archive in the workflow; `same-app/check` passes the
  sha256 to `pulumi plugin install --checksum`, which fails when the two
  versions differ. `npm ci` runs with `--ignore-scripts`,
  because the package's install script downloads the plugin unchecked, and
  automatic plugin downloads are disabled during `pulumi up`. Pulumi keeps
  its state in a local file backend in a temporary directory; no Pulumi
  Cloud account is used.

  The Terraform examples run OpenTofu (MPL-2.0) rather than Terraform
  (BUSL-1.1, not an open source license). Its
  providers are pinned by version in the configuration and by hash in a
  committed `.terraform.lock.hcl`, which `tofu init -lockfile=readonly`
  enforces. `tofu plan` runs with dummy AWS keys and the provider's
  `skip_*` flags, so it contacts no AWS endpoint, and without a
  kubeconfig, so it contacts no cluster.

  - Test: `manual:` review of `.github/workflows/examples.yml` and the `check` scripts;
    `renovate --platform=local --dry-run=lookup` with pins set one release
    back; workflow job `pins`. On 2026-10-22 Renovate 44.171.1 got
    `chart-vs-kapitan` with cert-manager's chart, CRDs and four images at
    v1.21.1 and the metrics-server image at v0.8.0. It opened one branch,
    `renovate/chart-vs-kapitan-cert-manager`, that moves all six to
    v1.21.2, and none for metrics-server and Prometheus v3.15.1. A stale
    digest on cert-manager's webhook tag got a branch of its own, and so
    did the kubernetes generator one release back (#50). `--platform=local`
    stops before the branch worker, which applies `minimumGroupSize`.
    Against a local Gitea with `--dry-run=full`, Renovate would commit the
    group's branch, and skipped it with the CRDs' release age raised to 90
    days, which leaves five updates
  - Since: 237f674; checksums by Renovate: #15; operator charts and images: #21;
    every pin by Renovate: #23; `cert-manager-mutate`: #28; `gvisor-ci/run`:
    #33; `chart-vs-kapitan` follows the chart: #50; cert-manager's group in
    `chart-vs-kapitan`: #51; kafka moved: #77; keycloak moved: #81;
    cryptography override: #86; recipes in a fetch inventory: #132;
    recipe pins through the org preset: #154;
    `platform-baseline`: #135; `helmfile-vs-kapitan`: #140; Playwright in
    `sso-keycloak`: #166

- EX-3i: The install steps of the CI jobs MUST download their release
  assets from GitHub with the job's `GITHUB_TOKEN`.

  They use `gh release download` with `GH_TOKEN` set to `github.token`,
  because github.com ignores a token on a release download URL. GitHub
  rate-limits anonymous requests more tightly, and on 2026-11-08, during
  its timeouts for unauthenticated users, anonymous release downloads
  failed CI runs of kadet-hub/registry and kadet-hub/recipes with HTTP 504.
  The sha256 checks of EX-3 stay as they are, and no job needs a new
  permission.

  The `check` scripts still fetch their manifests and files from GitHub
  anonymously, as they do for a reader who runs them locally. So do the
  workflow templates in `apiserver-dry-run/` and `policy-checks/`, which
  run in a reader's repository, and the k3s download in the cloud-init
  script of `kubevirt-csi`, which runs in a VM without a token.

  - Test: workflow `examples`, whose jobs all run when `.github/` changes
    (EX-2a); `manual:` actionlint 1.7.12 and zizmor 1.31.1 on `.github/`
  - Since: #203

- EX-3h: Renovate MUST merge its own pull request once every check on it
  passed, unless it is a major update or a digest update of a GitHub Action.

  Renovate merges without GitHub's auto-merge (`platformAutomerge: false`),
  so it waits for every check, including `advisories`. The `main` ruleset
  asks for no approval, so no bypass is needed. A digest update of an
  action under an unchanged version is a moved tag, the pattern of a
  hijacked action. The rule also covers the generator pins that the
  kadet-hub preset leaves unmerged for consumers.

  - Test: manual: `renovate.json` `automerge` rules
  - Since: #107

- EX-3a: Every image that an inventory, a Chainsaw test, a script or a
  workflow names MUST be pinned as `tag@sha256:digest`.

  The tag tells the reader which release runs, the digest makes every run
  pull the image CI checked. Renovate updates tag and digest in one pull
  request, and opens a digest-only one when the publisher rebuilds a tag,
  as CloudNativePG does with `postgresql:18.6-system-trixie`. Where the tag
  points to a multi-arch index, the digest is the index's, which
  `crane digest` and Renovate's docker datasource both return.

  The rootfs image of `gvisor-ci/run` stays on Python 3.13, the version
  `run` also uses on the host through `uv run --python 3.13`, so that the
  escape scripts run on the same minor version inside and outside the
  sandbox. A package rule for that file keeps it below 3.14; Renovate
  updates the digest of `3.13-slim` and proposes no `3.14-slim`.

  Three kinds of reference carry no digest. The `ghcr.io/example/*` images
  in `same-app`, `config-tools`, `timoni-vs-kapitan` and `kcl-vs-kapitan`
  are placeholders that no registry holds;
  Renovate skips them. The documents in `apiserver-dry-run/manifests/` only
  reach kubeconform and an API server without a kubelet, so nothing pulls
  their images. Images that a chart or a release
  manifest names itself keep the publisher's reference. The chart
  digest or the manifest's sha256 fixes such a reference, not the image
  behind it.

  - Test: `manual:` `git grep -nE 'image(_name)?(: |=)[a-z0-9.-]+\.[a-z]+/' -- '**/inventory/**' '*/tests/**' | grep -v @sha256:`
    lists the placeholders only; `renovate --platform=local --dry-run=lookup`
    reports every image with its current digest, and with the digest of
    `gvisor-ci/run` set back proposes the current `3.13-slim` digest and
    no 3.14
  - Since: #32; `gvisor-ci/run`: #33; `chart-vs-kapitan`: #50; kafka moved: #77

- EX-3b: Renovate MUST propose a version only once it has been published
  for three days.

  Security fixes (EX-3c), lock file maintenance (EX-3d) and rebuilt tags
  (EX-3e) are exempt.

  `minimumReleaseAge` counts from the release timestamp the datasource
  reports, and `internalChecksFilter: strict` holds back branch and pull
  request until then. A version without a timestamp is held
  (`minimumReleaseAgeBehaviour: timestamp-required`). npm, PyPI, GitHub
  releases and their assets report the publish time; `github-tags` does
  where the tag has a GitHub release, as argo-cd's and kubeconform's have.
  `github-digest` reports the date of the commit that `main` points to,
  which for the registry's merge commits is the merge.

  Registries other than Docker Hub list tags without a date, so images and
  OCI charts from ghcr.io, quay.io, registry.k8s.io, mirror.gcr.io and
  Oracle's registry cannot be held and go through at once
  (`timestamp-optional`), as do the generator pins of the org preset. Docker
  Hub dates a tag by its last push, which a rebuild only moves later.

  cert-manager's chart and images in `chart-vs-kapitan` wait for its CRDs.
  Their group (EX-3) gets a branch only once the CRDs' GitHub release is
  three days old.

  Renovate's `terraform-provider` datasource dates a version on
  registry.opentofu.org by the `published` field of api.opentofu.org, which
  is the date of the tagged commit. HashiCorp tagged kubernetes provider
  3.4.0 on 2026-10-16 and published it on 2026-10-19; the OpenTofu registry
  added its build at 21:01 UTC that day, and #27 updated it the next
  morning. A package rule therefore looks these providers up through the
  custom datasource `opentofu-provider`, which reads the registry's
  metadata in opentofu/registry (`providers/<n>/<namespace>/<name>.json`)
  and takes the `discovered` field, the time the registry added the
  version. Versions added before 2026-04-21 carry that date instead, which
  is later than their release. `registryUrls: []` makes the custom
  datasource use its own URL; the lock file update takes the hashes from
  the registry named in `.terraform.lock.hcl`, as before.

  `node-version` dates a release by day, at midnight UTC, so Node.js waits
  four days.

  - Test: `manual:` `renovate --platform=local --dry-run=lookup` with the
    kubernetes provider set back to 3.3.0 in `main.tf` and the lock file.
    On 2026-10-20 Renovate 44.171.1 dated 3.4.0 2026-10-19T21:01:52Z and
    held it, and held rabbitmq 4.4.0 (Docker Hub), oras 1.3.5, uv 0.13.3
    and cdk8s 2.70.112; with the previous configuration it dated 3.4.0
    2026-10-16T16:43:56Z and proposed it (partial: the lookup does not
    update the lock file; the next provider pull request does)
  - Since: #35

- EX-3c: Renovate MUST propose the fix for a dependency with an open
  Dependabot alert at once, outside any schedule and without a release age.

  `vulnerabilityAlerts` is enabled in `renovate.json`. Renovate's defaults
  for it drop `schedule` and `minimumReleaseAge` and create the pull request
  immediately, with `[SECURITY]` in its title. The alerts come from GitHub's
  dependency graph, which reads `uv.lock` and both `package-lock.json`,
  transitive entries included. A fix that needs a lifted upstream
  constraint, as cryptography in `first-platform` did, gets no pull request
  and needs a person (EX-3).

  - Test: `manual:` the Dependency Dashboard lists the open alerts, and an
    alert with a fixed version gets a `[SECURITY]` pull request within a day
  - Since: #87

- EX-3d: Renovate MUST refresh every lock file once a week.

  `lockFileMaintenance` regenerates `uv.lock`, both `package-lock.json`,
  both `jsonnetfile.lock.json` and the `.terraform.lock.hcl` of
  `helm-vs-terraform/terraform-only` in one pull request, on Renovate's
  default schedule (Monday before 4 am UTC).
  Before, only the jsonnet locks were refreshed, and transitive npm and uv
  entries stayed at the version they were first locked at. The maintenance
  takes the newest version each lock allows and no release age applies to
  it: Renovate checks the age of the versions it proposes, not of what the
  package manager resolves.

  - Test: `manual:` the Dependency Dashboard lists "Lock file maintenance"
    with its schedule
  - Since: #87

- EX-3e: Renovate MUST propose a new digest of a pinned tag without a
  release age.

  This covers images and OCI charts (`datasource=docker`). A rebuilt tag
  usually carries base image fixes. Registries other than Docker Hub report
  no timestamp and pass at once already (EX-3b); Docker Hub dates the
  rebuild by its push, which held it three days. Digest updates of the
  registry workflow (`github-digest`) and of actions keep the release age.

  - Test: `manual:` `renovate --platform=local --dry-run=lookup` on a pin
    whose Docker Hub tag was rebuilt within three days. On 2026-10-29
    Renovate 44.194.0 got busybox 1.38.0, pushed again 2026-10-28T22:58Z,
    in `kubevirt-csi/tests/pvc.yaml`: the new digest was pending with the
    previous configuration and proposed with this one
  - Since: #87

- EX-4: Examples MUST NOT use `kapitan compile --fetch` unless the fetched
  generators were verified before.

  `--fetch` checks neither the index nor the attestations. The scripts verify
  the index signature and each artifact's attestation with the registry's
  release workflow identity, pull by digest with `oras` and compile without
  `--fetch`.

  `chart-vs-kapitan/check`, `same-app/check`, `config-tools/check`,
  `timoni-vs-kapitan/check` and `kcl-vs-kapitan/check` keep the generators
  they pulled in `kapitan/lib/`, each with the reference it
  was pulled by. When a pin in `kapitan/inventory/classes/` names another
  digest, or a generator in `kapitan/lib/` has no reference, they verify
  and pull that generator again.

  - Test: `manual:` `grep -rn -- --fetch */check`; `manual:`
    `chart-vs-kapitan/check` and `same-app/check` pull the kubernetes
    generator again after its pin in `common.yml` changed, and not while
    the pin is unchanged; `same-app/check` also pulls it again over a
    `kapitan/lib/kubernetes` without a reference
  - Since: 237f674; `chart-vs-kapitan` pulls again on a changed pin: #50;
    `same-app` and `config-tools`: #51

- EX-15: Every pull request MUST request a review from `neat-bot`. That
  review MUST NOT be a condition for merging.

  The `request review` workflow requests `neat-bot` with the repository's
  own token when a pull request is opened, reopened or marked ready. It skips
  drafts, pull requests opened by bots, and pull requests from forks, whose
  token is read-only; on a fork the bot is requested by hand after a look at
  the pull request. `neat-bot` has read access only (terraform-homezone
  GHO-6a), so CODEOWNERS, which requests a code owner only with write access,
  cannot do it, and an approval by `neat-bot` counts toward no approval a
  ruleset requires.

  - Test: manual: on a new pull request the `request review` run succeeds and
    `gh pr view <n> --json reviewRequests` lists `neat-bot`;
    `gh api repos/kadet-hub/examples/collaborators/neat-bot/permission` reports
    `read`
  - Since: #67 (CODEOWNERS), #71, #72 (workflow)

- EX-3g: Renovate MUST regenerate `package-lock.json` with npm below 12.

  npm 12 rejects `npm install --package-lock-only` for a package that
  declares `bundleDependencies` with `EALLOWREMOTE` (npm/cli#9800).
  `cdk8s` declares them, so Renovate's lock update failed on #48 and #57
  and the lock had to be regenerated by hand. `renovate.json` sets
  `constraints.npm` to `<12`, which the Mend Renovate app honours when it
  installs npm. CI runs the npm that Node 26 ships, 11.20.0, so both
  generate the same lock. `allow-remote=all` in `.npmrc` was considered;
  it turns off the npm 12 protection for every package. The constraint
  goes once npm/cli#9800 is fixed.

  - Test: `manual:` the next Renovate pull request that changes
    `config-tools/cdk8s/package-lock.json` carries an updated lock file;
    `npm install --package-lock-only` in a copy of `config-tools/cdk8s`
    without `package-lock.json` fails with `EALLOWREMOTE` on npm 12.2.2
    and passes on npm 11.20.0 (with the committed lock, npm 12 passes too)
  - Since: #95

- EX-3f: CI MUST fail when osv-scanner reports a published advisory for a
  package in a lock file of the repository, on every push to `main`, in
  the weekly run and on a pull request that changes a lock file, an
  `osv-scanner.toml`, the osv-scanner pin or the job.

  The `advisories` job runs `osv-scanner scan source -r .`. A pull request
  that changes none of its inputs cannot change its result, so an advisory
  published in between fails the next run on `main` or the weekly run, not
  every open pull request. It reads `uv.lock` and both
  `package-lock.json`, dev dependencies included, since a reader copies them
  whole. osv-scanner matches versions; it does not check whether an example
  reaches the vulnerable code. An advisory without a usable fix is accepted
  in `osv-scanner.toml` next to the lock file, with a reason, the date it
  was checked and an `ignoreUntil`. osv-scanner reads no
  `.terraform.lock.hcl`, `jsonnetfile.lock.json`, image or downloaded tool,
  and not the packages the scripts' `uv run --with` resolve at run time.
  osv-scanner itself is a release asset pinned by version and sha256 (EX-3).

  - Test: `examples` workflow, job `advisories`; `manual:` on `main` before
    #86 it exits 1 with the 8 advisories of certifi, cryptography and
    fast-uri, after #86 it exits 0
  - Since: #88; pull requests that change its inputs only: this change

## Open questions

- OQ-1: Python interpreters are downloaded by uv and package versions come
  from PyPI without a hash pin outside `first-platform/uv.lock`. Is a uv lock
  per example worth the extra files?

## Inventory

| Path | Content |
|---|---|
| `.github/workflows/request-review.yml` | requests `neat-bot` (EX-15) |
| `renovate.json` | Org preset for generator pins; regex managers for `# renovate:` comments, inventory charts and images, `==` pins in scripts; package rules that group pins, cert-manager's in `chart-vs-kapitan` and Playwright's in `sso-keycloak` included, and leave the rest of its Kapitan side to the chart (EX-3), keep the Python image of `gvisor-ci/run` on 3.13 (EX-3a); release age and the custom datasource `opentofu-provider` (EX-3b) |
