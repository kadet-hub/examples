# Examples: Single sign-on

Status: Draft
Code: `sso-keycloak/`
Verified against: main @ 34709ad

Covers: Keycloak as the identity provider of Gitea, Open WebUI, Miniflux,
Mattermost and Synapse.

Rules from other files that apply: [checks.md](checks.md) EX-1 and EX-2a (when a script fails and when it runs), [checks.md](checks.md) EX-12 and EX-6 (deploy to kind, stop on a broken pod),
[supply-chain.md](supply-chain.md) EX-3 and EX-3a (pins), [supply-chain.md](supply-chain.md) EX-4 (verify generators before the compile),
[applications.md](applications.md) EX-17 (verify the recipes of the fetch inventory).

## Single sign-on with Keycloak

`sso-keycloak/` backs the kadet-hub.org blog post on single sign-on for
self-hosted apps. Keycloak is the identity provider of Gitea, Open WebUI,
Miniflux, Mattermost and Synapse. All six come from published recipes of
kadet-hub/recipes: `keycloak` with the operator recipe
`keycloak-operator`, `gitea`, `open-webui`, `miniflux`, `mattermost` and
`matrix-synapse`. The fetch inventory `fetch/targets/recipes.yml` pins
these seven and `cert-manager` and `cnpg`, the recipes the targets
include. `check` adds the recipes their index records list under
`includes`, `postgresql`, `valkey` and `ollama`, as EX-17 describes. The
operators `cert-manager`, `cnpg` and `keycloak-operator` get a target and a
namespace each, and so do Keycloak and the five apps. Renovate moves the
nine pinned recipes in one pull request, the group `sso-keycloak
recipes`. `keycloak-operator` runs only the Keycloak version of
`keycloak`. `keycloak`, `gitea`, `mattermost` and `matrix-synapse` share
`postgresql`, and `gitea` and `open-webui` share `valkey`, which one
project takes at one digest only.

The class `sso` holds what both ends of a login read. It sets the issuer,
and per app the client ID, the app's URL, the redirect URI, the client
secret as a ref with the base64 backend and the group the app admits. The
target `keycloak` renders a KeycloakRealmImport with the realm `home`, the
groups `git`, `chat` and `family`, the users `alice` and `bob` and one
confidential client per app, whose client ID and redirect URI come from the
class. The app targets read the same values: Gitea's `ROOT_URL` and the
client ID and secret of its login source, Open WebUI's and Miniflux's
redirect URI, client ID and secret, and Mattermost's and Synapse's URL,
client ID and secret, from which each builds its redirect URI. The client
secrets and the users'
passwords reach the realm as placeholders, which the import fills from the
Secrets `sso-clients` and `sso-users` of the target `keycloak`. Those
Secrets hold the same refs as the apps' Secrets. The target renders them
with the kubernetes generator that the app recipes pin into
`lib/kubernetes`, as `platform-baseline` uses the one of its
cert-manager recipe. It pins no generator itself, so the project has one
kubernetes generator version, the one of the recipes. The keycloak generator
1.1.0 logs a warning about plaintext credentials for every user and client
of the realm, although the values are placeholders.

