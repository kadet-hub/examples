# Examples: Applications

Status: Draft
Code: `open-webui-searxng/`, `immich-cnpg/`, `pihole-powerdns/`, `compose-kubernetes/`, `matrix-federation/`, `open-webui-rag/`
Verified against: main @ 34709ad

Covers: applications built from published recipes. EX-17, the check of the
recipes in a fetch inventory that other files refer to, is here.

Rules from other files that apply: [checks.md](checks.md) EX-1 and EX-2a (when a script fails and when it runs), [checks.md](checks.md) EX-12 and EX-6 (deploy to kind, stop on a broken pod),
[supply-chain.md](supply-chain.md) EX-3 and EX-3a (pins), [supply-chain.md](supply-chain.md) EX-4 (verify generators before the compile).

## Open WebUI and SearXNG

`open-webui-searxng/` backs the kadet-hub.org blog post on a self-hosted
chat assistant with web search, put together from published recipes of
kadet-hub/recipes. Open WebUI is the chat interface and API, Ollama runs
the model on the CPU and SearXNG is Open WebUI's web search.

The fetch inventory `fetch/targets/recipes.yml` pins `open-webui` and
`searxng` by version and digest, the recipes the targets include, as the
registry's `docs/consumers.md` asks since kadet-hub/registry#536. `check`
adds the recipes their index records list under `includes`, at the
versions and digests listed there, as the consumer workflow does.
`open-webui` includes `ollama` and `valkey`, `searxng` includes `valkey`,
both at the digest of valkey 1.0.2, so the two share one
`inventory/classes/recipes/valkey`. `check` does not compile the fetch
inventory. It verifies and pulls each recipe as "Verifying a recipe by
hand" in the registry's `docs/consumers.md` describes, and each generator
the recipes pin as in EX-4. The recipes are written for the omegaconf
backend, which `.kapitan` selects.

Each recipe gets a target and a namespace of its own, `searxng` and
`open-webui`, and each target runs the Valkey of its included recipe. The
target `searxng` adds `json` to `search.formats`: SearXNG's settings
template enables `html` only and answers `format=json`, which Open WebUI
asks for, with 403. The target `open-webui` sets `ENABLE_WEB_SEARCH`,
`WEB_SEARCH_ENGINE` and `SEARXNG_QUERY_URL`, the last to the Service
`searxng` in the namespace `searxng`. The secrets are refs with the base64
backend and a `random` function, which the first compile creates in a
temporary refs path and the second writes with `--reveal`. The images of
SearXNG, Open WebUI and Ollama run as root, so both namespaces enforce the
Pod Security level `baseline`.

- EX-17: `open-webui-searxng/check` MUST fail unless every recipe of the
  fetch inventory, and every recipe its record lists under `includes` at
  the version and digest listed there, is listed in the attested index at
  that version and digest, is not yanked and has a valid attestation, no
  recipe is wanted at two digests, the recipes come to four, every
  generator the recipes pin passes EX-4, and, deployed to a new kind cluster, Open WebUI's
  web search returns at least one result, the same search fails once
  SearXNG is scaled to zero, and `smollm:135m`, pulled into Ollama through
  Open WebUI, answers a chat completion through Open WebUI.

  `check` signs up the first account, which Open WebUI makes admin, and
  calls `/api/v1/retrieval/process/web/search` with the query
  `kubernetes`. Open WebUI sends the query to SearXNG with `format=json`,
  loads the pages of the results and embeds them with the model its image
  ships. With SearXNG scaled to zero the same call must return 400, and
  Open WebUI's log must show that it cannot connect to the host of
  `SEARXNG_QUERY_URL`. SearXNG is the only search engine Open WebUI is
  configured with, so the results of the first call come from SearXNG.
  `check` reads the log whole before it searches it. `grep -q` exits at
  the first match, and under `pipefail` a `kubectl logs` that still writes
  into the pipe then fails with SIGPIPE. The job failed at this step with
  the required 400, on `main` after #185 and on #181.

  searxng 1.0.1 has a readiness probe on `/healthz` (RCP-185 in
  kadet-hub/recipes), so the rollout of SearXNG ends once it answers.
  open-webui 1.0.0 has none, so its rollout ends before Open WebUI
  listens. `check` waits for Open WebUI's `/health` through the API server
  and starts the port-forward only then, because a port-forward ends at
  the first connection the pod refuses. That ended the first run of #132.
  kadet-hub/recipes#109 adds the probe to open-webui.

  The results, and the pages Open WebUI loads for them, come from outside
  the cluster, so this step can fail without a change to the repository.
  In the first green run of #132 on an ubuntu-24.04 runner, SearXNG got
  results from Brave and Google CSE and a CAPTCHA from DuckDuckGo. When
  every engine refuses the runner, Open WebUI 0.12.5 answers 404 with `No
  results found from web search` (`process_web_search` in
  `routers/retrieval.py`), and `check` fails and prints the engines that
  did not answer. A rerun starts on a new runner, which may get another
  address. `check` prints the engines that answered on success as well,
  so the job logs show how often that happens.

  - Test: `examples` workflow, job `open-webui-searxng`; `manual:` with
    searxng set back to 1.0.0 in the fetch inventory, Renovate 44.194.0
    (`--platform=local --dry-run=lookup`, 2026-11-05) with the org preset
    alone proposed 1.0.1 at its digest on the branch
    `renovate/open-webui-searxng-recipes`
  - Since: #132; includes from the index and searxng 1.0.1: #154; log
    read whole: #187

