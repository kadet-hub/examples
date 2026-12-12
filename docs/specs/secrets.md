# Examples: Secrets

Status: Draft
Code: `secrets-end-to-end/`, `openbao-refs/`
Verified against: main @ 34709ad

Covers: Kapitan refs next to External Secrets, and refs kept in OpenBao.

Rules from other files that apply: [checks.md](checks.md) EX-1 and EX-2a (when a script fails and when it runs), [checks.md](checks.md) EX-12 and EX-6 (deploy to kind, stop on a broken pod),
[supply-chain.md](supply-chain.md) EX-3 and EX-3a (pins), [supply-chain.md](supply-chain.md) EX-4 (verify generators before the compile),
[applications.md](applications.md) EX-17 (verify the recipes of the fetch inventory).

## Kapitan refs and External Secrets

`secrets-end-to-end/` backs the kadet-hub.org blog post on which secrets of
an app belong in Kapitan refs and which in External Secrets. Vaultwarden,
from the recipe `vaultwarden`, takes its admin token from Vault through an
ExternalSecret. External Secrets logs in to Vault with an AppRole, and the
AppRole's secret ID is the one secret the inventory carries, as a gpg ref.

The secret ID is a bootstrap secret. External Secrets needs it before it
can read anything from Vault, so it cannot come from Vault through
External Secrets. The admin token is a runtime secret. Whoever runs Vault
changes it, and the change reaches the cluster without a commit or a
compile.

The target `vaultwarden` renders the Secret `vault-approle` with the ref
`?{gpg:vaultwarden/vault-secret-id}` through the kubernetes generator, and
the SecretStore `vault` and the ExternalSecret `vaultwarden` through the
external-secrets generator. The recipe renders a Secret `vaultwarden` with
`ADMIN_TOKEN` from the parameter `applications.vaultwarden.admin_token`.
The target drops that file with the `remove` input, and the ExternalSecret
writes a Secret of the same name with the same key, which the StatefulSet
reads unchanged. The recipe still requires the parameter, so the target
sets a placeholder.

The generators render custom resources only. `check` installs External
Secrets from its release manifest `external-secrets.yaml`, pinned by
version and sha256, as `platform-baseline/check` does. `vault-server.yaml`
stands in for a Vault outside the cluster. It runs Vault's dev server,
which keeps everything in memory, with the root token from a Secret that
`check` creates with a random value, and `-dev-no-store-token`, so the
server writes no token file. Its Service is a ClusterIP Service, and
`check` runs the vault CLI in the server's container with `kubectl exec`.
No Vault address leaves the cluster, and the Vault environment of the
machine that runs `check` plays no part. Vault is licensed BUSL-1.1.

`check` sets up Vault as its admin would. The dev server mounts KV version
2 at `secret/`. The admin token goes to `secret/vaultwarden`, a policy
reads only that path, and the AppRole `vaultwarden` gets the policy and the
role ID `vaultwarden`, which the SecretStore names. Vault issues the secret
ID. `check` writes it with `kapitan refs --write
gpg:vaultwarden/vault-secret-id -t vaultwarden`, which encrypts it for the
recipient the target lists under `kapitan.secrets.gpg.recipients`. The key
is created by `check` in a keyring of its own and exists for one run, so
the ref goes to a temporary refs path. A repository commits `refs/`.

The diagram shows the way of both secrets: the secret ID through the gpg ref, the admin token from Vault.

```mermaid
sequenceDiagram
  accTitle: Bootstrap secret and runtime secret
  accDescr: The secret ID of the AppRole reaches the cluster as a revealed gpg ref. External Secrets uses it to read the admin token from Vault into the Secret that Vaultwarden reads at its start, also after a rotation. The negative cases of EX-26 without a key are left out.
  participant C as check
  participant V as Vault
  participant E as External Secrets
  participant S as Secret vaultwarden
  participant W as Vaultwarden
  C->>V: admin token, policy and AppRole
  V-->>C: secret ID
  C->>C: write the secret ID as a gpg ref, compile without --reveal
  C->>E: apply the revealed Secret vault-approle, SecretStore and ExternalSecret
  E->>V: log in with the role ID and the secret ID
  V-->>E: admin token
  E->>S: write ADMIN_TOKEN
  C->>W: apply the whole target once the Secret exists
  S-->>W: ADMIN_TOKEN when the container starts
  C->>V: write a new admin token
  E->>V: read the token again
  E->>S: write the new ADMIN_TOKEN within 60 seconds
  Note over W: accepts only the old token until the restart
  C->>W: kubectl rollout restart
  S-->>W: new ADMIN_TOKEN when the container starts
```

