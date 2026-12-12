# Examples: Helm charts and other tools

Status: Draft
Code: `helm-mutate/`, `cert-manager-mutate/`, `chart-vs-kapitan/`, `helmfile-vs-kapitan/`, `timoni-vs-kapitan/`, `kcl-vs-kapitan/`
Verified against: main @ 34709ad

Covers: charts patched with `mutate`, charts rebuilt as inventories, and
Helmfile, Timoni and KCL next to Kapitan.

Rules from other files that apply: [checks.md](checks.md) EX-1 and EX-2a (when a script fails and when it runs), [checks.md](checks.md) EX-12 and EX-6 (deploy to kind, stop on a broken pod),
[supply-chain.md](supply-chain.md) EX-3 and EX-3a (pins), [supply-chain.md](supply-chain.md) EX-4 (verify generators before the compile).

## Helm chart patched with mutate

`helm-mutate/` backs the kadet-hub.org guide on patching a Helm chart
without forking it. One Kapitan project fetches podinfo's chart through
Kapitan's `helm` dependency, renders it with the `helm` input and patches
the output with the mutate generator, a second compile entry on the same
`output_path` with `output_type: plain`. Target `helm` renders the chart
alone, target `podinfo` renders and mutates it, targets `argocd` and `flux`
deliver `compiled/podinfo` as in `argocd-vs-flux`, from the same Git server
manifest.

The dependency names the chart's OCI artifact by digest and the version
6.15.0. Kapitan's `helm` dependency has no digest or verify field; it
passes source and version to `helm pull`, and Helm 4.3.0 fails with
"chart reference digest mismatch" when the tag points to another digest.
The OCI chart is also signed with cosign and Notation; `check` verifies
neither, because Kapitan's dependency has no place for it and it would add
a tool. The HTTP repository publishes no `.prov` files, and Kapitan does
not pass `--verify`.

Decided in #22 (OQ-3): the digest pin is the chart's only check,
because it makes the render reproducible. Renovate updates the chart's
version and digest and the tag and digest of `pin-image` in one pull
request (EX-3).

`check` fetches the chart with `kapitan compile --fetch -t helm`. Target
`helm` declares the chart and no generator, so EX-4 holds; the generators
are verified and pulled by digest before.

Kapitan's `helm` input passes `--skip-tests` unless the entry sets
`skip_tests: false`, which the class does, so that the chart's three helm
test Pods are rendered and the mutation `no-test-pods` has whole files to
empty. Their names end in five random characters (`randAlphaNum`), so the
mutation matches them by kind and label, not by name.

- EX-9: `helm-mutate/check` MUST fail unless the compiled target `podinfo`
  carries the change of each mutation, each test Pod file is the single
  comment line of MUT-3 (kadet-hub/generators `docs/specs/mutate.md`), a
  mutation whose `match` names a Deployment the chart does not render
  fails the compile with `expects 1+, matched 0`, and kubeconform passes.

  The mutations are `pin-image` (`images`, the podinfo image by tag and
  digest),
  `harden` (`merge` with `merge_lists: {containers: name}`: restricted
  `securityContext` and a memory limit, the chart's requests and env
  kept), `service-owner` (an annotation on every Service, matched by kind
  only), `replicas` (`json6902`: `test` that the chart renders one
  replica, then `replace` with two) and `no-test-pods` (`delete`). The
  failing mutation is added to a copy of the inventory in a temporary
  directory, never to a committed target. `check` prints the diff between
  the two renders with both sides loaded and dumped again with sorted
  keys, so that mutate's reformatting of a rewritten file does not show.

  - Test: `examples` workflow, job `helm-mutate`
  - Since: #19; OQ-3 decided: #22

- EX-10: CI MUST deploy `compiled/podinfo`, comment-only files included, to
  a new kind cluster once with `kubectl apply -R -f`, once through Argo CD
  and once through Flux, and fail unless the patched Deployment has two
  available replicas in a namespace that enforces restricted Pod Security,
  the Service carries the annotation, no helm test Pod exists, and the
  Application is `Synced` and `Healthy` (Flux: the Kustomization is
  `Ready`) at the pushed commit.

  A file that holds only a comment is the case to prove. Argo CD reads the
  path as a directory source with `recurse: true`. Flux's
  kustomize-controller finds no `kustomization.yaml` and generates one
  that lists every `.yaml` file kustomize's resource factory decodes
  without error; a comment decodes to zero objects. The restricted
  namespace admits podinfo's Pods only with the `harden` mutation, because
  the chart's defaults set no `securityContext`; the image's user is the
  name `app`, so `harden` sets a numeric `runAsUser` for `runAsNonRoot`.
  Install pins, the install order, the redis image rewrite and the failure
  output are those of EX-6 and EX-7.

  - Test: `helm-mutate/tests/<tool>/chainsaw-test.yaml`; `examples`
    workflow, job `helm-mutate` per tool
  - Since: #19