## Immich and CloudNativePG

`immich-cnpg/` backs the kadet-hub.org blog post on a self-hosted photo
library, put together from published recipes of kadet-hub/recipes.
Immich is the photo server with its web interface and API, and runs its
machine learning service on the CPU. PostgreSQL runs as a CloudNativePG
Cluster, and Valkey holds Immich's job queue.

The fetch inventory `fetch/targets/recipes.yml` pins `immich`,
`postgresql`, `valkey` and `cnpg` by version and digest. `immich`
includes `postgresql` and `valkey` at the digests pinned there.
`postgresql` requires the operator `cnpg`, which runs once per cluster
and gets a target of its own. `check` verifies and pulls the recipes and
generators as `open-webui-searxng/check` does.

The target `cnpg` deploys to the namespace `cnpg-system`, which enforces
the Pod Security level `restricted`. The target `immich` deploys to
`immich`, which enforces `baseline`, because Immich's server and machine
learning images run as root. `check` applies both server-side, because a
client-side apply stores the object in an annotation, which the API
server refuses for CRDs above 256 KiB, such as CloudNativePG's.
It applies the Cluster of `immich` first and waits until it is ready.
Immich's server exits while PostgreSQL refuses connections. In the first
local run it had restarted twice and waited in `CrashLoopBackOff` when
EX-6 stopped the check. The target sets one PostgreSQL instance, because
further instances on the one kind node would share its disk. The Valkey
password is a ref as in EX-17.

- EX-19: `immich-cnpg/check` MUST fail unless the recipes and generators
  pass the checks of EX-17 and, deployed to a new kind cluster with
  `cnpg` first, Immich sorts uploaded photos into its timeline by their
  EXIF dates and reverse-geocodes their GPS positions, a second user sees
  an album shared with them and no other photo, smart search finds a
  photo by its colour, a database backup in the library claim restores
  the photos' records, and photos, metadata and album survive deleting
  the server pod and the PostgreSQL pod.

  `check` generates four JPEGs with Pillow, each filled with one colour,
  with `DateTimeOriginal`, `OffsetTimeOriginal` and a GPS position in
  their EXIF data. It uploads them with the file dates set to the time of
  the upload, so the timeline can take their dates from the EXIF data
  only. The photo taken in New York at 23:30 on 31 December 2023, UTC-5,
  falls on 1 January in UTC and must land in the December bucket, because
  Immich buckets by local time. Each photo's position must match its
  EXIF data to 0.00001 degrees, and its country must be the expected one.

  Immich reverse-geocodes offline. On its first start the server imports
  the GeoNames places with 500 or more inhabitants that its image ships
  into PostgreSQL, and it looks up the nearest one with `earthdistance`,
  the extension of the option `earthdistance` of `postgresql`. `check`
  prints the city and does not compare it, because the nearest place is
  not always the expected one: in the first CI run of #137, on an
  ubuntu-24.04 runner, Times Square resolved to Weehawken, New Jersey,
  across the Hudson.

  The admin creates the second user, who gets 400 for the photo of the
  Eiffel Tower before the album `Paris 2024` with it is shared with them
  as viewer. Afterwards they must see the album, its two photos in its
  timeline bucket and the thumbnail of one, and still get 400 for the
  photo from New York.

  Smart search embeds each photo with the CLIP model `ViT-B-32__openai`
  and stores the vectors with pgvector, the extension of the option
  `pgvector`. Machine learning downloads the model from Hugging Face when
  the first photo needs it. `check` waits until a search finds all four
  photos, then requires the photo of each colour first for "a red photo"
  and the three other colours. In the first CI run of #137 the search
  found all four photos 16 seconds after their metadata, with 606 MB of
  CLIP model downloaded. Hugging Face is outside the cluster, so this
  step can fail without a change to the repository, as the web search of
  EX-17 can.

  `check` starts Immich's job `backup-database`, which writes a `pg_dump`
  of the database as its owner into `backups/` on the library claim.
  Immich runs the same job every night at 02:00 and keeps the last 14
  dumps. `check` copies the claim with `tar` through `kubectl exec`; the
  copy must hold every original byte for byte. It restores the dump with
  `psql` as the superuser into an empty database of the same Cluster,
  which must hold the four photos' checksums and the album's viewer. A
  CloudNativePG backup needs an object store or volume snapshots, and
  kind offers neither. It is not tested, and neither is a restore through
  Immich, which the README of the `immich` recipe expects to fail as the
  owner.

  After deleting the server pod, and again after deleting the PostgreSQL
  pod, `check` requires the four photos in the timeline, the country of
  one, the original of another byte for byte and the album as the second
  user sees it. With one instance, CloudNativePG creates the PostgreSQL
  pod again on the same claim. `kubectl delete` of that pod waits for the
  instance manager, which shuts PostgreSQL down smart first and waits up
  to `smartShutdownTimeout`, 180 seconds by default, for the clients to
  disconnect. Immich keeps its connections open, so the delete took 182
  seconds in the first CI run of #137.

  - Test: `examples` workflow, job `immich-cnpg`; `manual:` with cnpg set
    back to 1.0.1 in the fetch inventory, Renovate 44.194.0
    (`--platform=local --dry-run=lookup`, 2026-11-05) proposed 1.0.2 at
    its digest on the branch `renovate/immich-cnpg-recipes`
  - Since: #137

