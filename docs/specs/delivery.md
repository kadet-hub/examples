# Examples: Argo CD and Flux

Status: Draft
Code: `argocd-vs-flux/`, `argocd-cmp/`
Verified against: main @ 34709ad

Covers: the comparison of Argo CD and Flux, and Argo CD compiling a Kapitan
project in a config management plugin.

Rules from other files that apply: [checks.md](checks.md) EX-1 and EX-2a (when a script fails and when it runs), [checks.md](checks.md) EX-12 and EX-6 (deploy to kind, stop on a broken pod),
[supply-chain.md](supply-chain.md) EX-3 and EX-3a (pins), [supply-chain.md](supply-chain.md) EX-4 (verify generators before the compile),
[applications.md](applications.md) EX-17 (verify the recipes of the fetch inventory).

## Argo CD and Flux

`argocd-vs-flux/` backs the kadet-hub.org guide that compares the two
delivery tools. The guide states what each one needs installed, how long the
same app takes to come up and what each does when someone changes a
deployed object by hand. One Kapitan project renders the app with the
kubernetes generator, an Argo CD Application with the argocd generator and a
GitRepository plus Kustomization with the flux generator; `check <tool>`
runs one tool per kind cluster, so the two never manage the same objects.

Both tools read the compiled app from a Gitea in the cluster, not from
GitHub. The commit they deploy has to exist before the check runs, and a
commit of this repository reaches GitHub only after the push, so a local
run or a pull request could not deploy its own change. `check` pushes
`compiled/web` as one commit to `main` of that server and expects both tools
to report exactly that commit. The Gitea image is pinned by digest in
`argocd-vs-flux/git-server.yaml`.

- EX-7: CI MUST, for Argo CD and for Flux, install the tool from its pinned
  release manifest into a new kind cluster, apply the tool's compiled
  target and fail unless, within the time limit, the Application is
  `Synced` and `Healthy` (Flux: the Kustomization is `Ready`) at the pushed
  commit and the app's Deployment has all replicas available.

  The generators are verified and fetched as in EX-4. Broken pods stop the
  check and a timed-out install wait prints its namespace as in EX-6, for
  the Git server and the tool as for an operator.

  `check` applies Argo CD's manifest in two steps: the objects labelled
  `app.kubernetes.io/name=argocd-redis` first, the whole manifest once the
  Secret `argocd-redis` exists. The redis pod's init container
  `secret-init` creates that Secret; Argo CD's server, repo server and
  application controller cannot start without it. Applied in one step,
  every Argo CD pod pulls the Argo CD image at once, `secret-init` waits
  behind the others, and the three wait with `CreateContainerConfigError`,
  which EX-6 counts as broken. That stopped a healthy install in the first
  attempt of the `examples` run on main after #35, and in both local runs
  with `secret-init` delayed by 20 and 60 seconds. Exempting that wait
  from the watcher was tried and is not enough: the server then starts
  late, and dex exits with `server.secretkey is missing` until it runs,
  which the watcher counts as broken as well. A `secret-init` that fails
  or cannot pull its image still makes the redis pod broken. The install
  seconds the guide quotes count from the first step.

  `check` replaces the redis image of Argo CD's manifest, `public.ecr.aws/docker/library/redis`,
  with `REDIS_IMAGE`, the same tag on `mirror.gcr.io/library/redis` pinned
  by digest (for 8.10.1-alpine, the tag of Argo CD v3.6.1, identical on
  ECR Public, Docker Hub and the mirror, checked 2026-11-07), and fails
  when the manifest names another
  tag: ECR Public answered anonymous pulls from GitHub runners with "429 Too Many Requests" in three of four runs, and the
  manifest pulls redis with `imagePullPolicy: Always`, so a pull before the
  install would not help. The Argo CD Application syncs automatically with
  `prune` and `selfHeal`; the Flux objects keep the flux generator's
  defaults plus `prune: true`. `check` prints the numbers the guide quotes:
  the CRDs in the release manifest, the tool's pods and images, the seconds
  from applying the manifest until its Deployments are available, the
  seconds from creating the Application or Kustomization until the app's
  Deployment is available, and the memory working set of the tool's pods
  after the check, read from the kubelet summary API.

  - Test: `examples` workflow, job `argocd-vs-flux` per tool; the install
    order by hand, with `secret-init` delayed by 60 seconds (passes) or
    exiting non-zero (stops the check on the redis pod)
  - Since: #14, #16; redis first: #37

- EX-8: The check MUST scale the app's Deployment to one replica with
  `kubectl scale` and fail unless Argo CD restores two replicas within a
  minute on its own, and unless Flux keeps one replica for 30 seconds and
  restores two within a minute of a requested reconciliation.

  Argo CD watches the objects it deployed and, with `selfHeal`, syncs back
  on a difference. Flux's kustomize-controller applies the source again on
  its interval, 60 minutes for this Kustomization, or when the
  `reconcile.fluxcd.io/requestedAt` annotation changes, which is what
  `flux reconcile kustomization` sets. The 30 seconds show that Flux does
  not react to the change in between, not that it never would.

  - Test: `argocd-vs-flux/tests/<tool>/chainsaw-test.yaml`, second step
  - Since: #14

## Argo CD config management plugin

`argocd-cmp/` backs the kadet-hub.org blog post for teams that will not add
a compile step to CI and want Argo CD to compile the Kapitan project. A
config management plugin runs `kapitan compile` in a sidecar of Argo CD's
repo server, and the Application names the plugin and the target. The
project uses the recipe `blackbox-exporter`, which includes no other
recipe, pinned in the fetch inventory `fetch/targets/recipes.yml`.

The Application creates the namespace with the Pod Security level
`restricted`. The recipe 1.0.0 sets no seccomp profile, which that level
requires, so the target adds `RuntimeDefault` to the container's
`security_context`.