## cert-manager and trust-manager charts patched with mutate

`cert-manager-mutate/` backs the kadet-hub.org guide that fixes two
requests against the cert-manager project's Helm charts with mutate
instead of a chart value. cert-manager/cert-manager#6071 asks for init
containers on the controller Deployment; a maintainer declined the value
and pointed to a Helm post-rendering step. cert-manager/trust-manager#778
asks for the webhook certificate to come from an issuer managed outside
the chart; the chart always renders a selfSigned Issuer `trust-manager`
and points the webhook's Certificate `trust-manager` at it. Neither
cert-manager v1.21.2 nor trust-manager v0.25.0, the latest releases on
2026-10-20, has a value for it; cert-manager's chart takes
`extraContainers` only.

The project has the layout of `helm-mutate`. Classes `cert-manager` and
`trust-manager` pin each chart by version and OCI digest and render it
with the `helm` input. Both charts' values take tag and digest for every
image, so no mutation pins an image. Target `helm` renders both charts
alone and is the target `check` fetches with (EX-4); targets
`cert-manager` and `trust-manager` add one mutate entry each on the
chart's `output_path` with `output_type: plain`. trust-manager is
rendered into `cert-manager`, its default trust namespace.

`internal-ca.yaml` is the issuer managed outside the chart: a selfSigned
ClusterIssuer issues the CA Certificate `internal-ca` into
`cert-manager`, where cert-manager reads the Secrets of ClusterIssuers,
and the CA ClusterIssuer `internal-ca` signs with it. `bundle.yaml`
distributes that CA with a trust-manager Bundle, from the Secret in the
trust namespace. approver-policy is not installed, so
`app.webhook.tls.approverPolicy.enabled` stays false and the chart
renders no CertificateRequestPolicy; with it, the policy's `issuerRef`
selector would need the same change.

- EX-11: `cert-manager-mutate/check` MUST fail unless the compiled
  Deployment `cert-manager` carries the init container and the other two
  Deployments none, the compiled trust-manager output holds no Issuer and
  its Certificate `trust-manager` names the ClusterIssuer `internal-ca`,
  and, deployed to a new kind cluster, the controller pod is Ready with
  the init container terminated with exit code 0, the Certificate is
  Ready, no Issuer `trust-manager` exists, the webhook certificate
  verifies against the CA of `internal-ca`, that CA is the `ca.crt` of
  the webhook's Secret, the webhook's caBundle and the Bundle's
  ConfigMap, and the Bundle is Synced.

  The mutations are `init-containers` (`json6902` `add` of
  `/spec/template/spec/initContainers` on `apps/v1` Deployment
  `cert-manager`: a busybox container, pinned by tag and digest, that
  echoes one line), `no-selfsigned-issuer` (`delete` of
  `cert-manager.io/v1` Issuer `trust-manager`) and `webhook-issuer`
  (`merge` of `spec.issuerRef` on `cert-manager.io/v1` Certificate
  `trust-manager`). `add` creates the list because the chart renders
  none; on an existing list it would replace it. The pod sets
  `runAsNonRoot` and busybox runs as root, so the init container sets
  `runAsUser`.

  The Bundle passes trust-manager's webhook, whose caBundle cainjector
  copies from the webhook's Secret (`cert-manager.io/inject-ca-from-secret`),
  so its creation shows that the API server trusts the certificate
  `internal-ca` issued. `check` applies cert-manager's chart server-side,
  because three of its CRDs exceed the annotation size of a client-side
  apply, and repeats every apply as in EX-6, because cert-manager's
  webhook admits the Certificates and trust-manager's the Bundle. Broken pods and a
  timed-out wait are reported as in EX-6, and the diff between the two
  renders is printed as in EX-9. kubeconform is not run: mutate's schemas
  cover five core kinds, and the API server validates every object of the
  output on apply.

  - Test: `cert-manager-mutate/tests/chainsaw-test.yaml`; `examples`
    workflow, job `cert-manager-mutate`
  - Since: #28