## Pi-hole and PowerDNS

`pihole-powerdns/` backs the kadet-hub.org blog post on DNS for a home or
office network, put together from published recipes of kadet-hub/recipes.
PowerDNS is authoritative for the home zone. external-dns writes a record
into that zone for every annotated Service. Pi-hole is the resolver the
clients ask. It forwards the home zone to PowerDNS and every other name to
its upstream.

The fetch inventory `fetch/targets/recipes.yml` pins `pihole`,
`external-dns-powerdns` and `powerdns` by version and digest.
`external-dns-powerdns` 1.0.0 includes `powerdns` 1.0.0, so the fetch
inventory pins powerdns 1.0.0, not the later 1.0.1. A Renovate pull request
that moves powerdns to 1.0.1 alone fails `check` until an
external-dns-powerdns version that includes 1.0.1 is listed. `check`
verifies and pulls the recipes and the generator they pin as in EX-17.

The target `dns` renders PowerDNS and external-dns into the namespace
`dns`, at the Pod Security level `restricted`. The target `pihole` renders
Pi-hole into `pihole`, at `baseline`, because Pi-hole's image starts as
root. The class `home` sets the zone `home.example` once for both targets.

The target `pihole` wires Pi-hole through `components.pihole.env`.
`FTLCONF_misc_dnsmasq_lines` adds
`server=/home.example/powerdns.dns.svc.cluster.local` to the dnsmasq
configuration. FTL's dnsmasq resolves a server name with `getaddrinfo` when
it reads its configuration (`parse_server` in `src/dnsmasq/option.c` of FTL
v6.8). `check` therefore deploys `dns` before `pihole`, and Pi-hole needs a
restart when the Service `powerdns` is recreated with a new cluster IP.
Pi-hole's conditional forwarding, `dns.revServers`, writes the same
`server=` line, but it also requires the CIDR of a reverse zone, which
PowerDNS does not serve here. `FTLCONF_dns_upstreams` points Pi-hole at
the cluster's DNS, as the pihole recipe's test target does. The Service
`pihole` carries the annotation
`external-dns.kubernetes.io/hostname: pihole.home.example`, so external-dns
writes the Service's cluster IP into the zone.