Keycloak's operator creates a realm from a KeycloakRealmImport only when
the realm does not exist yet. It never updates it, as the operator's
[realm import guide](https://www.keycloak.org/operator/realm-import)
says. A change to the class after the first import reaches the compiled
realm import and the app, but not the running Keycloak. This is not
tested.

An app compares the issuer it was configured with to the `issuer` of
Keycloak's discovery document and to the `iss` claim of the ID token.
Keycloak's `hostname`, which the target sets to
`https://sso.example.test:8443`, makes every URL of the discovery document
name that host, whether the request came from a browser or from a pod. The
apps' pods therefore have to reach Keycloak by that name.

The Chainsaw test adds the rule `rewrite name exact sso.example.test
keycloak-service.keycloak.svc.cluster.local answer auto` to kind's
CoreDNS. It stands in for the split-horizon DNS or the hairpin through an
ingress that a real network uses. The issuer keeps the port 8443 of the
Service `keycloak-service`, because the port is part of the issuer and the
pods connect to the Service directly. The browser is Playwright's headless
Chromium, which `tests/login.py` drives on the machine that runs `check`.
It reaches Keycloak and each app through a port-forward on a free local
port. Chromium's `--host-resolver-rules` map the name and port of each
URL to that port and resolve no other name, so every request carries the
URL of the class, its `Host` header and TLS server name included. The
host names are under `.test`, which RFC 2606 reserves for testing.
Neither an `/etc/hosts` entry nor an ingress controller is needed.

Keycloak serves HTTPS on port 8443 with the certificate `keycloak-tls`,
which cert-manager issues with the CA Issuer `sso-ca`. `check` creates the
CA with openssl and writes certificate and key to the refs `sso/ca.crt`
and `sso/ca.key`, which the class and the target `keycloak` read. A
repository creates them once and commits the refs. Each app target renders
a Secret `sso-ca` with the certificate, mounts it at `/etc/sso` and sets
`SSL_CERT_FILE` to it. The apps themselves serve plain HTTP on their
Services, all but Synapse, which EX-32c explains. Chromium on Linux trusts the CAs in the NSS database of
`$HOME/.pki/nssdb`. `tests/login.py` adds the CA there with `certutil`,
in a temporary home directory, so Chromium verifies Keycloak's
certificate and name.

Each client secret is a ref with a `random` function in the class `sso`,
which the target `keycloak` and the app's target both read. `check` runs
the first compile, which creates these refs, one target at a time
(`--parallelism 1`). Kapitan 0.36.3 creates a ref file by opening it for
writing, and a parallel compile that reads the file in that moment finds
it empty and stops with `'NoneType' object has no attribute 'items'`.
2 of 40 parallel first compiles of this project on one machine with 24
CPUs failed that way. EX-31 describes the same race in `open-webui-rag`.

Gitea keeps its login sources in its database. `app.ini` has no setting
for them, and the admin page or the CLI creates them. The recipe `gitea`
1.0.1 leaves the chart's OAuth sources out. The target adds the init
container `configure-oauth` after the recipe's `configure-gitea`. It adds
the source `keycloak` with Gitea's CLI, or updates it when it exists, with
`--required-claim-name groups --required-claim-value git`. The CLI reads
Keycloak's discovery document, so the init container mounts the CA as
well. In the first local run without it, the init container failed with
`x509: certificate signed by unknown authority`. `[oauth2_client]` creates
a user on the first login, named after `preferred_username`. Gitea 28.3.0
accepts tokens only on its API (`buildAuthGroup` in
`routers/api/v1/api.go`), so `tests/login.py` reads the signed-in user
from the settings page.

Open WebUI 0.12.5 reads its OIDC settings from `OAUTH_*` and `OPENID_*`
variables. `ENABLE_OAUTH_ROLE_MANAGEMENT` with the claim `groups` and the
allowed role `chat` turns away a user whose groups do not include `chat`.
The first account Open WebUI creates becomes admin without that check
(`get_user_role` in `utils/oauth.py`), so `tests/login.py` signs `alice`
in first.
In the same function, a user without any group gets an account with the
default role `pending` instead of being turned away. Once a second account
exists, every login sets the role from the groups again, so the first
admin keeps admin only in a group that `OAUTH_ADMIN_ROLES` lists. Neither
is tested.

Miniflux 2.3.4 reads its OIDC settings from `OAUTH2_*` variables and has no
group restriction. It creates a user on the first login. Miniflux reads
Keycloak's discovery document on every login request (`getOAuth2Manager`
in `internal/ui/auth.go`) and logs an error when that fails. Gitea's init
container reads it before Gitea starts, so the apps start after the realm
import. Gitea exits while its database or Valkey refuses connections, and
Miniflux while its database does, so the Chainsaw test applies and waits
for those first. In a local run where Valkey's image took minutes to
pull, Gitea waited in `CrashLoopBackOff` and EX-6 stopped the check.

`check` creates the kind cluster and runs `tests/chainsaw-test.yaml`, which
deploys in five steps and waits after each for what the next one needs:
the CoreDNS rule, until CoreDNS has restarted; the namespaces of
`tests/namespaces.yaml` and the three operators, until their Deployments
are ready; Keycloak's PostgreSQL Cluster, until it is Ready, then
Keycloak, until it is Ready and the realm import is Done; the databases
and Valkey of Gitea, Open WebUI and Miniflux, then the apps, until every
Deployment and StatefulSet is ready; the PostgreSQL Clusters of
Mattermost and Synapse, until they are Ready, then both apps, until they
are ready and the Job `mattermost-admin` has completed. Once Chainsaw
passed, `check` runs `tests/login.py`.

Keycloak, its operator, Open WebUI and the PostgreSQL of Miniflux do not
meet the Pod Security level `restricted`. Their namespaces enforce
`baseline`, the namespaces of cert-manager, CloudNativePG, Mattermost and
Synapse `restricted`.