- EX-26: `secrets-end-to-end/check` MUST fail unless the recipe and the
  generators pass the checks of EX-17 and EX-4, and:

  - `kapitan compile` without `--reveal` and with an empty gpg keyring
    succeeds, and its output holds the ref's tag in the Secret
    `vault-approle`, neither the secret ID nor its base64 encoding, and no
    Secret `vaultwarden`;
  - `kapitan refs --reveal` of the Secret `vault-approle` fails with the
    empty keyring;
  - deployed to a new kind cluster with that Secret revealed by the run's
    key, External Secrets reports the SecretStore and the ExternalSecret
    ready and writes the admin token from Vault into the Secret
    `vaultwarden`, and Vaultwarden's admin page accepts that token;
  - after a new token is written to Vault, the Secret holds it within 60
    seconds, the running Vaultwarden still accepts the old token and
    refuses the new one, and after `kubectl rollout restart` it accepts
    the new token and refuses the old one.

  The compile shows for the gpg backend what kapicorp/kapitan#1646 adds
  to Kapitan's documentation. Without `--reveal`, Kapitan reads existing
  ref files and writes their tags, so the compile needs no key. Writing
  the ref needed the recipient's public key, and the reveal needs the
  private key. The other backends are not tested here. #1646 names what
  creating a ref needs for them: a Vault token, or cloud KMS credentials.

  Vaultwarden reads `ADMIN_TOKEN` from its environment, which the kubelet
  sets from the Secret when it starts the container. A changed Secret
  reaches Vaultwarden with the next start only. `check` asserts that the
  old token works until the restart, because the post shows it. Settings
  saved on the admin page go to `config.json` and take precedence over the
  environment, as the recipe's README says. `check` saves none.

  `check` applies the revealed Secret `vault-approle`, the SecretStore and
  the ExternalSecret first and the whole target once the Secret
  `vaultwarden` exists, so that Vaultwarden's pod does not wait for it
  with `CreateContainerConfigError` (EX-6).
  `kapitan refs --reveal` writes the revealed manifests to a pipe into
  `kubectl apply`, not to a file.

  Vaultwarden answers the fourth admin login from one address within 300
  seconds with 429, its defaults `ADMIN_RATELIMIT_MAX_BURST` 3 and
  `ADMIN_RATELIMIT_SECONDS` 300. The counter is kept in memory and starts
  over with the pod. `check` therefore logs in three times before the
  restart and twice after it, and a wrong token is tested as the new token
  before the restart and the old one after it. The first local run logged
  in a fourth time and got 429.

  The token is stored as plain text. Vaultwarden also accepts an Argon2id
  PHC string, which the recipe's README recommends. Not tested: the PHC
  string, Vault's Kubernetes auth method, which needs no secret in the
  inventory, rotating the secret ID, a reveal in Argo CD, ref backends
  other than gpg, and a Vault outside the cluster behind TLS.

  Related: EX-4, EX-6, EX-12, EX-17

  - Test: `examples` workflow, job `secrets-end-to-end`; `manual:` with
    `refresh_interval: 1h` in the target, a local run on 2026-11-05 timed
    out waiting for the new token in the Secret `vaultwarden`
  - Since: #146

## Kapitan refs in OpenBao

`openbao-refs/` backs the kadet-hub.org blog post on moving Kapitan refs
from gpg to `vaultkv` refs in OpenBao. A gpg ref can be revealed only
where a private key of one of its recipients is. A `vaultkv` ref file
names a path and a key in a KV version 2 engine, and every consumer that
reveals it logs in to OpenBao with a credential of its own.

The target `openbao` runs OpenBao's dev server, which keeps everything in
memory, behind a ClusterIP Service. It stands in for an OpenBao that
another team runs. `check` creates the Secret `openbao-root` with a random
root token and runs the `bao` CLI inside the container with `kubectl
exec`, as OpenBao's admin. Kapitan on the runner reaches OpenBao through
`kubectl port-forward`. The ServiceAccount `openbao` is bound to
`system:auth-delegator`, so OpenBao can send a token that a pod logs in
with to the API server's TokenReview.

The target `app` renders the Secret `app` with the refs `app/db-password`
and `app/api-key`. Both live in OpenBao's `secret/app`, one key each. Its
`kapitan.secrets.vaultkv` block sets `auth: token` and `addr: null`.
Kapitan 0.36.3 copies the block into every ref file it writes, values from
`VAULT_ADDR` and the other `VAULT_*` variables included, and on reveal
takes the settings from the ref file. Its vault client logs in with
`token`, `userpass`, `ldap`, `approle` or `github`
(`kapitan/refs/vault_resources.py`). Kubernetes auth is not among them,
and the auth type in the file would hold for every consumer. So every
consumer logs in on its own and passes the token in `VAULT_TOKEN`. The
runner reaches OpenBao at the port-forward's address and the Job at the
Service's name. With `addr: null` the ref files carry no address and
each consumer's `VAULT_ADDR` applies, because hvac falls back to it. The
model's default `skip_verify: true` stays in the files, which is
harmless over the plain HTTP used here.