- EX-20: `pihole-powerdns/check` MUST fail unless the recipes of the fetch
  inventory and every generator pass the checks of EX-17 and EX-4, and,
  deployed to a new kind cluster, a client pod that asks Pi-hole gets the
  cluster IP of the Service `pihole` for `pihole.home.example` over UDP
  and TCP, NXDOMAIN with the SOA of `home.example` for a name the zone
  lacks, and `0.0.0.0` over UDP and TCP for `ads.example` once it is
  denied through Pi-hole's API.

  The client is a pod of Pi-hole's image, which brings `dig` and `curl`.
  `check` first waits until PowerDNS itself answers `pihole.home.example`
  with the Service's cluster IP. external-dns syncs every 10 seconds.
  The SOA's contact is `hostmaster.home.example`, which PowerDNS derives
  from the zone name. Neither the cluster's DNS nor the root servers
  answer with that SOA, so the NXDOMAIN comes from PowerDNS through
  Pi-hole. The SOA's primary name server is
  `a.misconfigured.dns.server.invalid`, PowerDNS's `default-soa-content`,
  because the powerdns recipe 1.0.0 sets none, and `check` does not test
  it. `ads.example` lies under the reserved TLD
  `.example`. `check` requires NXDOMAIN for it before the deny entry, so
  the `0.0.0.0` afterwards comes from the entry and not from the blocklist
  that Pi-hole downloads at its first start.

  Not tested: an Ingress as the source of a record, because
  external-dns-powerdns 1.0.0 reads Services only (`--source=service`) and
  its ClusterRole grants no access to Ingresses. A LoadBalancer Service
  for Pi-hole, which clients on a LAN need and kind does not provide. The
  downloaded blocklist, and Pi-hole as the DHCP server.

  - Test: `examples` workflow, job `pihole-powerdns`
  - Since: #138

## Docker Compose and Kubernetes

`compose-kubernetes/` backs the kadet-hub.org blog post that runs one app
on Kubernetes and on a plain Docker host from one Kapitan inventory. The
app is Miniflux with its PostgreSQL database, from the recipe `miniflux`
1.0.0, pinned in the fetch inventory `fetch/targets/recipes.yml`. The
recipe was migrated from Miniflux's Compose file
`contrib/docker-compose/basic.yml` and defines the components `miniflux`
and `miniflux-db` for the kubernetes generator. `check` verifies and pulls
the recipe and the generator it pins as `argocd-cmp/check` does.

The class `miniflux` holds what both targets share. It includes the
recipe's classes `miniflux` and `db`, with image, environment, health
check and volume. It sets `applications.miniflux`, with both passwords as
refs with the base64 backend and a `random` function. The target
`cluster` adds the recipe's `init.yml`, which compiles with the kubernetes
generator, and the Namespace `miniflux` at the Pod Security level
`baseline`, because postgres starts as root. It also adds a readiness
probe on Miniflux's `/healthcheck`, which the recipe 1.0.0 lacks. Without
it the rollout ended before Miniflux listened, and the port-forward of the
first CI run of #147 ended at the refused connection, as in EX-17. The
target `compose` adds the compile entry of `components/compose` and, under
`compose.services`, what only a Docker host needs: the published port,
the start order and the restart policy. It leaves out `init.yml`, whose compile entry would run the
kubernetes generator as well. The class `miniflux` therefore also sets the
database user and name and the admin's username, which `init.yml` sets to
the same values.

kadet-hub's `docker` generator 1.0.2 renders Dockerfiles, not Compose
files, and ships no inventory schema. `components/compose` is a kadet
component in the folder. It maps the component keys the recipe uses:
`image`, `env` with plain values or a `secretKeyRef` to the component's
own Secret, `secrets` with `string_data`, a readiness probe of type
`command`, and `volume_mounts` of `volume_claims` as named volumes. It
drops `application`, `type`, `ports`, `service` and `volume_claims`, and
fails the compile on any other key. The target's `compose.services` is
merged over the result. A `secretKeyRef` becomes a plain value in
`environment`, because Compose has no reference from a variable to a
secret. Compose services reach each other by service name on the
container port, so the Service port 80 of `miniflux` has no counterpart.

- EX-30: `compose-kubernetes/check` MUST fail unless the recipe and the
  generator pass the checks of EX-17 and EX-4, and Miniflux answers
  `/healthcheck` with `OK`, reports the recipe's image tag as its version,
  and stores and lists a category through its API as the admin the recipe
  creates, both after `kubectl apply` of the target `cluster` to a new
  kind cluster and after `docker compose up` of the target `compose` on
  the runner.

  `check` applies the database of `cluster` first and waits for its
  rollout, in place of Compose's `depends_on`. Miniflux exits while
  PostgreSQL refuses connections. With all objects applied at once, a local
  run stopped on EX-6 while Miniflux waited in `CrashLoopBackOff`.

  The admin's password comes from the ref, so the login shows that both
  runtimes got the revealed value. A category is a row in PostgreSQL, so
  storing and listing one shows that Miniflux reached its database.
  `docker compose up --wait` returns once postgres reports healthy and
  Miniflux runs. `check` compiles `compose` without `--reveal` and pipes
  the output through `kapitan refs --reveal` into `docker compose -f -`,
  so no file on the host holds the passwords. The job installs docker
  compose v5.7.0 as a CLI plugin, pinned by version and sha256 as a
  release asset (EX-3), in place of the runner's own.

  Related: EX-1, EX-6, EX-12

  - Test: `examples` workflow, job `compose-kubernetes`
  - Since: #147