- EX-32: `sso-keycloak/check` MUST fail unless the recipes and generators
  pass the checks of EX-17 and, deployed to a new kind cluster:

  - `alice`, in the groups `git` and `chat`, signs in to Gitea with her
    password on Keycloak's login form, and to Open WebUI and Miniflux
    through Keycloak's session without the form, and each app's session
    names `alice`;
  - a wrong password gets Keycloak's form again with `Invalid username or
    password.`, and no app has a session;
  - `bob`, in the group `family` only, gets Gitea's `Sign-In Prohibited`
    page, is sent back to Open WebUI's `/auth` with an error, has a session
    in neither, and signs in to Miniflux;
  - Miniflux with `OAUTH2_OIDC_DISCOVERY_ENDPOINT` set to
    `https://keycloak-service.keycloak.svc:8443/realms/home` does not send
    the browser to Keycloak and logs that the issuer did not match the one
    Keycloak returned.

  The browser follows the authorization code flow with one browser
  context, and so one cookie jar, per user. The app's login URL redirects
  to Keycloak. Without a Keycloak session Keycloak answers with its login
  form, whose POST redirects to the app's redirect URI with a code. The
  app exchanges the code over its own connection to Keycloak, which is
  where the issuer has to match. With `alice`'s Keycloak session in the
  jar, Keycloak redirects back at once. That second and third login
  without a password is the single sign-on.

  The diagram shows the outcomes of a login at Gitea, Open WebUI and Miniflux.

  ```mermaid
  flowchart TD
    accTitle: Outcomes of a login through Keycloak
    accDescr: A browser without a Keycloak session gets the login form, a browser with one is redirected back at once. The app then exchanges the code and admits or refuses the user by group. The wrong issuer of Miniflux, which stops the login before Keycloak, and the first account of Open WebUI, which skips the group check, are left out.
    start["The app's login URL redirects to Keycloak"] --> session{"Keycloak session in the cookie jar?"}
    session -->|no| form["Keycloak's login form"]
    form --> password{"Password right?"}
    password -->|no| again["The form again with 'Invalid username or password.', no app session"]
    password -->|yes| code["Redirect to the app's redirect URI with a code"]
    session -->|"yes, single sign-on"| code
    code --> exchange["The app exchanges the code over its own connection to Keycloak"]
    exchange --> group{"Does the app admit the user's groups?"}
    group -->|"yes, or Miniflux without a group restriction"| signed["App session"]
    group -->|"Gitea, not in git"| prohibited["Sign-In Prohibited, no session"]
    group -->|"Open WebUI, not in chat"| auth["Back to /auth with an error, no session"]
  ```

  Not tested: logout, back-channel logout and token refresh, a second
  factor, more than one Keycloak instance, TLS between browser and apps,
  a real DNS or ingress in front of Keycloak, and changes to the realm
  after its import.

  Related: EX-4, EX-6, EX-12, EX-17

  - Test: `examples` workflow, job `sso-keycloak`: the deploy in
    `sso-keycloak/tests/chainsaw-test.yaml`, the logins in
    `sso-keycloak/tests/login.py`
  - Since: #156; Chainsaw and Playwright: #166; first compile one target
    at a time: #191

- EX-32a: `sso-keycloak/check` MUST fail unless changing Gitea's URL in a
  copy of the class `sso` changes the redirect URI of the client `gitea` in
  the compiled realm import and Gitea's `ROOT_URL`, and nothing else in the
  targets `keycloak` and `gitea`.

  Both compiles run without `--reveal` at the same refs, so no secret
  reaches the diff, which the post shows.

  - Test: `examples` workflow, job `sso-keycloak`
  - Since: #156

Mattermost 12.0.2 Team Edition has no OIDC login. GitLab is its only SSO
provider, as DEC-290 of the recipe `mattermost` in kadet-hub/recipes
notes. The GitLab login is an OAuth 2.0 authorization code flow against
three URLs of `GitLabSettings`. The target `mattermost` points them at
Keycloak's endpoints with `MM_GITLABSETTINGS_*` variables in the Secret
`mattermost-mattermost-team-edition-config`. Mattermost makes these calls
in `GetAuthorizationCode` and `AuthorizeOAuthUser` of
`server/channels/app/oauth.go` in v12.0.2:

