# AI-Fi AWS GPU Node

The cluster blueprint assigns GPU inference to an AWS node and sends its output to the strategy engine. This repository preserves the design notes for that role.

| Document | What it explains |
| --- | --- |
| [GPU node notes](backups/aws-gpu-node/README.md) | Proposed flow from market input through GPU processing to a strategy signal. |
| [Cluster reconstruction blueprint](RECONSTRUCTION.md) | How the AWS node fits into the historical eight-node topology. |
| [Original repository overview](docs/original-overview.md) | Earlier command-center diagram and operator notes that previously occupied this page. |

### Inspect the implementation inventory

The GPU notes name `QuantumReceptor.cjs` and `SentimentScraper.cjs`. A clone can check both paths alongside the node notes.

```sh
git ls-files -- backups/aws-gpu-node/README.md ':(glob)**/QuantumReceptor.cjs' ':(glob)**/SentimentScraper.cjs'
```

Only the node notes appear in this snapshot. Model weights, an inference entry point, deployment state and measurements would be needed to reproduce or benchmark the described service.