- EX-30a: `compose-kubernetes/check` MUST fail unless setting
  `components.miniflux.image` in a copy of the class `miniflux` changes
  the image line of `compiled/cluster/manifests/miniflux/miniflux-deploy.yml`
  and of `compiled/compose/compose.yml`, and nothing else.

  The copy sets the recipe's image with the next patch version and no
  digest. It is compiled, not pulled. Both compiles run without
  `--reveal`, so the diff, which the post shows, holds ref tags.

  - Test: `examples` workflow, job `compose-kubernetes`; `manual:` with
    the image also set under `compose.services.miniflux` of the target
    `compose`, `check` failed because only the Deployment changed
  - Since: #147

- EX-30b: `compose-kubernetes/check` MUST fail unless the target `compose`
  fails to compile once the class `miniflux` sets `security_profile` on
  the component `miniflux`.

  `security_profile` fills a pod's Pod Security fields. Compose has fields
  for some of them, such as `user`, `cap_drop` and `security_opt`. Nothing
  on a Docker host refuses a container by level, as the Namespace's label
  does. A key that only one runtime has a use for belongs in that
  runtime's target.

  - Test: `examples` workflow, job `compose-kubernetes`; `manual:` with
    `security_profile` added to the keys `components/compose` drops,
    `check` failed on EX-30b
  - Since: #147

Not tested: a NetworkPolicy, which the recipe does not render, and its
Compose counterpart, a network on which every service reaches every port
of the others. Liveness, startup and HTTP, TCP or gRPC probes, which
`components/compose` refuses. The size of the volume claim, which a volume
of Docker's `local` driver does not have. Data that survives a restart,
and the restart policies of both runtimes.

## Matrix federation

`matrix-federation/` proves in CI that two homeservers with the option
`federation` of the recipe `matrix-synapse` federate. The recipe's own
`check` in kadet-hub/recipes deploys one target, which keeps federation off
to test the default, so the recipe proves the option there by hand only
(RCP-362 in kadet-hub/recipes). The page is the recipe's page on
kadet-hub.org. The fetch inventory `fetch/targets/recipes.yml` pins
`matrix-synapse` and `cnpg`. `check` adds `postgresql`, which
`matrix-synapse` includes, at the version and digest of its index record,
as EX-17 describes. Renovate moves the two pinned recipes in one pull
request, the group `matrix-federation recipes`, because both pin the
kubernetes generator, which the project holds in `lib/` at one digest only.

The targets `synapse-a` and `synapse-b` render Synapse with the option
for the server names `a.example.test` and `b.example.test`, each in a
namespace of its own, and the target `cnpg` renders the operator. The class
`federated` holds what both servers share and derives the server name and
the paths of the refs from `federated.name`. The registration secrets and
the admins' passwords are refs with the base64 backend that get random
values in the first compile.

Synapse's federation client always speaks TLS. It reads
`https://<server name>/.well-known/matrix/server`, which the option serves
and which sends other servers to port 443 of the name. Each target
therefore runs an nginx, the component `matrix-tls`, that terminates TLS
on port 443 with a certificate for its server name and forwards to the
Service `matrix-synapse` on port 8008, where a real deployment has its
ingress. `check` creates a CA and the two certificates with openssl and
writes them to the refs `federated/ca.crt`, `federated/a.crt`,
`federated/a.key`, `federated/b.crt` and `federated/b.key`, as
`sso-keycloak` does with its CA. The class adds a file `kind.yaml` to
Synapse's ConfigMap with `federation_custom_ca_list`, the CA from the
Secret `matrix-synapse`, and `ip_range_whitelist: [10.96.0.0/12]`, kind's
range of Service addresses. Synapse drops every address of a private range
in its default `ip_range_blacklist` when it resolves another server, and
both proxies have such an address. The Chainsaw test adds a rule per server
name to kind's CoreDNS that rewrites the name to its proxy's Service, as
`sso-keycloak` does for Keycloak.