| Step | Mattermost sends | Variable | Keycloak endpoint |
|---|---|---|---|
| 1 | the browser to the URL with `response_type=code`, `client_id`, `redirect_uri` `<SiteURL>/signup/gitlab/complete` and `state`, without `scope` | `MM_GITLABSETTINGS_AUTHENDPOINT` | `<issuer>/protocol/openid-connect/auth` |
| 2 | a form POST with `client_id`, `client_secret`, `code`, `grant_type=authorization_code` and `redirect_uri` | `MM_GITLABSETTINGS_TOKENENDPOINT` | `<issuer>/protocol/openid-connect/token` |
| 3 | a GET with the access token as `Bearer` | `MM_GITLABSETTINGS_USERAPIENDPOINT` | `<issuer>/protocol/openid-connect/userinfo` |

Mattermost decodes the answer of step 3 as a GitLab user with the fields
`id`, an integer, `username`, `login`, `email`, `name` and
`preferred_username` (`server/channels/app/oauthproviders/gitlab/gitlab.go`).
It refuses a user without `id` or `email`. The decimal `id` becomes the
account's auth data, by which Mattermost finds the account on every later
login. The realm provides the fields this way:

| Field | Keycloak claim | Source in the realm |
|---|---|---|
| `id` | `id`, JSON type long | user attribute `mattermost_id`, through a mapper `oidc-usermodel-attribute-mapper` on the client `mattermost` |
| `email` | `email` | client scope `email` |
| `name` | `name` | client scope `profile` |
| `preferred_username` | `preferred_username` | client scope `profile`, which Mattermost takes as user name with `MM_GITLABSETTINGS_USEPREFERREDUSERNAME` |

Keycloak's `sub` is a UUID string and does not decode as an integer,
hence the attribute. Each user needs a number of their own. Two users with
one number share one Mattermost account, because Mattermost compares the
auth data only (`IsSameUser`). The realm import gives `alice` 1 and `bob`
2. Keycloak 26.8.1's default user profile treats `mattermost_id` as an
unmanaged attribute. The import stores it and the mapper reads it, but in
a local run the admin API returned no attributes for `alice`, so the admin
console does not show it either. A realm that adds users after the import
has to declare the attribute in its user profile, which is not tested.

Keycloak's userinfo endpoint answers 403 with `error="insufficient_scope",
error_description="Missing openid scope"` when the access token's scopes
lack `openid` (`UserInfoEndpoint.java` of 26.8.1). Mattermost cannot ask
for it. With `openid` in `GitLabSettings.Scope` it uses its OpenID
provider instead of GitLab's (`getSSOProvider` in `oauth.go`), which Team
Edition does not have. The realm import therefore adds a client scope
named `openid` and makes it a default client scope of the client
`mattermost`, next to `basic`, `profile` and `email`. Keycloak writes the
names of a client's default scopes into the token, whose `scope` then
reads `openid email profile`. An import that lists `clientScopes` creates
Keycloak's own default client scopes only with the realm attribute
`CreateDefaultClientScopes: "true"` (`isCreateDefaultClientScopes` in
`RealmManager.java`). In a local run without the scope, Mattermost logged
`Error getting OAuth user` with the response 403. curl, making the three
calls with the client `mattermost`, got the header above.

Mattermost makes steps 2 and 3 with an HTTP client that refuses private
addresses unless `ServiceSettings.AllowedUntrustedInternalConnections`
lists the host (`MakeTransport` in
`server/public/shared/httpservice/httpservice.go`). Keycloak's Service has
a private address, so the target sets
`MM_SERVICESETTINGS_ALLOWEDUNTRUSTEDINTERNALCONNECTIONS` to
`sso.example.test`. Without it, step 2 failed in a local run with
`address forbidden, you may need to set
AllowedUntrustedInternalConnections`. Mattermost reads Keycloak's
endpoints over TLS with `SSL_CERT_FILE`, as the other apps do.

Team Edition's GitLab login has no group restriction. Every user of the
realm with a `mattermost_id` gets an account on the first login, `bob`
too. A user without the attribute has no claim `id`, which Mattermost
refuses. That is read from the code and not tested. Mattermost makes the
first account a system admin, also one from the GitLab login. The
recipe's Job `mattermost-admin` creates that account from the target's
`applications.mattermost.admin` as soon as Mattermost answers, and the
Chainsaw test waits until the Job has completed. `alice`, the first to
sign in through Keycloak, therefore gets the role `system_user` only.

- EX-32b: `sso-keycloak/check` MUST fail unless, deployed as in EX-32,
  `alice` signs in to Mattermost through its GitLab login and Keycloak's
  session, and the session names `alice` with the auth service `gitlab`,
  the auth data `1` and no role `system_admin`; a wrong password gets
  Keycloak's form again and no Mattermost session; and `bob` signs in to
  Mattermost.

  Not tested: a group restriction, which Team Edition does not have, a
  user without `mattermost_id`, and changing the attribute after the
  import.

  Related: EX-32

  - Test: `examples` workflow, job `sso-keycloak`: the deploy in
    `sso-keycloak/tests/chainsaw-test.yaml`, the logins in
    `sso-keycloak/tests/login.py`
  - Since: #173

Synapse 1.164.2 logs in through the provider of the recipe option `oidc`,
DEC-287 of the recipe `matrix-synapse`, with the issuer, client ID and
secret of the class. The recipe's provider checks no group. The target
replaces the file `oidc.yaml` of the ConfigMap `matrix-synapse` with the
same provider and `attribute_requirements` for `chat` in the claim
`groups`, which the client `matrix-synapse` gets from `sso.groups_mapper`
as Gitea's and Open WebUI's do. Synapse answers a user outside the group
with status 400 and its page `Authentication failed` with `You are not
allowed to log in here.`, and logs `SSO attribute groups did not match
required value 'chat'`.

Synapse sets the cookies `oidc_session` and `oidc_session_no_samesite`
with `Secure` when it sends the browser to Keycloak (`_SESSION_COOKIES` in
`synapse/handlers/oidc.py`). Chromium keeps a `Secure` cookie only from
an HTTPS origin. In a local run with `public_baseurl` on plain HTTP,
Chromium ended on Synapse's page `No session cookie found`, and Synapse
logged `Received OIDC callback, with no session cookie`. `check` does not
repeat that run. Synapse therefore serves its
client API with TLS on port 8443, and `public_baseurl` is
`https://matrix.example.test:8443/`. The target adds the file `tls.yaml`
to the ConfigMap. Synapse reads it after `federation.yaml`, so its
`listeners` replace the recipe's. They are the plain listener on 8008,
which the readiness probe and the Job `matrix-synapse-admin` use, and the
TLS listener on 8443. The CA of the class signs the certificate for
`matrix.example.test`. `check` creates it with openssl after the CA and
writes it to the refs `matrix-synapse/tls.crt` and
`matrix-synapse/tls.key`, which the target adds to the Secret
`matrix-synapse`. In a real network an ingress terminates TLS in front of
Synapse, and the target needs neither file nor refs.

