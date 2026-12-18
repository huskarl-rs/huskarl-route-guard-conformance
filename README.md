# huskarl-route-guard-conformance

This suite compares [huskarl-route-guard](https://github.com/huskarl-rs/huskarl-route-guard)
with real web servers and proxy chains. The pinned server dependencies belong to
Docker test fixtures. They are separate from the library's dependencies.

## Run locally

Check out both repositories side by side under their repository names. Cargo
uses the working tree at `../huskarl-route-guard`, including local changes.
Run these commands from this repository with Rust 1.92 or newer, Python 3 and mise.

```sh
mise run test                         # harness and runner tests without Docker
mise run test-downstream express      # requires a local Docker daemon
mise run test-downstream              # all deployment profiles
mise run test-downstream-search       # add randomized search
```

See the [runner guide](tests/downstream/README.md) for reproduction instructions
and report formats. The library maintains the
[deployment recommendations](https://github.com/huskarl-rs/huskarl-route-guard/blob/main/docs/reference/deployments.md).

This repository runs baselines on its pushes to main and pull requests, plus
a nightly search. Both workflows check out the library's `main` branch.
To test a proposed library change locally, check out that revision in the
adjacent library directory and run `mise run test-downstream` here.

When reporting a mismatch, record both revisions and the search seed
and budget. Add a minimal Rust regression to the library when possible.