`check` creates the kind cluster and runs `tests/chainsaw-test.yaml`: the
CoreDNS rules, until CoreDNS has restarted; the namespaces of
`tests/namespaces.yaml`, all at the Pod Security level `restricted`, and
the operator, until its Deployment is ready; then per server the
PostgreSQL Cluster, until it is Ready, and the rest of the target, until
Synapse and the proxy are ready and the Job `matrix-synapse-admin` is
complete. Synapse exits while its database refuses connections, so the
Cluster comes first. `tests/federate.sh` then talks to each Synapse through
a port-forward to its Service.

- EX-33: `matrix-federation/check` MUST fail unless the recipes and
  generators pass the checks of EX-17 and, deployed to a new kind cluster,
  the admin of `a.example.test` joins a public room of `b.example.test` by
  its alias `#fed:b.example.test` and reads the message that the admin of
  `b.example.test` sent before, and the admin of `b.example.test` reads the
  reply.

  The join makes `a.example.test` look up the alias through the federation
  API of `b.example.test` and fetch the room from there over TLS. The reply
  reaches `b.example.test` through the federation sender of
  `a.example.test`. Each admin reads through the client API of their own
  server. Whether `a.example.test` got the keys of `b.example.test` from
  that server or through `matrix.org`, Synapse's default trusted key
  server, is not checked.

  The diagram shows the join, with the two failing variants of EX-33a.

  ```mermaid
  sequenceDiagram
    accTitle: A join across two federated homeservers
    accDescr: The admin of a.example.test joins a room of b.example.test through both Synapse servers and the TLS proxy of b.example.test. Without the whitelist the join ends with 502, without the option federation on b.example.test with 404. The lookups of the server name and of keys are left out.
    participant A as Admin of a.example.test
    participant SA as Synapse of a
    participant P as TLS proxy of b
    participant SB as Synapse of b
    participant B as Admin of b.example.test
    B->>SB: send a message to the public room
    A->>SA: join the room by its alias
    alt a without ip_range_whitelist (EX-33a)
      SA-->>A: 502
    else b without the option federation (EX-33a)
      SA->>P: look up the alias over TLS
      P->>SB: forward to port 8008
      SB-->>P: 404
      P-->>SA: 404
      SA-->>A: 404
    else both set (EX-33)
      SA->>P: look up the alias and fetch the room over TLS
      P->>SB: forward to port 8008
      SB-->>P: the room
      P-->>SA: the room
      A->>SA: read the message, send a reply
      SA->>P: federation sender
      P->>SB: forward to port 8008
      B->>SB: read the reply
    end
  ```

  Related: EX-4, EX-6, EX-12, EX-17

  - Test: `examples` workflow, job `matrix-federation`: the deploy in
    `matrix-federation/tests/chainsaw-test.yaml`, the federation in
    `matrix-federation/tests/federate.sh`
  - Since: #172

- EX-33a: `matrix-federation/check` MUST fail unless joining a new alias
  of `b.example.test` from `a.example.test` gets 404 while `b.example.test`
  runs without the option `federation`, and 502 while `a.example.test` runs
  without `ip_range_whitelist`.

  `check` compiles each variant from a copy of the inventory with one
  change, the class `recipes.matrix-synapse.federation` left out of the
  target `synapse-b` or the lines of `ip_range_whitelist` left out of the
  class `federated`, and requires that change in the ConfigMap
  `matrix-synapse`. `tests/federate.sh` applies the variant's ConfigMap,
  replaces the pod of Synapse and joins. Without the option the listener
  serves no federation API, and Synapse on `a.example.test` passes the 404
  of the alias lookup on. Without `ip_range_whitelist` it finds no address
  for `b.example.test` and answers 502. The ConfigMap of `synapse-b` with
  the option is applied again before the second variant.

  Not tested: a public DNS name, a certificate of a public CA, delegation
  to another host, port 8448, more than two servers, and federation with
  servers outside the cluster.

  - Test: `examples` workflow, job `matrix-federation`
  - Since: #172

## Retrieval with Open WebUI, Qdrant and LiteLLM

`open-webui-rag/` backs the kadet-hub.org blog post on
retrieval-augmented generation (RAG) from published recipes of
kadet-hub/recipes. Open WebUI is the chat interface and API and keeps the
knowledge bases. Qdrant stores the embedded chunks of their documents.
LiteLLM serves one OpenAI-compatible API for chat and embeddings in front of
Ollama, which runs both models on the CPU.

