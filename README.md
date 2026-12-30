# PQStamp migration inventory

List selected cryptography dependencies and algorithm declarations in a Node.js workspace. The Action uses the runner's Node 24 runtime and writes counts and a report to the job summary. It never installs the target's dependencies or runs its scripts.

## Quick start

Create `.github/workflows/pqstamp.yml`. The example uses read-only access and keeps checkout credentials out of the local Git config.

```yaml
name: PQStamp inventory
on:
  workflow_dispatch:
  pull_request:
permissions:
  contents: read
jobs:
  inventory:
    runs-on: ubuntu-latest
    timeout-minutes: 5
    steps:
      - uses: actions/checkout@d23441a48e516b6c34aea4fa41551a30e30af803
        with:
          persist-credentials: false
      - uses: umairinam76/pqstamp-action@v0.2.0
        id: inventory
        with:
          directory: .
          fail-on-review: 'false'
```

Pin the Action to a reviewed full commit SHA in production. Run one step per project directory. Read the [inventory coverage and file limits](AUDIT.md) before enabling strict mode. An empty report cannot certify readiness.

| Input | Behavior |
| --- | --- |
| directory | A directory inside the checkout, defaulting to the repository root. No recursive scan. |
| fail-on-review | Set to 'true' to fail on pending review or coverage warnings. Invalid inputs always fail. |

Outputs are `review-count`, `warning-count` and `report` (one JSON line). Reports and logs may reveal tool choices, so keep sensitive runs private. The Action performs no network requests. GitHub downloads the Action and checkout separately.

## Try locally

Run `npx pqstamp@0.2.0 audit --json` on Node.js 24.8+. The Action and the CLI share the [same inventory implementation](https://github.com/umairinam76/Post-Quantum-Security/blob/v0.2.0/audit.js). The [main project](https://github.com/umairinam76/Post-Quantum-Security) includes the signing SDK and the n8n example.

MIT licensed. Developer preview. Independent review is welcome.