## Charts rebuilt as Kapitan inventories

`chart-vs-kapitan` rebuilds widely used Helm charts as Kapitan inventories
on the omegaconf backend, rendered by kadet-hub generators, to show
what a chart author would maintain instead of templates. The chart side is
`helm template` with the values in `values/<chart>.yaml`; the Kapitan side
is `kapitan/inventory/targets/<chart>.yml`. Parts that are Helm hooks
(cert-manager's startupapicheck) are switched off on the chart side,
because Kapitan has no hooks.

Names, list order and RBAC layout differ by design: the generator names
objects by its own convention, puts one ClusterRole on each component and
cannot use colons in names, which double as label values. The check
therefore compares objects after the API server has defaulted them, with
names, labels, selectors and port order normalized, and compares RBAC by
what it grants. Two differences are normalized and named. The generator
keeps a webhook out of its own namespace, which the chart does not. The
Kapitan side names its images as `tag@sha256:digest` (EX-3a), including
the ACME solver image that cert-manager's controller takes as an
argument, while the chart names the tag alone. This digest pinning is
intended. The check strips the digest from container images and their
arguments on the Kapitan side only, so a tag that differs from the
chart's still fails.

- EX-13: `chart-vs-kapitan/check <chart>` MUST fail unless, for
  metrics-server and cert-manager,
  the objects of both sides outside RBAC are equal after a server-side dry
  run and the normalization above, `kubectl auth can-i --list` is equal for
  every ServiceAccount of the chart and for a user bound only to the
  built-in `view` ClusterRole, and the Kapitan side, installed on its own
  kind cluster, does what the chart does: `kubectl top nodes` answers for
  metrics-server, a self-signed ClusterIssuer issues a Certificate for
  cert-manager.

  Each side is installed on a fresh cluster, so neither sees runtime state
  the other left behind, such as cert-manager's webhook CA Secret. An
  empty normalized object list fails the check, so a broken normalization
  cannot pass as equality. The check prints the template and values lines
  the chart maintains and the inventory lines the Kapitan side needs.

  - Test: `examples` workflow, job `chart-vs-kapitan`; `manual:` with the
    metrics-server image set to v0.8.0 and its digest, or cert-manager's
    ACME solver image to v1.21.1 and its digest, the object diff fails on
    the tag
  - Since: #44; digest pinning: #50

kube-prometheus-stack 93.1.0 cannot be compared object by object. Its
Kapitan side renders the operator, kube-state-metrics, node-exporter and
Grafana with the `kubernetes` generator and Prometheus, Alertmanager and
the 13 ServiceMonitors with the `prometheus-operator` generator, under the
generators' names wherever nothing selects an object by its name. `rbac:
true` on Prometheus grants the generator's fixed rule set, which adds `get`
on ConfigMaps and leaves out `/metrics/cadvisor`. For this chart `check`
prints the objects of both sides by kind and compares what they do.

The Kapitan side carries over every setting of the chart that changes what
runs, except these:

- Alertmanager runs under the namespace's `default` ServiceAccount; the
  chart creates one for it, which it does not use to call the API.
- Prometheus and Alertmanager have no preferred pod anti-affinity, which
  spreads replicas the chart does not run (it runs one of each).
- Grafana declares no container ports for gossip and profiling and no
  `POD_IP`, which Grafana uses only with a high-availability setup the
  chart does not configure, and keeps its search index in its data
  directory, where the chart mounts another emptyDir.

The rest of what it leaves out equals the defaults of the operator,
kube-state-metrics, node-exporter, Grafana's image and the sidecar, such
as the operator's `--kubelet-endpoints` and `--web.listen-address`, and
Grafana's `GF_PATHS_*` and log mode.

- EX-13a: `chart-vs-kapitan/check kube-prometheus-stack` MUST fail unless
  both sides, each installed on its own kind cluster, report the same
  scrape jobs with the same health, the same alerting and recording rule
  names, Alertmanager ready, and Grafana healthy with the same datasources
  and dashboard titles.

  `check` reads Prometheus' `/api/v1/targets` and `/api/v1/rules` and
  Alertmanager's `/-/ready` through the API server's service proxy, and
  Grafana's `/api/health`, `/api/datasources` and `/api/search` through a
  port-forward, with the admin password from the Secret that Grafana's
  Deployment names. A target reports health `unknown` until its first
  scrape. `check` polls every 30 seconds, longer than the scrape interval,
  until no target is `unknown` and two rounds agree, and fails after ten
  minutes. An empty set of targets, rules, datasources or dashboards fails
  the check.

  Health is compared, not required to be `up`: kind binds the metrics of
  kube-controller-manager, kube-scheduler, etcd and kube-proxy to
  localhost, so these targets are down on both sides. No other difference
  needs an allowlist.

  - Test: `examples` workflow, job `chart-vs-kapitan`
    (`kube-prometheus-stack`); `manual:` with one ServiceMonitor and one
    rule group dropped from the Kapitan side, the check fails on the
    missing job and rules
  - Since: #47; Kapitan side at chart 93.1.0: #195

Prometheus names a scrape job after the Service it scrapes, unless the
ServiceMonitor's `jobLabel` names a label of that Service. The chart's
rules select the jobs by these names, `job="kube-prometheus-stack-operator"`
for example, so the Kapitan side names the scraped Services like the chart,
from the parameter `release`. Prometheus and Alertmanager run in pods the
operator creates, and the control-plane Services select pods kind runs.
The `kubernetes` generator renders Services only for its own components,
so these seven Services are `manifests` entries.

The rules and dashboards are not copied from the chart.
`kapitan/components/kube-prometheus-stack.jsonnet` builds them with
Kapitan's `jsonnet` input from the sources that the chart's
`hack/sync_prometheus_rules.py` and `hack/sync_grafana_dashboards.py` read
at the tag `kube-prometheus-stack-93.1.0`: kube-prometheus at
`b6c2f62b287524652592e6e2f7ea0d3054cb8ac6`, the etcd mixin at
`479c194f3f5754f039a74c396f3e70f6419edf8e` and the chart's own
`files/dashboards/k8s-coredns.json`. The kubernetes-mixin commit the
scripts name is used for the Windows rules and dashboards only, which the
chart leaves out at its default values. The jsonnet applies the settings
and text edits of the two scripts at the chart's default values: job
names, a space between `by` or `on` and the parenthesis, trailing
whitespace, the etcd runbook URLs, and the dashboards' timezone, editable
flag, interval and `cluster` variable.

Rendered side by side, 34 of the chart's 35 rule groups and all 29
dashboards are equal. The chart's group `k8s.rules.container_resource`
comes from a template that the sync at these commits no longer writes. The
sources split it into `k8s.rules.container_cpu_limits`,
`k8s.rules.container_cpu_requests`, `k8s.rules.container_memory_limits` and
`k8s.rules.container_memory_requests`. The chart ships these four as well
but switches them off, because its values lack the keys that enable them.
Both hold the same eight recording rules, with expressions that differ in
whitespace only, so the rule names are equal and the Kapitan side has 38
PrometheusRules to the chart's 35.

`kapitan/jsonnetfile.json` pins the three sources by commit, and pins the
libraries that kube-prometheus pulls at a branch, such as grafonnet,
mixin-utils and the Perses mixins, at the commits of kube-prometheus' own
lock file, which the chart's sync installs from. Lock file maintenance,
`jb update`, therefore leaves `jsonnetfile.lock.json` as it is. The pull
request that moves the chart to a new version has to move the sources to
the commits its sync scripts name. `check` vendors them with `jb install`
into `kapitan/vendor/` and compiles with go-jsonnet, which takes seconds
where the C++ implementation takes over a minute.

The chart side sets `prometheusOperator.admissionWebhooks.enabled=false`
and `grafana.testFramework.enabled=false`, which are Helm hooks, and
`prometheusOperator.tls.enabled=false`. Without the webhooks' certificate
Job nothing creates the Secret `kube-prometheus-stack-admission`, which the
operator mounts while TLS is on. Its pod then stays in `ContainerCreating`
with `MountVolume.SetUp failed for volume "tls-secret"`, seen on kind with
chart 92.11.0.

The chart generates Grafana's admin password into a Secret. The Kapitan
side commits none: `admin-password` is the Kapitan ref
`?{base64:grafana/admin-password||random:str:40}`, which the first compile
creates in `check`'s temporary refs path and the second, with `--reveal`,
writes into the Secret. The base64 backend encrypts nothing, as in the
recipes (EX-5).

## Helmfile and Kapitan

`helmfile-vs-kapitan/` backs the kadet-hub.org blog post that compares
Helmfile with Kapitan on a setup Helmfile is usually chosen for: two
upstream charts, podinfo and Valkey as its cache, in the environments `dev`
and `prod`. Both sides pin the charts at the same version and OCI digest
and render them with the same helm binary. `helmfile/helmfile.yaml` lists
the two releases, `helmfile/environments/` holds what differs per
environment, and `helmfile/values/` holds the chart values as Go
templates that read it. The targets in `kapitan/inventory/targets/` hold
the same values as parameters, and the classes `podinfo` and `valkey`
render the charts with Kapitan's `helm` input. The release `podinfo`
`needs` `valkey`.

podinfo logs in to Valkey as the user `default`. Its chart value
`extraEnvs` reads the password from the Secret `valkey-auth` and builds
`PODINFO_CACHE_SERVER` from it with the kubelet's `$(VAR)` expansion.
`check` creates the password per run. Helmfile reads it through vals from
the environment, `ref+envsubst://$VALKEY_PASSWORD`, and passes it to the
chart, which writes it base64-encoded into `valkey-auth`. Kapitan reads it
from the ref `?{base64:valkey/password}`, which `check` writes to a
temporary refs path. Kapitan hands `helm_values` to Helm as written and
reveals refs only in its own output. Given to the chart, the ref tag ends up
base64-encoded in the chart's Secret, where `--reveal` does not find it.
The class `valkey` therefore drops the chart's `secret.yaml` with the
`remove` input, and the kubernetes generator writes `valkey-auth` with the
ref in `stringData`. Helmfile with vals turned off,
`HELMFILE_DISABLE_VALS=true`, hands the chart the `ref+` string, which
ends up base64-encoded in the same way.

`check` normalizes both sides as `same-app` does (EX-1), with two rules
of its own. An object without a namespace gets `podinfo`, the namespace
both sides give Helm. A Secret is compared by name, namespace, type and
decoded data, because on the Kapitan side the generator writes it, with its
own labels. An empty object list fails the check.

- EX-21: `helmfile-vs-kapitan/check` MUST fail unless, for `dev` and
  `prod`, the normalized output of `helmfile template` equals that of
  `kapitan compile --reveal`, Helmfile's output holds the password
  base64-encoded, Kapitan's output without `--reveal` holds neither the
  password nor its base64 encoding but the ref token in `valkey-auth`, a
  compile without the `remove` entry leaves the ref tag in the chart's
  Secret after `--reveal`, `helmfile template` with
  `HELMFILE_DISABLE_VALS=true` leaves the `ref+` string in it, and `prod`,
  deployed to a new kind cluster with `helmfile sync` and then with
  `kubectl apply` of Kapitan's output, lets podinfo store and read a key in
  Valkey, which refuses `valkey-cli` without the password. `helmfile sync`
  MUST process `valkey` in an earlier group than `podinfo`.

  Helmfile 1.8.2 logs its groups at the log level `debug` only, which
  `check` sets for `sync`. `check` prints that log when `sync` fails. It
  holds the password neither plain nor base64-encoded, as `grep` showed
  for a local `sync` of `prod` on kind on 2026-11-05.

  `check` writes and reads the key through the API server's service proxy.
  `kubectl create --raw` exits 0 when podinfo answers the write with an
  error, and prints the answer, while the 202 of a write has no body. In
  the second CI run of #140 the read right after the Helmfile rollout found
  no key. Locally, with Valkey scaled to zero and back to one, podinfo
  answered five writes with 500 `cache set failed` and stored the sixth,
  11 seconds later. `check` therefore repeats write and read for up to a
  minute until the read returns the value. A wrong password keeps the write
  failing and fails the check.
  Between the two deploys it runs `helmfile destroy` and deletes the
  namespace. After the Kapitan deploy `helm list` must be empty. The
  Kapitan side has no order. podinfo starts while Valkey is down and
  connects later (`startCachePool` in podinfo 6.17.0), so it needs none.

  Not tested: `helmfile diff` and `helmfile apply`, which need the
  helm-diff plugin; helm-secrets with sops; vals backends other than
  `envsubst`; `dev` on a cluster.

  Related: EX-1, EX-4, EX-6, EX-12

  - Test: `examples` workflow, job `helmfile-vs-kapitan`; `manual:` with
    prod's podinfo replicas changed in `kapitan/inventory/targets/prod.yml`
    alone, `check` fails on the Deployment's `replicas`; `manual:` with
    `valkey-auth` changed after the deploy and podinfo restarted, all 30
    writes got 500 and podinfo logged `WRONGPASS`; `manual:` with
    podinfo set back to 6.16.0 and Valkey to 0.12.0 on both sides, Renovate
    44.194.0 (`--platform=local --dry-run=lookup`, 2026-11-05) proposed
    6.17.0 and 0.12.1 at their digests for all four pins on the branch
    `renovate/helmfile-vs-kapitan-charts`
  - Since: #140

## Timoni modules and bundles

`timoni-vs-kapitan/` backs the kadet-hub.org blog post that compares
Timoni with Kapitan. Both sides render the app of `same-app`: namespace
`shop`, apps `web` and `api`, environments dev and prod. The Kapitan side
is the inventory of `config-tools`.

The Timoni module `timoni/app` declares the values schema `#Config` and
one template per kind. The templates are typed with the Kubernetes 1.37
API schemas that `timoni mod vendor k8s -v 1.37` wrote to `cue.mod/gen`.
The bundle `timoni/shop.cue` declares the instances `web` and `api` and the
values both environments share, and `timoni/dev.cue` and `timoni/prod.cue`
add the values of one environment. The api's `web_url` is built in the
bundle from the web instance's namespace and Service port, as the
inventory builds it with interpolation.

The bundle names the module by registry URL and version,
`oci://localhost:5001/modules/app` at 1.0.0. `check` starts a registry
from the `registry` image on that port, pushes `timoni/app` with
`timoni mod push` and pins the bundle to the digest of that push through
a bundle file it writes. The digest is not committed: `timoni mod push`
annotates the artifact with the Git commit and its time, so the digest
changes with every commit.

- EX-22: `timoni-vs-kapitan/check` MUST fail unless Timoni and Kapitan
  render the same manifests for dev and prod.

  Both renderings are normalized as in `config-tools`: one document per
  object, sorted, keys sorted. Only the label `app.kubernetes.io/managed-by`
  is dropped, which the Kapitan generator alone sets. The module sets the
  Service port's `appProtocol` and the fields the generator writes out,
  such as the probe thresholds and `defaultMode: 420`.

  - Test: `examples` workflow, job `timoni-vs-kapitan`
  - Since: #142

- EX-22a: `timoni-vs-kapitan/check` MUST fail unless Timoni refuses the
  pinned bundle after a second push moved the tag 1.0.0, and builds the
  second push from the bundle without the pin.

  The second push sets `imagePullPolicy: Always` in the module. Timoni
  compares the digest the registry returns for the version with the
  pinned one and reports that they do not match. `check` reads the build
  of the unpinned bundle whole before it searches it, as EX-17 describes.

  - Test: `examples` workflow, job `timoni-vs-kapitan`
  - Since: #142; build read whole: #187

- EX-22b: `timoni-vs-kapitan/check` MUST fail unless Timoni rejects the
  prod bundle with `replica: 3` in place of `replicas: 3` for web, and
  Kapitan compiles the same change in its prod target to a Deployment
  `web` with `replicas: 1`.

  `#Config` is a CUE definition, and a definition is closed, so Timoni
  reports `replica: field not allowed`. Kapitan 0.36.3 and the kubernetes
  generator 1.14.0 ignore a key they do not know. The generator falls
  back to one replica and logs that `pdb_min_available` 2 then allows no
  eviction, a warning that the compile does not fail on.

  - Test: `examples` workflow, job `timoni-vs-kapitan`
  - Since: #142

Not tested: signing and verifying the module with cosign, `timoni bundle
apply` on a cluster, and runtime values in bundles.

## KCL modules

`kcl-vs-kapitan/` backs the kadet-hub.org blog post that compares KCL
with Kapitan, on the app and the Kapitan inventory of
`timoni-vs-kapitan`.

`kcl/app/app.k` declares the schema `App` and a function that renders an
app's objects with the schemas of the `k8s` module. `kcl/shop.k` declares
`web` and `api` with the values both environments share and prints their
objects as one YAML stream. `kcl run shop.k prod.k` merges the values of
`prod.k` into `web` and `api`. `kcl.mod` declares `k8s = "1.36"`, which
kcl pulls from `ghcr.io/kcl-lang/k8s` by that tag, and `kcl.mod.lock`
records its checksum. `check` sets `KCL_PKG_PATH` to a temporary
directory, so every run downloads the module.

- EX-23: `kcl-vs-kapitan/check` MUST fail unless KCL and Kapitan render
  the same manifests for dev and prod, normalized as in EX-22.

  - Test: `examples` workflow, job `kcl-vs-kapitan`
  - Since: #142

- EX-23a: `kcl-vs-kapitan/check` MUST fail unless KCL rejects
  `replica = 3` in place of `replicas = 3` for web in prod, and Kapitan
  compiles the same change as in EX-22b.

  A KCL schema is closed. kcl reports `Cannot add member 'replica' to
  schema 'App'` at the line in `prod.k` and suggests `replicas`.

  - Test: `examples` workflow, job `kcl-vs-kapitan`
  - Since: #142

- EX-23b: `kcl-vs-kapitan/check` MUST fail unless kcl, given a wrong
  `sum` for the `k8s` module in `kcl.mod.lock` and an empty module
  directory, downloads the module and renders the same prod manifests.

  The post states that the lock file records the checksum and that kcl
  0.13.3 does not compare it, and this check fails once that changes.
  kcl 0.13.3 builds on kpm 0.13.2, which checks a dependency's sum only
  behind the feature gate `SupportModCheck` (`KPM_FEATURE_GATES`), off by
  default.

  - Test: `examples` workflow, job `kcl-vs-kapitan`; `manual:` with
    `KPM_FEATURE_GATES=SupportModCheck=true` and a wrong sum, `kcl run`
    still rendered on 2026-11-05
  - Since: #142

Not tested: publishing the app as a KCL module with `kcl mod push`, and
KCL's other outputs than YAML.

## Open questions

- OQ-6: `chart-vs-kapitan/check kube-prometheus-stack` compares what both
  sides do, not their versions. A chart pull request that leaves an image
  tag or the CRDs of the Kapitan side behind passes CI. #122 and #182 moved
  the chart from 92.11.0 to 92.22.0 that way, and #195 brought the Kapitan
  side to 93.1.0. Should `check` also compare the image tags of both sides?

## Inventory

| Path | Content |
|---|---|
| `helm-mutate/` | One Kapitan project (targets `helm`, `podinfo`, `argocd`, `flux`), the podinfo chart pinned in `inventory/classes/podinfo.yml`, the mutations in `inventory/targets/podinfo.yml`, a Chainsaw test per tool; `check <kubectl\|argocd\|flux>` |
| `cert-manager-mutate/` | One Kapitan project (targets `helm`, `cert-manager`, `trust-manager`), the charts pinned in `inventory/classes/`, the mutations in the two targets, `internal-ca.yaml`, `bundle.yaml`, one Chainsaw test; `check` |
| `chart-vs-kapitan/` | One Kapitan project on the omegaconf backend, one target per chart, chart values in `values/`, CRDs and jsonnet libraries fetched by `check` into `kapitan/vendor/`; `check <chart>` (EX-13, EX-13a) |
| `chart-vs-kapitan/kapitan/components/kube-prometheus-stack.jsonnet`, `chart-vs-kapitan/kapitan/jsonnetfile.json`, `chart-vs-kapitan/kapitan/jsonnetfile.lock.json` | Rules and dashboards of kube-prometheus-stack and the pins of their sources (EX-13a) |
| `helmfile-vs-kapitan/` | `helmfile/` (releases, environments, values templates) and `kapitan/` (targets `dev`, `prod`, classes `common`, `podinfo`, `valkey`), both pinning podinfo and Valkey; `check` (EX-21) |
| `timoni-vs-kapitan/` | The Timoni module `timoni/app` with its vendored Kubernetes schemas, the bundle `timoni/shop.cue` with `dev.cue` and `prod.cue`, the Kapitan project of `config-tools`; `check` (EX-22 to EX-22b) |
| `kcl-vs-kapitan/` | The KCL module `kcl/` (`app/app.k`, `shop.k`, `dev.k`, `prod.k`, `kcl.mod`, `kcl.mod.lock`), the Kapitan project of `config-tools`; `check` (EX-23 to EX-23b) |