`check` installs Argo CD from its release manifest at the commit of its
tag, in the two steps of EX-7 and with the redis image of EX-7. It then
applies the ConfigMap of `kapitan-plugin.yaml` and patches the Deployment
`argocd-repo-server` with `repo-server-patch.yaml`. The argocd generator
renders Applications, ApplicationSets and AppProjects, and its README
leaves the installation to the `helm` input, so it cannot add the sidecar.
The sidecar runs Kapitan's image, pinned as `tag@sha256:digest`, as user
999 with Argo CD's `argocd-cmp-server` as its command, as Argo CD's
documentation requires. The plugin has no `discover` section, so it
renders only Applications that name it. The Application passes the target
in its plugin env `TARGET`, which the plugin reads as `ARGOCD_ENV_TARGET`.

The plugin compiles without `--fetch` (EX-4). `check` verifies and pulls
the recipe and the kubernetes generator it pins as `pihole-powerdns/check`
does and pushes them with `.kapitan`, `fetch/` and `inventory/` to the
Gitea of EX-7. A sidecar could not fetch the recipe with `kapitan compile
--fetch` alone in any case, because Kapitan 0.36.3 reads the inventory,
which includes the recipe, before it fetches (kapicorp/kapitan#1638).
`generate` prints every `.yml` and `.yaml` file under `compiled/<target>`
and fails when there is none. Argo CD's documentation warns that a plugin
that prints nothing makes an Application with `prune` delete its
resources.

The diagram shows how a commit reaches the cluster through the plugin.

```mermaid
sequenceDiagram
  accTitle: Argo CD compiles the Kapitan project in the sidecar
  accDescr: The check pushes the project with the verified recipe and generator to the Git server. Argo CD hands the target to the plugin in the sidecar, which compiles it or fails when there is no YAML file. The token and egress tests of EX-24 are left out.
  participant C as check
  participant G as Git server
  participant A as Argo CD
  participant S as Sidecar with the plugin
  C->>C: verify and pull the recipe and the generator (EX-17, EX-4)
  C->>G: push .kapitan, fetch/, inventory/, recipe and generator
  C->>A: apply the Application with plugin and TARGET
  A->>G: read the pushed commit
  A->>S: generate with ARGOCD_ENV_TARGET
  S->>S: kapitan compile without --fetch
  alt no YAML file under the compiled target
    S-->>A: generate fails
  else
    S-->>A: every .yml and .yaml file
    A->>A: sync, one replica
  end
  C->>G: push a commit with two replicas
  C->>A: set the annotation refresh: normal
  Note over A,S: The same steps run at the new commit
```

- EX-24: `argocd-cmp/check` MUST fail unless the recipe and the generator
  pass the checks of EX-17 and EX-4, and, in a new kind cluster with Argo
  CD and the sidecar:

  - the sidecar has no service account token, opens a TCP connection to
    ghcr.io on port 443, and cannot open it once `repo-server-egress.yaml`
    applies;
  - Argo CD reports the Application `blackbox-exporter` with source type
    `Plugin`, `Synced` at the pushed commit and `Healthy`, and the
    exporter's Deployment has one replica, available;
  - after a commit that sets `replicas` to 2 in the target, and a refresh,
    the same holds at the new commit with two replicas.

  The post says what the sidecar can reach, and these steps check it.
  Argo CD's manifest sets `automountServiceAccountToken: false` on the
  repo server's pod, so no container in it can call the API server with
  the pod's identity. Its NetworkPolicies restrict ingress only, so the
  sidecar reaches the internet until a policy restricts egress.
  `repo-server-egress.yaml` allows DNS, Argo CD's Redis and the Git server,
  and both commits render under it, which shows that the plugin needs no
  other network. The connection test runs the sidecar's Python. `check`
  waits up to a minute for the policy to take effect and fails when it
  does not, so a CNI that ignores NetworkPolicy fails the check. kindnet,
  the CNI that kind v0.33.0 installs, enforces it.

  After the second push `check` sets the annotation
  `argocd.argoproj.io/refresh: normal`, which is what Argo CD's webhook
  handler sets on a push event (`RefreshApp` in `util/argo/argo.go`).
  Without a webhook Argo CD polls the repository every
  `timeout.reconciliation`, 120 seconds by default, plus up to 60 seconds
  of jitter.

  Refs are not tested. The recipe renders no Secret, and the plugin passes
  no `--reveal`. The repository's `.kapitan` can still set `reveal` and
  `fetch` for every compile (`from_dot_kapitan` in Kapitan 0.36.3's
  `cli.py`), so the plugin's command line does not keep a compile from
  revealing refs or fetching. What keeps refs closed is that the sidecar
  holds no key for them.

  Related: EX-6, EX-7, EX-12

  - Test: `examples` workflow, job `argocd-cmp`; `manual:` without the
    seccomp profile in the target, the first local run timed out waiting
    for the Application to become `Healthy`, while PodSecurity rejected
    every pod of the exporter's ReplicaSet
  - Since: #144

## Inventory

| Path | Content |
|---|---|
| `argocd-vs-flux/` | One Kapitan project (targets `web`, `argocd`, `flux`), the Gitea manifest and a Chainsaw test per tool; `check <argocd\|flux>` |
| `argocd-cmp/` | One Kapitan project (target `blackbox-exporter`) on the omegaconf backend, the recipe pinned in the fetch inventory `fetch/targets/recipes.yml`, the plugin's ConfigMap `kapitan-plugin.yaml`, the sidecar in `repo-server-patch.yaml`, the egress policy `repo-server-egress.yaml`, `application.yaml`, `git-server.yaml`; `check` (EX-24) |
