# statusline

Two-line Powerline status line for the host CLI, built design-first with kit
(kitsunium/platform). Successor of kodflow/status-line, which stays frozen at
207dfe2 (D14): nothing is bridged, the parity oracle in `testdata/parity` is
the only link.

## The rule of the repository

`design/` is law on the structure (ADR 0010 of platform): components,
exported types and functions, use cases, ports, which component imports
which, the links each body makes, the wiring of each process role. Bodies
are free. `kit gen` (kitsunium/studio, formerly platform; the version is pinned outside the product's
files — `KIT_VERSION` in the CI, `kit pin vX.Y.Z` in this clone's git dir,
platform ADR 0012 §8 — and read by kit's own toolchain switch) writes
`gen_*.go` / `gen_*_test.go` (kit's ADR 0014) — never edit them — and, once, the skeleton of
each hand-written twin in `<name>.go` (a twin already declared elsewhere in
the package is left alone). `kit gen -check`
and `lourd kit check` must stay green; `closed: true` with no exceptions.

- Every implemented method or function carries a named property
  (`properties:` in the design, `property<Type><Method><Name>` in
  `properties_test.go` or `more_properties_test.go`, with rapid).
- Every scenario is a `given<UseCase><Scenario>` in
  `<usecase>_scenarios_test.go`; every sequence a `givenSequence<Name>`.
- Named non-struct types are values with `underlying:` (quota `Kind`,
  `Source`, `Level`; snapshot `MCPSource`, `Health`, `OS`, `MCPServers`).
- The build identity (`version`, `vendorKey`) is declared under
  `binaries[].build`: `-ldflags -X main.version=… -X main.vendorKey=…`; the
  adapters that need it take `build:version` in their `uses`.
- `statusline daemon status|stop` belong to the daemon role (the command
  word `daemon` selects it); they ask the instance's daemon through the
  contract.
- Adapters take only what the design's `uses` gives their constructor;
  configuration (instance paths, endpoints) is read in the body.
- Anything a component keeps to itself lives in unexported code or its
  `internal/` zone (the renderer: `render/powerline/internal/`).

## Layout

```
design/            product.yaml (binary, roles, contract, evidence),
                   status.yaml (quota, snapshot, ipc libraries),
                   render.yaml (client), collect.yaml (daemon)
cmd/statusline     gen_main.go + client/ and daemon/ wiring (generated, D22)
quota/ snapshot/ ipc/   libraries shared by both roles; ipc = the contract
render/            session, powerline, show (use cases + ports), cli,
                   daemonlink, systemclock
collect/           state, collector (use cases + ports), daemon (Listener:
                   entry + contract), gitcli, mcpconfig, transcripts,
                   sessions, taskstore, sysinfo, usageapi, credentials,
                   statuspage, statefile, sessioncache, releases, wallclock
testdata/parity    legacy goldens, scenarios, latency, harness (own module)
docs/adr           decisions the design's evidence points to
```

## Client and daemon

- Instance = (UID, CLAUDE_CONFIG_DIR or ~/.claude, executable path), under
  `$XDG_RUNTIME_DIR/statusline/`: the socket the framework names
  (`daemon-daemon-<key>.sock`, `app.SocketPathFor`), the SDK file lock in
  `locks/`, and `statusline-<key>/` (0700): `daemon.pid`, `heartbeat`,
  `cache/<key>.json`, `state/{network,update}.json`, `daemon.log` (256 KiB,
  one rotation). The socket path must fit a sun_path (108 bytes): under a
  longer runtime directory the daemon refuses to start (`MISCONFIGURED`).
- Release builds are static (`CGO_ENABLED=0 -trimpath`, `make build`; the
  CI's parity job refuses a dynamic binary): no dynamic loader at every
  start of the client.
- The client dials with a 250 ms budget; no daemon → renders the key's cache
  and starts `statusline daemon`; an older daemon is asked to stop and
  replaced; a newer one is never stopped; a mute one (no answer, heartbeat
  10 s stale) is killed and replaced.
- The daemon: snapshot served as is for 750 ms, else collected; key evicted
  after 60 s; stops when no key is left for 60 s, or after installing an
  update. Usage API at most once a minute, 429 Retry-After persisted,
  exponential back-off to 1 h; status page every 2 min, unknown past 15 min.
- `STATUSLINE_USAGE_URL` / `STATUSLINE_HEALTH_URL` point the daemon at other
  endpoints (the parity harness serves synthetic payloads through them).
- `STATUSLINE_NO_SELF_UPDATE` (or the legacy `STATUS_LINE_NO_SELF_UPDATE`)
  switches the self-update off. A release sets `-X main.version=` and
  `-X main.vendorKey=` (`make build VERSION=… VENDOR_KEY=…`); without a key
  nothing is installed; without a version (`dev`) nothing is even checked.

## Working here

- Pull requests go to `develop`, as drafts, and are marked ready once finished: that
  starts `quick.yml` (gofmt, vet, race tests, design). `main` moves only by a
  promotion, where `ci.yml` adds the six builds and the parity oracle; before one,
  `gh workflow run ci.yml --ref <branch>` runs them all
  ([kodflow/post-commit](https://github.com/kodflow/post-commit/blob/main/flow/README.md)).
- Every go build/test/vet through `~/.local/bin/lourd`.
- `make test` (race), `make design` (kit gen -check, kit check), `kit test`
  (tests per component),
  `make parity` (88 black-box goldens must pass), `make latency`.
- Run the parity check outside the heavy slice: the client's 250 ms dial
  budget does not survive `lourd`'s CPU quota and nice level on a loaded
  machine, and a few goldens then fail on timing alone.
- `testdata/parity/latency-ab.sh -a <before> -b <after>` compares two
  binaries' warm p50, alternating them round by round and writing the load
  average next to every measure; it starts no measure at a 1-minute load of
  3 or more.
- `kit harness install` writes the kit hooks into this clone's local
  settings and excludes them through `.git/info/exclude` (generated files
  refused to Write/Edit, a digest check on Stop, each hook on the kit the
  clone's pin names); nothing of it is committed — the CI is the
  authority (D7). Rerun it after `kit pin` and after bumping the CI's
  `KIT_VERSION`.
- `kit test` judges regressions against the base branch's last report (the
  `kit-test-report` artifact of the last `design.yml` run on main).
- Test data is synthetic only: the repository is public.
- Commits: conventional, author Kodflow, no AI attribution (post-commit gate).
