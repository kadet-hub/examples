# Specs

The requirements of the examples, one file per topic.

| File | What is in it | Read it when |
|---|---|---|
| [checks.md](checks.md) | What each `check` proves, which jobs CI runs, the deploy to kind and its stop on a broken pod, the compile diff | you add an example or change a `check` or `examples.yml` |
| [supply-chain.md](supply-chain.md) | Pins, checksums, Renovate, advisories, verified generators, review request | you add or change a pin, an image, a lock or `renovate.json` |
| [delivery.md](delivery.md) | `argocd-vs-flux`, `argocd-cmp` | you work on Argo CD or Flux |
| [tool-comparisons.md](tool-comparisons.md) | `helm-mutate`, `cert-manager-mutate`, `chart-vs-kapitan`, `helmfile-vs-kapitan`, `timoni-vs-kapitan`, `kcl-vs-kapitan` | you compare Kapitan with a chart or another tool |
| [platform.md](platform.md) | `kubevirt-csi`, `platform-baseline`, `policy-checks`, `multi-env`, `talos-apps` | you work on cluster components or environments |
| [applications.md](applications.md) | `open-webui-searxng`, `immich-cnpg`, `pihole-powerdns`, `compose-kubernetes`, `matrix-federation`, `open-webui-rag`, and the recipe check EX-17 | you work on an app or use a published recipe |
| [secrets.md](secrets.md) | `secrets-end-to-end`, `openbao-refs` | you work on refs, External Secrets or OpenBao |
| [single-sign-on.md](single-sign-on.md) | `sso-keycloak` | you work on Keycloak or a login |

Every requirement is an `EX-n`, every open question an `OQ-n`, in all files.
An ID never changes and is defined once:

    grep -n '^- EX-17:' docs/specs/*.md

A new requirement changes the file of its topic only. It takes the next free
number over all files. A new example brings its section and its Inventory row
into the same file.

`examples.md` was split into these files. Plain `git blame` stops at the
split, this one does not:

    git blame -C --minimal docs/specs/<file>
