# roint-network-node

**Reserved, no code yet.** This repository is for future network-side software around
[ROInt.network](https://roint.network). The first planned piece is an **independent verifier**:
a program anyone can run to re-check, without trusting the ROInt server, that

- each upload is in a batch whose Merkle root is anchored on the Peaq blockchain,
- each daily dataset file matches the hash anchored for that day,
- each reward root matches the uploads it pays for, and
- each upload carries a valid signature from its node's device key.

The [Python SDK](https://pypi.org/project/roint/) already does the first three one item at a time
(`roint.proofs`, `roint.rewards`); this repository will hold the tool that runs them over the whole
network.

## Not the sensor device

A **ROInt Node** is an ESP32 electronic nose. Its firmware is in
[roint-firmware](https://github.com/roint-network/roint-firmware) and its wiring in
[hardware-design-files](https://github.com/roint-network/hardware-design-files). Software built
here will get its own name, so that "node" always means the sensor device.

## Where things live

| What | Repository |
|---|---|
| Website, API and dashboards | [roint-user-dashboard](https://github.com/roint-network/roint-user-dashboard) |
| API specification | [roint-network-core](https://github.com/roint-network/roint-network-core) |
| Smart contracts | [roint-contracts](https://github.com/roint-network/roint-contracts) |
| SDKs | [roint-sdk](https://github.com/roint-network/roint-sdk) (npm), [roint-sdk-python](https://github.com/roint-network/roint-sdk-python) (PyPI) |
| Handbook | [docs](https://github.com/roint-network/docs) |

Ideas and contributions are welcome; see
[CONTRIBUTING.md](https://github.com/roint-network/.github/blob/main/CONTRIBUTING.md).

## Licence

Apache-2.0, see [LICENSE](LICENSE).