A client starts the login at
`/_matrix/client/v3/login/sso/redirect/oidc?redirectUrl=<client URL>`.
After Keycloak, Synapse creates `@alice:example.test` from
`preferred_username` on the first login. It answers with its page
`Continue to your account`, which links to the client URL with a
`loginToken`. A client listed in `sso.client_whitelist` gets a redirect
instead, which the target does not set. The client trades the login token
once at `/_matrix/client/v3/login` with the type `m.login.token` for an
access token. Synapse keeps no browser session, so `tests/login.py` names
Synapse's user by such a login: it follows the link's token from the page,
trades it with `fetch` in the page, and calls
`/_matrix/client/v3/account/whoami` with the access token. Synapse reads
Keycloak's discovery document over TLS with `SSL_CERT_FILE`, as the other
apps do.

- EX-32c: `sso-keycloak/check` MUST fail unless, deployed as in EX-32 and
  reached over HTTPS, Synapse completes `alice`'s login through Keycloak's
  session with a login token, `/_matrix/client/v3/login` trades the token
  for an access token, and `/whoami` with it names `@alice:example.test`;
  a wrong password gets Keycloak's form again and no login token; and
  `bob`, in the group `family` only, gets Synapse's page with `You are not
  allowed to log in here.` and no login token.

  Not tested: a browser at Synapse over plain HTTP, which only the local
  run above tried, Element Web, federation and the renewal of Synapse's
  certificate.

  Related: EX-32

  - Test: `examples` workflow, job `sso-keycloak`: the deploy in
    `sso-keycloak/tests/chainsaw-test.yaml`, the logins in
    `sso-keycloak/tests/login.py`
  - Since: #173

## Inventory

| Path | Content |
|---|---|
| `sso-keycloak/` | One Kapitan project on the omegaconf backend (targets `cert-manager`, `cnpg`, `keycloak-operator`, `keycloak`, `gitea`, `open-webui`, `miniflux`, `mattermost`, `matrix-synapse`), the class `inventory/classes/sso.yml` that Keycloak and the apps read, the nine recipes pinned in the fetch inventory `fetch/targets/recipes.yml`, the Chainsaw test `tests/chainsaw-test.yaml` with `tests/namespaces.yaml`, the Playwright script `tests/login.py`; `check` (EX-32 to EX-32c) |