The fetch inventory `fetch/targets/recipes.yml` pins `ollama`, `litellm`,
`qdrant` and `open-webui`. `check` adds the recipes their index records
list under `includes`, `valkey` and `ollama` of `open-webui` and
`postgresql` of `litellm`, as EX-17 describes. The target `ollama`
includes `recipes.ollama`, so `ollama` is pinned as well, at the digest
that `open-webui` includes. Renovate moves the four pinned recipes in one
pull request, the group `open-webui-rag recipes`. `postgresql` and the
generator `cloudnative-pg` it pins are verified and pulled but not
compiled. Without the option `postgresql` LiteLLM routes requests with the
master key only, which is all Open WebUI sends.

Each of the four recipes gets a target and a namespace of its own. The
class `rag` holds what the targets share: the URLs of the Services
`ollama`, `litellm` and `qdrant`, the two Ollama models, and LiteLLM's
master key and Qdrant's API key as refs with the base64 backend and a
`random` function. LiteLLM routes the model name `chat` to
`ollama_chat/qwen2.5:0.5b` and `embedding` to `ollama/nomic-embed-text:v1.5`.
Open WebUI reaches LiteLLM through the recipe's option `openai`, with the
master key as the endpoint's key. Open WebUI 0.12.5 takes the URL and key
for embeddings from `RAG_OPENAI_API_BASE_URL` and `RAG_OPENAI_API_KEY`.
Without them it uses `https://api.openai.com/v1`, with an empty key unless
`OPENAI_API_BASE_URL` is that URL (`backend/open_webui/config.py`). The
target sets both, with `RAG_EMBEDDING_ENGINE=openai`,
`RAG_EMBEDDING_MODEL=embedding`, `VECTOR_DB=qdrant`, `QDRANT_URI` and
`QDRANT_API_KEY`. The Qdrant key is an extra key `qdrant-api-key` of the
recipe's Secret `open-webui`. Qdrant passes the Pod Security level
`restricted`. Ollama, LiteLLM and Open WebUI run as root in their images,
so their namespaces enforce `baseline`.

The first compile runs one target at a time (`--parallelism 1`). Three
targets read the refs of the class `rag`, and Kapitan 0.36.3 writes a new
ref file with `open(..., "w")` while another process may already read it.
A local run of `check` with a parallel first compile stopped with
`'NoneType' object has no attribute 'items'` in `refs/base64.py`, the
result of reading an empty ref file. The second compile only reads refs and
runs in parallel.

`check` creates the kind cluster and runs `tests/chainsaw-test.yaml`, which
applies the namespaces of `tests/namespaces.yaml` and the four targets in
one step, until Ollama, Qdrant, LiteLLM, Valkey and Open WebUI are ready.
`tests/rag.sh` then pulls both models into Ollama with `ollama pull`,
signs up the first account, which Open WebUI makes admin, and talks to
Open WebUI, Qdrant and LiteLLM through port-forwards to their Services.
It uploads `tests/document.md` with `process_in_background=false`, creates
a knowledge base and adds the file to it.

- EX-31: `open-webui-rag/check` MUST fail unless the recipes and
  generators pass the checks of EX-17 and, deployed to a new kind cluster,
  Qdrant holds a point of the knowledge base whose text contains the door
  code `4417-KESTREL` of `tests/document.md` and whose vector has a cosine
  similarity above 0.999 to LiteLLM's embedding of that text, and Open
  WebUI's answer to the question about the door code, asked with the
  knowledge base attached, contains the code.

  Open WebUI 0.12.5 keeps all knowledge bases in the Qdrant collection
  `open-webui_knowledge`, with the knowledge base's id as `tenant_id`
  (`ENABLE_QDRANT_MULTITENANCY_MODE`, on by default). `tests/rag.sh` reads
  the points of that tenant with their vectors through Qdrant's scroll API
  and sends the text of the point with the code to LiteLLM's
  `/v1/embeddings` as the model `embedding`. A matching vector shows that
  Open WebUI embedded the chunk through LiteLLM with the model in Ollama.
  The model Open WebUI ships, `sentence-transformers/all-MiniLM-L6-v2`,
  has 384 dimensions, `nomic-embed-text:v1.5` 768.

  `tests/rag.sh` asks through `/api/chat/completions` with the model
  `chat`, `temperature: 0` and the knowledge base as a file of the type
  `collection`. Open WebUI then searches the knowledge base in Qdrant with
  the embedding of the question and adds the chunks it finds to the prompt.

  The diagram shows how the document gets into Qdrant and how a question is answered with it and without Qdrant.

  ```mermaid
  sequenceDiagram
    accTitle: Retrieval through Open WebUI, LiteLLM, Ollama and Qdrant
    accDescr: Open WebUI embeds the document and the question through LiteLLM, searches Qdrant and asks the chat model. When Qdrant is scaled to zero it asks without context. The answers of Ollama to LiteLLM the check of the vector in Qdrant and the question without a knowledge base are left out.
    participant T as tests/rag.sh
    participant W as Open WebUI
    participant L as LiteLLM
    participant O as Ollama
    participant Q as Qdrant
    T->>W: add tests/document.md to a knowledge base
    W->>L: embed the chunks, model embedding
    L->>O: nomic-embed-text
    L-->>W: vectors
    W->>Q: store the chunks with their vectors
    T->>W: question with the knowledge base
    W->>L: embed the question, model embedding
    L->>O: nomic-embed-text
    L-->>W: vector
    W->>Q: search the knowledge base
    alt Qdrant runs (EX-31)
      Q-->>W: chunks, added to the prompt
    else Qdrant scaled to zero (EX-31a)
      W->>W: log the failed query, go on without context
    end
    W->>L: prompt, model chat
    L->>O: qwen2.5
    L-->>W: answer
    W-->>T: answer, with the door code only if Qdrant runs
  ```

  Related: EX-4, EX-6, EX-12, EX-17

  - Test: `examples` workflow, job `open-webui-rag`: the deploy in
    `open-webui-rag/tests/chainsaw-test.yaml`, the knowledge base and the
    question in `open-webui-rag/tests/rag.sh`
  - Since: #185

