# bsc-ptolemypq

Adds `--override.ptolemypq <unix time>` to geth, so a devnet can schedule the
PtolemyPQ fork from bnb-chain/bsc PR #3917 (the ML-DSA-44 and SLH-DSA-SHA2-128s
precompiles at `0x71` and `0x72`). It runs the public PQLane devnet:
https://pqlane.xyz.

The PR adds `ChainConfig.PtolemyPQTime` but no way to set it on a node that
runs a built-in chain config. node-deploy runs the built-in `RialtoChainConfig`
(via `--rialtohash`), which ignores the genesis file's config and has no Jenner
time of its own, so a hard-coded `PtolemyPQTime` would fall before Jenner after
the next reset. The flag mirrors `--override.ptolemy` in all seven places.

## Build

```bash
git clone https://github.com/bnb-chain/bsc.git && cd bsc
git fetch origin pull/3917/head:pr-3917 && git checkout pr-3917   # tested at 24f83b2
git apply ../0001-add-override-ptolemypq-flag.patch
GOTOOLCHAIN=local go build -trimpath -o build/bin/geth ./cmd/geth  # Go 1.25.5
build/bin/geth --help | grep override.ptolemypq
```

Start the node with `--override.ptolemypq` set strictly after
`--override.jenner`. The startup log prints `PtolemyPQTime: <N>` when it took.

## Licence

bsc is a go-ethereum fork: GPL-3.0 for `cmd/`, LGPL-3.0 for the libraries.
This patch is offered under the same terms.