`check` writes two gpg refs with a key made for the run, the state of a
repository before the move. Each ref is revealed with that key and piped
into `kapitan refs --write vaultkv:...`, with a token of the policy
`app-write`, which writes the value to OpenBao and the `vaultkv` ref file
over the gpg one. The key and its keyring are then deleted. CI is the
runner with a token of the AppRole `ci`. The Job `reveal` of the target
`deployer` runs `docker.io/kapicorp/kapitan` as the ServiceAccount
`deployer`, logs in with its mounted token through Kubernetes auth and
reveals the Secret. It prints a sha256 of what it revealed instead of
applying it, so its log holds no value. The ConfigMap `checkout`, which
`check` creates from the compiled Secret and the two ref files, stands in
for a checkout of the repository.

Kapitan checks a token with `auth/token/lookup-self` before it reads
anything (hvac's `is_authenticated`). OpenBao's `default` policy grants
that path. A token without it is refused by Kapitan before any read, with
an error that names the token as invalid or expired.

The diagram shows a reveal, from the consumer's login to the values or one of the three refusals.

```mermaid
sequenceDiagram
  accTitle: Reveal of a vaultkv ref
  accDescr: A consumer logs in to OpenBao, passes the token to Kapitan, and Kapitan checks the token before it reads the values. The move from gpg to vaultkv refs, the address kept in a ref file and the changed value of EX-35a are left out.
  participant C as Consumer, runner or Job
  participant K as Kapitan
  participant O as OpenBao
  participant A as API server
  C->>O: log in with an AppRole or a ServiceAccount token
  opt ServiceAccount token
    O->>A: TokenReview
  end
  break ServiceAccount other (EX-35a)
    O-->>C: 403
  end
  O-->>C: token
  C->>K: refs --reveal with VAULT_TOKEN and VAULT_ADDR
  K->>O: auth/token/lookup-self
  alt token without the default policy (EX-35a)
    O-->>K: refused
    K-->>C: Vault Authentication Error
  else default policy alone (EX-35a)
    K->>O: read secret/app
    O-->>K: refused
    K-->>C: Permission Denied
  else default and read policy (EX-35)
    K->>O: read secret/app
    O-->>K: values
    K-->>C: revealed Secret
  end
```

- EX-35: `openbao-refs/check` MUST fail unless the generator passes the
  checks of EX-4 and, with OpenBao in a new kind cluster:

  - after the move, `secret/app` holds both keys and every ref file of the
    target is a `vaultkv` ref, and the run's gpg keyring is gone;
  - with an empty gpg keyring and without a token or address, `kapitan
    compile` succeeds and the Secret `app` holds both refs' tags and
    neither value nor its base64 encoding;
  - a token of the AppRole `ci` reveals the Secret, and the Secret applied
    from it holds the values that the gpg refs had;
  - the Job `reveal` completes, finds no gpg secret key and prints the
    sha256 of the same revealed manifest.

  Related: EX-4, EX-6, EX-12

  - Test: `examples` workflow, job `openbao-refs`
  - Since: #271

- EX-35a: `openbao-refs/check` MUST fail unless:

  - a reveal with a token of OpenBao's `default` policy alone fails with
    Kapitan's `Permission Denied`;
  - a reveal with a token of the AppRole `ci-strict`, which has the read
    policy and `token_no_default_policy=true`, fails with `Vault
    Authentication Error`;
  - a Kubernetes auth login on the role `deployer` with a token of the
    ServiceAccount `other` gets 403;
  - a ref written without a target holds the runner's `VAULT_ADDR` in its
    file and reveals with `VAULT_ADDR` set to an address where nothing
    listens;
  - after `bao kv patch` changes a value in OpenBao, a new compile leaves
    `compiled/app` unchanged and the reveal holds the new value.

  The last two are the settings and the change that a `vaultkv` ref does
  not show in Git. A rotated value reaches the cluster with the next
  reveal and deploy, and no diff of `compiled/` announces it.

  Not tested: TLS to OpenBao and the settings it needs in the ref files,
  JWT auth from a CI provider's OIDC token, the `vaulttransit` backend,
  audit devices, revoking a secret ID or token, OpenBao's storage and
  backups, and a reveal inside Argo CD.

  - Test: `examples` workflow, job `openbao-refs`
  - Since: #271

## Inventory

| Path | Content |
|---|---|
| `secrets-end-to-end/` | One Kapitan project (target `vaultwarden`) on the omegaconf backend, the recipe pinned in the fetch inventory `fetch/targets/recipes.yml`, the gpg recipient, the Secret with the ref, the SecretStore and the ExternalSecret in the target, the Vault dev server `vault-server.yaml`; `check` (EX-26) |
| `openbao-refs/` | One Kapitan project on the omegaconf backend (targets `openbao`, `app`, `deployer`) with the kubernetes generator pinned in `inventory/classes/generators.yml`, the `vaultkv` settings and refs in `inventory/targets/app.yml`, the Job `reveal` in `inventory/targets/deployer.yml`; `check` (EX-35, EX-35a) |
