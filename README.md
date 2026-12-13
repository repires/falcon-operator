# Falcon Operator

Canary exporter for the split Falcon services. The pre-split application
was retired per issue #2 — see [docs/RETIREMENT.md](docs/RETIREMENT.md).

## What lives here

- `exporter/falcon_canary_exporter.py` — stdlib-only Prometheus exporter.
  Probes `FALCON_CANARY_TARGET` (default `http://falcon-trader:5000`),
  verifies TLS when the target is https, and exposes
  `falcon_sentinel_pass{name}`, `falcon_position_stale{symbol}`,
  `falcon_probe_up`, `falcon_probe_shape_ok` on port 9101.
- `quadlet/falcon-canary-exporter.container` — Quadlet unit that runs the
  exporter in a container. Install instructions are in its header comment.
- `tests/test_falcon_canary_exporter.py` — unit tests (stdlib `unittest`,
  no third-party dependencies).

## Run tests

```sh
python3 -m unittest discover -s tests -v
```

## History

The vendored pre-split app (`apps/falcon`, `deploy`, `inventory`,
`scripts`) was deleted in the `chore/retire-vendored-app` branch.
Last state is preserved in git history at commit `13745e8` and the
`vendored-falcon-final` tag; retrieve any file with
`git show vendored-falcon-final:<path>`.

Successor services live in `falcon-gateway`, `falcon-trader`, and
`falcon-core` (TradingAsBuddies org).