- EX-31a: `open-webui-rag/check` MUST fail unless the same question gets an
  answer without the door code when it is asked without the knowledge
  base, and when it is asked with the knowledge base while Qdrant is scaled
  to zero, and Open WebUI logs then that the query of the knowledge base
  failed.

  The code exists only in `tests/document.md`, so the model cannot answer
  with it unless Open WebUI puts the document into the prompt. With Qdrant
  scaled to zero, Open WebUI logs `query_collection: 1 collection(s) had
  failing queries: <id of the knowledge base>` and sends the question
  without context. The code in the answer of EX-31 therefore came from the
  search in Qdrant.

  Not tested: a GPU, documents other than Markdown, many documents or
  users, hybrid search and reranking, access control on knowledge bases,
  LiteLLM's virtual keys, and the web interface, which `tests/rag.sh` does
  not open.

  - Test: `examples` workflow, job `open-webui-rag`
  - Since: #185

## Inventory

| Path | Content |
|---|---|
| `open-webui-searxng/` | One Kapitan project (targets `open-webui`, `searxng`) on the omegaconf backend, `open-webui` and `searxng` pinned in the fetch inventory `fetch/targets/recipes.yml`, the recipes they include taken from the index; `check` (EX-17) |
| `immich-cnpg/` | One Kapitan project (targets `cnpg`, `immich`) on the omegaconf backend, the four recipes pinned in the fetch inventory `fetch/targets/recipes.yml`; `check` (EX-19) |
| `pihole-powerdns/` | One Kapitan project (targets `dns`, `pihole`) on the omegaconf backend, the zone in `inventory/classes/home.yml`, the three recipes pinned in the fetch inventory `fetch/targets/recipes.yml`; `check` (EX-20) |
| `compose-kubernetes/` | One Kapitan project on the omegaconf backend (targets `cluster`, `compose`), the shared class `inventory/classes/miniflux.yml`, the recipe pinned in the fetch inventory `fetch/targets/recipes.yml`, the kadet component `components/compose` that writes `compose.yml`; `check` (EX-30 to EX-30b) |
| `matrix-federation/` | One Kapitan project on the omegaconf backend (targets `cnpg`, `synapse-a`, `synapse-b`), the class `inventory/classes/federated.yml` with the TLS proxy and Synapse's settings for kind, the two recipes pinned in the fetch inventory `fetch/targets/recipes.yml`, the Chainsaw test `tests/chainsaw-test.yaml` with `tests/namespaces.yaml`, the federation script `tests/federate.sh`; `check` (EX-33, EX-33a) |
| `open-webui-rag/` | One Kapitan project on the omegaconf backend (targets `ollama`, `litellm`, `qdrant`, `open-webui`), the class `inventory/classes/rag.yml` that the targets share, the four recipes pinned in the fetch inventory `fetch/targets/recipes.yml`, the Chainsaw test `tests/chainsaw-test.yaml` with `tests/namespaces.yaml`, the script `tests/rag.sh` with `tests/document.md`; `check` (EX-31, EX-31a) |
